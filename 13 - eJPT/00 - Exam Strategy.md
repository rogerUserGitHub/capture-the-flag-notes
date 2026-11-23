# eJPT — Exam Strategy

## Format

|||
|---|---|
|Duration|48 hours|
|Format|Multiple choice + practical flags|
|Network|VPN into a small multi-machine network|
|Book|Open book — use this vault freely|
|Passing|~70% correct|

---

## Time Management Rules

Set these before you start and stick to them.

- **Max 45 min on any single machine** before moving to the next — come back later with fresh eyes
- **First 30 min:** map the entire network before exploiting anything
- **Flag every credential immediately** → [[02 - Credential Tracker]] — creds found on one machine often work on another
- **Document as you go** — don't rely on memory, fill in [[01 - Network Map]] in real time
- **If stuck:** move on, do not tunnel. Come back after touching other machines.

---

## Exam Start Checklist

- [ ] VPN connected and stable — `ping` the first host to confirm
- [ ] Open [[01 - Network Map]] — ready to fill in
- [ ] Open [[02 - Credential Tracker]] — ready to fill in
- [ ] Confirm rockyou.txt path: `find / -name "rockyou.txt" 2>/dev/null`
- [ ] Note your attacker IP: `ip a`

---

## Phase Order

```
1. Map the network         → find all live hosts
2. Scan every host         → ports + services
3. Fill in network map     → before touching anything
4. Enumerate each host     → web, SMB, FTP, etc.
5. Exploit lowest hanging fruit first
6. Track all credentials   → test everywhere
7. Pivot when needed       → chisel or SSH tunnel
8. Privesc each machine    → run checklists
```

---

## Mindset

- eJPT rewards **methodology**, not cleverness — run the checklist
- If you found nothing after 45 min, you missed something in enum, not exploitation
- The answer is almost always a misconfiguration or default credential, not a complex exploit
- Multiple choice questions often hint at what's on the network — read them before starting