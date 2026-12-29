# Hydra - Password Brute Forcing

Related: [[burpsuite]]

> **Contents** [[#Hydra or NetExec?]] · [[#Basic Syntax]] · [[#Examples by Service]] ([[#FTP (21)|FTP]] · [[#SSH (22)|SSH]] · [[#HTTP login forms|HTTP forms]] · [[#RDP (3389)|RDP]] · [[#Other services]]) · [[#Useful Flag Combos]] · [[#Default Credentials & Credential Stuffing|Defaults & stuffing]] · [[#Reading the Output]] · [[#Troubleshooting]] · [[#Wordlists]] · [[#Exam Tips (OSCP / CPTS)|Exam Tips]]

## What is Hydra?

Hydra is a fast, parallelised **online** login cracker: it tries username/password combinations against a live service until one works.

**When to use it:** a login service is exposed (SSH, FTP, a web login…) and you want to test weak or default credentials, or a targeted list ([[cewl]], [[hashcat]] custom rules).

> **Online = slow, noisy, can lock accounts.** Before you start: try default creds by hand, check the lockout policy on Windows/AD (`nxc smb DC -u '' -p '' --pass-pol`), and keep lists short. Offline cracking of a hash is always faster → [[hashcat]] / [[john]].

---

## Hydra or NetExec?

|Service|Port|Use|Why|
|---|---|---|---|
|SSH|22|**Hydra** (`-t 4`) · or `nxc ssh`|Both work; Hydra is the standard|
|FTP|21|**Hydra**||
|HTTP / HTTPS login forms, Basic Auth|80/443|**Hydra**|nxc has no web module|
|IMAP / POP3 / SMTP|143/110/25|**Hydra**||
|MySQL / PostgreSQL / Telnet / VNC|3306/5432/23/5900|**Hydra**||
|RDP|3389|**Hydra** (`-t 1 -W 3`) · or `nxc rdp`|Hydra's RDP module is "experimental"; nxc to confirm hits|
|**SMB**|445|**`nxc smb`**|Old Hydra fails on SMBv3 (`invalid reply`); nxc shows `(Pwn3d!)` and handles `--local-auth`|
|**WinRM**|5985/5986|**`nxc winrm`**|Hydra has no WinRM module|
|**MSSQL**|1433|**`nxc mssql`**|SQL vs Windows login (`--local-auth`), shows sysadmin|
|**LDAP / AD spraying**|389|**`nxc smb` / `nxc ldap`** against the DC|Domain-aware, shows lockouts (`STATUS_ACCOUNT_LOCKED_OUT`)|

**Rule of thumb:** Linux and web services → **Hydra**. Windows / AD services → **NetExec** ([[netexec]]).

```bash
# ── ATTACKER MACHINE — the nxc equivalents ────────────────────
nxc smb <target> -u users.txt -p passwords.txt --continue-on-success
nxc winrm <target> -u users.txt -p passwords.txt --continue-on-success
nxc mssql <target> -u users.txt -p passwords.txt --continue-on-success
# test known user:pass pairs line by line (not every combination)
nxc smb <target> -u users.txt -p passwords.txt --no-bruteforce --continue-on-success
```

---

## Basic Syntax

```
hydra -l <username> -P <wordlist> <service>://<target>
hydra -L <userlist> -P <wordlist> <service>://<target>
```

The older form `hydra … <target> <service>` does the same. The URL form also takes a port: `ssh://<target>:2222`.

|Flag|Meaning|
|---|---|
|`-l` / `-L`|Single username / file of usernames|
|`-p` / `-P`|Single password / file of passwords|
|`-C`|File of `user:pass` pairs (default-creds lists)|
|`-e nsr`|Also try: **n**ull (empty) password, **s**ame as username, **r**eversed username|
|`-s`|Custom port|
|`-t`|Parallel tasks per target (default 16)|
|`-W`|Seconds to wait between connections (slow services like RDP)|
|`-f`|Stop after the first valid login|
|`-u`|Loop over users first (one password across all users, then the next = spraying order)|
|`-M`|File of targets (one per line)|
|`-v` / `-V`|Verbose / show every attempt|
|`-o`|Save results to a file|
|`-I`|Ignore an old restore file and start fresh|

---

## Examples by Service

### FTP (21)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Single username, password wordlist
hydra -l mark -P /usr/share/wordlists/rockyou.txt ftp://10.113.174.107
# Non-standard port
hydra -l mark -P /usr/share/wordlists/rockyou.txt -s 2121 ftp://10.113.174.107
# Quick wins: empty / same-as-username / reversed
hydra -L users.txt -e nsr ftp://10.113.174.107
```

> Try `anonymous` with any password by hand first (`ftp <target>`): no brute force needed.

### SSH (22)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# -t 4: SSH servers drop or throttle many parallel logins
hydra -l frank -P /usr/share/wordlists/rockyou.txt -t 4 ssh://10.113.174.107
# User list + password list
hydra -L users.txt -P passwords.txt -t 4 ssh://10.113.174.107
# Non-standard port
hydra -l frank -P /usr/share/wordlists/rockyou.txt -t 4 ssh://10.113.174.107:2222
```

> `Password authentication not supported` in the output = the server only accepts keys. Brute force is pointless; hunt for a private key instead → [[ssh]].

### HTTP login forms

You need **3 things** from the login request: the **path**, the **POST parameters** (field names), and a **string that only appears on a failed login**. Get them from Burp or browser DevTools (Network tab → submit a wrong login → look at the request).

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Format: "<path>:<body with ^USER^ and ^PASS^>:F=<text shown on FAILED login>"
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.113.174.107 http-post-form "/login:username=^USER^&password=^PASS^:F=Invalid credentials"

# HTTPS site
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.113.174.107 https-post-form "/login.php:user=^USER^&pass=^PASS^:F=Login failed"

# Success string instead of failure string (S=): e.g. the page redirects to a dashboard
hydra -l admin -P passwords.txt 10.113.174.107 http-post-form "/login:username=^USER^&password=^PASS^:S=Dashboard"

# Form needs a cookie (session / CSRF): add H=Cookie\: ...
hydra -l admin -P passwords.txt 10.113.174.107 http-post-form "/login:username=^USER^&password=^PASS^:F=Invalid:H=Cookie\: PHPSESSID=abc123"

# GET form
hydra -l admin -P /usr/share/wordlists/rockyou.txt 10.113.174.107 http-get-form "/login:username=^USER^&password=^PASS^:F=Login failed"

# HTTP Basic Auth (browser pop-up login, e.g. router / admin panel)
hydra -l admin -P /usr/share/wordlists/rockyou.txt http-get://10.113.174.107/admin
```

> **Pick the `F=` string carefully:** it must appear on **every** failed login and **never** on success. A wrong string = Hydra reports every password as valid (or none). **Field names** come from the `name=` attributes of the form inputs, not their labels. Form has a CSRF token that changes every request? Hydra can't handle it: use Burp Intruder or ffuf with a script.

### RDP (3389)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# -t 1 -W 3: RDP servers drop parallel logins; wait 3 s between tries
hydra -L users.txt -P passwords.txt -t 1 -W 3 rdp://10.113.174.107
# Confirm a hit (and check if you may log in)
nxc rdp 10.113.174.107 -u <user> -p '<pass>'
```

### Other services

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Mail
hydra -l lazie -P /usr/share/wordlists/rockyou.txt imap://10.113.174.107
hydra -l lazie -P /usr/share/wordlists/rockyou.txt pop3://10.113.174.107
hydra -l lazie -P /usr/share/wordlists/rockyou.txt smtp://10.113.174.107
# TLS versions: imaps:// pop3s:// smtps://

# Databases
hydra -l root -P /usr/share/wordlists/rockyou.txt mysql://10.113.174.107
hydra -l postgres -P /usr/share/wordlists/rockyou.txt postgres://10.113.174.107

# Telnet, VNC (VNC has no username: just -P)
hydra -l admin -P /usr/share/wordlists/rockyou.txt telnet://10.113.174.107
hydra -P /usr/share/wordlists/rockyou.txt vnc://10.113.174.107

# SMB: works on old servers only, otherwise use nxc (see table above)
hydra -l administrator -P /usr/share/wordlists/rockyou.txt smb://10.113.174.107
```

> Full list of modules: `hydra -h` (bottom) · options for one module: `hydra -U http-post-form`.

---

## Useful Flag Combos

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Stop at first success, save results, verbose
hydra -l mark -P /usr/share/wordlists/rockyou.txt -f -o hydra_results.txt -v ssh://10.113.174.107

# Password spraying: ONE password against many users (stays under lockout limits)
hydra -L users.txt -p 'Winter2026!' ssh://10.113.174.107

# Default credentials list (user:pass per line)
hydra -C /usr/share/seclists/Passwords/Default-Credentials/ftp-betterdefaultpasslist.txt ftp://10.113.174.107

# Quick check of one pair
hydra -l admin -p admin ftp://10.113.174.107

# Many targets at once
hydra -l admin -P passwords.txt -M targets.txt ssh
```

---

## Default Credentials & Credential Stuffing

**Default credentials:** routers, printers, databases, CMSs and admin panels (Tomcat, Jenkins, phpMyAdmin…) often keep the vendor's default login. Always try these **before** any wordlist: often 2–3 attempts are all you need.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Install the lookup tool once
pip3 install defaultcreds-cheat-sheet
# 2. Look up the product you found (from the banner, page title, -sV)
creds search tomcat
creds search linksys
# 3. Turn the table into a user:pass file (<blank> → empty)
#    grep -v '(ssh)' drops rows meant for a different service; remove it to keep all rows
creds search mysql | grep -v '(ssh)' | awk -F'|' 'NF>3 && $3 !~ /username/ {gsub(/ /,"",$3); gsub(/ /,"",$4); sub(/<blank>/,"",$3); sub(/<blank>/,"",$4); print $3":"$4}' > defaults.txt
cat defaults.txt
# 4. Test them all (-C = user:pass file)
hydra -C defaults.txt mysql://<target>
hydra -C defaults.txt <target> http-get /manager/html
```

> **Alternative:** `creds search tomcat --export` writes separate username and password files (the output prints where). Use them with `hydra -L <users file> -P <passwords file>`: every user × every password, fine for these short lists. **Manual check is still worth it** for a web login with a CSRF token or JavaScript: Hydra can't handle those, so type the 2–3 likely pairs in the browser.

Other sources: the product's documentation (search `<product> default password`), and SecLists `Passwords/Default-Credentials/` (ready-made `-C` lists per service, e.g. `ftp-betterdefaultpasslist.txt`, `tomcat-betterdefaultpasslist.txt`).

**Credential stuffing:** reuse `user:pass` pairs found elsewhere (a database dump, a config file, a leak) against other services. Same `-C` format:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# pairs as found, one user:pass per line
hydra -C found_pairs.txt ssh://<target>
# Windows services: test the pairs line by line
nxc smb <target> -u users.txt -p passwords.txt --no-bruteforce --continue-on-success
```

|Attack|What you try|Tool|
|---|---|---|
|**Brute force**|many passwords × one/many users|`hydra -l/-L -P`|
|**Password spraying**|**one** password × many users (stays under lockout)|`hydra -L users.txt -p 'Pass'` · `nxc smb DC -u users.txt -p 'Pass'` → [[netexec]] §6|
|**Credential stuffing**|known `user:pass` **pairs**|`hydra -C pairs.txt` · `nxc … --no-bruteforce`|
|**Default credentials**|vendor defaults for the product|`creds search <product>` → `hydra -C`|

---

## Reading the Output

|You see|Meaning|Do|
|---|---|---|
|`[22][ssh] host: … login: frank password: password123`|Valid login|Log in, then try the password everywhere → [[credentials]] §2|
|`1 of 1 target successfully completed, 1 valid password found`|Summary: hits found|Scroll up for the `login:` lines (or `-o` file)|
|`0 valid passwords found`|Nothing in that list|Better list (targeted, [[cewl]]) or a different user|
|`[rdp] account … might be valid but account not active for remote desktop`|**Password is right**, user can't RDP|Same creds on WinRM / SMB with `nxc`|
|`[ERROR] invalid reply from target smb://…`|Old Hydra vs SMBv3|Use `nxc smb`|
|`[WARNING] … reduce the tasks: use -t 4`|Too many parallel logins|Add `-t 4` (SSH) / `-t 1 -W 3` (RDP)|
|Every password "valid" on an HTTP form|Wrong `F=` string|Fix the failure string (test one wrong login in the browser)|

---

## Troubleshooting

|Problem|Fix|
|---|---|
|`Restorefile … found, … waiting 10 seconds`|An earlier run was interrupted: `-I` to ignore it and start fresh|
|`Password authentication not supported` (SSH)|Keys only: no brute force possible|
|Connection errors / service stops answering|Too fast: lower `-t`, add `-W`, check you didn't trigger fail2ban|
|`rockyou.txt` missing|It's compressed: `sudo gunzip /usr/share/wordlists/rockyou.txt.gz`|

---

## Wordlists

|Path|Use case|
|---|---|
|`/usr/share/wordlists/rockyou.txt`|General passwords (14M, too big for online use: cut it with `head -n 1000`)|
|`/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000.txt`|Quick top-1000 test|
|`/usr/share/seclists/Passwords/Default-Credentials/`|Default `user:pass` lists per service (use with `-C`)|
|`/usr/share/seclists/Usernames/top-usernames-shortlist.txt`|Common usernames|
|`/usr/share/seclists/Usernames/xato-net-10-million-usernames.txt`|Large username list|
|`/usr/share/wordlists/metasploit/unix_passwords.txt`|Unix-style passwords|
|Your own|[[cewl]] (website words) + [[hashcat]] rules (targeted list)|

---

## Exam Tips (OSCP / CPTS)

- **Enumerate first** — only brute force services you've confirmed with Nmap, and try **default creds** (`creds search <product>`) before any wordlist.
- **Hydra for Linux/web services, `nxc` for SMB / WinRM / MSSQL / AD** ([[netexec]]).
- **Short, targeted lists beat rockyou online.** Exam brute force is meant to finish in minutes: a username you found + a small list. If it runs for an hour, it's probably not the intended path.
- **Use a username you found** (web page, FTP banner, SMB, email address) with `-l` instead of a big user list.
- **Only have names?** Generate usernames, then use them with `-L` → [[0.2 breaching#Generate the list with username-anarchy|username-anarchy]]
- **`-e nsr`** is a cheap first pass: empty password, password = username, reversed username.
- **`-t 4` for SSH, `-t 1 -W 3` for RDP** — faster isn't better if the service drops you.
- **HTTP forms: inspect the request first** (Burp / DevTools) to get the path, field names and a reliable `F=` string.
- **CPTS (AD):** check `--pass-pol` first and spray one password across all users with `nxc`. A locked-out account can cost you the path.
- **OSCP:** Hydra and nxc brute force are allowed. Metasploit login scanners (`auxiliary/scanner/*/…_login`) count as Metasploit use, so prefer Hydra/nxc.
- **Report it:** service, user, how many attempts, the wordlist, and that no lockout was in place. Weak/default credentials are a finding on their own.