# 🕵️ Information Gathering – Web Edition · Skills Assessment · My Write-up

```
 ___        __         ____       _   _               _
|_ _|_ __  / _| ___   / ___| __ _| |_| |__   ___ _ __(_)_ __   __ _
 | || '_ \| |_ / _ \ | |  _ / _` | __| '_ \ / _ \ '__| | '_ \ / _` |
 | || | | |  _| (_) || |_| | (_| | |_| | | |  __/ |  | | | | | (_| |
|___|_| |_|_|  \___/  \____|\__,_|\__|_| |_|\___|_|  |_|_| |_|\__, |
                                                              |___/
              HTB Academy · Information Gathering – Web Edition
```

> 📖 My "read before the exam" notes: what I did, where I went wrong, and which recon techniques worked.

**Legend:** 🟢 worked · 🔴 failed · 🟡 my mistake · 🐇 rabbit hole · 💡 lesson

---

## 📋 Contents

1. Assessment at a Glance
2. Phase 1 – Finding vHosts
    - Step 1 – vHost fuzzing with ffuf
    - Step 2 – Adding hosts and confirming with gobuster
3. Phase 2 – Enumerating web1337
    - Step 3 – Directory brute force
    - Step 4 – Crawling web1337 with ReconSpider
4. Phase 3 – Going One Level Deeper
    - Step 5 – vHost fuzzing on web1337
    - Step 6 – Fingerprinting dev.web1337
    - Step 7 – Crawling dev.web1337
5. Not Covered in My Notes
6. Recon Techniques to Remember
7. Key Takeaways

---

## 🎯 Assessment at a Glance

|||
|---|---|
|**Target**|`154.57.164.76` (port `32513`, later `33949` after a respawn)|
|**Domain**|`inlanefreight.htb`|
|**Type**|Web recon only: no exploitation, just finding information|
|**Path**|vHost fuzz → `web1337` → vHost fuzz again → `dev.web1337` → crawl → email + API key|

```
 inlanefreight.htb
        │  ffuf / gobuster vhost
        ▼
 web1337.inlanefreight.htb ──► /index.html · /robots.txt   (crawl: nothing)
        │  gobuster vhost (again!)
        ▼
 dev.web1337.inlanefreight.htb ──► 100 chained pages ──► 📧 email · 🔑 API key in comment 🏁
```

---

## 🔍 Phase 1 – Finding vHosts

### Step 1 – vHost fuzzing with ffuf

#### What I ran

```bash
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt:FUZZ \
     -u http://154.57.164.76:32513 -H "Host: FUZZ.inlanefreight.htb" -ac
```

#### 💡 How this works

The IP stays the same, and I only change the `Host:` header. The web server decides which site to serve based on that header. `-ac` (auto-calibrate) filters out the default "nothing here" response, so only real vHosts show up.

#### What I found

🟢 One hit in 20 seconds:

|vHost|Status|Size|
|---|---|---|
|`web1337.inlanefreight.htb`|200|104|

### Step 2 – Adding hosts and confirming with gobuster

#### What I ran

```bash
sudo nano /etc/hosts        # 154.57.164.76  inlanefreight.htb web1337.inlanefreight.htb
gobuster vhost -u http://inlanefreight.htb:32513 \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
  -t 60 --append-domain
```

#### What I found

🟢 Same single result: `web1337.inlanefreight.htb:32513` (200, 104 bytes).

#### 💡 Lesson

`--append-domain` matters: without it, gobuster sends `Host: web1337` instead of `Host: web1337.inlanefreight.htb`.

---

## 📂 Phase 2 – Enumerating web1337

### Step 3 – Directory brute force

#### What I ran

```bash
gobuster dir -u http://web1337.inlanefreight.htb:33949 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,html,txt,bak,zip,conf,log,sql,env,old \
  -t 50 -o gob_root.txt
```

#### 🟡 Mistakes (it took three tries)

|Try|URL|Result|
|---|---|---|
|1|`http://web1337.inlanefreight.htb`|🔴 timeout: **no port**, so it went to port 80|
|2|`http://web1337.inlanefreight.htb:32513`|🔴 connection refused: **the instance had respawned on a new port**|
|3|`http://web1337.inlanefreight.htb:33949`|🟢 worked|

#### What I found

|Path|Status|Size|
|---|---|---|
|`/index.html`|200|104|
|`/robots.txt`|200|99|

### Step 4 – Crawling web1337 with ReconSpider

#### What I ran

```bash
pip3 install scrapy
wget -O ReconSpider.zip https://cdn.services-k8s.prod.aws.htb.systems/content/modules/144/ReconSpider.v1.2.zip
unzip ReconSpider.zip
python3 ReconSpider.py http://web1337.inlanefreight.htb:33949/
```

#### Result

🔴 Only 1 page crawled, and every field in `results.json` was empty. The index page has no links to follow.

#### 💡 Not to worry about

- The pip **dependency conflict errors** (azure-*, mitmproxy, gevent) are about unrelated packages. scrapy still installed fine.
- The `ScrapyDeprecationWarning: Spider.log()` warnings are harmless.

---

## 🔁 Phase 3 – Going One Level Deeper

> [!IMPORTANT] **Once a subdomain is found, repeat the loop:**
> 
> 1. Add it to `/etc/hosts`
> 2. Enumerate **that** subdomain too (vhosts, dirs, crawl)
> 3. Keep going until there are **no more results**
> 
> ```
> inlanefreight.htb ──► web1337.inlanefreight.htb ──► dev.web1337.inlanefreight.htb ──► …
> ```

### Step 5 – vHost fuzzing on web1337

#### What I ran

```bash
gobuster vhost -u http://web1337.inlanefreight.htb:33949 \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
  -t 60 --append-domain
```

🟡 First try was on the old port `32513` → connection refused again.

#### What I found

🟢 **`dev.web1337.inlanefreight.htb`** (200, 123 bytes): a subdomain of a subdomain.

### Step 6 – Fingerprinting dev.web1337

#### What I ran

```bash
curl -I http://dev.web1337.inlanefreight.htb:33949/
```

#### 🟡 Mistake

🔴 `Could not resolve host`. I'd forgotten to add `dev.web1337` to `/etc/hosts`. After adding it:

#### What I found

```
HTTP/1.1 200 OK
Server: nginx/1.26.1
Content-Type: text/html
Last-Modified: Thu, 01 Aug 2024 09:35:23 GMT
```

🟢 **nginx/1.26.1**, serving static HTML.

### Step 7 – Crawling dev.web1337

#### What I ran

```bash
python3 ReconSpider.py http://dev.web1337.inlanefreight.htb:33949/
cat results.json
```

#### What I found

🟢 This time the spider followed a chain of **100 pages** (`index-24.html` … `index-1000.html`, depth 99) and pulled out:

|Field|Value|
|---|---|
|📧 Email|`1337testing@inlanefreight.htb`|
|🔑 HTML comment|`<!-- Remember to change the API key to ba988b835be4aa97d068941dc852ff33 -->`|

🏁 The page chain is designed so you can't find the end by hand. **A crawler is the right tool here.**

#### 💡 Lessons

- HTML comments are a classic leak. Developers forget they're sent to the browser.
- `results.json` is **overwritten** on every ReconSpider run. Rename it (`mv results.json dev_results.json`) if you want to keep each one.

---

## 📝 Not Covered in My Notes

These parts of the assessment aren't in my logs, so I need to check them again before the exam:

- **WHOIS** lookup on the domain
- The contents of **`/robots.txt`** on web1337 (99 bytes). robots.txt often lists "hidden" paths to look at next.

---

## 🧠 Recon Techniques to Remember

|#|Technique|Key command|
|---|---|---|
|1|vHost fuzzing (Host header)|`ffuf -w <list>:FUZZ -u http://<ip>:<port> -H "Host: FUZZ.<domain>" -ac`|
|2|vHost fuzzing (gobuster)|`gobuster vhost -u http://<domain>:<port> -w <list> --append-domain`|
|3|Directory brute force|`gobuster dir -u http://<host>:<port> -w common.txt -x php,html,txt,bak,...`|
|4|Header fingerprinting|`curl -I http://<host>:<port>/`|
|5|Crawling for emails/comments/links|`python3 ReconSpider.py http://<host>:<port>/` → `results.json`|
|6|Hidden paths|`curl http://<host>:<port>/robots.txt`|
|7|Registrar / ownership|`whois <domain>`|

## ✅ Key Takeaways

- 💡 **Repeat vHost fuzzing on every subdomain you find.** The interesting stuff was two levels deep.
- 💡 **Every new hostname goes into `/etc/hosts`**, or curl/gobuster can't resolve it.
- 💡 **Always include the port** in the URL. No port = port 80.
- 💡 **HTB instances can respawn on a new port.** "Connection refused" on a port that worked before → check the current port.
- 💡 A crawl with no results doesn't mean the site is empty: it means **this page** has no links. Try other hosts.
- 💡 Read HTML comments, and check `robots.txt` on every host.

```
   ___________
  |  GG  WP   |
  |___________|
   (\__/) ||
   (•ㅅ•) ||
   / 　 づ
```