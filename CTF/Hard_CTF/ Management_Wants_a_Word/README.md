# TryHackMe - Management Wants a Word (Writeup)

## 📋 Room Information
- **Platform:** TryHackMe
- **Room Name:** Management Wants a Word
- **Category:** Digital Forensics / Cryptography
- **Author:** MD.SYFUL HAQUE
- **Tools Used:** `impacket-secretsdump`, `hashcat` / `john`, `dpapick3` / `mimikatz`, `sqlite3`, `VeraCrypt`

---

## 📋 Executive Summary

| Attribute | Details |
| :--- | :--- |
| **Room** | [Management Wants a Word](https://tryhackme.com) (Hacker Holidays 2026 – Day 14) |
| **Difficulty** | Hard |
| **Domain** | Digital Forensics & Incident Response (DFIR), Windows Forensics, Cryptography |
| **Key Techniques** | Offline Registry Analysis, DPAPI Master Key Decryption, Chrome Credential Recovery, VeraCrypt Forensics |

### Overview
Following an early checkout at *The Byte Lotus Hotel*, housekeeping recovered an abandoned laptop from Room 214 registered to a guest named **Vera**. Before wiping the device, IT captured a full Windows forensic triage image. 

The goal of this investigation is to reconstruct Vera's activities and uncover exfiltrated data by exploiting Windows' cryptographic trust chain rather than relying on brute force:

1. **Registry Extraction:** Dumped local account secrets from offline `SAM`, `SYSTEM`, and `SECURITY` registry hives.
2. **DPAPI Unlocking:** Used the recovered user password to decrypt the Windows Data Protection API (DPAPI) Master Key.
3. **Browser Forensics:** Decrypted Chrome's AES master key (`Local State`) via DPAPI to extract saved passwords from the `Login Data` database.
4. **Container Decryption:** Mounted a disguised VeraCrypt volume (`backup`) using the recovered browser credentials.
5. **Data Recovery:** Audited the mounted volume's files and unallocated space to recover exfiltrated records and the final flag.

> **Key Takeaway:** Offline access to Windows registry hives compromises the entire DPAPI dependency chain, allowing deterministic decryption of browser-stored secrets and secondary encrypted containers.


## 🎯 Scenario Overview
We are provided with a KAPE triage acquisition from user `vera`'s workstation. The objective is to recover her local credentials, decrypt her DPAPI-protected Chrome database, unlock an encrypted VeraCrypt container, and retrieve the hidden flag.

---

## 🔍 Walkthrough

### 1. Extracting Local Password Hashes (SAM & SYSTEM)
Navigate to the registry hives inside the KAPE triage folder (`Windows/System32/config/`) and dump the local NTLM hashes using `impacket-secretsdump`:
```bash
find . -type f -iname "Login Data" 2>/dev/null
```
```bash
impacket-secretsdump -sam Windows/System32/config/SAM \
-security Windows/System32/config/SECURITY \
-system Windows/System32/config/SYSTEM \
LOCAL
```

```bash
impacket-secretsdump -sam SAM -system SYSTEM LOCAL
```

* **Target User:** `vera`
* **RID / SID:** `1000` (`S-1-5-21-...-1000`)
* **NTLM Hash:** `<INSERT_NTLM_HASH_HERE>`

---

### 2. Cracking Vera's Windows Password
Use `hashcat` (or `john`) with `rockyou.txt` to crack the extracted NTLM hash:

```bash
hashcat -m 1000 hash.txt /usr/share/wordlists/rockyou.txt
```

* **Recovered Windows Password:** `<INSERT_CRACKED_PASSWORD_HERE>`

---

### 3. Decrypting the DPAPI Master Key
Locate Vera's DPAPI Master Key file inside `Users/vera/AppData/Roaming/Microsoft/Protect/<SID>/`. Using Vera's SID and cracked password, decrypt the Master Key:

```bash
dpapick3-masterkey -s <VERA_SID> -p '<CRACKED_PASSWORD>' <MASTERKEY_FILE>
```
*(Alternatively, you can use `impacket-dpapi` with `-sid` and `-password` flags).*

```bash
impacket-dpapi masterkey \
-file "Users/vera/AppData/Roaming/Microsoft/Protect/S-1-5-21-2529683458-431225740-1723070931-1000/c90719ef-5b98-474e-b934-136d606a702a" \
-sid "S-1-5-21-2529683458-431225740-1723070931-1000" \
-password "minivera"
```


* **Decrypted Master Key:** `<INSERT_MASTER_KEY_HEX>`

---

### 4. Extracting Chrome Saved Credentials
Navigate to Chrome's User Data directory (`Users/vera/AppData/Local/Google/Chrome/User Data/`):
1. Extract the `encrypted_key` from the `Local State` JSON file.
2. Decrypt the `encrypted_key` using the DPAPI Master Key to get the AES-256-GCM key.
3. Decrypt the `password_value` blobs stored in the `Default/Login Data` SQLite database.

```bash
# Example using impacket-dpapi or a Python AES-GCM decryption script
python3 chrome_decrypt.py
```

* **Recovered Password from Chrome:** `<INSERT_CHROME_PASSWORD_HERE>`

---

### 5. Mounting the VeraCrypt Volume
Inside `Users/vera/Documents/`, there is a 100 MB file named `backup` with no file extension—identifying it as an encrypted **VeraCrypt** volume.

1. Open **VeraCrypt** (or use `veracrypt` CLI on Linux).
2. Select the `backup` file and mount it to a slot using the password recovered from Chrome:

```bash
sudo cryptsetup open --type tcrypt Users/vera/Documents/backup vaaault
```
or
```bash
sudo cryptsetup open --type tcrypt --veracrypt Users/vera/Documents/backup vaaault
```

Mount

 ```bash
sudo mkdir -p /mnt/veracrypt
```
```bash
veracrypt --text --mount /path/to/backup /mnt/veracrypt
```
```bash
sudo mount -o ro /dev/mapper/vaaault /mnt/v
```


4. Browse the mounted volume and open the document/spreadsheet inside.

```bash
ls -l /dev/mapper/
```
```bash
cd /mnt/v
ls
cd secret_financial_documents
ls
```
```bash
xdg-open important_invoice_byte_lotus.pdf
```

---

## 🚩 Flag
```text
THM{1t_w4s_--------------------}
```

