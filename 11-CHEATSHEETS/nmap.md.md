# Nmap - Network Scanning

## What is Nmap?

Nmap (Network Mapper) is the standard tool for network reconnaissance. It discovers live hosts, open ports, running services, and OS details. On the eJPT, almost every engagement starts here.

---

## How Nmap Decides What to Send

Nmap adapts its technique based on your privilege level and whether the target is on the same network as you.

|Situation|Method Nmap Uses|
|---|---|
|Root + **same subnet** (local)|ARP requests — bypasses firewalls, most reliable|
|Root + **different subnet** (remote)|ICMP echo, TCP ACK port 80, TCP SYN port 443, ICMP timestamp|
|Non-root + remote|TCP 3-way handshake on ports 80 and 443 only|

> **Always run Nmap with `sudo`** — privileged scans have more techniques available and produce more accurate results.

---

## Phase 1 — Host Discovery (Who is alive?)

Use `-sn` to find live hosts without port scanning. The right technique depends on where you are relative to the target.

### From Inside the Network (same subnet — local)

ARP is the best option here. It works at Layer 2 and **cannot be blocked by a firewall**.

```bash
# Best all-round local discovery — uses ARP automatically when root
sudo nmap -sn 10.200.6.0/24

# Force ARP explicitly
sudo nmap -PR -sn 10.200.6.0/24
```

### From Outside the Network (different subnet — remote)

ARP doesn't cross routers, so you need Layer 3/4 techniques. ICMP is common but often blocked — use TCP/UDP pings as fallback.

```bash
# ICMP Echo (standard ping) — may be blocked by firewall
sudo nmap -PE -sn 10.200.6.0/24

# ICMP Timestamp — alternative if echo is blocked
sudo nmap -PP -sn 10.200.6.0/24

# ICMP Address Mask — last resort ICMP option
sudo nmap -PM -sn 10.200.6.0/24

# TCP SYN ping — good when ICMP is blocked, targets common ports
sudo nmap -PS22,80,443 -sn 10.200.6.0/24

# TCP ACK ping — bypasses some stateless firewalls
sudo nmap -PA80,443 -sn 10.200.6.0/24

# UDP ping — useful when TCP is filtered
sudo nmap -PU53,161 -sn 10.200.6.0/24

# Combine multiple methods for best coverage (recommended for remote targets)
sudo nmap -PE -PS22,80,443 -PA80,443 -sn 10.200.6.0/24
```

### Host Discovery Scan Types — Summary

|Scan Type|Flag|Local or Remote|Notes|
|---|---|---|---|
|ARP Scan|`-PR`|**Local only**|Cannot cross routers, cannot be firewalled|
|ICMP Echo|`-PE`|Remote|Standard ping — often blocked|
|ICMP Timestamp|`-PP`|Remote|Alternative when echo is blocked|
|ICMP Address Mask|`-PM`|Remote|Rarely used, try if others fail|
|TCP SYN Ping|`-PS<ports>`|Remote|Good when ICMP blocked|
|TCP ACK Ping|`-PA<ports>`|Remote|Bypasses some stateless firewalls|
|UDP Ping|`-PU<ports>`|Remote|Useful when TCP is filtered|

### Key Host Discovery Flags

|Flag|Meaning|
|---|---|
|`-sn`|Host discovery only — skip port scan|
|`-n`|Skip DNS resolution (faster)|
|`-R`|Force reverse-DNS lookup for all hosts|
|`-Pn`|Skip host discovery entirely — assume host is up|

---

## Phase 2 — Port Scanning Progression

Once you have live hosts, scan in stages from fast → thorough.

```bash
# 1. Quick scan — top 100 common ports, fast feedback
nmap -T4 -F <target>

# 2. Full TCP port scan — ALL 65535 ports — NEVER skip this
nmap -p- -T4 <target>

# 3. Detailed scan — service versions + default scripts on discovered ports
nmap -sC -sV -p <open_ports> <target>

# 4. Aggressive scan — OS detection + traceroute + scripts
nmap -A -p <open_ports> <target>

# 5. UDP scan — slower, run only when needed (DNS=53, SNMP=161, TFTP=69)
sudo nmap -sU -p 53,67,68,69,161,162 <target>

# 6. Save everything for exam reference
nmap -sC -sV -p- -oA full_scan <target>
```

