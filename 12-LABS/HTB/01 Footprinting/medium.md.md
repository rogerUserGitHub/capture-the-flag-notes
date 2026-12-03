# 🕵️ Footprinting Lab – Medium · My Write-up

```
 _____           _              _       _   _
|  ___|__   ___ | |_ _ __  _ __(_)_ __ | |_(_)_ __   __ _
| |_ / _ \ / _ \| __| '_ \| '__| | '_ \| __| | '_ \ / _` |
|  _| (_) | (_) | |_| |_) | |  | | | | | |_| | | | | (_| |
|_|  \___/ \___/ \__| .__/|_|  |_|_| |_|\__|_|_| |_|\__, |
                    |_|                             |___/
                 HTB Academy · Footprinting Lab · Medium
```

> 📖 My "read before the exam" notes: what I did, where I went wrong, and which attack vectors worked.

**Legend:** 🟢 worked · 🔴 failed · 🟡 my mistake · 🐇 rabbit hole · 💡 lesson

---

## 📋 Contents

1. Box at a Glance
2. Phase 1 – Recon
    - Step 1 – Nmap
3. Phase 2 – Finding Credentials
    - Step 2 – NFS share
    - Step 3 – SMB shares
4. Phase 3 – Dead Ends
    - Step 4 – WMI / wmiexec
    - Step 5 – WinRM, enum4linux-ng, RID cycling
5. Phase 4 – Getting In
    - Step 6 – RDP as alex
    - Step 7 – Password reuse → Administrator
6. Phase 5 – Loot
    - Step 8 – Querying MSSQL
7. Attack Vectors to Remember
8. Key Takeaways

---

## 🎯 Box at a Glance

|||
|---|---|
|**Target**|`WINMEDIUM` (Windows Server 2019, build 17763)|
|**Goal**|Find the password of user **HTB**|
|**Path**|NFS → ticket with creds → SMB → `sa` password → RDP → reuse as Administrator → MSSQL|

```
 NFS /TechSupport ──► ticket: alex:lol123!mD ──► SMB devshare ──► important.txt: sa:87N1ns@slls83
                                                                           │
 RDP as alex ──► SSMS "Run as administrator" (Administrator + sa's pw) ◄───┘
                        │
                        └──► Windows Auth ──► accounts.dbo.devsacc ──► HTB password 🏁
```

---

## 🔍 Phase 1 – Recon

### Step 1 – Nmap: a Windows box with NFS?!

#### What I found

```
111  rpcbind      135  msrpc        139/445  SMB
2049 NFS          3389 RDP          5985  WinRM      47001  HTTPAPI
```

- RDP's NTLM info gave me the hostname (`WINMEDIUM`) and the build (10.0.17763 = Server 2019).
- SMB signing was **not required**.

#### 💡 Lesson

NFS on Windows is unusual, so I checked it first.

---

## 🔑 Phase 2 – Finding Credentials

### Step 2 – NFS: an open share

#### What I ran

```bash
showmount -e 10.129.202.41          # → /TechSupport (everyone)
sudo mount -t nfs 10.129.202.41:/TechSupport ./target-NFS -o nolock
sudo ls -n ./target-NFS/
```

#### 🟡 Mistakes

- I copied the module's `ls -n target-NFS/home/`. My share has no `home` folder. The mount point **is** the share root.
- `ls` as my normal user → 🔴 `Permission denied`. The mount was `drwx------ nobody:nogroup`. Running it with `sudo` fixed it.

#### What I found

A support ticket, `ticket4238791283782.txt`. A user had pasted their SMTP config into a support chat:

```diff
+ user="alex"
+ password="lol123!mD"
```

#### 💡 Lesson

Support tickets, configs and chat logs on file shares are gold. People paste passwords into them.

### Step 3 – SMB with alex's creds

#### What I ran

```bash
nxc smb 10.129.202.41 -u 'alex' -p 'lol123!mD' --shares
```

#### What I found

🟢 alex was valid.

|Share|Permissions|
|---|---|
|`devshare`|**READ,WRITE**|
|`Users`|READ|
|`ADMIN$` / `C$`|none|

In `devshare` was `important.txt`:

```
sa:87N1ns@slls83
```

`sa` is the default **MSSQL admin** name, so I wanted SQL… but 🔴 there was **no SQL port in nmap** (no 1433). That confused me.

---

## 🐇 Phase 3 – Dead Ends 🐇

### Step 4 – WMI / wmiexec

#### What I ran

```bash
nxc wmi 10.129.202.41 -u alex -p 'lol123!mD'      # [+]  valid
nxc wmi 10.129.202.41 -u sa   -p '87N1ns@slls83'  # [-]  RPC_S_ACCESS_DENIED
wmiexec.py alex:'lol123!mD'@10.129.202.41 "WINMEDIUM"   # rpc_s_access_denied
```

#### 🟡 Mistake

The last argument to wmiexec is the **command to run**, not the domain. I told it to run a program called `WINMEDIUM`.

#### 🔴 Why it was denied

**alex isn't a local admin.** I could have known before trying:

- `nxc` shows `[+]` for valid creds, but `(Pwn3d!)` only for admin.
- alex had **no permissions on `ADMIN$` / `C$`**.
- wmiexec needs admin: it starts processes over DCOM and reads the output back through `ADMIN$`.

```diff
- [+] WINMEDIUM\alex:lol123!mD             ← creds OK, NOT admin
+ [+] WINMEDIUM\alex:lol123!mD (Pwn3d!)    ← admin / can log in
```

### Step 5 – WinRM, enum4linux-ng, RID cycling

|Attempt|Result|
|---|---|
|`nxc winrm` as alex|🔴 `[-]`|
|`enum4linux-ng -A <ip> -oY e4l enum-results/`|🟡 wrong syntax (stray `e4l` argument) → fix: `-oY enum-results/e4l.yaml`|
|enum4linux-ng without creds|🔴 null and guest sessions both denied|
|RID cycling with `rpcclient` as alex (RIDs 500–1100)|🔴 no output|

---

## 🚪 Phase 4 – Getting In

### Step 6 – RDP as alex

#### What I ran

```bash
nxc rdp 10.129.202.41 -u alex -p 'lol123!mD'   # [+] ... (Pwn3d!)
```

#### What I found

🟢 For RDP, `(Pwn3d!)` means **alex is allowed to log in to the desktop**. Once in, I found SQL Server Management Studio (SSMS). So SQL _was_ there, just not reachable from outside.

#### 🔴 SSMS as `sa` → Error 18456

Error 18456 is a generic "login failed". Typical causes:

1. The wrong auth type was picked (Windows vs SQL Server Authentication).
2. SQL Server Authentication is turned off (Windows-only is the default).
3. `sa` is disabled, or that password isn't really `sa`'s.

### Step 7 – Password reuse → Administrator

#### What I did

The box hint said _"every Windows system has an Administrator account"_. The `sa` password was **also the local Administrator's password**.

```
Right-click SSMS → Run as administrator
   User: Administrator
   Pass: 87N1ns@slls83
SSMS connect box → Windows Authentication
```

#### 🟡 Problem: I couldn't type `@`

RDP sends **key positions, not characters**, and the remote keyboard was US. Fixes:

- **Shift+2**
- the on-screen keyboard
- `xfreerdp /kbd:layout:0x409`

#### 💡 Why this worked

SQL Server trusts the Windows account that opened SSMS, and local admins are usually `sysadmin` in SQL. The _label_ in `important.txt` said `sa`, but the _password_ belonged to Administrator.

---

## 🏁 Phase 5 – Loot

### Step 8 – Querying MSSQL

#### 🔴 First look

The `dbo.accounts` table I looked at first was empty.

#### What I did

The hint mentioned "edit the last 200 entries". The real table was **`devsacc`** inside the `accounts` database, and it had more than 200 rows. So I queried it:

```diff
- select * from dbo.devsacc where names contains 'HTB'
+ SELECT * FROM accounts.dbo.devsacc WHERE name = 'HTB';
```

#### 🟡 Mistakes in my first query

- `names` → `name`
- `contains` → `=`
- missing the `accounts.` prefix

#### What I found

|id|name|password|
|---|---|---|
|157|HTB|`lnch7ehrdn43i7AoqVPK4zWR`|

🏁 **Done!** The first character is a lowercase **L**. Copy it from SSMS, don't retype it.

---

## 🧠 Attack Vectors to Remember

|#|Vector|Key command|
|---|---|---|
|1|NFS share open to everyone|`showmount -e` → `sudo mount -t nfs`|
|2|Creds in tickets/configs|read _everything_ on shares|
|3|SMB share with creds|`nxc smb <ip> -u -p --shares`|
|4|RDP access check|`nxc rdp <ip> -u -p` → `(Pwn3d!)`|
|5|Password reuse (sa → Administrator)|Run as administrator + Windows Auth|
|6|MSSQL via SSMS|`SELECT * FROM db.dbo.table WHERE name='X'`|

## ✅ Key Takeaways

- 💡 `[+]` = creds valid only · `(Pwn3d!)` = admin / can log in
- 💡 wmiexec needs local admin; the last argument is the COMMAND, not the domain
- 💡 Error 18456 = SQL login failed → try Windows Auth / another account
- 💡 Password label ≠ password owner → try found passwords on Administrator
- 💡 Service missing from nmap? It may only be reachable from inside (RDP → SSMS)
- 💡 RDP sends key positions: `@` = Shift+2 on a US remote layout

```
   ___________
  |  GG  WP   |
  |___________|
   (\__/) ||
   (•ㅅ•) ||
   / 　 づ
```