# Gobuster - Web Enumeration

## What is Gobuster?

Gobuster is an open-source tool written in Go used to brute-force hidden content on web servers. Manual browsing and OSINT can only reveal what's visible — Gobuster sends hundreds or thousands of requests automatically to discover directories, files, subdomains, and virtual hosts that aren't linked anywhere.

**When to use it:** Any time you find a web server (port 80, 443, 8080, 8443). Always run Gobuster early — hidden directories often lead to login panels, config files, and flags.

Gobuster is pre-installed on Kali Linux and the AttackBox.

---

## Modes

Gobuster has three main modes depending on what you're looking for:

|Mode|What it Does|
|---|---|
|`dir`|Brute-force directories and files on a web server|
|`dns`|Enumerate subdomains of a domain|
|`vhost`|Enumerate virtual hosts (different sites on the same IP)|

---

## Global Flags (work in all modes)

|Flag|Description|
|---|---|
|`-t` / `--threads`|Number of concurrent threads (default: 10) — increase for speed|
|`-w` / `--wordlist`|Path to wordlist — **required** in all modes|
|`-o` / `--output`|Save results to a file instead of printing to terminal|
|`--delay`|Wait between requests — useful against rate-limited servers|
|`-v` / `--verbose`|Show more detail including errors and redirects|
|`-q` / `--quiet`|Suppress the banner and progress — cleaner output|

---

## Wordlists

A good wordlist is critical — Gobuster can only find what's in its list. The best collection is **SecLists**, pre-installed on Kali at `/usr/share/wordlists/SecLists/`.

|Wordlist Path|Use Case|
|---|---|
|`/usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt`|Quick scan — most common dirs/files (~4600 entries)|
|`/usr/share/wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt`|Thorough scan (~220k entries, slower)|
|`/usr/share/wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-small.txt`|Fast but less coverage|
|`/usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt`|Subdomain enumeration|
|`/usr/share/wordlists/dirb/common.txt`|Alternative if SecLists not available|

> **eJPT tip:** Start with `common.txt` for speed. If you find something promising but want more coverage, re-run with the medium list.

---

## dir Mode — Directory and File Enumeration

The most commonly used mode. Tries each word in the wordlist as a path on the target web server and reports back which ones exist.

### Basic Syntax

```bash
gobuster dir -u "http://TARGET" -w /path/to/wordlist
```

Both `-u` and `-w` are required — Gobuster will error without them.

### Common Examples

```bash
# Basic directory scan
gobuster dir -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt

# Search for specific file types (php, txt, html, js)
gobuster dir -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -x php,txt,html,js

# Faster scan with more threads
gobuster dir -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -t 50

# Save output to file
gobuster dir -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -o gobuster_results.txt

# HTTPS target — skip TLS verification (common in lab environments with self-signed certs)
gobuster dir -u "https://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -k

# Show only specific status codes (filter noise)
gobuster dir -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -s 200,301,302

# Follow redirects (see where 302s go)
gobuster dir -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -r

# Non-standard port
gobuster dir -u "http://10.114.146.126:8080" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt

# Full recommended scan — extensions + output + threads
gobuster dir -u "http://10.114.146.126" \
  -w /usr/share/wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -x php,txt,html,js,bak,zip \
  -t 50 \
  -o dir_scan.txt
```

### dir Mode Flags

|Flag|Description|
|---|---|
|`-u`|Target URL — **required**|
|`-w`|Wordlist — **required**|
|`-x`|File extensions to append to each word (e.g. `-x php,txt`)|
|`-r`|Follow HTTP redirects|
|`-k`|Skip TLS certificate verification|
|`-s`|Only show these status codes (e.g. `-s 200,301`)|
|`-b`|Blacklist status codes — hide these from output (default: 404)|
|`-a`|Set a custom User-Agent string|
|`--cookies`|Pass cookies with each request (for authenticated scans)|
|`-H`|Add custom HTTP headers|

---

## Understanding the Output

