---
aliases:
  - curl
---
# curl - HTTP Request Cheatsheet

Related: [[burpsuite]]

## What is curl?

curl is a command-line tool for making HTTP (and other protocol) requests. In web enumeration and penetration testing it's used to probe web servers, inspect headers, submit forms, test authentication, and interact with APIs — all without a browser.

---

## Basic Syntax

```
curl [flags] <url>
```

By default curl sends a **GET** request and prints the response body to the terminal.

---

## Essential Flags

|Flag|Description|
|---|---|
|`-I` / `--head`|Fetch headers only (HEAD request)|
|`-v` / `--verbose`|Show full request and response including headers|
|`-s` / `--silent`|Suppress progress bar and error messages|
|`-o <file>`|Save response body to a file|
|`-O`|Save with the remote filename|
|`-L` / `--location`|Follow redirects (301, 302)|
|`-k` / `--insecure`|Skip TLS certificate verification|
|`-x <proxy>`|Route request through a proxy|
|`-u <user:pass>`|HTTP Basic Auth credentials|
|`-b <cookie>`|Send cookies with request|
|`-c <file>`|Save cookies to a file|
|`-A <string>`|Set custom User-Agent|
|`-H <header>`|Add a custom header|
|`-d <data>`|Send POST data|
|`-X <method>`|Specify HTTP method (GET, POST, PUT, DELETE, etc.)|
|`-w <format>`|Output specific info after request (status code, timing etc.)|

---

## Viewing Requests and Responses

```bash
# Headers only (HEAD request) — fast way to fingerprint a server
curl -I http://target.com

# Verbose — shows full request headers sent AND response headers received
curl -v http://target.com

# Show only the HTTP status code
curl -s -o /dev/null -w "%{http_code}" http://target.com

# Show status code + final URL (after redirects)
curl -s -o /dev/null -w "%{http_code} %{url_effective}" -L http://target.com

# Suppress body — only show headers (alternative to -I)
curl -s -D - -o /dev/null http://target.com
# -D - dumps headers to stdout
```

### Reading the Verbose Output

```
> GET / HTTP/1.1          ← lines starting with > are YOUR request
> Host: target.com
> User-Agent: curl/7.88
>
< HTTP/1.1 200 OK         ← lines starting with < are the SERVER response
< Server: Apache/2.4.49
< X-Powered-By: PHP/7.4
< Set-Cookie: PHPSESSID=abc123
<
```

> **eJPT tip:** Always check `Server:`, `X-Powered-By:`, and `Set-Cookie:` — they reveal the tech stack and confirm the backend language.

---

## GET Requests

```bash
# Basic GET
curl http://target.com

# GET with query string parameters
curl "http://target.com/search?q=admin&page=1"

# Follow redirects
curl -L http://target.com

# Save response to file
curl -o index.html http://target.com

# Download a file keeping its remote name
curl -O http://target.com/files/backup.zip

# Skip TLS verification (self-signed certs in labs)
curl -k https://target.com
```

---

## POST Requests

```bash
# POST with form data (application/x-www-form-urlencoded)
curl -X POST -d "username=admin&password=admin" http://target.com/login

# Shorthand — curl infers POST when -d is used, -X POST not strictly needed
curl -d "username=admin&password=admin" http://target.com/login

# POST with JSON body (application/json)
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' \
  http://target.com/api/login

# POST with JSON from a file
curl -X POST \
  -H "Content-Type: application/json" \
  -d @payload.json \
  http://target.com/api/login

# POST multipart form (file upload)
curl -X POST \
  -F "file=@shell.php" \
  -F "submit=Upload" \
  http://target.com/upload
```

> **eJPT tip:** Use `-F` for file uploads — it sends `multipart/form-data`, which is what HTML file upload forms expect. Using `-d` for uploads won't work.

---

## Custom Headers

```bash
# Set a specific Content-Type
curl -H "Content-Type: application/json" http://target.com

# Set multiple headers
curl -H "Content-Type: application/json" \
     -H "Accept: application/json" \
     http://target.com/api/

# Set Authorization header (Bearer token)
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..." http://target.com/api/

# Set Authorization header (API key)
curl -H "X-API-Key: abc123secret" http://target.com/api/

# Change User-Agent (pretend to be a browser)
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" http://target.com

# Add a Referer header
curl -H "Referer: http://target.com/admin" http://target.com/dashboard

# Add a custom Host header (virtual host enumeration)
curl -H "Host: dev.target.com" http://10.10.10.10
```

---

## Authentication

