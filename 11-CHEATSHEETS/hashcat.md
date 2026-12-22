# Hashcat - Password Hash Cracking

> **Contents** [[#Step 1 — Identify the Hash Type|1 Identify]] · [[#Step 2 — Choose Your Attack Mode (-a)|2 Attack mode]] · [[#Step 3 — Choose Your Hash Type (-m)|3 Hash type]] · [[#Attack Examples]] ([[#Dictionary Attack (-a 0) — Most Common|Dictionary]] · [[#Rule-Based Attack — Dictionary + Mutations|Rules]] · [[#Brute Force / Mask Attack (-a 3)|Mask]]) · [[#Custom Wordlists & Rules — targeted guessing|Custom lists & rules]] · [[#Viewing Cracked Results|--show]] · [[#Useful Flags]] · [[#Hash File Formats]] · [[#Running on a VM (No GPU)|VM / no GPU]] · [[#Exam Tips (OSCP / CPTS)|Exam Tips]]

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

# hashID with the hashcat mode next to each guess
hashid -m '$1$FNr44XZC$wQxY6HHLrgrGX0e1195k.1'
#   [+] MD5 Crypt [Hashcat Mode: 500]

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

> **Several candidates?** (32 hex = MD5 or NTLM…) Decide by **where the hash came from** (web DB → MD5, SAM/secretsdump → NTLM). Still unsure: compare with the [hashcat example hashes](https://hashcat.net/wiki/doku.php?id=example_hashes) or `hashcat -m <mode> --hash-info` (older versions: `--example-hashes`).

---

## Step 2 — Choose Your Attack Mode (-a)

|Mode|Flag|Description|
|---|---|---|
|Dictionary|`-a 0`|Try every word in a wordlist|
|Combination|`-a 1`|Combine two wordlists together|
|Brute Force|`-a 3`|Try every possible character combination (uses masks)|
|Rule-based|`-a 0 -r`|Dictionary + mutation rules (add numbers, capitalise, etc.)|

---

## Step 3 — Choose Your Hash Type (-m)

### Common Hash Types for OSCP / CPTS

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
|WordPress / phpBB (phpass)|`400`|`$P$...` / `$H$...`|
|Kerberoast (TGS, RC4)|`13100`|`$krb5tgs$23$*...`|
|AS-REP roast|`18200`|`$krb5asrep$23$...`|
|Domain Cached Creds 2 (DCC2)|`2100`|`$DCC2$10240#user#...`|
|BitLocker (password)|`22100`|`$bitlocker$0$...` from `bitlocker2john` (very slow)|

> **Tip:** Linux `/etc/shadow` hashes start with `$N$` — that number tells you the algorithm:
> 
> - `$1$` = MD5crypt → `-m 500`
> - `$5$` = SHA-256crypt → `-m 7400`
> - `$6$` = SHA-512crypt → `-m 1800`
> - `$y$` = yescrypt → **not supported by hashcat** → use John: `john --format=crypt` ([[john]])
> 
> **Correction:** the old note said `$y$` = `-m 400`. Mode 400 is phpass (WordPress), not yescrypt.

---

## Attack Examples

### Dictionary Attack (-a 0) — Most Common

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
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule -r /usr/share/hashcat/rules/toggles1.rule
```

> **Common rule files on Kali:** `/usr/share/hashcat/rules/`
> 
> - `best64.rule` — fast, good coverage
> - `rockyou-30000.rule` — large, comprehensive
> - `dive.rule` — very thorough, slow
> - `toggles1.rule` — case variations

### Brute Force / Mask Attack (-a 3)

Use when you know something about the password format (e.g. 6 digits, or 8 chars ending in a number).

|Symbol|Charset|
|---|---|
|`?l`|`abcdefghijklmnopqrstuvwxyz`|
|`?u`|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|
|`?d`|`0123456789`|
|`?h`|`0123456789abcdef` (lowercase hex)|
|`?H`|`0123456789ABCDEF` (uppercase hex)|
|`?s`|space + all keyboard symbols (`!"#$%&'()*+,-./:;<=>?@[]^_{}~` …)|
|`?a`|`?l?u?d?s` (all printable characters)|
|`?b`|every byte `0x00`–`0xff`|
|`?1`–`?4`|your own charset, defined with `-1` … `-4`|

```bash

# All 4-digit PINs (0000–9999)
hashcat -m 0 -a 3 hash.txt ?d?d?d?d

# All 6-character lowercase passwords
hashcat -m 0 -a 3 hash.txt ?l?l?l?l?l?l

# 8-char password: uppercase + 6 lowercase + digit (e.g. Password1)
hashcat -m 0 -a 3 hash.txt ?u?l?l?l?l?l?l?d

# Known prefix: passwords starting with "admin" + 3 digits
hashcat -m 0 -a 3 hash.txt admin?d?d?d

# Custom charset: -1 defines ?1 (here lowercase + digits), 6 chars
hashcat -m 0 -a 3 hash.txt -1 ?l?d '?1?1?1?1?1?1'

# Try lengths 1 to 6 instead of exactly 6
hashcat -m 0 -a 3 hash.txt '?d?d?d?d?d?d' --increment
```

> **Quote masks** (`'?u?l?l?l?l?d?s'`), otherwise the shell can expand `?` as a filename wildcard. **`?s` and `?a`** include space and symbols. `?a` × 8 chars is far too big for a VM. Keep masks tight.

### Combination Attack (-a 1)

Combines every word from list 1 with every word from list 2.

```bash
# e.g. "password" + "123" = "password123"
hashcat -m 0 -a 1 hash.txt wordlist1.txt wordlist2.txt
```

---

## Custom Wordlists & Rules — targeted guessing

When rockyou fails, build a list around **the target**: company name, city, pets, kids, hobbies, the season/year, words from their website. Users meet a password policy in predictable ways:

|Pattern|Example|
|---|---|
|Capital first letter|`Password`|
|Numbers / year / month at the end|`Password123` · `Password2022` · `Password02`|
|`!` at the end|`Password2022!`|
|Leetspeak|`P@ssw0rd2022!`|

**Workflow at a glance** — run top to bottom, each step feeds the next file:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. SPIDER the site → raw words (cewl.list)
cewl http://<target> -d 4 -m 5 --lowercase --with-numbers -w cewl.list

# 2. ADD your own words (names, pets, city, company, hobbies) → words.list
nano osint.list
cat cewl.list osint.list | tr 'A-Z' 'a-z' | sort -u > words.list

# 3. MUTATE with rules → every word × every rule (mut.list)
hashcat words.list -r case.rule -r suffix.rule --stdout | sort -u > mut.list

# 4. FILTER to the password policy → only valid candidates (policy.list)
grep -E '^.{12,}$' mut.list | grep '[A-Z]' | grep '[a-z]' | grep '[0-9]' | grep '[^A-Za-z0-9]' > policy.list

# 5a. USE offline — you have a hash
hashcat -m <mode> -a 0 hash.txt policy.list

# 5b. USE online — a login (slow + lockouts: keep the list short)
hydra -L users.txt -P policy.list ssh://<target>
nxc smb <target> -u users.txt -p policy.list --continue-on-success
```

|Step|In|Out|Tool|
|---|---|---|---|
|1 Spider|website|`cewl.list`|[[cewl]]|
|2 Add OSINT words|`cewl.list` + your words|`words.list`|`cat \| sort -u`|
|3 Mutate|`words.list` + rules|`mut.list`|`hashcat --stdout`|
|4 Filter|`mut.list` + policy|`policy.list`|`grep`|
|5 Use|`policy.list`|password|hashcat (hash) · [[hydra]] / [[netexec]] (login)|

The steps below explain each part.

### Step 1 — Collect base words

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Words from the company website (-d depth, -m min length)
cewl http://<target> -d 4 -m 6 --lowercase -w cewl.list
# Words from OSINT / found files: one per line, lowercase
nano words.list
```

More CeWL options (depth, emails, authenticated crawl) → [[cewl]].

### Step 2 — Write rules

One rule per line; functions on a line are applied left to right.

|Function|Does|Example on `password`|
|---|---|---|
|`:`|nothing (keep the original)|`password`|
|`l` / `u`|all lower / all upper|`PASSWORD`|
|`c`|capitalise first letter|`Password`|
|`sXY`|replace every X with Y|`so0` → `passw0rd`|
|`$X`|append X|`$!` → `password!`|
|`^X`|prepend X|`^1` → `1password`|
|`$1 $9 $9 $8`|append several chars (a year)|`password1998`|

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# custom.rule — quick hand-written example: capitalise + year + symbol, with and without leetspeak
cat > custom.rule << 'EOF'
:
c
c $!
c $1 $9 $9 $8
c $1 $9 $9 $8 $!
c sa@ so0 $1 $9 $9 $8 $!
EOF
```

**More exhaustive: two stacked rule files** (case/leet first, then suffix). Generate them once with this script, keep them in your toolbox:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# case.rule: keep · Capital · UPPER · common leetspeak
printf '%s\n' ':' 'c' 'u' 'c sa@' 'c so0' 'c sa@ so0' 'c se3' 'c sa@ so0 se3 si1' > case.rule

# suffix.rule: nothing · symbol · 0-99 · year 1990-2026 · year+symbol
{
  echo ':'
  for s in '!' '@' '#' '$' '?' '*'; do echo "\$$s"; done
  for n in $(seq 0 99); do echo "$n" | sed 's/./$& /g; s/ $//'; done
  for y in $(seq 1990 2026); do
    r=$(echo "$y" | sed 's/./$& /g; s/ $//')
    echo "$r"
    for s in '!' '@' '#' '$' '?' '*'; do echo "$r \$$s"; done
  done
} > suffix.rule
# Parrot/Pwnbox: strip colour codes its shell writes into files made by loops (see note below)
sed -i 's/\x1b\[[0-9;]*m//g' case.rule suffix.rule

# Stack them: every case rule × every suffix rule (8 × 366 ≈ 2,900 per word)
hashcat words.list -r case.rule -r suffix.rule --stdout | sort -u > mut.list
```

What the two files contain (excerpt):

```
case.rule (8 lines)        suffix.rule (366 lines)
:                          :                      ← nothing added
c                          $!                     ← one symbol: ! @ # $ ? *
u                          $@
c sa@                      ...
c so0                      $0                     ← numbers 0–99
c sa@ so0                  $9 $9
c se3                      $1 $9 $9 $0            ← years 1990–2026
c sa@ so0 se3 si1          $1 $9 $9 $0 $!         ← year + symbol
                           ...
                           $2 $0 $2 $6 $*
```

> **"Skipping invalid or unsupported rule" on every line (even `:`)?** Check `head -3 suffix.rule | od -c`. If you see `033 [ 0 m`, the Parrot/Pwnbox shell wrote colour-reset codes into the file (its `.bashrc` prints them before every command, and inside a loop that output lands in your file). Fix: `sed -i 's/\x1b\[[0-9;]*m//g' suffix.rule`.

> `bella` → `Bella1998!`, `B3ll@2024#`, `BELLA`, `bella7`… about 2,200 unique candidates per word. 20 OSINT words ≈ 44k, still seconds to crack, and small enough to filter to the policy. Add birthdays as suffixes too (`0805`, `5898`) if you have them: one line each, e.g. `$0 $8 $0 $5`.

### Step 3 — Generate the list, filter to the policy, crack

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Apply the rules to every word, print instead of cracking
hashcat words.list -r custom.rule --stdout | sort -u > mut.list
# Keep only candidates that meet the policy (here: 12+ chars, upper, lower, digit, symbol)
grep -E '^.{12,}$' mut.list | grep '[A-Z]' | grep '[a-z]' | grep '[0-9]' | grep '[^A-Za-z0-9]' > policy.list
wc -l policy.list
# Crack
hashcat -m <mode> -a 0 hash.txt policy.list
```

**Adjust the filter to the policy you know** (each `grep` = one requirement, drop the ones the policy doesn't have):

|Policy rule|Filter|
|---|---|
|Min length N (here 12)|`grep -E '^.{12,}$'`|
|Max length N (e.g. 16)|`grep -E '^.{12,16}$'` (min and max together)|
|At least 1 uppercase|`grep '[A-Z]'`|
|At least 1 lowercase|`grep '[a-z]'`|
|At least 1 digit|`grep '[0-9]'`|
|At least 1 symbol|`grep '[^A-Za-z0-9]'`|
|At least 2 digits|`grep -E '[0-9].*[0-9]'`|

> hashcat has no "policy" flag for wordlist attacks: generate, then filter. For **mask attacks** the mask itself is the policy (`'?u?l?l?l?l?l?d?d?s'`), and `--increment --increment-min 12` sets the minimum length.

> **Or skip the file:** `hashcat -m <mode> -a 0 hash.txt words.list -r custom.rule` applies the rules on the fly. Generating with `--stdout` first lets you check the candidates look right.  
> **Bigger coverage:** run the base words through `best64.rule` too, and add the current/previous years and seasons (`Summer2024!`). John uses its own rule syntax in `john.conf` → [[john]] (Custom rules). The hashcat rule above is the easier one to write.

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

# /etc/shadow line — has extra fields after the hash
mark:$6$rounds=5000$salt$hashedpassword...:18000:0:99999:7:::
```

```bash
# Keep only user:hash (drop the extra shadow fields), skip locked/empty accounts
grep '\$' shadow | cut -d: -f1,2 > shadow_hashes.txt
# Crack with the username stripped
hashcat -m 1800 -a 0 shadow_hashes.txt /usr/share/wordlists/rockyou.txt --username
hashcat -m 1800 shadow_hashes.txt --username --show
```

> **Correction:** the old note said the raw shadow line can be fed directly. The trailing `:18000:0:...` fields make hashcat reject the line ("Separator unmatched" / "Token length exception"). Cut to `user:hash` first. (John takes the `unshadow` output as is → [[john]].)

---

## Running on a VM (No GPU)

In a Kali VM hashcat runs on the CPU (through OpenCL/PoCL). Usually it just works. Use `--force` **only** if it refuses to start with a warning (it skips safety checks and can give wrong results):

```bash
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt --force
```

> CPU cracking is much slower than GPU. Fine for exam hashes, they're meant to crack fast. Slow hashes (bcrypt `3200`, `$6$` `1800`) on CPU: use a short wordlist, or crack on your host machine's GPU.

---

## Exam Tips (OSCP / CPTS)

- **Always identify the hash type first** — wrong `-m` value = no results, no error.
- **Start with rockyou.txt + dictionary attack** — most lab hashes are in there.
- **If dictionary fails, try rules** — `best64.rule` catches passwords like `Password1`, `secret123`, `admin!`.
- **Still nothing? Build a targeted list:** `cewl` the company site + names/places you found, run a custom rule, filter to the password policy (see [[#Custom Wordlists & Rules — targeted guessing|Custom lists & rules]]). The same list works for password spraying.
- **Exam hashes crack in minutes.** Running for hours = wrong mode, wrong hash or wrong path. Go back to enumeration.
- **hashcat or John?** Same results. hashcat for plain hashes (NTLM, MD5, Kerberos); John for `$y$` shadow and everything from `*2john` (SSH keys, ZIPs, KeePass) → [[john]].
- Common places to find hashes during an engagement:
    - `/etc/shadow` (Linux — needs root/sudo to read)
    - Windows SAM (`hashdump`, secretsdump, `reg save`) → [[0.7 cred_harvesting]]
    - Database dumps (MySQL, SQLite), web app configs
    - Responder captures (NetNTLMv2 `5600`)
- **CPTS (AD):** Kerberoast `13100`, AS-REP `18200`, NetNTLMv2 `5600`, DCC2 `2100`.
- **NTLM `1000` doesn't need cracking to be useful:** pass-the-hash with `nxc` / `evil-winrm -H` / impacket → [[netexec]] · [[0.8 lateral_movement]].
- Use `--show` after cracking — if you've already cracked a hash in a previous session, Hashcat won't show it again unless you ask.
- **Every cracked password: spray it everywhere** (SSH, `su`, SMB, WinRM, web logins). Note where the hash came from for the report.