# TryHackMe - Management Wants a Word (Writeup)

## 📋 Room Information
- **Platform:** TryHackMe
- **Room Name:** Management Wants a Word
- **Category:** Digital Forensics / Cryptography
- **Author:** MD.SYFUL HAQUE
- **Tools Used:** `impacket-secretsdump`, `hashcat` / `john`, `dpapick3` / `mimikatz`, `sqlite3`, `VeraCrypt`

---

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