### Recommended Clean Workflow

```bash
# Step 1: Find all open TCP ports
nmap -p- -T4 <target>

# Step 2: Deep scan only on the open ports (much faster than -p- with -sV)
nmap -sC -sV -p <open_ports> <target>

# Step 3: Aggressive scan if you need OS detection
sudo nmap -A -p <open_ports> <target>
```

> **Why this order?** Running `-sV` and `-sC` across all 65535 ports is very slow. Find open ports first, then scan only those in detail.

---

## Scanning Through or Around Firewalls

When standard scans return no results or filtered ports, try these techniques.

### The Host Appears Down (but you know it's up)

```bash
# Skip ping/host discovery — treat host as alive regardless
nmap -Pn <target>

# Combine with full port scan
nmap -Pn -p- -T4 <target>
```

> Use `-Pn` when a host is blocking ICMP (ping) but still has open ports. Common in CTFs and exam labs.

### Ports Showing as "Filtered"

Filtered means a firewall is dropping packets rather than responding. Try:

```bash
# TCP SYN scan (stealth) — default for root, less likely to be logged
sudo nmap -sS <target>

# TCP ACK scan — maps firewall rules, shows which ports are unfiltered
sudo nmap -sA <target>

# Window scan — similar to ACK, can sometimes differentiate open vs closed
sudo nmap -sW <target>

# FIN scan — sends FIN instead of SYN, may bypass simple packet filters
sudo nmap -sF <target>

# NULL scan — no flags set, may bypass some firewalls
sudo nmap -sN <target>

# Xmas scan — FIN+PSH+URG flags, may bypass some firewalls
sudo nmap -sX <target>
```

> **Note:** FIN, NULL, and Xmas scans do not work reliably against Windows targets. Windows always responds with RST regardless, making open and closed ports look the same.

### Packet Fragmentation

Fragmentation splits each probe packet into smaller IP fragments. Firewalls and IDS systems that inspect full packets may fail to reassemble and match rules against tiny fragments, letting them pass through.

```bash
# Fragment into 8-byte chunks (default -f behaviour)
sudo nmap -f <target>

# Fragment into 16-byte chunks (double fragmentation — even smaller pieces)
sudo nmap -ff <target>

# Manually set fragment size (must be a multiple of 8)
sudo nmap --mtu 16 <target>
```

> **When to use:** When ports show as filtered despite the service being up, or when you suspect a stateful firewall or IDS is inspecting your packets. Less effective against modern deep-packet inspection (DPI) firewalls.

### Decoy Scans

A decoy scan sends probes that appear to come from multiple IP addresses simultaneously — your real IP is hidden among fake ones. The target and its IDS see scan traffic from all the decoy IPs as well as yours, making it hard to identify the real attacker.

```bash
# Use specific decoy IPs — ME marks your real IP's position in the list
sudo nmap -D 10.0.0.1,10.0.0.2,ME 10.112.181.175

# Use randomly generated decoy IPs (RND:N = N random IPs)
sudo nmap -D RND:10 10.112.181.175
```

> **Requirements:** Decoy IPs must be live hosts on the network — if they don't respond at all, the target may be able to filter them out. Your real IP still sends the packets; this is obfuscation, not anonymity.

### Spoofed Source IP

Tells Nmap to use a fake source IP address in every packet it sends. The target will send replies to the spoofed IP, not to you — so **you won't see the results** unless you're also sniffing traffic on the network (e.g. via Wireshark on the same segment).

```bash
sudo nmap -S SPOOFED_IP 10.112.181.175

# Usually combined with -e to specify which interface to send from,
# and -Pn to skip ping (since replies won't reach you)
sudo nmap -S 10.200.6.50 -e eth0 -Pn 10.112.181.175
```

