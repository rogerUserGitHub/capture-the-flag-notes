---
aliases:
  - reporting
---
# Reporting

On **CPTS** the report **is** the exam. Capturing enough flags without a commercial-grade report is a **fail**, and many first attempts fail on the report alone. On **OSCP**, every point you score has to be backed up in the report, or it's worth **zero**.

This note covers three things: what to **collect while hacking**, how to **structure and write** the report, and each exam's **submission rules**.

## Contents

- [[#CPTS vs OSCP — the rules at a glance|CPTS vs OSCP — the rules at a glance]]
- [[#1. During testing — collect evidence as you go|1. During testing — collect evidence as you go]]
- [[#2. Report structure|2. Report structure]]
- [[#3. Writing a finding|3. Writing a finding]]
- [[#4. Severity and CVSS|4. Severity and CVSS]]
- [[#5. Writing style|5. Writing style]]
- [[#6. OSCP — report specifics|6. OSCP — report specifics]]
- [[#7. CPTS — report specifics|7. CPTS — report specifics]]
- [[#8. Final checklist before you submit|8. Final checklist before you submit]]
- [[#Exam Tips (CPTS / OSCP)|Exam Tips]]

> **📚 Sources to keep open**
> 
> - OffSec **OSCP+ Exam Guide** — [help.offsec.com/hc/en-us/articles/360040165632](https://help.offsec.com/hc/en-us/articles/360040165632) (re-read before the exam: rules change)
> - HTB Academy certifications (CPTS report rules) — [help.hackthebox.com/en/articles/12741732-academy-certifications](https://help.hackthebox.com/en/articles/12741732-academy-certifications)
> - SysReptor HTB templates — [github.com/Syslifters/HackTheBox-Reporting](https://github.com/Syslifters/HackTheBox-Reporting) · empty CPTS template: [HTB-CPTS-Report.pdf](https://docs.sysreptor.com/assets/reports/HTB-CPTS-Report.pdf)
> - CVSS 3.1 calculator — [first.org/cvss/calculator/3.1](https://www.first.org/cvss/calculator/3.1)
> - HTB Academy module **Documentation & Reporting**: its sample report is the best model of what HTB expects.

---

## CPTS vs OSCP — the rules at a glance

||**CPTS**|**OSCP(+)**|
|---|---|---|
|Time to hack|10 days|23 h 45 min|
|Time to write the report|**Within the same 10 days**: hacking and writing share the clock|**Another 24 h** after the exam ends. Lab access is gone by then|
|Pass needs|Enough points from flags **and** a report that meets HTB's quality bar|Enough points (70), **each one proven** in the report|
|What the report is|A **commercial-grade pentest report** for a client: executive summary, attack walkthrough, findings with CVSS and remediation, appendices|A **step-by-step exploitation write-up** per machine, reproducible by the grader, with proof screenshots|
|Template|HTB's template (comes with the exam) or **SysReptor**'s HTB CPTS design|OffSec's templates recommended. Your own is allowed if it's "structured, professional"|
|Language / format|English · **PDF** or **ZIP**, unencrypted, **≤ 20 MB**|**PDF** inside a **.7z** (no password), **≤ 200 MB**, exact file name: §6|
|Submit|"Upload report" step on the exam dashboard. Submitting **ends your lab access**|[upload.offsec.com](https://upload.offsec.com/)|
|AI|Allowed for local reference (syntax). **Not allowed to write or generate the report**|Check the current exam guide|
|Missing evidence|You can still go back into the lab (until the 10 days end)|**Can't be added later**: a missing proof screenshot = **0 points** for that machine|

---

## 1. During testing — collect evidence as you go

Write the report **while** you hack, not after. A finding you can't prove with output or a screenshot can't go in the report.

### Step 1 — Set up before you start

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
mkdir -p ~/exam/{scans,loot,screenshots,exploits,notes}
cd ~/exam

# Log EVERY command and its output in this terminal (repeat in each new terminal/tab)
script -a -f ~/exam/notes/terminal_$(date +%F_%H%M).log
#   -a append · -f flush as you go. Type `exit` to stop logging.

# Screenshot tool: region select + annotate (arrows, boxes, blur)
sudo apt install flameshot && flameshot gui
```

- **Nmap:** always `-oA scans/<host>_<scan>`. The files are evidence for the "Host & Service Discovery" appendix.
- **Timestamps:** add `export PROMPT_COMMAND='echo -n "[$(date +%T)] "'` to `~/.bashrc` so every prompt shows the time. Graders and clients like to see _when_ something happened.
- **Pwnbox (CPTS):** sessions last up to **4 days** and **files are lost when they end**. Copy logs, screenshots and notes to your own machine every day.

### Step 2 — One note per finding, filled in immediately

Copy this block into `notes/` the moment you find something. Filling it in later from memory is where reports go wrong.

```markdown
## Finding: <short name — what is wrong, e.g. "Anonymous FTP with writable web root">
- Host / service:   10.129.x.x (WEB01) — 21/tcp vsftpd 3.0.3
- Found:            <date time>
- What I did:       exact commands, in order (copy from the terminal log)
- Result:           what it gave me (shell as www-data, creds, file …)
- Screenshots:      screenshots/WEB01_01_ftp-anon.png, WEB01_02_shell.png
- Why it's vulnerable (root cause):
- Fix:
- CVE / reference:
```

### Step 3 — Screenshots that work in a report

|Do|Why|
|---|---|
|Name them `HOST_NN_what.png` (`DC01_03_dcsync.png`)|In order, and easy to find while writing|
|Include the **command and its output** in the same shot|The reader sees what you typed and what happened|
|Show **who and where** (`whoami` / `id`, `hostname`, the IP)|Proves which host and which user|
|Crop to what matters, add a box or arrow on the key line|The reader shouldn't have to search|
|Blur/redact passwords **partially** (`P@ss******`)|Common practice in client reports. Keep the full value in your notes|
|Also save the **text** output (terminal log)|Text can be copied into the report; screenshots alone are hard to read|

### Step 4 — Keep these running tables (they become appendices)

|Track|Appendix in the CPTS template|
|---|---|
|Every host + open ports|A.2 Host & Service Discovery|
|Every subdomain / vhost|A.3 Subdomain Discovery|
|Every host you got a shell on, as which user, how|A.4 Exploited Hosts|
|Every **credential** found: user, where found, where it worked|A.5 Compromised Users|
|Every **change** you made: uploaded files (path), users created, settings changed|A.6 Changes / Host Cleanup|
|Every flag: host, path, value|A.7 Flags Discovered|

> **Track the changes as you make them.** Shells uploaded to `C:\Windows\Temp`, users added, `authorized_keys` you edited: a real client needs this list to clean up, and HTB expects it.

---

## 2. Report structure

HTB's short version of any assessment report has four parts: **Executive Summary**, **Overview of Assessment** (methodology), **Scope and Duration**, and **Vulnerabilities and Recommendations**. The CPTS template expands them into these sections:

|Section (CPTS template)|What goes in it|Who reads it|
|---|---|---|
|1. Statement of Confidentiality|Standard text. Template provides it|—|
|2. Engagement Contacts|Client and tester contacts (from the letter of engagement)|—|
|**3. Executive Summary**|3.1 **Approach** (black/grey box, type of test) · 3.2 **Scope** (in-scope hosts, ranges, domains, test window) · 3.3 **Assessment Overview and Recommendations** (what happened, how bad, what to fix first)|**Executives**: non-technical|
|4. Assessment Summary|4.1 **Summary of Findings**: count per severity (chart) + table of every finding|Managers|
|**5. Compromise Walkthrough**|The **attack chain** start to finish: how each step led to the next|Technical team|
|6. Remediation Summary|6.1 Short term · 6.2 Medium term · 6.3 Long term|Managers + technical|
|**7. Technical Findings Details**|One entry per finding (§3)|Technical team|
|Appendices|A.1 Severities · A.2 Hosts & services · A.3 Subdomains · A.4 Exploited hosts · A.5 Compromised users · A.6 Changes / cleanup · A.7 Flags|Technical team|

### Executive Summary — how to write it

Write for someone who knows nothing about IT and has five minutes.

- **No jargon.** Not "Kerberoasting yielded a crackable TGS". Write "a service account had a weak password that could be guessed offline, which gave full control of the company network".
- **Lead with the outcome.** Example: "The tester gained full administrative control of the internal network (Domain Admin) starting from the public website."
- **Business impact:** what an attacker could do. Read every user's email, encrypt every server, steal customer data.
- **Top 3–5 things to fix**, in priority order.
- **Severity chart**: number of findings per severity (Critical / High / Medium / Low). SysReptor builds it automatically.
- **Mention the positives too** (e.g. "phishing-resistant MFA on the VPN stopped …"). It shows the test was fair.

### Compromise Walkthrough (CPTS) — the attack chain

A numbered story of **how** you got from the start point to the objective. Each step names the host, what you did and what it gave you, and links to the detailed finding.

```text
1. Discovered vhost dev.inlanefreight.local via subdomain brute force (A.3).
2. Exploited a file upload flaw on dev.inlanefreight.local → shell as www-data on WEB01 (Finding 3).
3. Found database credentials in /var/www/dev/config.php (Finding 5).
4. Reused them over SSH as user "srvadm" on WEB01 (Finding 6: password reuse).
5. Set up a tunnel through WEB01 to reach the internal 172.16.8.0/23 network.
6. Requested a Kerberos ticket for svc_sql and cracked its weak password offline (Finding 2).
7. svc_sql had local admin on DB01 → dumped credentials → Domain Admin (Finding 1).
```

Keep each step to one or two sentences. Commands and screenshots go in the **findings**, not here.

### Remediation Summary — short / medium / long term

|Term|Typical content|
|---|---|
|**Short term** (days)|Patch the exploited software · change every compromised password · remove default creds · remove the tester's leftover files (A.6)|
|**Medium term** (weeks–months)|Enforce SMB signing · disable LLMNR/NBT-NS · LAPS for local admin passwords · long service-account passwords / gMSA · tighten file-share permissions|
|**Long term** (program)|Patch management process · regular internal tests · least-privilege reviews of AD groups · security-awareness training · network segmentation|

---

## 3. Writing a finding

Every finding answers: **what is wrong, where, why it matters, how you proved it, how to fix it.**

|Field|What to write|
|---|---|
|**Title**|The weakness, not the tool. ✅ "Weak Kerberos service account password" · ❌ "Kerberoasting with GetUserSPNs"|
|**Severity + CVSS 3.1**|Rating and vector string (§4)|
|**CWE** / **CVE**|CWE = the _type_ of weakness (CWE-521 weak password). CVE = a specific bug in specific software. Not every finding has a CVE|
|**Affected systems**|Hosts / URLs / accounts, e.g. `DB01 (172.16.8.20)`, `svc_sql`|
|**Description / Root cause**|What is wrong and **why** it exists (missing patch, default config, weak password policy)|
|**Impact**|What an attacker gains: data, access, the next step in the chain|
|**Remediation**|Concrete steps the client can follow. Not "improve security"|
|**References**|Vendor advisory, CVE entry, Microsoft docs, OWASP, MITRE ATT&CK|
|**Evidence / Proof of Concept**|Numbered steps: **commands + output + screenshots**. Enough that someone else can **reproduce** it|

**Rules HTB's module stresses:**

- **Verify first.** Only report what you confirmed by hand. Scanner output alone is not a finding (false positives).
- **Group related findings.** Ten hosts with the same missing patch = **one** finding listing ten affected systems, not ten findings.
- **Order by severity**, Critical first.
- **Explain every technical term or tool** the first time you use it, so the reader can understand and reproduce it.

### Example finding (layout)

```markdown
### 2. Weak Kerberos Service Account Password — HIGH

| CVSS 3.1 | 8.8 — AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H   (any domain user can do it; the cracked account gives full control of DB01) |
| CWE      | CWE-521: Weak Password Requirements |
| Affected | svc_sql (INLANEFREIGHT.LOCAL) |

**Root cause:** The service account svc_sql has a Service Principal Name (SPN). Any domain user can
request a Kerberos ticket for it, and part of that ticket is encrypted with the account's password.
The password was short enough to be guessed offline.

**Impact:** The tester recovered the cleartext password in under 5 minutes. svc_sql is a local
administrator on DB01, which led to full domain compromise (see Walkthrough step 7).

**Remediation:** Set a random password of 25+ characters on all service accounts with an SPN, or
convert them to Group Managed Service Accounts (gMSA). Remove local admin rights not required.

**References:** MITRE ATT&CK T1558.003 · Microsoft docs: Group Managed Service Accounts

**Evidence:**
1. Requested service tickets as user jsmith:   `GetUserSPNs.py INLANEFREIGHT.LOCAL/jsmith -request`
   [screenshot]
2. Cracked the ticket offline:   `hashcat -m 13100 svc_sql.tgs wordlist.txt`
   [screenshot — password partially redacted]
```

### Common findings → remediation (copy-ready)

|Finding|Remediation|
|---|---|
|Default / blank credentials (Tomcat, `sa`, IPMI, Jenkins…)|Change on install. Inventory all admin interfaces|
|Weak password policy / guessable passwords|Longer minimum length (14+), block common passwords, MFA where possible|
|**Password reuse** across accounts / hosts|Unique passwords. **LAPS** for local admin accounts|
|Cleartext credentials in files / scripts / shares|Remove them. Use a secrets vault. Restrict share permissions|
|Outdated software with a public exploit|Patch to the vendor's fixed version. Patch-management process|
|Anonymous FTP / SMB null session / NFS export to `*`|Disable anonymous access. Restrict to named hosts/users|
|Kerberoastable account with weak password|25+ char random password or gMSA (see example)|
|AS-REP roastable account|Enable Kerberos pre-authentication on every account|
|LLMNR / NBT-NS enabled|Disable via Group Policy|
|SMB signing not required|Require SMB signing via Group Policy|
|SQL injection / file upload / command injection|Parameterised queries · allow-list file types and store uploads outside the web root · never pass user input to a shell|
|Excessive AD rights (ACL abuse: GenericAll, WriteDACL…)|Remove the right. Regularly audit AD permissions (e.g. with BloodHound)|
|Sudo / SUID / service misconfiguration (privesc)|Least privilege: remove the sudo rule/SUID bit, fix service/file permissions|

---

## 4. Severity and CVSS

**CVSS 3.1** gives each finding a 0–10 score from a **vector string**. Use the [calculator](https://www.first.org/cvss/calculator/3.1), and put both the score **and** the vector in the report so the client can check it.

|Score|Severity|
|---|---|
|9.0 – 10.0|**Critical**|
|7.0 – 8.9|**High**|
|4.0 – 6.9|**Medium**|
|0.1 – 3.9|**Low**|
|0.0|None / Informational|

|Metric|Ask yourself|
|---|---|
|**AV** Attack Vector|From the network (N), adjacent network (A), local shell (L) or physical (P)?|
|**AC** Attack Complexity|Works every time (L) or needs special conditions (H)?|
|**PR** Privileges Required|No account (N), normal user (L), admin (H)?|
|**UI** User Interaction|Does a victim have to click something?|
|**S** Scope|Does the impact reach beyond the vulnerable component (e.g. web app → whole server/domain)?|
|**C / I / A**|Impact on Confidentiality / Integrity / Availability: None, Low, High|

> Reference point: **unauthenticated remote code execution** = `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = **9.8 Critical**.

> **Be consistent and realistic.** A weak password that led to Domain Admin is rated by what _it_ allows, not by everything that followed. The chain itself is described in the walkthrough and executive summary.

---

## 5. Writing style

- **Short, plain sentences.** One idea per sentence. Correct grammar and spelling. Run a spell checker.
- **Past tense, third person:** "The tester identified…", "The tester was able to…". Not "I hacked…".
- **Say exactly what, where and how:** host name + IP, port, URL, account. Not "a server".
- **Explain each tool and technique the first time** ("Responder, a tool that answers name-resolution requests on the local network, …").
- **Code and output in code blocks**, trimmed to the relevant lines. Use `[...]` where you cut.
- **Every screenshot gets a caption** saying what it shows ("Figure 4: Shell as NT AUTHORITY\SYSTEM on DB01").
- **Consistent names** for hosts, users and findings throughout the report.
- **No blame, no drama.** "The password was weak", not "the admin was careless".

---

## 6. OSCP — report specifics

The OSCP report is a **reproducible exploitation write-up**. The grader must be able to follow it step by step.

### Per machine

```text
<Machine IP / hostname>
  1. Service enumeration — open ports and services (nmap output, trimmed)
  2. Initial access — vulnerability, exploit (URL or modified code), exact commands, output
     → local.txt proof screenshot
  3. Privilege escalation — vulnerability, exact commands, output
     → proof.txt proof screenshot
  (each step: short explanation + "how to fix" line)
```

For the AD set: document each machine in the chain the same way, including how each credential was obtained and where it was used.

### Proof screenshots — the rule that costs most points

From the guide, each `local.txt` / `proof.txt` needs:

- a screenshot showing the **file contents** **and** the target's **IP address** (`ipconfig` / `ifconfig` / `ip addr`);
- read in an **interactive shell on the target**, with `type` or `cat`, from the file's **original location**;
- its value **also submitted in the control panel** before the exam ends.

Any other way of getting the contents = **zero points** for that machine. For example: a web shell, reading it through LFI or SQLi, or copying the file somewhere else first.

```bash
# ── TARGET MACHINE (Linux) — all in ONE screenshot ────────────
hostname; id; cat /root/proof.txt; ip addr
```

```powershell
# ── TARGET MACHINE (Windows cmd) — all in ONE screenshot ──────
hostname & whoami & type C:\Users\Administrator\Desktop\proof.txt & ipconfig
```

> Take the screenshot **immediately**, before anything else. Then take a second one in case the first is cropped badly. After the exam ends you **can't** go back.

### Exploit code

|Situation|Put in the report|
|---|---|
|Public exploit, **unmodified**|Only the **URL** (e.g. the Exploit-DB link). Don't paste the code|
|Public exploit, **modified**|The modified code, the original URL, the `msfvenom` / shellcode command, and your changes **highlighted** with a reason for each|
|Your own script|Its full code, **as text in the PDF**|

### File name and submission

```bash
# ── ATTACKER MACHINE ──────────────────────────────────────────
# OS-XXXXX = your OSID. Names are CASE-SENSITIVE.
7z a OSCP-OS-XXXXX-Exam-Report.7z OSCP-OS-XXXXX-Exam-Report.pdf     # no password!
7z l OSCP-OS-XXXXX-Exam-Report.7z                                   # check: one PDF inside
```

- Only **PDF** inside the `.7z`. Scripts and PoCs go **inside the PDF as text**.
- Upload at [upload.offsec.com](https://upload.offsec.com/) within **24 h** after the exam ends. Max 200 MB. **Submission is final.**
- Machines are graded **in the order they appear** in the report.

---

## 7. CPTS — report specifics

- **Use SysReptor** (cloud or self-hosted) with the **HTB CPTS design**, or HTB's template from the exam page. SysReptor gives you the layout, severity chart, table of contents and PDF export, so you spend the time on content.
- **Read the letter of engagement** at the start. Scope, objectives and contacts in it go straight into sections 2–3.
- **Budget the time.** Hacking and writing share the 10 days. Plan **at least 2–3 days** for the report alone and write findings as you go (§1).
- **Report everything relevant you find**, not just the path to the flags. Separate weaknesses you confirmed but didn't need (e.g. SMB signing off, a second Kerberoastable account) are findings too.
- **Write it yourself.** AI may help with command syntax, but **not** with writing or generating the report.
- **Submission:** PDF or ZIP, unencrypted, English, **≤ 20 MB**: compress big screenshots. Upload via "Upload report" on the exam dashboard. **Uploading ends your lab access**, so check you have every screenshot first.
- **Failed on the report?** You get feedback (History tab) and can start the second attempt straight away. You have **14 days** from feedback to start it. No first report submitted = no second attempt.

---

## 8. Final checklist before you submit

- [ ] Every finding has: title, severity + CVSS vector, affected systems, root cause, impact, remediation, references, evidence
- [ ] Every finding was **confirmed by hand** (no scanner-only findings)
- [ ] Executive summary readable by a non-technical person, top fixes listed
- [ ] Walkthrough steps link to the right findings
- [ ] Appendices complete: hosts, compromised users, **changes/cleanup**, flags (CPTS)
- [ ] **OSCP:** a proof screenshot (contents + IP, interactive shell, `type`/`cat`) for **every** flag · values also in the control panel
- [ ] **OSCP:** exploit URLs / modified code with highlighted changes
- [ ] Screenshots readable, captioned, passwords partially redacted
- [ ] Spell check, consistent host/user names, page numbers, table of contents
- [ ] Right format, name and size: CPTS PDF/ZIP ≤ 20 MB · OSCP `OSCP-OS-XXXXX-Exam-Report.pdf` in a `.7z`, no password
- [ ] Opened the final PDF and scrolled through it once

---

## Exam Tips (CPTS / OSCP)

- **Screenshot first, celebrate later.** Every shell, every privesc, every flag: screenshot with `whoami`/`id` + `hostname` + IP before you move on.
- **Fill in the finding note (§1 Step 2) the moment you find something.** Ten days later you won't remember which password came from which file.
- **Practise the report before the exam.** Write a full report for HTB Academy's AEN lab, or a retired box, in SysReptor (CPTS) or the OffSec template (OSCP). The first report always takes far longer than you expect.
- **CPTS:** keep evidence off Pwnbox (lost after 4 days) · stop hacking with enough days left to write · report the weaknesses you found along the way, not only the flag path.
- **OSCP:** stop hacking ~1–2 h before the end to check every proof screenshot and control-panel value. Afterwards the lab is gone and missing evidence can't be sent later.
- Related: proof-screenshot commands per OS → [[windows]] / [[linux]] · password handling → [[credentials]] · scan output (`-oA`) → [[nmap]].