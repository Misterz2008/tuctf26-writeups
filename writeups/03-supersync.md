# [Web] SuperSync

**TL;DR:** A news post announced an internal "request replay console", and it was reachable from the internet without a login. One ticket contained a capture of an organizer's dashboard request, including a valid session cookie, which I replayed in Burp Suite.

**Challenge description**

SuperSync (medium, 50 pts) was a small company site at `https://supersync.tuctf.com`.

**Recon**

I read the site content instead of scanning ports first. I opened the news index, found exactly one clickable article and read it:

```
https://supersync.tuctf.com/news
https://supersync.tuctf.com/news/october-update
```

The article described a new feature for support staff:

> The biggest addition is a request replay console for support engineers. When an issue is hard to reproduce, support can now attach a capture of the affected HTTP requests to the ticket and replay them against a staging environment. The console lives alongside our other internal support tools at `/support/replay`.

That is a description of an internal tool, published on a public marketing page, with the path spelled out.

**Solution**

1. Open the console. The path from the article worked directly, with no login:

```
https://supersync.tuctf.com/support/replay
```

*Why: an internal tool that answers an anonymous request is already the bug; everything after that is just reading.*

2. It listed four tickets. I opened each one, and ticket **4418** had an entry called *"Request 4 · Request organizer dashboard"*. *Why: the ticket title already says the capture is a privileged page, not a public one.*

3. Read the capture. It contained a full request and the recorded response:

```http
Request

GET /organizer/dashboard HTTP/1.1
Host: supersync.local
User-Agent: Mozilla/5.0
Cookie: summit_session=CONF-xxxx-xxxx-xxxx

Recorded response

HTTP/1.1 502 Bad Gateway
Content-Type: text/html
X-Cache: HIT (stale)

<html><body>Upstream error</body></html>
```

The response was useless (an upstream error served from a stale cache), but the **request** carried a session cookie for the organizer account. Support tooling had stored a live credential in a place I could read. *Why: the value of the ticket is the header, not the body.*

4. Replay it. In Burp Suite I enabled interception for `/organizer/dashboard`, loaded the page on the real host, and replaced the `Cookie` header with the one from the ticket:

```http
Cookie: summit_session=CONF-xxxx-xxxx-xxxx
```

5. The application accepted the cookie and returned the organizer dashboard, which held an *"Organizer Notes"* section with a pinned internal note. That note contained the flag.

**Flag**

`TUCTF{...}`

**What I learned**

- Read the text before touching the tools. The vulnerability was announced in a blog post.
- Support and debug tooling is attack surface. A replay console that stores real cookies is a credential store, and if it is internet-facing and needs no login, anyone can read it.
- A recorded 502 tells you nothing about the data, but the request that produced it can still be worth more than the response.

**Tools used**

Browser, Burp Suite (Proxy interception).

**Defender's view**

Internal consoles belong behind authentication and a network boundary, not on a path announced in a public post. Captured traffic must be redacted before it is stored: session identifiers, `Set-Cookie` values and `Authorization` headers should be stripped or masked. Sessions seen in support artifacts should be short-lived and rotated, and organizer-level access should require more than one static cookie.
