# [Web] Stale Press

**TL;DR:** The site ran WordPress 6.9.4, one patch behind a public pre-auth RCE chain called wp2shell. I did not build the exploit: I found a public PoC on GitHub, ran it, and it created an administrator, uploaded a plugin webshell and executed `/readflag`.

**Challenge description**

Stale Press (medium, 50 pts) was a WordPress blog for the *Rusty Rivets Robotics Club* ("Build. Break. Rebuild. Repeat."). The target was a per-instance host, `https://<instance-id>.instances.tuctf.com`.

**Recon**

A service scan identified the platform and the version straight away:

```bash
sudo nmap -A <instance-id>.instances.tuctf.com
```

```
443/tcp open  ssl/https
|_http-title: Rusty Rivets Robotics Club &#8211; Build. Break. Rebuild. Repeat.
|_http-generator: WordPress 6.9.4
|_http-server-header: envoy
```

`http-generator` gave an exact version, not a guess. That was the whole recon phase: one number.

**Solution**

1. Identify the version. Nmap reported WordPress **6.9.4**, so I searched for "wordpress 6.9.4 vulnerabilities" instead of poking at the site blindly. *Why: an exact version turns recon into a search problem.*

2. Find the matching bug. The result was the **wp2shell RCE chain (CVE-2026-63030 + CVE-2026-60137)**, discovered after 6.9.4 shipped, listed in CISA's Known Exploited Vulnerabilities catalog and fixed in **6.9.5**. It combines routing confusion in the REST API endpoint `/wp-json/batch/v1` (CVE-2026-63030) with SQL injection in `WP_Query` via `author__not_in` (CVE-2026-60137) to reach unauthenticated remote code execution.

3. Find a public exploit. I searched GitHub and found `Icex0/wp2shell-poc`. **I did not write it and I did not modify it.** I ran it as documented.

4. Run it. One command, with the target and the command I wanted to execute:

```bash
./wp2shell.py shell https://<instance-id>.instances.tuctf.com --cmd 'cd / ; /readflag'
```

The script does four things, all visible in its own output:

```
[!] No credentials supplied; attempting pre-auth administrator creation.
[*] Creating administrator through the SQLi-to-customizer bridge...
[+] Administrator created: wp2_<redacted>
[+]     password: <redacted>
[*] Authenticating as 'wp2_<redacted>'...
[+] Webshell: https://<instance-id>.instances.tuctf.com/wp-content/plugins/wp2shell_<id>/wp2shell_<id>.php
```

5. Read the flag from the command output:

```
TUCTF{...}
```

6. Note the cleanup. The script deleted its own administrator account and removed the webshell plugin at the end. That is good etiquette on a CTF box, and it is also why a log review afterwards can look almost clean.

**Flag**

`TUCTF{...}`

**What I learned**

- Version banners are the fastest way into a WordPress box. `http-generator` gave me an exact number and the exploit followed from it.
- Using a public exploit is honest work but shallow work. I can now run a chain like this end to end, but I cannot yet explain how the batch routing confusion and the `author__not_in` injection actually connect, or rebuild it from the patch diff.
- The rules allowed publishing write-ups, so I am naming the tool I used rather than describing it as my own.

**Tools used**

`nmap`, a web search, the public `wp2shell` PoC written by Icex0.

**Defender's view**

WordPress 6.9.5 fixes both issues, so this was a patching failure, and a version banner told me exactly which patch was missing. Detection should watch for new administrator accounts, for plugin directories that appear and vanish within minutes, and for `POST /wp-json/batch/v1` from unauthenticated clients.