```bash
# HTTP Basic Auth
curl -u admin:password http://target.com/admin

# HTTP Basic Auth — prompt for password (safer, doesn't appear in shell history)
curl -u admin http://target.com/admin

# Digest Auth
curl --digest -u admin:password http://target.com/admin

# Bearer token (JWT)
curl -H "Authorization: Bearer <token>" http://target.com/api/profile

# Send session cookie manually
curl -b "PHPSESSID=abc123def456" http://target.com/dashboard

# Save cookies from a response (login and store the session)
curl -c cookies.txt -d "username=admin&password=admin" http://target.com/login

# Send saved cookies in a follow-up request
curl -b cookies.txt http://target.com/dashboard

# Full login → authenticated request flow
curl -c cookies.txt -d "username=admin&password=admin" http://target.com/login
curl -b cookies.txt http://target.com/admin/panel
```

---

## Other HTTP Methods

```bash
# PUT — upload or replace a resource
curl -X PUT -d "new content" http://target.com/file.txt

# DELETE — delete a resource
curl -X DELETE http://target.com/api/user/5

# PATCH — partial update
curl -X PATCH \
  -H "Content-Type: application/json" \
  -d '{"email":"new@email.com"}' \
  http://target.com/api/user/5

# OPTIONS — check what methods the server allows
curl -X OPTIONS -v http://target.com/
# Look for: Allow: GET, POST, PUT, DELETE...

# TRACE — may be enabled on misconfigured servers (XST vulnerability)
curl -X TRACE http://target.com/
```

> **eJPT tip:** Run `OPTIONS` against interesting endpoints. If `PUT` or `DELETE` are allowed without authentication, that's a finding.

---

## Working with HTTPS / TLS

```bash
# Ignore certificate errors (self-signed certs in labs)
curl -k https://target.com

# Specify a CA cert bundle
curl --cacert /path/to/ca.crt https://target.com

# Client certificate authentication
curl --cert client.crt --key client.key https://target.com

# Show TLS certificate info
curl -v -I https://target.com 2>&1 | grep -A 10 "Server certificate"
```

---

## Proxying Through Burp Suite

Route curl traffic through Burp Suite (running on 127.0.0.1:8080) to intercept and inspect requests.

```bash
# Proxy HTTP traffic through Burp
curl -x http://127.0.0.1:8080 http://target.com

# Proxy HTTPS traffic through Burp (need -k for Burp's cert)
curl -x http://127.0.0.1:8080 -k https://target.com

# Proxy + verbose to see everything
curl -x http://127.0.0.1:8080 -k -v https://target.com/login \
  -d "username=admin&password=test"
```

---

## Useful Recon One-Liners

```bash
# Check if a path exists (status code only)
curl -s -o /dev/null -w "%{http_code}" http://target.com/admin

# Check multiple paths quickly
for path in admin login robots.txt .env config.php; do
  echo -n "$path: "
  curl -s -o /dev/null -w "%{http_code}\n" http://target.com/$path
done

# Download robots.txt and sitemap
curl -s http://target.com/robots.txt
curl -s http://target.com/sitemap.xml

# Extract all links from a page
curl -s http://target.com | grep -oP 'href="[^"]*"' | sort -u

# Check for common sensitive files
for f in .env .git/config wp-config.php config.php backup.zip db.sql; do
  code=$(curl -s -o /dev/null -w "%{http_code}" http://target.com/$f)
  [ "$code" != "404" ] && echo "$f → $code"
done

# Grab the page title
curl -s http://target.com | grep -oP '(?<=<title>)[^<]+'

# Virtual host probing (try different Host headers on same IP)
curl -H "Host: admin.target.com" http://10.10.10.10
curl -H "Host: dev.target.com" http://10.10.10.10
curl -H "Host: staging.target.com" http://10.10.10.10
```

---

## Timing and Performance

```bash
# Show timing breakdown (DNS lookup, connect, TTFB, total)
curl -s -o /dev/null -w "
DNS:        %{time_namelookup}s
Connect:    %{time_connect}s
TLS:        %{time_appconnect}s
Pre-trans:  %{time_pretransfer}s
Redirect:   %{time_redirect}s
TTFB:       %{time_starttransfer}s
Total:      %{time_total}s
" http://target.com

# Set a timeout (don't hang on unresponsive servers)
curl --max-time 5 http://target.com

# Set connection timeout separately
curl --connect-timeout 3 http://target.com
```

---

## eJPT Tips

- **`curl -I` before everything** — headers often reveal server software, PHP version, and CMS before you run any other tool.
- **Always try `-k` on HTTPS targets in labs** — self-signed certs will cause errors without it.
- **Cookie flow matters** — use `-c` to save cookies on login, then `-b` to send them on subsequent requests. Many labs gate content behind a session.
- **`-L` for redirects** — without it, curl stops at the 301/302 and you miss the actual page.
- **`-x 127.0.0.1:8080`** — route through Burp to intercept any curl request for inspection or modification.
- **Test HTTP methods** — some lab servers allow `PUT` or `DELETE` without auth. A quick `OPTIONS` check costs seconds.
- **The sensitive file loop** above is a fast manual check for common misconfigs — run it before a full Gobuster scan.