# 02 — Recon

## 02.1 Passive Recon

Gather info **without touching the target**. Leaves no logs on their systems.

### WHOIS

```bash
whois <domain>
```

Reveals registrar, registration dates, name servers, sometimes contact info.

### DNS Enumeration

```bash
# Basic lookup: - Use DoH/DoT resolvers (e.g., `1.1.1.1`) to keep your own queries private.
nslookup <domain> 1.1.1.1
dig @1.1.1.1 <domain> ANY

# Zone transfer attempt — misconfiguration that dumps all DNS records
dig axfr @<nameserver> <domain>

# Automated DNS enum
dnsenum <domain>
dnsrecon -d <domain>

# online souurce for subdomain detection
https://dnsdumpster.com/

```

### Subdomain Discovery

```bash
# Passive — uses public data, no direct contact with target
subfinder -d <domain>
amass enum -passive -d <domain>

# Active — sends DNS queries directly
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
     -u http://<domain> -H "Host: FUZZ.<domain>" -fw <baseline_word_count>
```

### OSINT

- **Shodan** (`shodan.io`) — search exposed services and banners by IP or org
- **Censys** — similar to Shodan, strong on TLS/cert data
- **theHarvester** — emails, subdomains, hosts from public sources
    
    ```bash
    theHarvester -d <domain> -b google,bing,linkedin
    ```
    
- **Google Dorks**
    
    ```
    site:<domain>               → all indexed pagessite:<domain> filetype:pdf  → exposed documentsintitle:"index of"          → open directory listingsinurl:admin                 → admin panels
    ```
    
- **LinkedIn / GitHub / Pastebin** — employee names, leaked creds, exposed repos

---

## 02.2Active Recon

Direct contact with the target. **Will appear in their logs.**

### Host Discovery

```bash
# ping
ping <target>

# telnet (can detect server version)
telnet <target> <port> 
GET ? HTTP/1.1
ENTER
ENTER

# netcat
nc <target> <port> 

# netcat as server (starts listener)
# -l = listener, -p = port, -v = verbose, n = numeric only without detection
nc -lvnp PORT_NUMBER
# netcat as client (to transmit to listener)
nc 10.112.136.74 PORT_NUMBER

# netcat as client (for listener)
nc -lvnp PORT_NUMBER

# traceroute
traceroute <target>

# Ping sweep
nmap -sn 192.168.1.0/24

# ARP scan (local network only, works without ICMP)
arp-scan --localnet
netdiscover -r 192.168.1.0/24
```


## 02.3 Protocols & Servers

```bash
# FTP - try with username anonymous or ftp, pw any email or nothing at all
ftp <target>

# SMPT
telnet <target> 25

# POP3
USER <username>
PASS <PW>
STAT # returns number of messages and total sizes
RETR n # retrieves n messages
DELE n # deletes n messages

# IMAP
telnet <target> 143
LOGIN <username> <PW>
```

## 02.4 OS Fingerprinting

```bash
nmap -O <target>       # OS detection only
nmap -A <target>       # OS + scripts + traceroute
```

> Once you have live hosts and open ports, move to [[enumeration.md]].