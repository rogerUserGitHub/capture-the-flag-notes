# Burp Suite - Web Application Testing

## What is Burp Suite?

Burp Suite is a web application security testing platform. It sits between your browser and the target as a proxy, intercepting and allowing you to modify every HTTP/HTTPS request and response. The Community Edition (free) covers everything needed for eJPT.

**When to use it:** Any time you find a web application — login forms, file uploads, API endpoints, or anything you want to inspect, modify, or replay.

---

## Setup — Browser Proxy Configuration

Burp listens on `127.0.0.1:8080` by default. You need to tell your browser to route traffic through it.

### Firefox (Recommended for Burp)

```
Settings → Network Settings → Manual proxy:
  HTTP Proxy: 127.0.0.1   Port: 8080
  ☑ Also use this proxy for HTTPS
```

Or install the **FoxyProxy** extension — lets you toggle the proxy on/off with one click without changing system settings each time.

### curl Through Burp

```bash
curl -x http://127.0.0.1:8080 http://<target>
curl -x http://127.0.0.1:8080 -k https://<target>   # -k for HTTPS
```

### Installing the Burp CA Certificate (for HTTPS)

Without this, Burp can't intercept HTTPS — your browser will show a certificate error on every HTTPS site.

```
1. Start Burp → ensure proxy is running on 127.0.0.1:8080
2. With browser pointing at Burp, go to: http://burpsuite
3. Click "CA Certificate" → download cacert.der
4. Firefox: Settings → Privacy & Security → Certificates → Import
   ☑ Trust this CA to identify websites
```

---

## Core Tools

### Proxy — Intercept and Inspect Traffic

The foundation of Burp. Every request your browser makes passes through here.

```
Proxy → Intercept → "Intercept is on"
```

- **Forward** — send the request as-is
- **Drop** — discard the request
- **Action** — send to another Burp tool (Repeater, Intruder, etc.)
- **HTTP history** — log of all requests even when intercept is off — use this to find requests to analyse without stopping traffic

> **Tip:** Keep intercept **off** most of the time and use HTTP history instead. Intercepting every request is slow and annoying. Turn it on only when you want to modify a specific request.

### Repeater — Manually Modify and Replay Requests

Send a request to Repeater to modify it and resend as many times as you want. Essential for testing parameters, auth, and injection.

```
Right-click any request → Send to Repeater (Ctrl+R)
Repeater tab → modify request → Send → inspect response
```

**Common uses:**

- Test different values in a parameter
- Add, remove, or modify headers
- Test authentication bypass (remove auth header, change user ID)
- Manually test for SQLi, XSS, path traversal
- Replay a login request with different credentials

### Intruder — Automated Payload Injection

Intruder automates sending many requests with different payloads — used for brute forcing, fuzzing, and enumeration.

> **Note:** Community Edition throttles Intruder heavily (slow). Use `ffuf` or `hydra` for speed-critical brute forcing. Intruder is still useful for smaller targeted attacks.

#### Setting Up an Attack

```
1. Send request to Intruder (Ctrl+I)
2. Positions tab → Clear § → highlight the parameter to fuzz → Add §
   e.g. username=§admin§&password=§password§
3. Payloads tab → load a wordlist
4. Start Attack
```

#### Attack Types

|Type|Use Case|
|---|---|
|**Sniper**|One payload position, one list — tests each value in turn. Most common.|
|**Battering Ram**|Multiple positions, same payload in all — useful when same value goes in multiple fields|
|**Pitchfork**|Multiple positions, multiple lists in parallel — list 1 → position 1, list 2 → position 2. Good for username:password pairs|
|**Cluster Bomb**|Multiple positions, all combinations of all lists — thorough but generates huge request counts|

#### Reading Results

Sort by **Status** or **Length** — a different response length usually means a different result (successful login, found path, valid user, etc.).

### Scanner (Pro only)

Automated vulnerability scanner — not available in Community Edition. On eJPT use Nikto instead.

### Decoder — Encode and Decode Data

Quickly encode or decode values you find in requests/responses.

```
Decoder tab → paste value → select encoding
```

|Encoding|When You'll See It|
|---|---|
|URL encoding|`%20` = space, `%27` = `'` — common in GET parameters|
|Base64|Long strings ending in `==` — often tokens, cookies, serialised data|
|HTML entities|`&amp;` `&lt;` `&gt;` — in web page source|
|Hex|Raw byte values|

