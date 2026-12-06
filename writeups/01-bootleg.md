# [Web] Bootleg

**TL;DR:** A fake casino where the roulette outcome was seeded from a "secret" number stored inside my own session token. The IV of that token came from the same `java.util.Random` instance as the secret, so I recovered the generator state from public data, predicted every bet, and bought the flag.

**Challenge description**

Bootleg (medium, 50 pts, by TNAR5) was a betting site at `https://bootleg.tuctf.com`. You register, receive $100, and can play dice or roulette. The flag sits in the shop for **$1,000,000**. Every five minutes a new game starts and everyone's balance resets to $100, so the money has to be earned inside a single round.

**Recon**

`robots.txt` handed over two paths:

```
$ curl -s https://bootleg.tuctf.com/robots.txt
Disallow: /bkup/
Disallow: allowed.txt
```

`/allowed.txt` is a word list (`admin`, `apple`, `wizard`, `coffee`, `0`-`9`, ...) and explains the registration error I hit first: `Bad name. Try to find our allow list ;)`. Directory listing under `/bkup/` was disabled, but `/bkup/backup.zip` returned HTTP 200.

**Solution**

1. Register. The form is protected by an [altcha](https://altcha.org) proof-of-work widget. I let the widget solve once and decoded the hidden field to learn the scheme: the counter is appended to the nonce as a big-endian uint32, then `PBKDF2-HMAC-SHA512(password, salt, 80000, 32)` must start with `00`. *Why: solving it myself gave me a reusable register script instead of one browser session.*

2. Pass the username check. Digits are in the allow list, so `<allowed word><digits>` always passes, so I registered as `admin8471`. The validator also fails open: after 1000 failed guesses it returns `true`. *Why: knowing the exact check avoided pointless name guessing.*

3. Unpack the backup. `file` reported a ZipCrypto archive, so a candidate password is verifiable cheaply (last byte of the decrypted header vs. the high byte of the CRC-32), and a passing candidate gets a full decrypt + `inflateRaw` + CRC check. *Why: 1/256 false positives are cheap to filter, so the fast test costs almost nothing.*

4. Crack it. A Node script at ~7.5M candidates/second over `rockyou.txt` found the password at line ~3.5M: `sunflowers!`.

```bash
unzip -P 'sunflowers!' backup.zip
# bootleg/BootlegApplication.java, BLSessionTokenFactory.java, db/*.java
```

5. Read the source. Every bet is seeded from `rand + match + gameNum`, through `new Random(secretSauce).nextInt(37)`. `match` is my own bet counter, `gameNum` is printed on the front page, and `rand` lives inside the AES-encrypted cookie and looks secret. *Why: one unknown left meant the whole game was already deterministic.*

6. Notice the leak. The cookie is `base64(IV) + "." + base64(AES-CBC(JSON))`, and the token factory draws the IV from **the same `Random` instance**, right after `nextLong()`:

```java
Random rand = new Random();
node.put("rand", rand.nextLong());   // calls 1 and 2
byte[] iv = new byte[16];
rand.nextBytes(iv);                  // calls 3, 4, 5 and 6  <-- public
```

7. Recover the state. `java.util.Random` is a 48-bit LCG, `nextBytes` writes four bytes per call (little-endian), so the visible IV gives four 32-bit outputs. Try all 2^16 low halves of the first output, keep the one that reproduces the other three, then walk the LCG backwards three steps with the modular inverse of `A` to reach the state before `nextLong()`.

```python
MASK, A, C = (1 << 48) - 1, 0x5DEECE66D, 0xB
step = lambda s: (s * A + C) & MASK
INV  = pow(A, -1, 1 << 48)
inv  = lambda s: ((s - C) * INV) & MASK
S0   = inv(inv(inv(S3)))        # state after the 4 IV words
```

*Why: four outputs pin a 48-bit state completely, so the "secret" is derived, not guessed.*

8. Play. `match` cannot be observed directly, but a new game resets it. The reset happens on the first visit to `/` after the round timer (`data-seconds`) expires. So: wait for zero, load `/`, then for each bet predict `JavaRandom(rand + match + gameNum).nextInt(37)`, put the whole balance on that colour, and increment `match`.

```
0 M=0  pred=15 got=15 won=True bal=100
1 M=1  pred=4  got=4  won=True bal=200
...
13 M=13 pred=18 got=18 won=True bal=819200
READY 1638400
```

Fourteen logged wins, zero misses.

9. Buy the flag.

```
POST /shop/buy   item=flag
```

**Flag**

`TUCTF{...}`

**What I learned**

- Predictable randomness is a crypto bug even when the challenge looks like a logic bug. `java.util.Random` is not a secret store.
- Reading the source beat guessing: three lines in `BLSessionTokenFactory` decided the challenge.
- Leaked backups are still the cheapest way into a web app.

**Tools used**

Burp Suite, `curl`, `unzip`, Node.js (rockyou cracker), Python 3 (LCG recovery and betting script).

**Defender's view**

`java.util.Random` must never protect money or tokens; `SecureRandom` has no recoverable state. An IV must not be drawn from the same generator as a secret, and AES-GCM would additionally authenticate the cookie. Finally, source code should not be shipped in a password-protected zip on the same host.
