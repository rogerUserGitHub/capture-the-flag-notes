## John the Ripper

```bash
# Specify hash format + wordlist
john --format=whirlpool --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

# Crack /etc/shadow — must combine with /etc/passwd first
unshadow /etc/passwd /etc/shadow > combined.txt
john --wordlist=/usr/share/wordlists/rockyou.txt combined.txt

# Single crack mode — mutates the username to guess the password
# Prefix the hash with the username before running:
# mike:1efee03cdcb96d90ad48ccc7b8666033
john --single --format=<format> hash.txt

# Custom rules (defined in john.conf)
john --wordlist=<wordlist> --rule=PoloPassword hash.txt
```

### Preprocessing — convert formats before cracking

```bash
# Zip archive
zip2john archive.zip > zip.hash

# RAR archive
rar2john archive.rar > rar.hash

# SSH private key passphrase
ssh2john id_rsa > ssh.hash
```

Then crack the output file normally:
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt <output.hash>
```


### Single Crack Mode

Instead of a wordlist, uses the username itself to guess the password — applies heuristic mutations like capitalising letters, appending numbers, or substituting characters.

Also pulls from the **GECOS field** (the user info field in `/etc/passwd`) to broaden guesses.

```bash
# Prefix the hash with the username before running
# mike:1efee03cdcb96d90ad48ccc7b8666033
john --single --format=<format> hash.txt
```

### Custom Rules

Exploits the fact that most users place special characters and numbers predictably (e.g. capital at the start, number at the end). Define a rule once, reuse it forever.

1. Add the rule to `/etc/john/john.conf`
2. Reference it by name in the command

```bash
john --wordlist=<wordlist> --rule=PoloPassword hash.txt
```