# Hashcat - Password Hash Cracking

## What is Hashcat?

Hashcat is a fast, GPU-accelerated password cracker. It takes a **hash** (the scrambled output of a password) and tries to reverse it by hashing candidate passwords until one matches.

**When to use it:** You've found a hash (from a database dump, `/etc/shadow`, NTLM capture, etc.) and want to recover the plaintext password.

> **Hash vs Password:** A hash is a one-way fingerprint of a password. `password123` might hash to `ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f`. Hashcat works backwards from the hash to find the original.

---

## Basic Syntax

```
hashcat -m <hash_type> -a <attack_mode> <hash_file> <wordlist_or_mask>
```

---

## Step 1 — Identify the Hash Type

Before cracking, you need to know what algorithm produced the hash.

```bash
# Built-in identifier (Hashcat 6.0+)
hashcat --identify hash.txt

# Example with a raw hash string
hashcat --identify '5f4dcc3b5aa765d61d8327deb882cf99'
```

> If `--identify` isn't available, use these alternatives:

```bash
# hash-identifier tool (pre-installed on Kali)
hash-identifier

# haiti (more accurate, install with: gem install haiti-hash)
haiti 5f4dcc3b5aa765d61d8327deb882cf99

# Online: https://hashes.com/en/tools/hash_identifier
```

---

## Step 2 — Choose Your Attack Mode (`-a`)

|Mode|Flag|Description|
|---|---|---|
|Dictionary|`-a 0`|Try every word in a wordlist|
|Combination|`-a 1`|Combine two wordlists together|
|Brute Force|`-a 3`|Try every possible character combination (uses masks)|
|Rule-based|`-a 0 -r`|Dictionary + mutation rules (add numbers, capitalise, etc.)|

---

## Step 3 — Choose Your Hash Type (`-m`)

### Common Hash Types for eJPT / CTFs

|Hash Type|`-m` value|Example Hash Looks Like|
|---|---|---|
|MD5|`0`|`5f4dcc3b5aa765d61d8327deb882cf99` (32 chars)|
|SHA-1|`100`|`5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8` (40 chars)|
|SHA-256|`1400`|`ef92b778...` (64 chars)|
|SHA-512|`1700`|(128 chars)|
|bcrypt|`3200`|`$2a$...` or `$2b$...`|
|NTLM (Windows)|`1000`|`cc36cf7a8514893efccd332446158b1a` (32 chars, no username)|
|NTLMv2 (captured)|`5600`|From Responder captures|
|NetNTLMv1|`5500`|From Responder captures|
|MD5crypt Linux (`$1$`)|`500`|`$1$...`|
|SHA-512crypt Linux (`$6$`)|`1800`|`$6$...` — from `/etc/shadow`|
|SHA-256crypt Linux (`$5$`)|`7400`|`$5$...` — from `/etc/shadow`|
|WPA/WPA2|`22000`|From `.hccapx` capture file|
|MySQL 4.1+|`300`|`*A4B6157319038724...`|

> **Tip:** Linux `/etc/shadow` hashes start with `$N$` — that number tells you the algorithm:
> 
> - `$1$` = MD5crypt → `-m 500`
> - `$5$` = SHA-256crypt → `-m 7400`
> - `$6$` = SHA-512crypt → `-m 1800`
> - `$y$` = yescrypt → `-m 400`

---

## Attack Examples

### Dictionary Attack (`-a 0`) — Most Common

```bash
# SHA-256 hash with rockyou.txt
hashcat -m 1400 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

# MD5
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

# NTLM (Windows)
hashcat -m 1000 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

# Linux shadow hash (SHA-512crypt)
hashcat -m 1800 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

# Show progress while cracking
hashcat -m 1400 -a 0 hash.txt /usr/share/wordlists/rockyou.txt --status
```

### Rule-Based Attack — Dictionary + Mutations

Rules mutate wordlist entries (add `1`, capitalise, append `!`, etc.) to massively increase coverage without a bigger wordlist.

```bash
# Use the built-in best64 ruleset (good starting point)
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule

# Use dive ruleset (more thorough, slower)
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/dive.rule

# Stack multiple rules
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt -r best64.rule -r toggles1.rule
```

