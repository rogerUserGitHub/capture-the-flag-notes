# John the Ripper

Cracks hashes and password-protected files **offline, on your own machine**. No lockouts, no noise on the target. Workflow: **identify the format → pick the mode → crack → `--show`**.

> **Contents** [[#Step 1 — Identify the hash format|1 Identify]] · [[#Step 2 — Crack|2 Crack]] · [[#Step 3 — Show the result|3 Show]] · [[#Linux /etc/shadow|shadow]] · [[#Password-protected files — 2john first|Files (2john)]] · [[#Custom rules]] · [[#Exam Tips (OSCP / CPTS)|Exam Tips]]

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
|32 hex, from SAM / `hashdump` / secretsdump|NTLM|`nt`|
|32 hex, from a web DB|MD5|`raw-md5`|
|`user::DOMAIN:...` (Responder)|NetNTLMv2|`netntlmv2`|
|`$krb5tgs$23$...` (Kerberoast)|Kerberos TGS|`krb5tgs`|
|`$krb5asrep$23$...` (AS-REP roast)|Kerberos AS-REP|`krb5asrep`|
|`$P$...` (WordPress)|phpass|`phpass`|

> **Hash file format:** one hash per line. `user:hash` also works and helps (`--single` uses the username, `--show` prints it).

## Step 2 — Crack

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# use format output from hashid result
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

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# Merge passwd + shadow so John gets the usernames + GECOS (makes --single work)
unshadow passwd shadow > combined.txt
john --single combined.txt
john --wordlist=/usr/share/wordlists/rockyou.txt combined.txt
john --show combined.txt
```

## Password-protected files — 2john first

Convert the file into a hash, then crack the hash like any other. Check 2john for full list of file extensions it can crack.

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
|SSH key (`id_rsa` with passphrase)|`ssh2john`|
|ZIP / RAR / 7z|`zip2john` · `rar2john` · `7z2john.pl`|
|KeePass `.kdbx`|`keepass2john`|
|Office doc|`office2john.py`|
|PDF|`pdf2john.pl`|
|PuTTY `.ppk`|`putty2john`|
|Anything else|`locate '*2john*'`|

> Some converters are scripts in `/usr/share/john/` (`.py` / `.pl`), not on your PATH. Run them with the full path, e.g. `python3 /usr/share/john/office2john.py file.docx > office.hash`.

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