```
# Common workflow:
# 1. Copy a cookie or token value from Proxy
# 2. Paste into Decoder
# 3. Decode as Base64 → see plaintext
# 4. Modify value → re-encode → paste back into Repeater
```

### Comparer — Diff Two Responses

Paste two responses to highlight exactly what differs between them — useful when you're not sure if a response changed.

```
Right-click response → Send to Comparer
Comparer → compare by Words or Bytes
```

**Common use:** Compare a valid login response vs a failed login response to understand what changes — then use that difference in Intruder to identify successes.

---

## Common Workflows

### Testing a Login Form

```
1. Proxy → HTTP history → find the POST /login request
2. Right-click → Send to Repeater
3. Modify username and password values → Send
4. Check response: redirect = success, "Invalid" = fail
5. For brute force → Send to Intruder
   Attack type: Pitchfork
   Position 1: username field → load users.txt
   Position 2: password field → load passwords.txt
   Sort results by Length or Status
```

### Testing for SQL Injection Manually

```
1. Find a parameter in a GET or POST request
2. Send to Repeater
3. Try these payloads one at a time in the parameter:
   '
   ''
   ' OR '1'='1
   ' OR '1'='1'--
   ' OR 1=1--
   admin'--
4. Look for: database errors, different page content, login bypass
```

### Testing for Path Traversal

```
1. Find a parameter that loads a file (e.g. ?file=image.jpg)
2. Send to Repeater
3. Try:
   ?file=../../../etc/passwd
   ?file=....//....//....//etc/passwd
   ?file=%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd   (URL encoded)
4. If you see /etc/passwd contents in the response — path traversal confirmed
```

### Intercepting and Modifying a File Upload

```
1. Intercept is on
2. Upload a file through the web form
3. Request appears in Proxy — modify before forwarding:
   - Change filename: shell.jpg → shell.php
   - Change Content-Type: image/jpeg → application/x-php
   - Replace file content with a webshell
4. Forward → check if upload succeeded
```

### Scanning a Target with Active Scan (Passive only in Community)

In Community Edition, Burp runs **passive scanning** automatically as you browse — it flags issues it sees without sending additional requests. Check the **Dashboard** tab for findings.

For active scanning use Nikto alongside Burp.

---

## Useful Shortcuts

|Shortcut|Action|
|---|---|
|`Ctrl+R`|Send to Repeater|
|`Ctrl+I`|Send to Intruder|
|`Ctrl+S`|Send to Scanner (Pro)|
|`Ctrl+U`|URL encode selection|
|`Ctrl+Shift+U`|URL decode selection|
|`Ctrl+F`|Search in request/response|
|`Ctrl+Z`|Undo in editor|
|`F12`|Toggle intercept|

---

## Tips and Gotchas

- **HTTP history is your best friend** — browse the app normally with intercept off, then go back through history to find interesting requests. Much faster than intercepting everything.
- **Right-click is powerful** — right-clicking any request gives you send to Repeater/Intruder, copy as curl command, and more.
- **Copy as curl** — right-click a request → Copy as curl command → paste into terminal. Useful for scripting or sharing.
- **Match and Replace** — `Proxy → Options → Match and Replace` lets you automatically modify every request (e.g. swap a cookie value, add a header) without manual interception.
- **Scope** — set a target scope (`Target → Scope`) so Burp only logs traffic to your target, not every site your browser loads.
- **Save your project** — Burp Community doesn't save projects on exit. Export important requests from history before closing.
- **HTTPS not intercepting?** — you haven't installed the CA cert. See Setup above.
- **Community Intruder is slow** — for anything needing speed use `hydra` (login brute force) or `ffuf` (directory/parameter fuzzing) and use Burp to understand the request format first.

---

## eJPT Tips

- **Always set up Burp at the start** of any web engagement — even if you don't use it immediately, having history running means you won't miss requests.
- The **HTTP history tab** often reveals API calls, hidden parameters, and authentication tokens you'd never find by looking at the page source.
- Use **Repeater** to manually test anything suspicious before running automated tools — it's faster to confirm a finding by hand first.
- **Decoder** is useful for reading JWT tokens, base64-encoded cookies, and URL-encoded parameters — paste and decode in seconds.
- If you find a request that changes behaviour based on a parameter — **send to Intruder**, load a wordlist, and let it run while you do other things.