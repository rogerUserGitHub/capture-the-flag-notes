# 01 — Methodology

Related: [[searchsploit]] · [[peas]] · [[ffuf]] · [[gobuster]] · [[0.0 index]] · [[10-CRYPTO/index.md|crypto]]

## Attack Flow

Follow this order. Don't skip phases — missing enum causes rabbit holes later.

```
1. Recon              → understand the target before touching it
2. Scanning           → map the attack surface (ports, services)
3. Enumeration        → extract detail from every open service
4. Exploitation       → gain initial access
5. Post-Exploitation  → stabilise, situational awareness, loot
6. Privesc            → escalate to root/SYSTEM
7. Pivot              → enumerate and move to internal hosts
```

---

## Mindset

- **Enumerate before you exploit.** Most beginners exploit too early.
- **Document everything.** Screenshot, copy command output, note timestamps.
- **When stuck: go back one phase.** You almost always missed something in enum.
- **One shell isn't done.** Stabilise, escalate, then check for pivots.
- **Try credentials everywhere.** Found a password in a config file? Try it on SSH, SMB, FTP, web login, and every other service. Credential reuse is extremely common.
- **Version strings are search queries.** `vsftpd 2.3.4` or `Apache 2.4.49` goes straight into searchsploit and Google. Every service version is a potential CVE.
- **Check for low-hanging fruit first.** Default credentials, anonymous logins, and missing patches are faster wins than complex exploitation chains.

---

## Phase Checklist

### Recon

- Passive recon — WHOIS, DNS, OSINT, subdomains
- Identify technologies, people, emails, GitHub repos, S3 buckets
- Google dorks for exposed files, admin panels, indexed sensitive content
- See [[02-RECON/index.md|index.md]]

### Scanning

- Ping sweep / host discovery if given a network range
- Full TCP port scan (`-p-`) — **never skip this**, services hide on non-standard ports
- Service and version scan on discovered ports (`-sC -sV`)
- UDP scan if TCP yields nothing useful (`-sU --top-ports 100`)
- Save all output: `nmap -sC -sV -p- -oA full_scan <target>`
- See [[nmap]]

### Enumeration

- Identify and enumerate every open service
- **Web (80/443/8080/8443):** `whatweb`, `nikto`, `gobuster dir`, check `robots.txt` and `sitemap.xml`, look for login pages and upload forms
- **FTP (21):** anonymous login, readable/writable directories, download everything
- **SSH (22):** banner grab, look for keys on other services to try here
- **SMB (139/445):** null session, share listing, `enum4linux`
- **SMTP (25):** `VRFY` username enumeration
- **Databases (3306/1433/5432/6379/27017):** try blank/default credentials, check for unauthenticated access
- Run `searchsploit <service> <version>` on every version found
- See [[enumeration]]

### Exploitation

- Search known CVEs for discovered service versions (`searchsploit`, NVD, GitHub)
- Try default credentials on **all** services before attempting complex exploits
- Test web vulnerabilities: SQLi, LFI/RFI, file upload bypass, XSS, CSRF, SSRF, command injection, IDOR, SSTI
- Use `msfvenom` to generate payloads when no exploit module exists
- Brute force logins with Hydra or ffuf — use CeWL to generate site-specific wordlists first
- Crack any hashes found during enum
- See [[web]], [[server]]

### Post-Exploitation

- **Stabilise the shell immediately** — Python PTY or socat before anything else
- Situational awareness — `id`, `hostname`, `uname -a`, `ip a`, `cat /etc/hosts`
- Harvest credentials — shell history, env vars, config files, SSH keys
- Transfer and run linpeas/winpeas
- Check for other internal hosts and services (`ss -tulpn`, `arp -a`, `cat /etc/hosts`)
- See [[05-POST-EXPLOITATION/index|index.md]]

### Privesc

- Run linpeas / winpeas — read highlighted output carefully
- **Linux:** `sudo -l`, SUID binaries, cron jobs, writable paths, kernel version, weak file permissions, credentials in files
- **Windows:** `whoami /priv`, unquoted service paths, AlwaysInstallElevated, stored credentials, unpatched local CVEs
- Check [GTFOBins](https://gtfobins.github.io/) for SUID/sudo abuse
- See [[linux]]

### Pivot

- Identify internal subnets from `ip route`, `ifconfig`, `cat /etc/hosts`, `arp -a`
- Scan internal hosts through the compromised machine
- Reuse found credentials against internal services
- Set up tunnels (chisel, SSH port forwarding, Metasploit `autoroute`)
- See [[08-PIVOTING/index.md|index.md]]

---

## Output Saving

Save everything. You will refer back to it constantly.

```bash
# Nmap — save all formats
nmap -sC -sV -p- -oA full_scan <target>
# Creates: full_scan.nmap, full_scan.xml, full_scan.gnmap

# Metasploit — log console output
msf6 > spool /tmp/msf_engagement.log

# Gobuster — save results
gobuster dir -u http://<target> -w <wordlist> -o gobuster_results.txt

# linpeas — save output for grepping later
./linpeas.sh | tee linpeas_output.txt
grep -i password linpeas_output.txt

# Screenshots — take them for every significant finding
```

---

## Tool Index

|Phase|Primary Tools|
|---|---|
|Recon|`whois`, `dig`, `dnsenum`, `theHarvester`, `subfinder`, Shodan|
|Scanning|`nmap`, `db_nmap` (Metasploit)|
|Web Enum|`whatweb`, `nikto`, `gobuster`, `ffuf`, `feroxbuster`, `curl`, Burp Suite|
|Service Enum|`smbclient`, `smbmap`, `enum4linux`, `ftp`, `mysql`, `redis-cli`|
|Exploitation|`searchsploit`, `msfconsole`, `msfvenom`, `sqlmap`, Burp Suite|
|Brute Force|`hydra`, `ffuf`, `medusa`|
|Wordlists|`cewl`, `crunch`, `cupp`, rockyou.txt, SecLists|
|Post-Exploit|`linpeas`, `winpeas`, Meterpreter, `python3 pty`|
|Creds|`hashcat`, `john`, crackstation.net|
|Pivoting|`chisel`, `ssh -L/-D`, Metasploit `autoroute`|

---

## When Stuck

```
1. Did you run a full port scan (-p-)? Services hide on high ports.
2. Did you check UDP? DNS (53), SNMP (161), TFTP (69) often missed.
3. Did you try ALL credentials found so far against ALL services?
4. Did you check robots.txt, sitemap.xml, and response headers on web targets?
5. Did you run gobuster with file extensions (-x php,txt,bak,zip)?
6. Did you searchsploit every service version?
7. Did you check for anonymous/guest access on FTP and SMB?
8. Did you read the full linpeas output? All highlighted sections?
9. Go back one phase — you probably missed something in enumeration.
```