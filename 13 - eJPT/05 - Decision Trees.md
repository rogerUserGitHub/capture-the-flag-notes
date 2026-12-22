# eJPT — Attack Decision Trees

Use these when you're not sure what to try next. Work top to bottom — don't skip ahead.

---

## I just found an open port — what do I do?

```
Port 21  (FTP)   → see FTP tree below
Port 22  (SSH)   → try found credentials / keys; brute if nothing else
Port 23  (Telnet)→ try default creds; sniff if on same network
Port 25  (SMTP)  → user enumeration: VRFY, EXPN
Port 80/443 (Web)→ see Web tree below
Port 139/445 (SMB) → see SMB tree below
Port 3306 (MySQL)→ try root with blank password; try found creds
Port 3389 (RDP)  → try found credentials; brute as last resort
Port 5985 (WinRM)→ try found credentials → evil-winrm if valid
Port 8080/8443   → treat as web, often admin panels
```

---

## Web

```
1. whatweb / curl -I          → identify tech stack and server version
2. gobuster / ffuf            → directory and file brute force
3. Any login page?
   └─ Try default credentials  → admin:admin, admin:password, user:user
   └─ Try SQLi                 → ' OR '1'='1'--
4. Any ?file= or ?page= param? → try LFI  → ../../../../etc/passwd
5. Any file upload?            → try webshell upload
6. Any ?id= or form inputs?   → try SQLi with sqlmap
7. CMS detected?
   └─ WordPress  → /wp-admin, wpscan
   └─ Joomla     → /administrator
   └─ phpMyAdmin → default creds, SQLi
8. Nothing found?
   └─ Try different wordlist (bigger)
   └─ Try adding extensions: -x php,html,txt,bak
   └─ Check page source for comments and hidden fields
```

---

## FTP

```
1. Try anonymous login        → user: anonymous | pass: (blank)
2. List all files             → look for creds, keys, backups
3. Check if writable          → can you upload a webshell?
4. Note the FTP banner        → searchsploit for version vulnerabilities
5. Try found credentials
6. Brute force (last resort)  → hydra -l <user> -P rockyou.txt ftp://<target>
```

---

## SMB

```
1. Null session share listing → smbclient -L //<target> -N
2. smbmap -H <target>         → check permissions per share
3. Any readable shares?       → look for creds, configs, scripts
4. Any writable shares?       → upload payload
5. enum4linux -a <target>     → users, groups, policies
6. Try found credentials
7. Check for EternalBlue      → nmap --script smb-vuln-ms17-010 -p 445 <target>
```

---

## I have a shell — what do I do next?

```
1. Stabilise the shell        → [[05-POST-EXPLOITATION]]
2. id && whoami               → am I already root/SYSTEM?
3. Situational awareness      → ip a, hostname, ss -tulpn
4. Harvest credentials        → history, env, config files
5. Log everything in          → [[02 - Credential Tracker]]
6. Run privesc checklist      → [[03 - Linux Checklist]] or [[04 - Windows Checklist]]
```

---

## I have credentials — what do I try?

```
1. SSH into every known host
2. SMB → crackmapexec smb <range> -u <user> -p <pass>
3. RDP (Windows hosts)        → port 3389
4. WinRM (Windows hosts)      → evil-winrm -i <target> -u <user> -p <pass>
5. FTP
6. Web login pages
7. MySQL / DB ports
8. Log result in              → [[02 - Credential Tracker]]
```

---

## I'm stuck — what do I check?

```
1. Did I run a FULL port scan?    → nmap -p- (not just common ports)
2. Did I try UDP?                 → nmap -sU --top-ports 100
3. Did I try all services?        → go through every open port
4. Did I reuse all credentials?   → check [[02 - Credential Tracker]]
5. Did I brute force directories? → try a bigger wordlist
6. Did I check the page source?   → hidden fields, comments, JS files
7. Did I check for subdomains?    → ffuf vhost fuzzing
8. Move to another machine        → come back with fresh eyes
```