# Nmap — Cheatsheet & Reference

Nmap (Network Mapper) finds live hosts, open ports, the services and versions behind them, and the OS — and, through its scripting engine (NSE), a lot more. Almost every engagement starts here.

This note is the **reference**: how each scan works, what the output means, flags, NSE, evasion. The step-by-step "what do I run on a new box" workflow is in [[enumeration]].

> **📚 Sources** — [Nmap reference guide](https://nmap.org/book/man.html) · [NSE script docs](https://nmap.org/nsedoc/) (search any script name to see what it does and its arguments)

> **Always run Nmap with `sudo`.** Raw-packet features (SYN scan, UDP, OS detection, ARP discovery, most evasion) need root. Without it Nmap silently falls back to slower, noisier methods.

---

## 1. How Nmap Decides What to Send

Before scanning ports, Nmap checks whether each host is alive. What it sends depends on your privileges and where the target is:

|Situation|Discovery probes Nmap uses|
|---|---|
|Root + **same subnet**|ARP requests — fastest and most reliable|
|Root + **different subnet**|ICMP echo, TCP SYN to 443, TCP ACK to 80, ICMP timestamp|
|Not root|TCP connect to 80 and 443 only|

Then, for the port scan itself: **root → SYN scan (`-sS`)**, **not root → connect scan (`-sT`)**. With no `-p`, it scans the **top 1,000 TCP ports**.

---

## 2. Host Discovery (who is alive?)

`-sn` = discovery only, no port scan.

### Same subnet — ARP

ARP works at Layer 2, below IP. Host firewalls almost never filter it, so if a host is on your subnet, ARP will find it. It can't cross routers.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sn 10.200.6.0/24             # uses ARP automatically when root + local
sudo nmap -sn -PR 10.200.6.0/24         # force ARP
```

### Different subnet — ICMP / TCP / UDP pings

ICMP is often blocked, so combine methods:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sn -PE -PS22,80,443 -PA80,443 10.200.6.0/24 -oA hosts   # good default for remote ranges
grep Up hosts.gnmap | cut -d' ' -f2 > live.txt                     # IPs only → feed to: nmap -iL live.txt
```

|Probe|Flag|Notes|
|---|---|---|
|ARP|`-PR`|Local subnet only|
|ICMP echo|`-PE`|Standard ping — often blocked|
|ICMP timestamp|`-PP`|Try when echo is blocked|
|ICMP address mask|`-PM`|Rarely answered|
|TCP SYN ping|`-PS<ports>`|Good when ICMP is blocked|
|TCP ACK ping|`-PA<ports>`|Gets past some stateless filters|
|UDP ping|`-PU<ports>`|When TCP is filtered|

|Flag|Meaning|
|---|---|
|`-Pn`|**Skip discovery** — treat every host as up and port-scan anyway. Use when a host blocks ping but you know it's there (common on Windows).|
|`-n`|No DNS resolution — faster, quieter|
|`-R`|Reverse-DNS every host (can reveal hostnames)|
|`-iL <file>`|Read targets from a file|
|`--disable-arp-ping`|Don't use ARP even on a local subnet (for testing other probes)|

---

## 3. Port States — What the Output Means

|State|What Nmap saw|What to do|
|---|---|---|
|`open`|A service answered (TCP **SYN-ACK**, or a UDP reply)|Enumerate it|
|`closed`|TCP **RST** — host is up, nothing listens|Move on (but it proves the host is alive)|
|`filtered`|No reply, **or** an ICMP "unreachable" error|A firewall is in the way — revisit later|
|`unfiltered`|ACK scan only (`-sA`): reachable, open/closed unknown|Firewall mapping|
|`open\|filtered`|No reply and Nmap can't tell why — typical for **UDP**|Probe with the service's own tool|
|`closed\|filtered`|Idle scan only|Rare|

Add `--reason` to any scan to get a REASON column (`syn-ack`, `reset`, `no-response`, `port-unreach`), and `--open` to hide everything that isn't open.

---

## 4. Scan Types — How They Work

### SYN scan `-sS` — "half-open" (default as root)

```
you → SYN
  target → SYN-ACK      = open     (Nmap sends RST — handshake never completes)
  target → RST / RST-ACK = closed
  (nothing)              = filtered (Nmap retries, then gives up)
  ICMP unreachable       = filtered
```

Fast, and because the handshake never completes the **service** never logs a connection. Firewalls and IDS still see it.

### Connect scan `-sT` (default without root)

Completes the full three-way handshake, exactly like a normal client.

- **Most accurate**, and the gentlest on fragile services — it behaves like a real connection.
- **Least stealthy** — every connection is logged by the service and easily spotted by IDS.
- **The only TCP scan that works through a SOCKS proxy** (proxychains while pivoting). Pair it with `-Pn`.

### UDP scan `-sU`

UDP has no handshake. Nmap sends a datagram (often empty) and waits:

|Response|State|
|---|---|
|A UDP reply|`open`|
|ICMP port unreachable (type 3 / code 3)|`closed`|
|Other ICMP unreachable errors|`filtered`|
|Nothing|`open\|filtered`|

Most services ignore an empty datagram, so "nothing" is the common result — and Nmap must wait for a timeout on every port. HTB's top-100 UDP scan took **98 seconds**. Keep it to `--top-ports` or a short list, and add `-sV` so Nmap sends real protocol probes (which turns many `open|filtered` into `open`):

```bash
sudo nmap -sU -sV --top-ports 20 <target>
sudo nmap -sU -p 53,69,123,161,500 <target>
```

> **Correction to the HTB text:** HTB says "all other ICMP responses" mark a UDP port `open|filtered`. In Nmap, other ICMP _unreachable_ errors mark it **`filtered`**; `open|filtered` means **no response at all** (HTB's own port-138 example shows exactly that).

### Firewall-probing scans

|Scan|Flag|Sends|Use|
|---|---|---|---|
|ACK|`-sA`|ACK|Maps firewall rules: `unfiltered` = packet got through. Doesn't find open ports|
|Window|`-sW`|ACK|Like ACK, but on some systems can tell open from closed|
|FIN|`-sF`|FIN|May slip past simple stateless filters|
|NULL|`-sN`|no flags|Same idea|
|Xmas|`-sX`|FIN+PSH+URG|Same idea|

> FIN / NULL / Xmas **don't work against Windows** — it answers RST for every port, so open and closed look identical.

---

## 5. Got `filtered`? — Step-by-Step Playbook

`filtered` means **something between you and the service stopped your probe** — a firewall dropped it, or rejected it with an ICMP error. It does **not** mean nothing is there. Work through the steps below **in order** and stop as soon as one works.

Throughout: `T` = target IP, `P` = the filtered port, `tun0` = your VPN interface.

### Symptom → first command

|What you see|Jump to|
|---|---|
|One or a few TCP ports `filtered`, the rest `open`/`closed`|**Step 1**|
|Hundreds of ports `filtered` / "Host seems down"|**Whole host filtered** (below Step 7)|
|UDP ports `open\|filtered`|**UDP** (below Step 7)|
|Port `open` but `-sV` says `tcpwrapped`|**tcpwrapped** (below Step 7)|
|Results change between runs, or the host stops answering mid-scan|**Step 5 — IPS**|

### Step 1 — Look at what's actually happening on that port

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap T -p P -sS -Pn -n --disable-arp-ping --packet-trace --reason
```

Read the `RCVD` lines (or the lack of them):

|You see|Meaning|Next|
|---|---|---|
|`SENT … S` twice, **no RCVD**, takes ~2 s|Firewall **drops** packets to P|Step 2|
|`RCVD … ICMP … Port unreachable (type=3/code=3)`|Firewall **rejects** — host is up, a rule targets P|Step 2|
|`RCVD … ICMP … (type=3/code=13)` "admin prohibited"|Explicit firewall **reject** rule|Step 2|
|`RCVD … SA`|Actually **open** — the earlier result was timing/packet loss|Rescan with default timing|
|`RCVD … RA`|Actually **closed**|Move on|

> A `filtered` port that turned out `open` here is common after a fast `-p- --min-rate` scan on a lossy VPN. **Always re-check surprising results at default timing** before concluding anything.

### Step 2 — Map the firewall with an ACK scan

Scan the **same ports** with SYN and with ACK, then compare:

```bash
sudo nmap T -p 21,22,25,P -sS -Pn -n --disable-arp-ping --reason
sudo nmap T -p 21,22,25,P -sA -Pn -n --disable-arp-ping --reason
```

An ACK packet looks like part of a connection that already exists. Any host that receives one answers RST, so ACK results only say whether the packet **got through**: `unfiltered` (RST came back) or `filtered` (blocked).

|SYN (`-sS`)|ACK (`-sA`)|What the firewall is doing|Next|
|---|---|---|---|
|`filtered`|`unfiltered`|Packets reach the host on P, but **new connections (SYN) are blocked** — a simple rule that only checks the SYN flag|Step 3, then Step 4|
|`filtered`|`filtered`|**Everything** to P is blocked (or the firewall is stateful)|Step 3 — source port is the main bypass left|
|`open`|`unfiltered`|No filtering on that port|Enumerate it|

### Step 3 — Try a trusted source port (the most common bypass)

Lazy rules like "allow anything coming **from** port 53" (meant to let DNS replies in) also let your scan in, if you send it from port 53. Other ports admins commonly trust: **20** (FTP data), **67** (DHCP), **80**, **88** (Kerberos), **123** (NTP), **443**.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap T -p P -sS -Pn -n --disable-arp-ping --packet-trace --source-port 53
#   --source-port 53  ==  -g 53

# Try the common trusted source ports in one go:
for sp in 53 20 67 80 88 123 443; do
  echo "== source port $sp =="; sudo nmap T -p P -sS -Pn -n -g $sp --reason | grep "/tcp"
done

# Found one that works? Rescan the WHOLE host from it — more ports may hide behind the same rule
sudo nmap T -p- -sS -Pn -n -g 53 --min-rate 1000 -oA srcport53
```

If `P` flips from `filtered` to **`open`**, you've found the weakness. Nmap's version scan often **won't** identify the service through it (`-sV` connects from a random source port, gets blocked, and may report `tcpwrapped`), so talk to it yourself **from the same source port**:

```bash
# ── ATTACKER MACHINE — grab the banner from source port 53 ────
sudo ncat -nv --source-port 53 T P            # sudo: binding a port <1024 needs root
#   (nc -p 53 T P works with traditional/OpenBSD netcat too)

# Need a browser, curl or another tool to reach it? Relay through socat:
sudo socat TCP-LISTEN:8000,fork,reuseaddr TCP:T:P,sourceport=53
#   then point your tool at 127.0.0.1:8000 — every connection leaves from source port 53
curl http://127.0.0.1:8000/
```

> **This is exactly the HTB "Hard" firewall-evasion lab:** a full `-p- -g 53` scan reveals port 50000, `-sV` gives nothing useful, and `ncat --source-port 53` prints the banner with the answer.

> **Report it.** "Firewall trusts traffic from source port 53" is a real finding. Remediation: make rules stateful and filter by destination + established state, not by source port.

### Step 4 — Try different TCP flags (stateless filters)

Some filters only block packets with the SYN flag set. Probes without SYN may get through. **Linux/Unix targets only** — Windows answers RST to everything, so these show every port as closed.

```bash
sudo nmap T -p P -sF -Pn -n --reason     # FIN
sudo nmap T -p P -sN -Pn -n --reason     # NULL (no flags)
sudo nmap T -p P -sX -Pn -n --reason     # Xmas (FIN+PSH+URG)
sudo nmap T -p P -sS -Pn -n -f --reason  # fragmented SYN (old filters can't reassemble)
```

With these scans, **no reply = `open|filtered`** and RST = `closed`. If a port comes back `closed` on every port except P, P is probably open behind a filter.

### Step 5 — Suspect an IPS (results get worse as you scan)

Signs: a port was `open` earlier and is now `filtered`; the host stops answering entirely partway through; ports that were `closed` become `filtered`. An IPS spotted the scan and **blocked your IP**.

```bash
# Is it you that's blocked? Probe a port you KNOW was open:
sudo nmap T -p 22 -Pn -n --reason          # now filtered/no-response → your IP is banned

# Lab: reset the machine. Real test: wait, or ask the client to unblock you.
# Then scan quietly — few ports, slow, spread out:
sudo nmap T -p 22,80,443,P -sS -Pn -n -T2 --max-rate 20 --reason
sudo nmap T -p P -sS -Pn -n -D RND:5 --reason   # decoys: blocking "the scanner" gets harder
```

> **Don't scan wider when an IPS is active** — scan narrower. Pick the few ports that matter and probe them individually.

### Step 6 — Try a source IP the firewall trusts

Sometimes a rule allows only certain IPs or subnets. If the lab tells you about another IP range, or you suspect one:

```bash
sudo nmap T -p P -sS -Pn -n -S 10.129.2.200 -e tun0 --reason
#   -S = fake source IP   -e = interface to send from (required with -S)
```

Replies go to the spoofed IP, not to you, so this only shows results when you're positioned to see that traffic (same segment, or a lab built for it). The useful real-world version is Step 7: actually **be** on a trusted host.

### Step 7 — Still filtered: write it down and come back from inside

Some ports are simply not reachable from where you are. Note `T:P filtered (drop/reject)` and revisit once you have a foothold:

```bash
# ── TARGET MACHINE (a compromised host on the inside) ─────────
nc -zv T P                                  # Linux
Test-NetConnection T -Port P                # Windows PowerShell

# ── ATTACKER MACHINE — through a pivot (connect scan only) ────
proxychains nmap T -p P -sT -Pn -n          # or route via Ligolo-ng and scan normally → [[pivoting]]
```

---

### Whole host filtered / "Host seems down"

```bash
# 1. Skip discovery — the host may just block ping
sudo nmap T -Pn -n --top-ports 100 --reason

# 2. Still nothing? Try other discovery probes to prove it's alive
sudo nmap T -sn -PS22,80,443,445,3389 -PA80,443 -PE -PP -n --reason

# 3. Alive but everything filtered → source-port sweep (Step 3) on the top ports
sudo nmap T -Pn -n -g 53 --top-ports 1000 --reason
```

### UDP `open|filtered`

UDP rarely answers an empty probe, so `open|filtered` is the normal result, not a firewall sign. Make the service answer:

```bash
sudo nmap T -sU -sV -p 53,69,123,161,500 -Pn -n --reason   # -sV sends real protocol requests

# Then ask each service directly:
dig @T version.bind CH TXT          # DNS — server software/version  (HTB "Medium" lab)
dig @T <domain> axfr                # DNS zone transfer
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt T   # SNMP
tftp T  →  get <file>               # TFTP
```

> **HTB "Medium" lab:** the IPS blocks heavy TCP scanning, but DNS on **UDP 53** answers. `-sU -sV -p 53` (or `dig version.bind CH TXT`) shows the DNS version banner.

### `tcpwrapped`

`-sV` connected, then the connection was closed straight away before any data was sent. The cause can be TCP Wrappers on the host, a firewall/proxy that only allows certain clients, or a service waiting for you to speak first. It is **not** "nothing there".

```bash
sudo ncat -nv T P                         # see if anything is said or accepted
sudo ncat -nv --source-port 53 T P        # if it's only open from a trusted source port
echo -e "GET / HTTP/1.0\r\n" | ncat -nv T P   # nudge it with an HTTP request
```

### HTB Firewall & IDS/IPS Evasion labs — approach (no answers)

|Lab|What blocks you|What works|
|---|---|---|
|**Easy** — identify the OS|Many ports filtered|`-Pn -n` scan → `-sV` on SSH/HTTP: the banners (`OpenSSH … Ubuntu`) give the OS|
|**Medium** — DNS server version|IPS bans noisy TCP scans|**Quiet**, targeted UDP: `-sU -sV -p 53` or `dig version.bind CH TXT`|
|**Hard** — version of a hidden service|Firewall trusts source port 53 only|`-p- -g 53` → finds 50000 → `ncat --source-port 53 T 50000` for the banner|

---

## 6. Troubleshooting — Watch the Packets

When a result looks wrong, scan one port with every extra variable switched off:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap <target> -p 445 -Pn -n --disable-arp-ping --packet-trace --reason
```

|Flag|Why|
|---|---|
|`-Pn`|No discovery probes cluttering the trace (HTB describes it as "disables ICMP echo" — it actually skips **all** discovery)|
|`-n`|No DNS lookups|
|`--disable-arp-ping`|No ARP|
|`--packet-trace`|Print every packet: `SENT` (you → target), `RCVD` (target → you), `CONN` (connect-scan attempts)|
|`--reason`|Why Nmap chose that state|

```
SENT (0.04s) TCP 10.10.14.2:63090 > 10.129.2.28:21 S  ttl=56 ...   ← you send SYN to port 21
RCVD (0.05s) TCP 10.129.2.28:21 > 10.10.14.2:63090 RA ttl=64 ...   ← RST+ACK back = closed
```

**TCP flag letters:** `S` SYN · `A` ACK · `R` RST · `F` FIN · `P` PSH · `U` URG. `SA` back = open; `RA` back = closed.

> **TTL hints at the OS:** reply TTL near **64** → usually Linux/Unix; near **128** → Windows (each router hop subtracts 1). A free OS clue before `-O`.

---

## 7. Service, Version & OS Detection

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sV -p 22,80,445 <target>                 # service + version
sudo nmap -sV --version-intensity 9 -p 8080 <target>   # try every probe on a stubborn port
sudo nmap -O -p 22,80 <target>                      # OS fingerprint
sudo nmap -A -p 22,80 <target>                      # -sV -O -sC --traceroute together
```

`-sV` connects and sends protocol probes, then matches the reply against Nmap's database — that's how HTB's example identified `Samba smbd 3.X - 4.X` on port 445.

> **OS detection needs at least one open AND one closed port** to be reliable. HTB's `-A` against only port 80 printed _"OSScan results may be unreliable because we could not find at least 1 open and 1 closed port"_ and guessed everything from Linux 2.6 to a network camera. Run `-O` against a wider port range, and trust the **service banners** (`Apache/2.4.29 (Ubuntu)`) more than the OS guess.

> **Banners leak the OS release.** `OpenSSH 7.6p1 Ubuntu 4ubuntu0.3` or `Apache/2.4.29 (Ubuntu)` → search the version string + "launchpad" to map it to an exact Ubuntu release (2.4.29 → Ubuntu 18.04).

---

## 8. Nmap Scripting Engine (NSE)

NSE runs Lua scripts against hosts and services — extra enumeration, vulnerability checks, brute force. Scripts live in `/usr/share/nmap/scripts/`.

### Running scripts

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sC <target>                                   # default category (= --script default)
sudo nmap --script <category> <target>                   # a whole category, e.g. vuln
sudo nmap --script banner,smtp-commands -p 25 <target>   # specific scripts, comma-separated
sudo nmap --script "smb-vuln*" -p 445 <target>           # wildcard (quote it)
sudo nmap --script "default and safe" <target>           # boolean expressions
sudo nmap --script "vuln and not dos" -p 80 <target>     # exclude a category

# Arguments
sudo nmap --script http-wordpress-users --script-args http-wordpress-users.limit=100 -p 80 <target>

# Finding and understanding scripts
ls /usr/share/nmap/scripts/ | grep -i smb
nmap --script-help smb-enum-shares                       # description + categories
grep -l '"vuln"' /usr/share/nmap/scripts/*.nse | head    # which scripts are in a category
sudo nmap --script-updatedb                              # after adding a new .nse file
```

> **Add `-sV` when running scripts.** Many scripts trigger on the _detected service_, not the port number — `-sV` makes sure an HTTP script runs on HTTP even if it's on port 9090.

> **Always pin `-p` for script runs.** Category runs (`vuln`, `discovery`) against all ports are slow and noisy.

### The 14 categories

|Category|What it does|Use it?|
|---|---|---|
|`default`|Useful, reasonably safe scripts — what `-sC` runs|✅ Always|
|`safe`|Won't crash services or brute force|✅ Freely|
|`discovery`|Pulls extra info (shares, users, titles, DB names)|✅ Yes|
|`version`|Extends `-sV` (runs automatically with it)|✅ Automatic|
|`vuln`|Checks for specific known vulnerabilities|✅ On targeted ports — some scripts are also `intrusive`|
|`auth`|Checks authentication: anonymous/default/null logins, auth bypasses|✅ Yes|
|`brute`|Brute-forces credentials|⚠️ Lockout risk — check policy first|
|`intrusive`|May crash or disrupt the target, or use lots of resources|⚠️ Only deliberately|
|`exploit`|Actively exploits a vulnerability|⚠️ ❌ on OSCP (automated exploitation)|
|`malware`|Looks for backdoors/infections|Rarely|
|`broadcast`|Discovers hosts by broadcasting on the local network|Local subnet only|
|`external`|Sends data to third-party services (e.g. `vulners` queries a CVE database online)|⚠️ Never with client data on real tests|
|`fuzzer`|Sends malformed input — slow, can crash things|❌ Avoid|
|`dos`|Tests for denial-of-service bugs|❌ Avoid — can take the target down|

> A script can belong to several categories. `smb-vuln-ms08-067`, for example, is `vuln` **and** `intrusive`/`dos` — it can crash the old Windows hosts it targets. Check with `--script-help` before running unfamiliar ones.

### Reading script output

Script results appear under the port, prefixed with `|` (and `|_` on the last line):

```
25/tcp open  smtp
|_banner: 220 inlane ESMTP Postfix (Ubuntu)
|_smtp-commands: inlane, PIPELINING, SIZE 10240000, VRFY, ETRN, STARTTLS, ...
```

From two lines: the OS (Ubuntu), the mail server (Postfix), and **`VRFY` is enabled** — so you can confirm usernames (`smtp-user-enum -M VRFY`, see [[enumeration]]).

```
80/tcp open  http  Apache httpd 2.4.29 ((Ubuntu))
| http-enum:
|   /wp-login.php: Possible admin folder
|   /readme.html: Wordpress version: 2
|   /wp-includes/images/rss.png: Wordpress version 2.2 found.
|_  ...
| http-wordpress-users:
|_  Username found: admin
| vulners:
|   cpe:/a:apache:http_server:2.4.29:
|_      CVE-2019-0211   7.2   https://vulners.com/cve/CVE-2019-0211
```

How to read HTB's `--script vuln` result:

- **`http-enum` fingerprints are noisy.** It "found" WordPress 2, 2.2, 2.5, 2.6, 2.7 — those are files that _exist in every version_. Trust `http-generator` / the page source (**5.3.4**) and confirm with `wpscan`.
- **`http-wordpress-users` gave a real username** (`admin`) → a target for password attacks.
- **`vulners` lists CVEs by version number only** — it hasn't tested anything. Each CVE is a lead: check whether it applies (local vs remote, required config) before chasing it.

### Scripts worth knowing

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Banners / general
--script banner                          # raw service banner

# HTTP
--script http-title,http-headers,http-methods   # title, headers, allowed methods (PUT? DELETE?)
--script http-enum                       # common paths (noisy — see above)
--script http-robots.txt
--script http-default-accounts           # default creds on known web apps

# FTP / SSH
--script ftp-anon                        # anonymous login (in default)
--script ssh-auth-methods                # password allowed, or keys only?

# SMB
--script smb-os-discovery,smb2-security-mode   # OS/host info; SMB signing (relay attacks)
--script smb-enum-shares,smb-enum-users
--script smb-vuln-ms17-010               # EternalBlue

# SMTP
--script smtp-commands,smtp-enum-users,smtp-open-relay

# Databases / RDP
--script mysql-info,mysql-empty-password
--script ms-sql-info,ms-sql-ntlm-info
--script rdp-ntlm-info                   # hostname, domain, OS build

# NFS / SNMP (SNMP is UDP: add -sU)
--script nfs-showmount,nfs-ls
--script snmp-info,snmp-processes
```

---

## 9. Output — Save Everything

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
sudo nmap -sC -sV -p- <target> -oA scans/target     # writes .nmap, .gnmap, .xml
```

|Flag|Format|Good for|
|---|---|---|
|`-oN`|Normal (`.nmap`)|Reading; pasting into notes|
|`-oG`|Grepable (`.gnmap`)|One line per host — `grep`/`cut`|
|`-oX`|XML (`.xml`)|Tools, and HTML reports|
|`-oA`|All three|**Always use this**|

```bash
# Comma list of open ports, ready for the next scan
grep -oP '\d+/open' scans/target.gnmap | cut -d/ -f1 | paste -sd,

# Readable HTML report from the XML — good for the pentest report appendix
xsltproc scans/target.xml -o scans/target.html
```

> **While a scan runs:** press **Space** for a progress estimate, **v** for more verbosity, **d** for debug. Or add `--stats-every 30s`.

---

## 10. Speed & Timing

|Template|Flag|Use|
|---|---|---|
|Paranoid / Sneaky|`-T0` / `-T1`|IDS evasion — extremely slow|
|Polite|`-T2`|Fragile networks|
|Normal|`-T3`|Default|
|Aggressive|`-T4`|**Labs and exams** — fast and reliable on a good VPN|
|Insane|`-T5`|Drops packets → **misses open ports**|

Finer control, for when you understand the trade-off:

|Flag|Effect|
|---|---|
|`--min-rate 1000`|Send at least 1,000 packets/s — big speed-up on `-p-`|
|`--max-retries 1`|Fewer re-sends to silent ports (faster; may miss ports on a lossy link)|
|`--initial-rtt-timeout 50ms` / `--max-rtt-timeout 100ms`|Shorter waits for replies|

> **Faster = less accurate.** On an exam, run the fast `-p-` scan first, then re-check anything surprising with default timing. A missed port costs far more than five extra minutes.

---

## 11. Firewall & IDS Evasion

Covered in the CPTS path (Nmap module) and useful in firewalled lab networks. Rarely needed on OSCP.

> **This section is the flag reference.** For _which_ technique to try, in what order, when you hit `filtered` → **§5 playbook**.

### Fragmentation

Splits each probe into small IP fragments, which some older filters and IDS fail to reassemble before matching rules.

```bash
sudo nmap -f <target>          # 8-byte fragments
sudo nmap -ff <target>         # 16-byte fragments
sudo nmap --mtu 24 <target>    # custom size (multiple of 8)
```

Little effect on modern firewalls, which reassemble before inspecting.

### Decoys

```bash
sudo nmap -D RND:5 <target>                     # 5 random decoys + you
sudo nmap -D 10.10.10.1,10.10.10.2,ME <target>  # ME = where your real IP sits in the list
```

The target sees the same scan from several source IPs, so yours is harder to single out. Your real IP is still in there — this is obfuscation, not anonymity. Use live hosts as decoys, otherwise a firewall can spot that the "other scanners" never respond, and you may SYN-flood the target.

### Source IP / interface / MAC spoofing

```bash
sudo nmap -S 10.129.2.200 -e tun0 -Pn <target>   # fake source IP — replies go to THAT IP, not you
sudo nmap --spoof-mac 0 <target>                 # random MAC (local subnet only)
sudo nmap --spoof-mac Cisco <target>             # MAC with a vendor prefix
```

`-S` is useful when a firewall trusts a particular internal IP and you're positioned to see the replies (same segment), or to test whether a rule is IP-based. MAC addresses don't cross routers, so `--spoof-mac` only matters on your local segment.

### Source port

```bash
sudo nmap -g 53 <target>                          # --source-port 53
sudo nmap -sS -Pn -n -p 50000 -g 53 <target>
```

Badly written rules sometimes allow anything _from_ port 53 (DNS) or 80. If a port is `filtered` normally but `open` with `-g 53`, the firewall trusts that source port — and you can connect through it too: `sudo ncat -nv --source-port 53 <target> 50000`.

### Idle (zombie) scan

Your IP never sends a packet to the target; probes appear to come from an idle third host.

```bash
sudo nmap -sI <zombie_ip> -Pn <target>
```

1. Nmap reads the zombie's current **IP ID** counter.
2. Nmap sends the target a SYN spoofed as coming from the zombie.
3. **Open port:** target sends SYN-ACK to the zombie → zombie answers RST → its IP ID goes **up by one**. **Closed port:** target sends RST to the zombie → zombie ignores it → IP ID unchanged.
4. Nmap re-reads the zombie's IP ID: +2 since step 1 means open, +1 means closed/filtered.

Needs a genuinely idle zombie with **incrementing** IP IDs — most modern OSes randomise them. Mostly theory.

### Other

```bash
sudo nmap --data-length 25 <target>     # pad packets with random bytes (beats naive size signatures)
sudo nmap -T1 <target>                  # slow down to stay under rate-based IDS alerts
```

|Technique|Flag|Limitation|
|---|---|---|
|Fragmentation|`-f` / `-ff` / `--mtu`|Modern firewalls reassemble first|
|Decoys|`-D`|Your IP is still in the mix|
|Spoof source IP|`-S` (+ `-e`, `-Pn`)|You don't get the replies|
|Spoof MAC|`--spoof-mac`|Local segment only|
|Source port|`-g` / `--source-port`|Only beats badly written rules|
|Idle scan|`-sI`|Needs a predictable zombie|
|Padding|`--data-length`|Minimal against modern IDS|
|Slow timing|`-T0`/`-T1`|Very slow|

---

## 12. Flag Reference

|Flag|Root?|Meaning|
|---|---|---|
|`-sS`|Yes|SYN scan (default as root)|
|`-sT`|No|Connect scan (default without root; works through proxies)|
|`-sU`|Yes|UDP scan|
|`-sA` / `-sW`|Yes|ACK / Window scan — firewall mapping|
|`-sF` / `-sN` / `-sX`|Yes|FIN / NULL / Xmas|
|`-sn`|No*|Host discovery only|
|`-Pn`|No|Skip host discovery|
|`-sV`|No|Service/version detection|
|`-sC`|No|Default scripts|
|`-O`|Yes|OS detection|
|`-A`|Yes†|`-sV -sC -O --traceroute`|
|`-p-` / `-p 1-1000` / `-p 22,80`|—|All ports / range / list|
|`--top-ports N` / `-F`|—|N most common / top 100|
|`-oA <name>`|—|Save all formats|
|`-n`|—|No DNS|
|`-v` / `-vv`|—|Verbose — shows open ports as found|
|`--open`|—|Show only open ports|
|`--reason`|—|Why each state was chosen|
|`--packet-trace`|—|Show every packet|
|`-iL <file>`|—|Targets from file|

* Works without root but uses TCP connect probes instead of ARP/ICMP. † The `-O` part needs root; without it you get the rest.

---

## Exam Tips (CPTS / OSCP)

- **`sudo` always** — otherwise you silently get connect scans and no OS detection.
- **Two-stage workflow:** fast `-p-` to find ports, then `-sC -sV` only on those. Full workflow → [[enumeration]].
- **`-oA` every scan** — evidence for the report, and you'll grep it constantly.
- **Host "down"? `-Pn`.** Many Windows hosts drop ping.
- **UDP: short list + `-sV`.** SNMP 161 is the classic missed foothold.
- **`filtered` → run the §5 playbook, in order:** `--packet-trace` → `-sA` → `-g 53` → `ncat --source-port 53`. Still filtered → note it and retry from inside after you pivot.
- **IPS banned you?** Stop widening the scan; reset (lab) and probe a few ports slowly.
- **Through proxychains: `-sT -Pn` only** (and expect it to be slow — scan a few ports, or use Ligolo-ng instead → [[pivoting]]).
- **NSE `vuln`/`vulners` output is a list of leads, not findings.** Verify each one manually before it goes in a report.
- **Avoid `dos`, `fuzzer`, `exploit` and unknown `intrusive` scripts** — crashing an exam box costs you a revert and time; on OSCP, `exploit` scripts count as automated exploitation.
- **`-T5` misses ports.** `-T4` + `--min-rate` is the reliable fast option.