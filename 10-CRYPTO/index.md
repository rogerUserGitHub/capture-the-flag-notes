# 10 — Crypto

## RSA

### Core Variables

|Variable|Meaning|
|---|---|
|`p`, `q`|Two large prime numbers (kept secret)|
|`n`|Modulus — `n = p × q` (public)|
|`e`|Public exponent (public) — commonly 65537|
|`d`|Private exponent (secret)|
|`ϕ(n)`|Euler's totient — `ϕ(n) = (p-1)(q-1)`|
|`m`|Plaintext message|
|`c`|Ciphertext|

**Key relationships:**

- Public key = `(n, e)`
- Private key = `(n, d)`
- `e × d ≡ 1 mod ϕ(n)` — e and d are modular inverses of each other

### Encryption & Decryption

```
Encrypt:  c = m^e mod n
Decrypt:  m = c^d mod n
```

**Worked example:**

- `p = 157`, `q = 199` → `n = 31243`
- `ϕ(n) = 31243 - 157 - 199 + 1 = 30888`
- `e = 163`, `d = 379` (because `163 × 379 mod 30888 = 1`)
- Encrypt `m = 13`: `c = 13^163 mod 31243 = 16341`
- Decrypt: `m = 16341^379 mod 31243 = 13` ✓

---

### CTF Weaknesses & Attacks

|Weakness|Condition|Attack|
|---|---|---|
|Weak primes|`n` is small or uses known primes|Factor `n` → recover `p`, `q` → compute `d`|
|Small `e`|`e = 3` with no padding|Cube-root attack on `c`|
|Wiener attack|`d` is unusually small|Recover `d` from public key alone|
|Shared prime|Two different `n` values share a factor|`gcd(n1, n2)` reveals the shared prime|
|Same modulus|Two ciphertexts with same `n`, different `e`|Common modulus attack|

### Attack Flow

```
1. Can n be factored?          → factordb.com or msieve
2. Is d suspiciously small?    → Wiener attack
3. Multiple ciphertexts?       → check for shared primes or common modulus
4. Try RsaCtfTool first        → it auto-detects most weaknesses
```

### Tools

```bash
# RsaCtfTool — automated, tries many attacks
python3 RsaCtfTool.py --publickey pub.key --uncipherfile cipher.txt
python3 RsaCtfTool.py -n <n> -e <e> --uncipher <c>

# rsatool — compute private key from known components
python3 rsatool.py -p <p> -q <q> -e <e>

# factordb — online factorisation database
# → http://www.factordb.com/
```

---

## SSH Key Cryptography

SSH uses asymmetric cryptography for authentication — no password sent over the wire.

**How it works:**

1. You generate a keypair: `ssh-keygen`
2. **Private key** stays on your machine (`~/.ssh/id_rsa`) — never share
3. **Public key** is placed on the remote server (`~/.ssh/authorized_keys`)
4. On connect: server encrypts a challenge with your public key; only your private key decrypts it → identity proved

```bash
# Generate keypair
ssh-keygen -t ed25519 -C "label"
ssh-keygen -t rsa -b 4096 -f custom_key

# Login with a specific key
ssh -i id_rsa user@target
```

For abusing found SSH keys → [[ssh#Using a Found Private Key]]

---

## Password Hashing

### /etc/shadow Format

```
username:$prefix$options$salt$hash:last_changed:min:max:warn:inactive:expire
```

Example:

```
strategos:$y$j9T$76UzfgEM5PnymhQ7TlJey1$/OOSg64dhfF.TigVPdzqiFang6uZA4QA1pzzegKdVm4:19965:0:99999:7:::
```

- `$y$` → yescrypt algorithm
- `j9T` → parameters
- `76UzfgEM5PnymhQ7TlJey1` → salt
- `/OOSg64...` → hash value

**Why salting matters:** two users with the same password produce completely different hashes. The salt is unique per user and stored alongside the hash. This makes rainbow tables useless.

---

## HMACs

HMAC (Hash-based Message Authentication Code) verifies both **integrity** (message wasn't modified) and **authenticity** (came from someone with the secret key).

**Why plain hashing isn't enough for authentication:** anyone can hash a message. An attacker can modify a message and recompute its hash. HMAC requires a secret key to produce a valid tag — only parties who share the key can verify or generate it.

**How it works:**

1. Pad secret key to hash function's block size
2. XOR padded key with inner constant → hash with the message
3. XOR padded key with outer constant → hash the result from step 2
4. Output = HMAC tag

**Common uses:** API authentication, JWT signatures (`HS256`), webhook verification, TLS.