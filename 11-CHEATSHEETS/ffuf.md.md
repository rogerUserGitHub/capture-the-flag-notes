---
aliases:
  - ffuf
---
# ffuf - Web Fuzzer

Related: [[gobuster]] · [[burpsuite]]

## What is ffuf?

ffuf (Fuzz Faster U Fool) is a fast web fuzzer written in Go. It substitutes each entry from a wordlist into a placeholder (`FUZZ`) inside an HTTP request and reports responses that match a condition you define. It's faster than Burp Intruder (Community Edition) and more flexible than Gobuster for anything beyond directory brute-forcing.

**When to use it over Gobuster:** ffuf handles POST bodies, custom headers, multiple wordlists, vhost fuzzing, and parameter discovery. Gobuster is simpler for straight directory/file scanning. Use ffuf when you need to fuzz anything that isn't just a URL path.

---

## Basic Syntax

```
ffuf -w <wordlist> -u <url with FUZZ marker> [filters/matchers]
```

The `FUZZ` keyword is the default placeholder — ffuf replaces it with each line from the wordlist in turn.

---

## Core Flags

|Flag|Description|
|---|---|
|`-w`|Wordlist path. Append `:<MARKER>` to name it (e.g. `-w list.txt:W1`)|
|`-u`|Target URL — place `FUZZ` (or named marker) where input goes|
|`-X`|HTTP method (default: GET)|
|`-d`|POST body data|
|`-H`|Add a header (repeatable: `-H "X-Foo: bar" -H "Cookie: ..."`)|
|`-b`|Cookie string (shorthand for `-H "Cookie: ..."`)|
|`-t`|Threads (default: 40)|
|`-rate`|Max requests per second (rate limiting)|
|`-o`|Output file|
|`-of`|Output format: `json`, `csv`, `html`, `md`|
|`-v`|Verbose — show full URL and redirects|
|`-s`|Silent — suppress banner|
|`-recursion`|Recursively fuzz discovered directories|
|`-recursion-depth`|Max depth for recursion|
|`-e`|Extensions to append (e.g. `-e .php,.html,.txt`)|
|`-ic`|Ignore wordlist comments (lines starting with `#`)|

### Match Flags (show responses that match)

|Flag|Description|
|---|---|
|`-mc`|Match HTTP status codes (e.g. `-mc 200,301,302`)|
|`-ms`|Match response size (bytes)|
|`-mw`|Match word count in response|
|`-ml`|Match line count in response|
|`-mr`|Match regex in response body|

### Filter Flags (hide responses that match)

|Flag|Description|
|---|---|
|`-fc`|Filter HTTP status codes (e.g. `-fc 404` or `-fc 200`)|
|`-fs`|Filter by response size|
|`-fw`|Filter by word count|
|`-fl`|Filter by line count|
|`-fr`|Filter regex from response body|

> **Match vs Filter:** Use match (`-mc`, `-mr`) when you know what success looks like. Use filter (`-fc`, `-fs`) when you know what failure looks like. You often need both.

---

## Directory and File Enumeration

```bash
# Basic directory scan
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt \
  -u http://<target>/FUZZ

# With file extensions
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt \
  -u http://<target>/FUZZ \
  -e .php,.html,.txt,.bak,.zip

# Only show 200 responses
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt \
  -u http://<target>/FUZZ \
  -mc 200

# Recursive — scan discovered directories automatically
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt \
  -u http://<target>/FUZZ \
  -recursion -recursion-depth 2

# HTTPS — skip TLS verification
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt \
  -u https://<target>/FUZZ \
  -k
```

---

## Username Enumeration (POST Form)

Used when a signup or login form returns a different response for valid vs invalid usernames — e.g. "username already exists" vs "invalid email".

```bash
ffuf -w /usr/share/wordlists/SecLists/Usernames/Names/names.txt \
  -X POST \
  -d "username=FUZZ&email=x&password=x&cpassword=x" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://<target>/signup \
  -mr "username already exists"
```

**How to find the right string for `-mr`:**

1. Submit a username you _know_ exists manually in a browser
2. Check the response — find the unique string that only appears when the username is valid
3. Use that string in `-mr`

Save valid usernames to a file for the next step:

```bash
# ffuf output → manually note the matches, or parse the JSON output
ffuf ... -o results.json -of json
cat results.json | python3 -c "import sys,json; [print(r['input']['FUZZ']) for r in json.load(sys.stdin)['results']]" > valid_usernames.txt
```

---

## Login Brute Force (Multiple Wordlists)

When you have a short username list (from enumeration) and want to test it against a password list. Use named markers (`W1`, `W2`) to assign a wordlist to each position independently.

```bash
ffuf -w valid_usernames.txt:W1,/usr/share/wordlists/SecLists/Passwords/Common-Credentials/10-million-password-list-top-100.txt:W2 \
  -X POST \
  -d "username=W1&password=W2" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://<target>/login \
  -fc 200
```

