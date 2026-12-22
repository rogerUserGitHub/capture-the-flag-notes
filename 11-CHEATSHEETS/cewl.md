# CeWL - Custom Wordlist Generator

Related: [[ffuf]]

> **Contents** [[#Common Examples]] · [[#Flag Reference]] · [[#Next — Mutate with Rules]] · [[#Combining CeWL with Hydra|+ Hydra]] · [[#Combining CeWL with ffuf|+ ffuf]] · [[#Exam Tips (OSCP / CPTS)|Exam Tips]]

## What is CeWL?

CeWL (Custom Word List Generator) is a tool that spiders a target website and generates a wordlist from the words it finds on the pages. The idea is that people often use passwords related to their organisation, product names, or content on their own website — so a wordlist built from the target's own content is often more effective than a generic one like rockyou.txt.

**When to use it:** Before running Hydra or ffuf against a login page. Use CeWL to generate a target-specific wordlist, then feed it into your brute force tool. Particularly effective against company intranets, CMS platforms (WordPress, Joomla), and any site where staff likely chose passwords related to company content.

---

## Basic Syntax

```
cewl [options] <url>
```

---

## Common Examples

```bash
# Basic — spider the site and output wordlist to terminal
cewl http://<target>

# Save wordlist to a file (almost always do this)
cewl http://<target> -w wordlist.txt

# Set spider depth (default is 2 — how many links deep to follow)
cewl http://<target> -d 3 -w wordlist.txt

# Set minimum word length (default is 3 — increase to reduce noise)
cewl http://<target> -m 5 -w wordlist.txt

# Include numbers in the wordlist (default: excluded)
cewl http://<target> --with-numbers -w wordlist.txt

# Combine depth + min length + numbers (recommended)
cewl http://<target> -d 3 -m 5 --with-numbers -w wordlist.txt

# Also extract email addresses found on the site (useful for username lists)
cewl http://<target> -e -w wordlist.txt

# Authenticated crawl — pass a cookie for pages behind login
cewl http://<target> -H "Cookie: session=<value>" -w wordlist.txt

# Basic Auth
cewl http://<target> --auth_type basic --auth_user admin --auth_pass password -w wordlist.txt

# Verbose — see what pages are being spidered
cewl http://<target> -v -w wordlist.txt

# Follow redirects
cewl http://<target> --follow-redirect -w wordlist.txt
```

---

## Flag Reference

|Flag|Description|
|---|---|
|`-w <file>`|Save output to file|
|`-d <depth>`|Spider depth (default: 2)|
|`-m <length>`|Minimum word length (default: 3)|
|`--with-numbers`|Include words containing numbers|
|`-e`|Extract email addresses|
|`-H <header>`|Add custom HTTP header (repeatable)|
|`--auth_type`|Auth type: `basic` or `digest`|
|`--auth_user`|Username for authenticated crawl|
|`--auth_pass`|Password for authenticated crawl|
|`--follow-redirect`|Follow HTTP redirects|
|`-v`|Verbose — show URLs being spidered|
|`--lowercase`|Convert all words to lowercase|
|`--ua <string>`|Set custom User-Agent|
|`-o`|Include words from offsite links|

---

## Next — Mutate with Rules

Raw CeWL words rarely meet a password policy (`inlanefreight` vs `Inlanefreight2024!`). Lowercase them, then add capitals, years and symbols with hashcat rules:

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 1. Collect, lowercase
cewl http://<target> -d 4 -m 6 --lowercase -w cewl.list
# 2. Mutate (best64 or your own custom.rule)
hashcat cewl.list -r /usr/share/hashcat/rules/best64.rule --stdout | sort -u > cewl_mut.list
# 3. Use cewl_mut.list for cracking or brute force
```

Writing your own rules, filtering to the password policy → [[hashcat]] (Custom Wordlists & Rules).

## Combining CeWL with Hydra

Generate a site-specific wordlist, then brute force the login. Full Hydra syntax → [[hydra]] · AD/SMB logins → `nxc` ([[netexec]] §6):

```bash
# Step 1 — generate wordlist from target
cewl http://<target> -d 3 -m 5 --with-numbers -w cewl_wordlist.txt

# Step 2 — brute force SSH with the custom wordlist
hydra -l admin -P cewl_wordlist.txt ssh://<target>

# Step 3 — brute force a web login form
hydra -l admin -P cewl_wordlist.txt <target> http-post-form \
  "/login:username=^USER^&password=^PASS^:F=Invalid credentials"
```

## Combining CeWL with ffuf

```bash
# Generate wordlist
cewl http://<target> -d 2 -m 6 -w cewl_wordlist.txt

# Use it for login brute force with ffuf
ffuf -w cewl_wordlist.txt:W2 -w users.txt:W1 \
  -X POST \
  -d "username=W1&password=W2" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u http://<target>/login \
  -fc 200
```

---

## Exam Tips (OSCP / CPTS)

- **Always save to a file** — terminal output is hard to pipe cleanly into other tools.
- **Increase `-m` to 6 or 7** — shorter words are mostly common English. Longer words are far more likely to be company/product-specific.
- **`--with-numbers` matters** — years and product codes on a site (`Product2024`) are what people use as passwords.
- **Use `-e` for usernames** — emails scraped from the site give you a username list for Hydra, ffuf or password spraying.
- **Mutate before you use it** — raw words + `best64.rule` or a custom rule catches `Company2024!`.
- **CeWL first, rockyou as fallback** — targeted list is fast; rockyou is comprehensive.
- **Authenticated pages have richer content** — with any login, crawl with `-H "Cookie: ..."` for a better list.
- **Online brute force is slow and noisy:** keep the list short (hundreds, not millions), and check the lockout policy first. **CPTS (AD):** spray one password across all users, don't hammer one user.