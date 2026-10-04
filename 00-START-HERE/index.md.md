# 🗂️ Pentest Vault — Start Here

## Vault Structure

|Folder|Purpose|
|---|---|
|[[01-METHODOLOGY]]|Attack flow, mindset, phase checklist|
|[[02-RECON]]|Passive & active recon|
|[[03-ENUMERATION]]|NMAP, service/web/DB enumeration|
|[[04-EXPLOITATION]]|Web attacks, payloads, exploit frameworks|
|[[05-POST-EXPLOITATION]]|Shell stabilisation, situational awareness, loot|
|[[06-PRIVESC]]|Linux & Windows privilege escalation|
|[[07-CREDENTIALS]]|Hash cracking tools and techniques|
|[[08-PIVOTING]]|Tunnelling, proxychains, lateral movement|
|[[09-ACTIVE-DIRECTORY]]|AD enumeration and attacks|
|[[10-CRYPTO]]|RSA, SSH keys, hashing theory|
|[[11-CHEATSHEETS/nmap]]|NMAP quick reference|
|[[11-CHEATSHEETS/hydra]]|Hydra quick reference|
|[[hashcat.md]]|Hashcat modes & usage|
|[[11-CHEATSHEETS/shells]]|Reverse shells & listeners|
|[[11-CHEATSHEETS/gtfobins]]|GTFOBins quick reference|
|[[12-LABS]]|Lab write-ups & index|

---

## Per-Target Quick Checklist

- [ ] Full port scan → `nmap -p- -T4 <target>`
- [ ] Service detection → `nmap -sC -sV -p <ports> <target>`
- [ ] Web exists? → [[04-EXPLOITATION]]
- [ ] FTP/SMB? → [[03-ENUMERATION]]
- [ ] Shell obtained? → [[05-POST-EXPLOITATION]]
- [ ] Escalated? → [[06-PRIVESC]]
- [ ] Credentials found? → [[07-CREDENTIALS]]
- [ ] More hosts reachable? → [[08-PIVOTING]]

---

## Global Commands

```bash
# Find rockyou.txt
find / -name "rockyou.txt" 2>/dev/null

# Common wordlist paths
/usr/share/wordlists/rockyou.txt
/usr/share/seclists/
```