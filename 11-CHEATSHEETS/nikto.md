# Nikto - Web Vulnerability Scanner

Related: [[gobuster]] · [[web_enumeration]]

## What is Nikto?

Nikto is an automated web server scanner that checks for common vulnerabilities, misconfigurations, outdated software, and dangerous files. It's noisy (not stealthy) but fast — good for a quick automated sweep of a web target.

**When to use it:** After confirming a web server is up. Run it alongside Gobuster — they complement each other. Nikto checks for known issues; Gobuster finds hidden content.

> Nikto is **not stealthy** — it will appear in server logs. Fine for labs and eJPT, avoid on real engagements without permission.

---

## Basic Usage

```bash
# Basic scan
nikto -h http://target.com

# HTTPS target
nikto -h https://target.com

# Non-standard port
nikto -h http://target.com -p 8080

# Target by IP
nikto -h 10.10.10.10
```

---

## Useful Flags

|Flag|Description|
|---|---|
|`-h`|Target host or URL — **required**|
|`-p`|Port (default: 80)|
|`-ssl`|Force SSL/HTTPS|
|`-id <user:pass>`|HTTP Basic Auth credentials|
|`-o <file>`|Save output to file|
|`-Format <fmt>`|Output format: `txt`, `csv`, `html`, `xml`|
|`-Tuning <x>`|Scan tuning — filter test types (see below)|
|`-timeout`|Request timeout in seconds|
|`-useproxy`|Route through proxy (set in `nikto.conf`)|
|`-C all`|Check all CGI directories|

---

## Common Examples

```bash
# Scan and save output as HTML report
nikto -h http://target.com -o report.html -Format html

# Scan specific port with SSL
nikto -h target.com -p 8443 -ssl

# Authenticated scan (Basic Auth)
nikto -h http://target.com -id admin:password

# Scan through Burp Suite proxy
nikto -h http://target.com -useproxy http://127.0.0.1:8080

# Tune scan to only check for interesting files and misconfigs
nikto -h http://target.com -Tuning 23
```

---

## Scan Tuning (`-Tuning`)

Tuning filters which tests Nikto runs — useful for reducing noise or focusing on specific issues.

|Value|Test Type|
|---|---|
|`1`|Interesting files / seen in logs|
|`2`|Misconfiguration|
|`3`|Information disclosure|
|`4`|Injection (XSS, SSI)|
|`5`|Remote file retrieval|
|`6`|Denial of Service|
|`7`|Remote file retrieval (server root)|
|`8`|Command execution|
|`9`|SQL injection|
|`0`|File upload|
|`x`|Reverse tuning — run everything _except_ this|

```bash
# Only run misconfiguration and info disclosure checks
nikto -h http://target.com -Tuning 23

# Everything except DoS (safe for fragile lab machines)
nikto -h http://target.com -Tuning x6
```

---

## What Nikto Finds

- Outdated server software with known CVEs
- Default files and pages left on the server (`/phpinfo.php`, `/test.php`)
- Dangerous HTTP methods enabled (`PUT`, `DELETE`, `TRACE`)
- Missing security headers (`X-Frame-Options`, `Content-Security-Policy`)
- Default credentials on common apps
- Exposed admin interfaces
- Directory indexing enabled
- Shellshock, Heartbleed, and other classic vulnerabilities

---

## eJPT Tips

- Nikto output is verbose — look for lines marked `OSVDB` or `+ ...` as these are actual findings.
- **Run it in the background** while you manually explore the site — it's slow but hands-off.
- It won't find everything Gobuster finds (it's not a directory brute-forcer) — use both.
- If a finding mentions a CVE, look it up with `searchsploit` immediately.
- Use `-o report.html -Format html` for cleaner reading of results.