> **When it's useful:** On a local network where you can sniff responses — lets you make a scan appear to come from a trusted internal host (e.g. a printer or server that the target firewall trusts).

### Spoofed MAC Address

Spoofs the source MAC address of your packets at Layer 2. Only effective on the **local network segment** — MAC addresses don't cross routers.

```bash
# Spoof a specific MAC address
sudo nmap --spoof-mac 00:11:22:33:44:55 <target>

# Spoof a MAC from a specific vendor (Nmap looks up OUI prefix)
sudo nmap --spoof-mac Cisco <target>
sudo nmap --spoof-mac Apple <target>

# Generate a completely random MAC
sudo nmap --spoof-mac 0 <target>
```

> **When it's useful:** When a firewall or switch uses MAC-based filtering to allow/block traffic. Spoofing a trusted device's MAC may let your packets through. Only works locally (same broadcast domain).

### Idle (Zombie) Scan

The most stealthy scan type in Nmap. Your real IP **never communicates with the target** — all probes appear to come from a third "zombie" host. It exploits the predictable IP ID increment behaviour of idle hosts.

```bash
sudo nmap -sI ZOMBIE_IP 10.112.181.175

# Specify a port on the zombie if needed
sudo nmap -sI ZOMBIE_IP:80 10.112.181.175
```

**How it works (simplified):**

1. Nmap checks the zombie's current IP ID counter.
2. Nmap sends a spoofed SYN to the target, appearing to come from the zombie.
3. If the target port is **open**, it replies with SYN-ACK to the zombie, which increments the zombie's IP ID.
4. If the port is **closed**, the target replies with RST — the zombie ignores it, IP ID doesn't change.
5. Nmap checks the zombie's IP ID again — if it went up, the port is open.

> **Requirements:** The zombie must be a truly idle host with predictable (incrementing) IP IDs. Many modern OSes use random IP IDs, making them unsuitable as zombies. On the eJPT, this is more of a theoretical concept — good to understand for the exam but rarely needed in practice.

### Firewall Evasion — Port and Timing Tricks

```bash
# Use a specific source port — some firewalls allow inbound traffic from port 53 (DNS) or 80
sudo nmap --source-port 53 <target>
sudo nmap -g 80 <target>           # -g is shorthand for --source-port

# Append random data to packets — pads packet size to confuse DPI signatures
sudo nmap --data-length 25 <target>

# Slow down to avoid IDS rate-based detection
nmap -T1 <target>
```

### Evasion Techniques — Quick Reference

|Technique|Flag|What it Does|Limitation|
|---|---|---|---|
|Fragmentation (8B)|`-f`|Splits packets into 8-byte fragments|Less effective vs modern DPI|
|Fragmentation (16B)|`-ff`|Splits into 16-byte fragments|Same as above|
|Custom MTU|`--mtu <size>`|Fragment to specific size (multiple of 8)|Same as above|
|Decoy scan|`-D <IPs>`|Hides your IP among fake source IPs|Decoys must be live hosts|
|Spoof source IP|`-S <IP>`|Packets appear to come from another IP|You won't receive replies|
|Spoof MAC|`--spoof-mac`|Fake Layer 2 address|Local network only|
|Idle/Zombie scan|`-sI <zombie>`|Real IP never touches the target|Zombie must have predictable IP ID|
|Source port spoof|`-g` / `--source-port`|Appear to come from a trusted port|Limited to basic firewall rules|
|Pad packet data|`--data-length`|Adds random bytes to confuse signatures|Minimal effect on modern IDS|

---

## Scan Type Reference

