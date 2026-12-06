# TUCTF26 write-ups

Four web challenges from my first CTF, written up honestly: what I did, which tools I used, and where I ran somebody else's code.

Repo: <https://github.com/Misterz2008/tuctf26-writeups>

## Event

| | |
|---|---|
| Event | TUCTF26 |
| Dates | 4-6 December 2026 |
| Team | hoopers (2 players) |
| My category | web (4 challenges solved, all medium / 50 pts) |
| Also tried | crypto, no solves; I had only just started learning it |
| Result | Certificate of Completion, dated 6 December 2026: 191st overall, 111th in the university bracket |

The event rules allow publishing write-ups. Flags are redacted as `TUCTF{...}`, and instance hostnames and any captured session data are replaced with placeholders.

## Challenges

All four were **medium, 50 points**.

| # | Challenge | Category | Vulnerability | Tools | Write-up |
|---|-----------|----------|---------------|-------|----------|
| 1 | Bootleg | Web | Predictable `java.util.Random` seed recovered from the AES-CBC IV; ZipCrypto backup crackable with rockyou | Burp Suite, curl, unzip, Node.js, Python 3 | [01-bootleg.md](writeups/01-bootleg.md) |
| 2 | Stale Press | Web | WordPress 6.9.4, public **wp2shell** chain (CVE-2026-63030 + CVE-2026-60137), pre-auth admin + plugin webshell | nmap, public wp2shell PoC | [02-stale-press.md](writeups/02-stale-press.md) |
| 3 | SuperSync | Web | Internet-facing support replay console stored a live organizer session cookie | Browser, Burp Suite | [03-supersync.md](writeups/03-supersync.md) |
| 4 | MedGraph Reloaded | Web | GraphQL field-level authorization missing on nested resolvers (`SpecialistType.patients`, `PatientType.caseNotes`) | Burp Suite, introspection | [04-medgraph-reloaded.md](writeups/04-medgraph-reloaded.md) |

## What was my own work, and what was not

- **Bootleg**: my own work. I solved the proof-of-work, cracked the backup, recovered the `java.util.Random` state from the leaked IV, and wrote the betting script.
- **Stale Press**: **not my exploit.** I identified WordPress 6.9.4, matched it to the public wp2shell chain, and ran the public proof of concept `Icex0/wp2shell-poc` without modifying it. It created an administrator, installed a plugin webshell and executed `/readflag`. I can run this chain; I cannot yet rebuild it from the patch diff.
- **SuperSync**: my own work. The finding came from reading one news post and following a link to a support console that was reachable without a login.
- **MedGraph Reloaded**: my own work. I learned GraphQL during the event and built the nested query by hand in Burp.

## Repo layout

```
.
├── README.md
├── writeups/
│   ├── 01-bootleg.md
│   ├── 02-stale-press.md
│   ├── 03-supersync.md
│   └── 04-medgraph-reloaded.md
├── assets/
    └── certificate.pdf

```

## Post

LinkedIn post: [https://www.linkedin.com/feed/update/urn:li:share:7535452822608367616/](https://lnkd.in/p/dhErTdTu)