```
/assets       (Status: 301) [Size: 178] [--> http://target/assets/]
/contact      (Status: 200) [Size: 3108]
/customers    (Status: 302) [Size: 0]   [--> /customers/login]
/development.log (Status: 200) [Size: 27]
/private      (Status: 301) [Size: 178] [--> http://target/private/]
/robots.txt   (Status: 200) [Size: 46]
```

### HTTP Status Codes — What They Mean

|Status|Meaning|Action|
|---|---|---|
|`200 OK`|Page exists and is accessible|**Investigate** — open in browser|
|`301 Moved Permanently`|Redirects to another URL (shown in output)|Follow the redirect|
|`302 Found`|Temporary redirect — often to a login page|**Note it** — login panel found|
|`403 Forbidden`|Exists but you don't have access|Worth noting — try other methods|
|`401 Unauthorized`|Requires authentication|Try default creds|
|`404 Not Found`|Doesn't exist|Gobuster hides these by default|
|`500 Server Error`|Something broke on the server|Could indicate a vulnerability|

### What to Look For

- **Login panels** — `/admin`, `/login`, `/customers/login` → try default credentials
- **Log files** — `/development.log`, `/error.log` → may contain credentials, stack traces, internal paths
- **Backup files** — `/backup.zip`, `/config.bak`, `/db.sql` → use `-x zip,bak,sql`
- **Config files** — `/config.php`, `/.env`, `/wp-config.php` → often contain database passwords
- **robots.txt** — lists paths the site tries to hide from search engines — always check manually
- **sitemap.xml** — lists all pages the site wants indexed — good map of the app
- **Admin panels** — `/admin`, `/administrator`, `/manager`, `/phpmyadmin`

---

## dns Mode — Subdomain Enumeration

Used when you have a domain name and want to find subdomains (e.g. `admin.example.com`, `dev.example.com`).

```bash
# Basic subdomain enumeration
gobuster dns -d example.com -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt

# Show IP addresses of found subdomains
gobuster dns -d example.com -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -i

# Save results
gobuster dns -d example.com -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -o dns_results.txt
```

> **dns mode flags:**
> 
> - `-d` — target domain name (required)
> - `-i` — show IP addresses of found subdomains
> - `-r` — use a custom DNS resolver (e.g. `-r 8.8.8.8`)

---

## vhost Mode — Virtual Host Enumeration

Web servers can host multiple websites on one IP address, distinguished by the `Host` header. Vhost mode brute-forces these.

```bash
# Virtual host enumeration
gobuster vhost -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt

# Append domain to wordlist entries automatically
gobuster vhost -u "http://10.114.146.126" -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain
```

> **When to use vhost vs dns:** Use `dns` when you have a real domain and working DNS. Use `vhost` when the target is an IP address or a custom domain in a lab (the DNS isn't real — the server just checks the Host header).

---

## eJPT Tips

- **Always run Gobuster on any open HTTP/HTTPS port** — web apps often hide admin panels and sensitive files.
- **Check `robots.txt` and `sitemap.xml` manually first** — quick wins before running a full scan.
- **Use `-x php,txt,html,bak,zip`** — many flags are files, not just directories. Without `-x`, Gobuster only looks for directories.
- **`-k` for HTTPS labs** — lab environments almost always use self-signed certificates; without `-k` Gobuster will error.
- **Try 403s with other tools** — a 403 means the resource exists. Try accessing it with modified headers, different HTTP methods, or path traversal.
- **`/development.log`, `/.env`, `/config.php`** — these are exam gold. Always try log and config file extensions.
- **Scan subdirectories you find** — if you discover `/admin/`, scan that too: `gobuster dir -u http://target/admin/ -w ...`
- **Save output** — use `-o` so you can review results after the scan finishes.

### Recommended eJPT Workflow

```bash
# Step 1: Quick scan to get the lay of the land
gobuster dir -u "http://<target>" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -t 50

# Step 2: File extension scan — find config/log/backup files
gobuster dir -u "http://<target>" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -x php,txt,html,bak,zip,sql -t 50

# Step 3: Deeper scan if needed
gobuster dir -u "http://<target>" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,txt -t 50 -o full_scan.txt

# Step 4: Scan any interesting subdirectory you found
gobuster dir -u "http://<target>/admin/" -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -t 50
```