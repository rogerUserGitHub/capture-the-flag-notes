# 🕵️ Footprinting Lab – Easy · My Write-up

```
 _____           _              _       _   _
|  ___|__   ___ | |_ _ __  _ __(_)_ __ | |_(_)_ __   __ _
| |_ / _ \ / _ \| __| '_ \| '__| | '_ \| __| | '_ \ / _` |
|  _| (_) | (_) | |_| |_) | |  | | | | | |_| | | | | (_| |
|_|  \___/ \___/ \__| .__/|_|  |_|_| |_|\__|_|_| |_|\__, |
                    |_|                             |___/
                 HTB Academy · Footprinting Lab · Easy
```

> 📖 My "read before the exam" notes: what I did, where I went wrong, and which attack vectors worked.

**Legend:** 🟢 worked · 🔴 failed · 🟡 my mistake · 🐇 rabbit hole · 💡 lesson

---

## 📋 Contents

1. Box at a Glance
2. Phase 1 – DNS Recon
    - Step 1 – Zone transfer
    - Step 2 – AXFR on subdomains
3. Phase 2 – Dead Ends
    - Step 3 – Subdomain brute force
4. Phase 3 – FTP
    - Step 4 – FTP with the provided creds
    - Step 5 – The rest of the box (from walkthroughs)
5. Attack Vectors to Remember
6. Key Takeaways

---

## 🎯 Box at a Glance

|||
|---|---|
|**Target**|`inlanefreight.htb` (Linux)|
|**Goal**|Find and read `flag.txt`|
|**Given**|`ceil:qwer1234`|
|**Path**|DNS recon → FTP (21 empty) → FTP 2121 → SSH key → shell → flag|

```
 DNS zone transfer ──► hostnames (recon only)
 FTP :21 (ceil) ──► empty 🔴
 FTP :2121 (ceil) ──► ~/.ssh/id_rsa ──► SSH as ceil ──► /home/flag/flag.txt 🏁
```

---

## 🔍 Phase 1 – DNS Recon

### Step 1 – Zone transfer

#### What I ran

I started with DNS because I already had the domain name.

```diff
- dig afxr inlanefreight.htb @10.129.213.197
+ dig axfr inlanefreight.htb @10.129.213.197
```

#### 🟡 Mistake

I typed `afxr` instead of `axfr`. dig didn't complain. It treated `afxr` as a _hostname_, sent that query to my default resolver (1.1.1.1), got NXDOMAIN, and then did a normal A lookup on the target. So I only saw the SOA record.

#### What I found

🟢 With the correct `axfr`, the **zone transfer worked**, and the server handed me every record:

|Host|IP|
|---|---|
|`app.inlanefreight.htb`|10.129.18.15|
|`internal.inlanefreight.htb`|10.129.1.6|
|`mail1.inlanefreight.htb`|10.129.18.201|
|`ns.inlanefreight.htb`|10.129.34.136|

There were also TXT records (Microsoft 365, Atlassian, and an SPF record listing mail providers and IPs). That's good recon, but it didn't lead anywhere on this box.

### Step 2 – AXFR on subdomains

#### What I ran

```bash
dig axfr app.inlanefreight.htb @10.129.213.197
dig axfr internal.inlanefreight.htb @10.129.213.197
dig axfr mail.inlanefreight.htb @10.129.213.197
```

#### Result

🔴 `Transfer failed` on all three. They're just hosts, not separate zones.

---

## 🐇 Phase 2 – Dead Ends 🐇

### Step 3 – Subdomain brute force

#### What I ran

`dnsenum` with the 110k subdomain wordlist (`subdomains-top1million-110000.txt`).

#### What happened

It sat there for ages and printed almost nothing, so I thought it had frozen. `ps aux | grep dnsenum` showed it was alive (state `Sl+` = sleeping, waiting on DNS replies).

#### 💡 Lessons

- dnsenum only prints when it finds a hit. Big wordlists take a long time.
- **The flag wasn't in DNS at all.** DNS was recon, not the way in. There were 4 open TCP ports, and I should have looked at all of them earlier.

---

## 📂 Phase 3 – FTP

### Step 4 – FTP with the provided creds

#### What I ran

```bash
wget -m --no-passive ftp://ceil:qwer1234@10.129.213.197
```

#### What I found

🟢 The login worked, but 🔴 the FTP root on **port 21** was empty (only `.` and `..`, owned by root).

### Step 5 – The rest of the box (from walkthroughs)

> 📝 My notes stop at Step 4, and I didn't log the rest. This part comes from the walkthroughs.

- There's a **second FTP service on port 2121**.
- It holds ceil's home folder, including an `.ssh` folder with a private key.
- The SSH key gets you in as ceil, and the flag is at `/home/flag/flag.txt`. 🏁

#### 💡 Lessons

- Always run `nmap -p-`. A second FTP on a weird port (2121) is easy to miss with a default scan.
- An empty FTP root doesn't mean "nothing here". Check **every** FTP port, and look for hidden folders (`ls -la`).

---

## 🧠 Attack Vectors to Remember

|#|Vector|Key command|
|---|---|---|
|1|DNS zone transfer|`dig axfr <domain> @<dns-ip>`|
|2|FTP on non-default port|`nmap -p-` → `ftp <ip> 2121`|
|3|Hidden folders on FTP (`.ssh`)|`ls -la` / `wget -m ftp://u:p@ip:port`|

## ✅ Key Takeaways

- 💡 Always `nmap -p-`: a second FTP on 2121 is easy to miss
- 💡 `axfr`, not `afxr`: dig doesn't warn you, it just queries the wrong thing
- 💡 dnsenum is silent until it finds a hit. Check `ps aux` before assuming it froze
- 💡 DNS was recon, not the way in. Look at every open port early

```
   ___________
  |  GG  WP   |
  |___________|
   (\__/) ||
   (•ㅅ•) ||
   / 　 づ
```