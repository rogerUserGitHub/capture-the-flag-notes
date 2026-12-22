---
aliases:
  - john
---
# John the Ripper

Cracks hashes and password-protected files **offline, on your own machine**. No lockouts, no noise on the target. Workflow: **identify the format → pick the mode → crack → `--show`**.

> **Contents** [[#Step 1 — Identify the hash format|1 Identify]] · [[#Step 2 — Crack|2 Crack]] · [[#Step 3 — Show the result|3 Show]] · [[#Linux /etc/shadow|shadow]] · [[#Password-protected files — 2john first|Files (2john)]] · [[#Not sure what the file is? Ask file first|file / archives]] · [[#BitLocker drive / .vhd|BitLocker]] · [[#Custom rules]] · [[#Exam Tips (OSCP / CPTS)|Exam Tips]]

## Step 1 — Identify the hash format

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Suggest formats + the matching John format name
hashid -j '<hash>'
# Confirm the exact John name
john --list=formats | tr ',' '\n' | grep -i <guess>
```

`hashid` often lists 10+ options for a plain 32-char hex hash. **Where the hash came from** usually decides it:

|Looks like / came from|Format|`--format=`|
|---|---|---|
|`$6$...` (`/etc/shadow`)|sha512crypt|`sha512crypt`|
|`$y$...` (newer Debian/Ubuntu shadow)|yescrypt|`crypt`|
|`$2y$` / `$2b$` (web app DB)|bcrypt (slow)|`bcrypt`|
|32 hex, from SAM / `hashdump` / secretsdump ([[0.7 cred_harvesting]])|NTLM|`nt`|
|32 hex, from a web DB|MD5|`raw-md5`|
|`user::DOMAIN:...` (Responder)|NetNTLMv2|`netntlmv2`|
|`$krb5tgs$23$...` (Kerberoast)|Kerberos TGS|`krb5tgs`|
|`$krb5asrep$23$...` (AS-REP roast)|Kerberos AS-REP|`krb5asrep`|
|`$P$...` (WordPress)|phpass|`phpass`|

> **Hash file format:** one hash per line. `user:hash` also works and helps (`--single` uses the username, `--show` prints it).

## Step 2 — Crack

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Wordlist mode (start here)
john --format=<format> --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

# Wordlist + built-in mangling rules (Password → Password1, P@ssword…)
john --format=<format> --wordlist=/usr/share/wordlists/rockyou.txt --rules hash.txt

# Single mode: guesses from the username / GECOS (full name). Fast, try it early
# needs user:hash lines, e.g. mike:1efee03cdcb96d90ad48ccc7b8666033
john --single --format=<format> hash.txt

# Incremental (brute force with smart ordering): LAST resort, can run for days
john --incremental --format=<format> hash.txt
```

|Mode|Use when|Speed|
|---|---|---|
|`--single`|You have usernames / full names (shadow + passwd)|Seconds|
|`--wordlist`|Default choice|Minutes|
|`--wordlist --rules`|Wordlist alone failed|Minutes–hours|
|`--incremental`|Short password suspected, nothing else worked|Hours–days|

## Step 3 — Show the result

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Print cracked passwords (same --format as the crack)
john --show --format=<format> hash.txt
```

> **"No password hashes left to crack"** = it was already cracked earlier. John saves results in `~/.john/john.pot`, so use `--show`.

## Linux /etc/shadow

You need **two separate files** on your box: a copy of `/etc/passwd` and a copy of `/etc/shadow` (root needed to read shadow). Don't paste them into one file yourself: `unshadow` merges them.

```bash
# ── TARGET MACHINE (as root) ──────────────────────────────────
cat /etc/passwd
cat /etc/shadow
```

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Two files: paste the passwd output into one, the shadow output into the other
#    (or transfer them → [[file_transfers]])
nano passwd
nano shadow
# 2. Merge: puts each user's hash from shadow in place of the x in passwd
unshadow passwd shadow > combined.txt
# 3. Crack
john --single combined.txt # single uses user data for password guesses)
john --wordlist=/usr/share/wordlists/rockyou.txt combined.txt # brute force
john --show combined.txt
```

> **hashcat instead?** It rejects the extra `:uid:gid:…` fields of `unshadow` / shadow lines. Cut to `user:hash` first: `cut -d: -f1,2 combined.txt > hc.txt` → `hashcat -m 1800 hc.txt rockyou.txt --username` ($6$). `$y$` (yescrypt, modern Debian/Ubuntu/Kali) → hashcat can't, use `john --format=crypt`.  
> **Correction to the HTB text:** `hashcat -m 1800 -a 0 /tmp/unshadowed.hashes …` fails on unshadow output for this reason ("Separator unmatched" / token errors).

## Password-protected files — 2john first

Convert the file into a hash, then crack the hash like any other.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Convert
ssh2john id_rsa > ssh.hash
zip2john archive.zip > zip.hash
# 2. Crack
john --wordlist=/usr/share/wordlists/rockyou.txt ssh.hash
# 3. Show
john --show ssh.hash
```

|File|Tool|
|---|---|
|SSH key (`id_rsa` with passphrase)|`ssh2john` · using the key after → [[ssh]]|
|ZIP / RAR / 7z|`zip2john` · `rar2john` · `7z2john.pl`|
|KeePass `.kdbx`|`keepass2john`|
|Office doc|`office2john.py`|
|PDF|`pdf2john.pl` (or `pdf2john.py`, depends on the John version)|
|PuTTY `.ppk`|`putty2john`|
|Anything else|`locate '*2john*'`|

**SSH key: is it encrypted at all?** No passphrase = just use it, nothing to crack.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# prints a public key → NOT encrypted → chmod 600 + ssh -i
# asks "Enter passphrase" → encrypted → ssh2john + crack
ssh-keygen -yf id_rsa
```

> Old PEM keys show it in the header (`Proc-Type: 4,ENCRYPTED`); modern `OPENSSH PRIVATE KEY` files look the same either way, so use `ssh-keygen -yf`. The SSH format can give **false positives** (John keeps running after a hit). Confirm the passphrase with `ssh-keygen -yf id_rsa` before you rely on it. Cracked a document (Office/PDF/KeePass)? Open it and read it: they often hold more passwords.

> Some converters are scripts in `/usr/share/john/` (`.py` / `.pl`), not on your PATH. Run them with the full path, e.g. `python3 /usr/share/john/office2john.py file.docx > office.hash`.

### Not sure what the file is? Ask file first

The extension can lie (an encrypted `.gzip` is not a gzip).

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
file backup.gzip
```

|`file` says|It is|Crack with|
|---|---|---|
|`Zip archive data`|ZIP|`zip2john` (below)|
|`7-zip archive data`|7z|`7z2john.pl`|
|`openssl enc'd data with salted password`|OpenSSL-encrypted file|openssl loop (below)|
|`Keepass password database 2.x KDBX`|KeePass|`keepass2john`|
|`DOS/MBR boot sector` / `.vhd` / `.vhdx`|disk image (maybe BitLocker)|`bitlocker2john` (below)|

### ZIP

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
zip2john backup.zip > zip.hash
john --wordlist=/usr/share/wordlists/rockyou.txt zip.hash
john --show zip.hash
# open it with the cracked password
unzip backup.zip
```

### OpenSSL-encrypted file (no 2john tool)

No hash to extract: try each password with `openssl` and stop when the archive unpacks.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# prints the password and leaves the extracted files in the current folder
while read -r p; do openssl enc -aes-256-cbc -d -in backup.gzip -k "$p" 2>/dev/null | tar xz 2>/dev/null && { echo "[+] password: $p"; break; }; done < /usr/share/wordlists/rockyou.txt
```

> One openssl process per password: slow (minutes for the top of rockyou, hours for all of it). Start with a short list. Not a tar.gz inside? Drop `| tar xz` and save the output instead: `openssl enc -aes-256-cbc -d -in f.enc -k "$p" -out out.bin 2>/dev/null && file out.bin`. Encrypted on an old OpenSSL (< 1.1)? Add `-md md5`. Encrypted with `-pbkdf2`? Add `-pbkdf2`.

### BitLocker drive / .vhd

**What it is:** BitLocker is Windows' built-in disk encryption. Companies often keep an encrypted **virtual disk** (`.vhd` / `.vhdx`) for backups or sensitive notes. Everything on it is unreadable until you unlock it with its **password** (or the 48-digit **recovery key**).

**Where you find it:** SMB shares, backup folders, user `Documents` / `Desktop`, FTP. A `.vhd` called `Backup.vhd` or `Private.vhdx` is worth grabbing (download it to your box; it can be large).

**The plan:** extract a hash from the disk → crack the password offline → use the password to decrypt and mount the disk → read the files.

#### Part 1 — Get the password

`bitlocker2john` prints **4 hashes**: two for the user **password** (`$bitlocker$0$` and `$bitlocker$1$`) and two for the **recovery key** (`$bitlocker$2$` / `$3$`). The recovery key is 48 random digits, so don't bother cracking it. Keep only `$bitlocker$0$`.

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Extract all hashes from the disk image
bitlocker2john -i Backup.vhd > backup.hashes
# 2. Keep only the password hash
grep 'bitlocker\$0' backup.hashes > backup.hash
# 3. BitLocker is built to be slow (~25 guesses/s on CPU): all of rockyou would take days, so use the top of it
head -n 10000 /usr/share/wordlists/rockyou.txt > short.txt
# 4. Crack (hashcat mode 22100)
hashcat -a 0 -m 22100 backup.hash short.txt
# 5. Show the result: <hash>:<password>
hashcat -m 22100 backup.hash --show
```

> No luck with the short list? Build a targeted one (company name, seasons, years → [[hashcat]] Custom Wordlists & Rules) before trying more of rockyou. John works too: `john --format=bitlocker --wordlist=short.txt backup.hash`.

#### Part 2 — Open the disk on Linux

Mounting is **two steps** because Linux can't read BitLocker directly:

1. `dislocker` uses the password to **decrypt** the partition and exposes the result as one big file, `dislocker-file`, in a first folder.
2. `mount` opens that decrypted file as a normal **NTFS** drive in a second folder, where you browse the files.

|Folder|Holds|
|---|---|
|`/media/bitlocker`|`dislocker-file` = the decrypted partition (one big file, not browsable)|
|`/media/bitlockermount`|the actual files and folders from the drive|

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Install the tool and create the two folders
sudo apt install dislocker
sudo mkdir -p /media/bitlocker /media/bitlockermount
# 2. Make the .vhd look like a real disk (loop device); -P also creates its partitions
sudo losetup -f -P Backup.vhd
# 3. Find the device and the BitLocker partition (usually the larger one, e.g. loop0p2)
lsblk
# 4. Decrypt with the cracked password (no space after -u)
sudo dislocker /dev/loop0p2 -u'<password>' -- /media/bitlocker
# 5. Mount the decrypted partition and browse it
sudo mount -o loop /media/bitlocker/dislocker-file /media/bitlockermount
ls -la /media/bitlockermount
```

```bash
# ── ATTACKER MACHINE — clean up when done ─────────────────────
# unmount in reverse order, then detach the loop device
sudo umount /media/bitlockermount
sudo umount /media/bitlocker
sudo losetup -d /dev/loop0
```

|Problem|Fix|
|---|---|
|`lsblk` shows no `loop0p1` / `p2`|You forgot `-P`: `sudo losetup -d /dev/loop0`, then `sudo losetup -f -P Backup.vhd`|
|dislocker: "unable to decrypt" / wrong password|Wrong partition (try the other `loopXpN`) or a typo, quote the password|
|`mount`: "wrong fs type"|Add `-t ntfs-3g`: `sudo mount -t ntfs-3g -o loop …`|
|Your loop device isn't `loop0`|Use the name `lsblk` shows in every later command|

> **On Windows:** double-click the `.vhd` (Windows attaches it and reports the error that it's encrypted), then double-click the new BitLocker drive in File Explorer and type the password.  
> **Report it:** where you found the disk, that its password was weak enough to crack, and what was inside.

## Custom rules

Users put capitals and numbers in predictable places (capital first, year/`!` at the end). Define a rule once in `/etc/john/john.conf` and call it by name:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
john --wordlist=<wordlist> --rules=PoloPassword hash.txt
```

## Exam Tips (OSCP / CPTS)

- **Always add `--format=`** when the hash is ambiguous (32 hex = NT or MD5?). A wrong guess cracks nothing and gives no error.
- **Try `--single` and plain rockyou first**, then `--rules`. Exam passwords are meant to crack in minutes; if it's taking hours, you have the wrong hash or the wrong path.
- **bcrypt (`$2y$`) is very slow:** use a short list (top 1–10k of rockyou), not the whole thing.
- **Every cracked password: try it everywhere.** SSH, `su`, RDP/WinRM, SMB (`nxc`), web logins. Reuse is the point.
- **CPTS:** you'll hit NetNTLMv2 (Responder) and Kerberos (`krb5tgs` / `krb5asrep`) hashes in the AD part. Same workflow, just the right `--format`.
- **Report it:** note where the hash came from, how long it took, and the wordlist. A weak password cracked from rockyou is its own finding.