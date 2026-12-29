---
aliases:
  - recon
---
---

aliases:

- recon

---

# 02 — Recon

Recon = finding out **what belongs to the target** (domains, hosts, people, technologies) before attacking it. Next step: enumerate every service you find → [[enumeration]].

|Type|What it means|Shows up in their logs?|
|---|---|---|
|**Passive** (02.1)|Ask **third parties** about the target: WHOIS, public DNS, certificate logs, search engines|No|
|**Active** (02.2+)|Talk **to the target** directly: ping, port scans, DNS brute force, crawling|Yes|

> **Exam relevance:** exam labs (OSCP, CPTS) use internal names (`.htb`, `.local`) and have **no internet**. **Passive** recon (WHOIS, crt.sh, Shodan, dorks) usually returns nothing there, so don't spend exam time on it. It matters for the HTB _Information Gathering – Web Edition_ module and real external tests. **Active** recon applies everywhere.

## Contents

- [[#02.1 Passive Recon|02.1 Passive Recon]] — [[#WHOIS|WHOIS]] · [[#DNS (passive)|DNS]] · [[#Subdomain Discovery|Subdomains]] · [[#OSINT|OSINT]] · [[#Automating Recon — FinalRecon|FinalRecon]]
- [[#02.2 Active Recon — Host Discovery|02.2 Active Recon — Host Discovery]]
- [[#02.3 Protocols & Servers|02.3 Protocols & Servers]]
- [[#02.4 OS Fingerprinting|02.4 OS Fingerprinting]]
- [[#Exam Tips (CPTS / OSCP)|Exam Tips]]

---

## 02.1 Passive Recon

Gather info **without touching the target**. Leaves no logs on their systems.

### WHOIS

WHOIS is a public lookup for **who registered a domain**, or who owns an IP range: registrar, dates, name servers and, if not hidden, the owner's contacts.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo apt install whois                 # if missing
whois inlanefreight.com
whois inlanefreight.com | grep -iE "registrar|iana|creation|expir|name server|email|organization|phone"   # just the useful lines
```

#### Step 1 — Read the domain record

Example output (trimmed; the field names are what matters):

```
Domain Name: inlanefreight.com
Registrar WHOIS Server: whois.registrar.amazon
Registrar URL: https://registrar.amazon.com
Registrar IANA ID: 468                      ← module questions ask for fields like this
Updated Date: 2023-07-03T01:11:15Z
Creation Date: 2019-08-05T22:43:09Z         ← how old the domain is
Registrant Organization: REDACTED FOR PRIVACY
Admin Email: …                              ← contact / username format (if not redacted)
Name Server: NS-1303.AWSDNS-34.ORG          ← who runs their DNS (here: AWS)
```

|Field|What you do with it|
|---|---|
|**Registrant / Admin / Tech contact**|Names, emails, phones → **username format** (`j.smith@…`), people for phishing, password guesses|
|**Registrar** (+ IANA ID)|Where it's registered. Trivia, but module questions ask for it|
|**Creation / Expiry date**|A brand-new domain can be a phishing look-alike. An almost-expired one is a takeover risk (report it)|
|**Name Servers**|Who hosts their DNS (`awsdns` = AWS, `cloudflare` = Cloudflare). The servers to query next|
|**Registrant Organization**|Confirms the domain really belongs to the client|

> **`REDACTED FOR PRIVACY` everywhere?** Normal since GDPR (2018): most registrars hide personal contacts. When they _are_ visible, the company never enabled privacy protection.

#### Step 2 — WHOIS on an IP: whose server is it? (scope check)

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
dig +short inlanefreight.com            # domain → IP
whois <IP> | grep -iE "netrange|cidr|inetnum|orgname|org-name|netname|originas|country"
```

|Result|Means for you|
|---|---|
|The **client's own** organization and range|Their infrastructure. If in scope, test it|
|A **cloud / hosting provider** (AWS, Azure, DigitalOcean…)|A third party's server. Only test what the **scope document lists**|
|**Cloudflare** / another CDN|A proxy in front of the real server. You're not hitting the client's machine|
|`OriginAS` / ASN|The network's ID. Big companies own their own ASN, and its ranges can reveal more of their IPs|

#### Step 3 — RDAP and history (optional)

- **RDAP** = modern WHOIS with structured JSON output: `curl -sL https://rdap.org/domain/inlanefreight.com | jq`
- **Historical WHOIS** ([WhoisFreaks](https://whoisfreaks.com/) and similar, mostly paid): old records often still show contacts from **before** privacy protection was switched on.

### DNS (passive)

Querying a **public resolver** (Cloudflare `1.1.1.1`, Google `8.8.8.8`) instead of the target's own name server: the resolver asks on your behalf, so the target's DNS server doesn't see you directly.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
dig @1.1.1.1 <domain> A +short           # IPv4
dig @1.1.1.1 <domain> MX +short          # mail servers
dig @1.1.1.1 <domain> NS +short          # name servers (also in WHOIS)
dig @1.1.1.1 <domain> TXT +short         # SPF/verification records → cloud services used
nslookup <domain> 1.1.1.1                # same idea, older tool
dig +https @1.1.1.1 <domain>             # DNS-over-HTTPS (dig 9.18+): your query is also encrypted on the wire
```

> **`ANY` queries:** many public resolvers (Cloudflare included) refuse `ANY` and return almost nothing. Ask for each record type separately. Plain `dig @1.1.1.1` is **not** encrypted. Only `+https` (DoH) / `+tls` (DoT) hide your queries from your own network.

- **dnsdumpster.com** (web): subdomains, MX, TXT and a host map from public data.

**How a lookup travels, and what it means for you:** your machine → **resolver** (ISP or `1.1.1.1`, which caches answers) → **root** server → **TLD** server (`.com`) → the domain's **authoritative** name server (the `NS` records), which holds the real answer.

- Ask the **authoritative** server (`dig @<its NS>`) when you need the real, current records rather than a resolver's cached copy. On internal targets, their DNS server **is** the authoritative one, which is why [[enumeration]] always uses `@<target>`.
- `dig +trace <domain>` shows every hop of that chain.
- Record types and what each reveals (A, CNAME, MX, TXT, SRV…) → [[enumeration]] DNS table. The hosts file (`/etc/hosts`) → same section.

**Active** DNS (zone transfers `dig axfr`, record queries against **their** server, `dnsenum` / `dnsrecon` brute force) → [[enumeration]] DNS section.

### Subdomain Discovery

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Passive — public data sources, no contact with the target
subfinder -d <domain>
amass enum -passive -d <domain>
```

**Certificate Transparency (crt.sh):** every public TLS certificate is logged publicly, including the hostnames it covers, so the logs list subdomains you'd never guess. Internet only: **not usable in the exam**, but quick for module questions and real external tests.

```bash
curl -s "https://crt.sh/?q=<domain>&output=json" | jq -r '.[].name_value' | sed 's/^\*\.//' | sort -u              # all names
curl -s "https://crt.sh/?q=<domain>&output=json" | jq -r '.[].name_value' | grep -i dev | sort -u                  # only "dev…" names
#   *.dev.example.com → the wildcard means "anything under dev.example.com": dev itself is a name to check
```

> In the exam the equivalent is reading the certificate of the **target itself** (its names and SANs) → [[web_enumeration]] Step 1.

**Active** (sends traffic to the target):

- DNS brute force / zone transfers against their name server → [[enumeration]] DNS.
- **Vhost fuzzing** against their web server (finds sites with **no** DNS record) → [[web_enumeration]] Virtual Host Enumeration.

### OSINT

|Source|Gives you|
|---|---|
|**Shodan** (`shodan.io`)|Exposed services and banners by IP, org or hostname (`org:"Inlanefreight"`, `hostname:inlanefreight.com`)|
|**Censys**|Like Shodan, strong on TLS certificates (finds hosts by cert name)|
|**theHarvester**|Emails, subdomains, hosts from public sources|
|**LinkedIn**|Employee names + job titles → username lists, who the admins are|
|**GitHub / Pastebin**|Leaked code, config files, credentials, internal hostnames|

> **Only have names?** Generate usernames → [[0.2 breaching#Generate the list with username-anarchy|username-anarchy]]

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
theHarvester -d <domain> -b crtsh,duckduckgo,bing
theHarvester -h                          # sources change between versions; many need API keys
```

**Google dorks:**

```
site:<domain>                    → all indexed pages
site:<domain> filetype:pdf       → exposed documents (check metadata for usernames)
site:<domain> inurl:admin        → admin panels
intitle:"index of" site:<domain> → open directory listings
site:<domain> -site:www.<domain> → subdomains other than www
```

### Automating Recon — FinalRecon

All-in-one recon script: headers, WHOIS, certificate, crawl, DNS, subdomains, directories, Wayback, port scan, in one command. Good for the module questions and a quick first overview of real external targets. In the exam, the manual steps in [[enumeration]] / [[web_enumeration]] are more reliable, and you have to explain each step in the report anyway.

```bash
# ── ATTACKER MACHINE — install (before the exam) ──────────────
git clone https://github.com/thewhiteh4t/FinalRecon.git && cd FinalRecon
pip3 install -r requirements.txt          # Kali: add --break-system-packages, or use a venv
./finalrecon.py --help

# ── Run only the modules you need ─────────────────────────────
./finalrecon.py --url http://inlanefreight.com --headers --whois
./finalrecon.py --url http://inlanefreight.com --headers --sslinfo --crawl
./finalrecon.py --url http://inlanefreight.com --full -nb       # everything (-nb = no banner)
```

|Module|Does|Works offline (exam)?|
|---|---|---|
|`--headers` · `--sslinfo` · `--crawl`|Response headers · certificate · links, JS, robots/sitemap|✅ (target only)|
|`--dir` (`-w <wordlist> -e php,txt`)|Directory brute force (gobuster is better)|✅|
|`--dns` (`-d <dns-server>`)|DNS records. Default resolver is 1.1.1.1, so set `-d <target>` in labs|✅ with `-d`|
|`--ps`|Fast port scan (Nmap is better)|✅|
|`--whois` · `--sub` · `--wayback`|WHOIS · public subdomain sources · archived URLs|❌ internet|

Results are saved to `~/.local/share/finalrecon/dumps/` (change with `-cd <dir>`).

> HTB also lists Recon-ng, SpiderFoot, theHarvester (above) and the OSINT Framework website. They're mostly **passive / internet-based**, so they're for real external work, not exams.

---

## 02.2 Active Recon — Host Discovery

Direct contact with the target. **Will appear in their logs.**

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Ping sweep — which hosts in a range are up
sudo nmap -sn 192.168.1.0/24 -oA hosts

# One host
ping -c 2 <target>                       # no reply ≠ down: Windows firewalls drop ping → nmap -Pn
traceroute <target>                      # the network path / hops

# ARP scan — same local network only, works even when ICMP is blocked
sudo arp-scan --localnet
sudo netdiscover -r 192.168.1.0/24
```

### Talking to a single port by hand

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
nc -nv <target> <port>                   # connect, read the banner (-n = no DNS lookup, -v = verbose)
telnet <target> <port>                   # same idea

# Web server by hand — type the request, then press Enter TWICE
nc -nv <target> 80
GET / HTTP/1.1
Host: <target>

#   → HTTP/1.1 200 OK … Server: Apache/2.4.41 (Ubuntu)   ← server software + version
```

> Netcat **listeners** (`nc -lvnp <port>`) are for catching shells and files, not recon → [[shells]] · [[file_transfers]].

---

## 02.3 Protocols & Servers

Per-service enumeration (FTP, SMTP, POP3/IMAP, SMB, SNMP, databases…) with full steps → **[[enumeration]]**. Quick manual reminders:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
ftp <target>                       # user: anonymous (or ftp), password: blank or any email
nc -nv <target> 25                 # SMTP → EHLO test · VRFY <user>
nc -nv <target> 110                # POP3 → USER <u> · PASS <p> · STAT · LIST · RETR 1
nc -nv <target> 143                # IMAP → a1 LOGIN <u> <p> · a2 LIST "" "*"
#   993 / 995 (TLS ports) → openssl s_client -connect <target>:993 -quiet  (nc won't work)
```

> **Avoid `DELE` (POP3)**: it deletes the user's mail when you `QUIT`.

---

## 02.4 OS Fingerprinting

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -O <target>       # OS detection (needs root)
sudo nmap -A <target>       # OS + versions + default scripts + traceroute (noisy)
ping -c 1 <target>          # quick guess from the TTL in the reply
```

|TTL in the reply|Likely OS|
|---|---|
|~64|Linux / Unix|
|~128|Windows|
|~255|Network device (Cisco, etc.)|

The TTL drops by 1 per network hop, so 63 still means Linux. A service banner (SSH, HTTP `Server:`, SMB) is usually a more reliable OS hint than `-O` → [[enumeration]].

> Once you have live hosts and open ports, move to [[enumeration]].

---

## Exam Tips (CPTS / OSCP)

- **No internet in the exam:** skip WHOIS, Shodan, crt.sh and dorks there. Start with host discovery and full port scans → [[nmap]].
- **Module questions:** `whois <domain> | grep -i "<field>"` answers most WHOIS questions (IANA ID, emails, dates).
- **Real external tests:** run WHOIS on every IP **before** testing it, to confirm it's the client's and in scope.
- **Vhost fuzzing finds what DNS can't.** Always try it when a web server answers on an IP with a hostname.
- **Contacts and employee names → username format** for spraying → [[credentials]].