### Choosing the Right Filter/Matcher for Login

Every app signals login success differently — check before running:

|App Behaviour on Success|Use|
|---|---|
|Returns 302 redirect|`-fc 200` (filter out failed 200s)|
|Returns 200 with "Welcome" in body|`-mr "Welcome"`|
|Returns 200 with different body size|`-fs <failed_size>`|
|Sets a new cookie on success|Check with `-v`, filter by size|

**How to find the failed response size:**

```bash
# Make one deliberate failed login, check the size in output
ffuf -w /dev/null:W1 -w /dev/null:W2 \
  -X POST -d "username=fakeuser&password=fakepass" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://<target>/login
# Note the Size: value — use that with -fs
```

Or in Burp: send a known-bad login to Repeater, note the response size → `ffuf ... -fs <that size>`.

> **Why enumerate usernames first?** 5 usernames × 100 passwords = 500 attempts (seconds). 10,000 usernames × 100 passwords = 1,000,000 attempts (slow, likely triggers lockouts). A short, high-quality username list from enumeration makes brute force practical.

---

## Virtual Host (vhost) Enumeration

Fuzzes the `Host` header to find hidden virtual hosts on the same IP.

```bash
ffuf -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt \
  -u http://<target>/ \
  -H "Host: FUZZ.<domain>" \
  -fs <default_response_size>
```

Get the default response size first:

```bash
curl -s -o /dev/null -w "%{size_download}" http://<target>/
```

Use that number with `-fs` to filter out the default "no vhost found" response.

---

## Subdomain Enumeration (DNS)

```bash
ffuf -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt \
  -u http://FUZZ.<domain>/ \
  -mc 200,301,302
```

---

## GET Parameter Fuzzing

Find hidden or undocumented GET parameters.

```bash
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/burp-parameter-names.txt \
  -u "http://<target>/page?FUZZ=value" \
  -fs <baseline_size>
```

Find the value that a known parameter accepts:

```bash
ffuf -w /usr/share/wordlists/SecLists/Fuzzing/LFI/LFI-Jhaddix.txt \
  -u "http://<target>/page?file=FUZZ" \
  -fs <baseline_size>
```

---

## POST Parameter Fuzzing

```bash
# Fuzz parameter names
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/burp-parameter-names.txt \
  -X POST \
  -d "FUZZ=value" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://<target>/api/endpoint \
  -fs <baseline_size>

# Fuzz parameter values (e.g. testing for IDOR)
ffuf -w ids.txt \
  -X POST \
  -d "id=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://<target>/api/user \
  -fs <baseline_size>
```

---

## Authenticated Fuzzing (With Session Cookie)

```bash
# Pass a session cookie to fuzz endpoints that require login
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt \
  -u http://<target>/admin/FUZZ \
  -b "session=<your_session_cookie>" \
  -mc 200,301,302,403
```

---

## JSON Body Fuzzing (APIs)

```bash
ffuf -w /usr/share/wordlists/SecLists/Usernames/Names/names.txt \
  -X POST \
  -d '{"username":"FUZZ","password":"password"}' \
  -H "Content-Type: application/json" \
  -u http://<target>/api/login \
  -mr "token"
```

---

## Useful Wordlists

|Path|Use Case|
|---|---|
|`SecLists/Discovery/Web-Content/common.txt`|Directory/file scan — quick|
|`SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt`|Directory/file scan — thorough|
|`SecLists/Discovery/Web-Content/burp-parameter-names.txt`|Parameter name fuzzing|
|`SecLists/Discovery/DNS/subdomains-top1million-5000.txt`|Subdomain/vhost fuzzing|
|`SecLists/Usernames/Names/names.txt`|Username enumeration|
|`SecLists/Passwords/Common-Credentials/10-million-password-list-top-100.txt`|Quick password brute force|
|`SecLists/Fuzzing/LFI/LFI-Jhaddix.txt`|LFI path traversal payloads|
|`/usr/share/wordlists/rockyou.txt`|Password brute force — comprehensive|

---

## eJPT Tips

- **Always establish a baseline first** — make one known-bad request manually, note the response size, and use `-fs <size>` to filter it. This avoids drowning in false positives.
- **`-mr` is more reliable than `-fc` for login forms** — status codes don't always change on success; response body content is more consistent.
- **Username enumeration before brute force** — always. A short list is the difference between a 5-minute attack and an hour-long one that trips lockouts.
- **Named markers for multiple positions** — `-w list1.txt:W1,list2.txt:W2` with `W1` and `W2` in the body/URL. Don't try to chain two `FUZZ` keywords in one request without naming them.
- **`-v` shows the full URL** — useful when fuzzing redirects or when you want to confirm exactly what's being sent.
- **Combine with Burp** — use Burp to capture and understand a request, then build an ffuf command from it. They complement each other well.