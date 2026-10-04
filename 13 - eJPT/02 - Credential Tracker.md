# eJPT — Credential Tracker

**Rule:** every credential found gets logged here immediately. Always test each one against every other host and service.

---

## Credentials Found

|Username|Password / Hash|Type|Found On|Works On|
|---|---|---|---|---|
|||plaintext / hash / key|||
||||||
||||||
||||||

---

## SSH Keys Found

|Key Path|Encrypted?|Passphrase|Works As|Works On|
|---|---|---|---|---|
||yes / no||||

---

## Reuse Testing Checklist

For each new credential found, test against:

- [ ] SSH — all known hosts
- [ ] SMB — `crackmapexec smb <range> -u <user> -p <pass>`
- [ ] FTP
- [ ] RDP (Windows hosts)
- [ ] WinRM port 5985 (Windows hosts)
- [ ] Web login pages
- [ ] MySQL / other exposed DBs

---

## Hashes to Crack

|Hash|Type|Source|Status|Plaintext|
|---|---|---|---|---|
||||cracked / pending||