|Scan|Flag|Requires Root|Notes|
|---|---|---|---|
|TCP SYN (Stealth)|`-sS`|Yes|Default for root — fast, less logged|
|TCP Connect|`-sT`|No|Default without root — completes full handshake|
|TCP ACK|`-sA`|Yes|Maps firewall rules — doesn't detect open ports|
|TCP FIN|`-sF`|Yes|Bypasses some filters — unreliable on Windows|
|TCP NULL|`-sN`|Yes|No flags — bypasses some filters|
|TCP Xmas|`-sX`|Yes|FIN+PSH+URG — bypasses some filters|
|UDP|`-sU`|Yes|Slow — use `--top-ports 20` to speed up|
|Service/Version|`-sV`|No|Detects what's running on open ports|
|Default Scripts|`-sC`|No|Runs NSE scripts — good for extra info|
|OS Detection|`-O`|Yes|Guesses OS from network fingerprint|
|Aggressive|`-A`|No|Combines `-sV -sC -O --traceroute`|
|Ping scan only|`-sn`|No|Host discovery, no port scan|
|No ping|`-Pn`|No|Skip host discovery — treat all hosts as up|

---

## Output Formats

```bash
# Normal text output
nmap -sC -sV <target> -oN output.txt

# Grepable output (easy to parse with grep/awk)
nmap -sC -sV <target> -oG output.gnmap

# XML output
nmap -sC -sV <target> -oX output.xml

# All three formats at once (recommended — saves output.nmap, .gnmap, .xml)
nmap -sC -sV <target> -oA output
```

---

## Timing Templates (`-T`)

|Level|Flag|Speed|Use Case|
|---|---|---|---|
|Paranoid|`-T0`|Slowest|IDS evasion — one packet every 5 min|
|Sneaky|`-T1`|Very slow|IDS evasion|
|Polite|`-T2`|Slow|Reduce bandwidth impact|
|Normal|`-T3`|Default|Balanced|
|Aggressive|`-T4`|Fast|Good for labs and eJPT|
|Insane|`-T5`|Fastest|May miss results on slow networks|

> For eJPT labs, `-T4` is the sweet spot — fast without dropping results.

---

## Useful Flag Combos

```bash
# Scan without DNS resolution (faster, less noise)
nmap -n <target>

# Scan specific ports
nmap -p 21,22,80,443,3306,3389 <target>

# Scan a port range
nmap -p 1-1000 <target>

# Top 100 most common ports
nmap --top-ports 100 <target>

# Increase verbosity — see results as they come in
nmap -v <target>
nmap -vv <target>
```

---

## NSE Scripts (Nmap Scripting Engine)

Scripts add extra intelligence — vulnerability checks, enumeration, brute forcing.

```bash
# Run default scripts (same as -sC)
nmap --script=default <target>

# Useful specific scripts
nmap --script=http-title <target>              # grab web page titles
nmap --script=ftp-anon <target>               # check for anonymous FTP login
nmap --script=smb-vuln-ms17-010 <target>      # check for EternalBlue (MS17-010)
nmap --script=smb-enum-shares <target>        # list SMB shares
nmap --script=http-enum <target>              # enumerate web directories

# Run all scripts in a category
nmap --script=vuln <target>                   # vulnerability checks
nmap --script=auth <target>                   # authentication checks
nmap --script=discovery <target>              # extra enumeration
nmap --script=brute <target>                  # brute force (careful in labs)

# Run script with arguments
nmap --script=http-brute --script-args userdb=users.txt,passdb=passwords.txt <target>
```

### Script Categories

|Category|Description|eJPT Relevance|
|---|---|---|
|`default`|Safe, useful scripts — runs with `-sC`|**High** — always run|
|`auth`|Tests authentication on services|**High** — finds weak/default creds|
|`vuln`|Checks for known vulnerabilities|**High** — quick CVE checks|
|`discovery`|Extracts info (DNS names, DB tables, etc.)|**High** — extra enumeration|
|`safe`|Scripts that won't crash or harm the target|**High** — safe to use freely|
|`version`|Retrieves detailed service version info|Medium — supplements `-sV`|
|`brute`|Brute-force password attacks|Medium — use carefully|
|`exploit`|Attempts to exploit vulnerable services|Low — Metasploit is better for this|
|`intrusive`|Aggressive — brute force, exploitation|Low — risk of crashing services|
|`malware`|Scans for backdoors|Low — rarely needed in labs|
|`dos`|Detects DoS-vulnerable services|**Avoid** — can crash targets|
|`broadcast`|Discovers hosts via broadcast messages|Low|
|`external`|Uses third-party services (VirusTotal etc.)|Low|
|`fuzzer`|Sends malformed data to find crashes|**Avoid** — can break services|