> **Common rule files on Kali:** `/usr/share/hashcat/rules/`
> 
> - `best64.rule` — fast, good coverage
> - `rockyou-30000.rule` — large, comprehensive
> - `dive.rule` — very thorough, slow
> - `toggles1.rule` — case variations

### Brute Force / Mask Attack (`-a 3`)

Use when you know something about the password format (e.g. 6 digits, or 8 chars ending in a number).

```bash
# Mask character sets:
# ?l = lowercase letters (a-z)
# ?u = uppercase letters (A-Z)
# ?d = digits (0-9)
# ?s = special characters
# ?a = all of the above

# All 4-digit PINs (0000–9999)
hashcat -m 0 -a 3 hash.txt ?d?d?d?d

# All 6-character lowercase passwords
hashcat -m 0 -a 3 hash.txt ?l?l?l?l?l?l

# 8-char password: uppercase + 6 lowercase + digit (e.g. Password1)
hashcat -m 0 -a 3 hash.txt ?u?l?l?l?l?l?l?d

# Known prefix: passwords starting with "admin" + 3 digits
hashcat -m 0 -a 3 hash.txt admin?d?d?d
```

### Combination Attack (`-a 1`)

Combines every word from list 1 with every word from list 2.

```bash
# e.g. "password" + "123" = "password123"
hashcat -m 0 -a 1 hash.txt wordlist1.txt wordlist2.txt
```

---

## Viewing Cracked Results

```bash
# Show cracked passwords after a session
hashcat -m 1400 hash.txt --show

# Output format: hash:plaintext
# e.g. ef92b778...:password123
```

> Hashcat stores cracked hashes in `~/.local/share/hashcat/hashcat.potfile`. Once cracked, it won't re-crack the same hash unless you use `--potfile-disable`.

---

## Useful Flags

|Flag|Meaning|
|---|---|
|`-m`|Hash type (see table above)|
|`-a`|Attack mode (0=dict, 3=brute, etc.)|
|`-r`|Rules file|
|`-o output.txt`|Save cracked results to file|
|`--show`|Display previously cracked hashes|
|`--status`|Show live progress during cracking|
|`--force`|Ignore warnings (use in VMs where GPU isn't available)|
|`--potfile-disable`|Don't use/save the potfile cache|
|`-w 3`|Workload profile (1=low, 4=max — careful on your own hardware)|
|`--username`|Hash file includes `username:hash` format — strips username|

---

## Hash File Formats

```bash
# Simple: just the hash on each line
5f4dcc3b5aa765d61d8327deb882cf99
ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f

# With username prefix (use --username flag)
mark:5f4dcc3b5aa765d61d8327deb882cf99
frank:ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f

# /etc/shadow format (can feed directly with correct -m)
mark:$6$rounds=5000$salt$hashedpassword...:18000:0:99999:7:::
```

```bash
# Crack shadow file with username stripped automatically
hashcat -m 1800 -a 0 shadow.txt /usr/share/wordlists/rockyou.txt --username
```

---

## Running on a VM (No GPU)

Hashcat defaults to GPU. In a VM or without a GPU, use `--force` to run on CPU:

```bash
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt --force
```

> CPU cracking is much slower than GPU. For the eJPT lab environment this is fine — hashes are designed to be crackable quickly.

---

## eJPT Tips

- **Always identify the hash type first** — wrong `-m` value = no results, no error.
- **Start with rockyou.txt + dictionary attack** — most lab hashes are in there.
- **If dictionary fails, try rules** — `best64.rule` catches passwords like `Password1`, `secret123`, `admin!`.
- Common places to find hashes during an engagement:
    - `/etc/shadow` (Linux — needs root/sudo to read)
    - Windows SAM database (via Metasploit `hashdump`)
    - Database dumps (MySQL, SQLite)
    - Config files with stored credentials
- Use `--show` after cracking — if you've already cracked a hash in a previous session, Hashcat won't show it again unless you ask.
- If you get a hash from `/etc/shadow`, the format is `$algorithm$salt$hash` — paste the whole thing including the `$6$...` prefix into your hash file.