> **eJPT rule of thumb:** Stick to `default`, `vuln`, `auth`, `discovery`, and `safe`. Avoid `dos`, `fuzzer`, and `intrusive` — they can crash lab machines.

### Useful Scripts for eJPT

bash

```bash
# HTTP — web enumeration
nmap --script=http-title <target>              # page titles — quick check for web apps
nmap --script=http-enum <target>              # enumerate common web directories
nmap --script=http-methods <target>           # check allowed HTTP methods
nmap --script=http-auth-finder <target>       # detect authentication type
nmap --script=http-default-accounts <target>  # check default credentials on web apps

# FTP
nmap --script=ftp-anon <target>               # check for anonymous FTP login (common finding)
nmap --script=ftp-brute <target>              # brute force FTP credentials

# SSH
nmap --script=ssh-auth-methods <target>       # what auth methods are accepted
nmap --script=ssh-brute <target>              # brute force SSH

# SMB (Windows)
nmap --script=smb-enum-shares <target>        # list SMB shares
nmap --script=smb-enum-users <target>         # list SMB users
nmap --script=smb-vuln-ms17-010 <target>      # EternalBlue check (MS17-010)
nmap --script=smb-vuln-ms08-067 <target>      # MS08-067 check (older Windows)

# SMTP
nmap --script=smtp-enum-users <target>        # enumerate valid email users
nmap --script=smtp-commands <target>          # list supported SMTP commands

# MySQL / databases
nmap --script=mysql-info <target>             # MySQL version and info
nmap --script=mysql-empty-password <target>   # check for passwordless root login

# General vuln sweep
nmap --script=vuln <target>                   # run all vulnerability checks
```

### What Scripts Actually Return — Example

Running `sudo nmap -sS -sC` against a target shows extra detail per service beyond just open/closed:

```
22/tcp open ssh
| ssh-hostkey:
|   256 a3:dc:d7:... (ECDSA)
|_  256 3c:e4:c0:... (ED25519)

80/tcp open http
|_http-title: Welcome to nginx on Debian!

25/tcp open smtp
|_smtp-commands: hostname, PIPELINING, SIZE 10240000, VRFY, STARTTLS...
```

This is much more useful than just knowing a port is open — you can see SSH key types, page titles, and SMTP capabilities without running separate tools.

---

## eJPT Tips

- **Always do a full port scan (`-p-`)** — services are often on non-standard ports. Missing port 8080 could mean missing an entire web app.
- **`-Pn` is your friend** — if a host appears down but you know it's there, add `-Pn` to skip ping and scan regardless.
- **Save your output (`-oA`)** — you'll refer back constantly during the exam.
- **Don't run `-sV` on all ports** — find open ports first with `-p- -T4`, then run `-sC -sV -p <ports>`. Much faster.
- **UDP matters** — SNMP (161) and DNS (53) can leak a lot of info. If you're stuck, try a UDP scan.
- **If ports show as filtered** — try `-sA` to map firewall rules, or `-Pn -sS` to force a SYN scan past ping blocking.
- **Combine `-sC -sV`** — always run these together on the detailed scan phase.
- Common ports to never miss:

|Port|Service|
|---|---|
|21|FTP|
|22|SSH|
|23|Telnet|
|25|SMTP|
|53|DNS|
|80 / 443|HTTP / HTTPS|
|139 / 445|SMB|
|3306|MySQL|
|3389|RDP|
|8080 / 8443|HTTP alternate|
|161|SNMP (UDP)|