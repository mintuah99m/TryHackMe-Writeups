# TryHackMe - Management Wants a Word (Writeup)

![Room Banner](PoC/5dbea226085ab6182a2ee0f7-1785252041755.png)

## 📋 Room Information
- **Platform:** TryHackMe
- **Room Name:** Management Wants a Word
- **Difficulty:** Hard
- **Category / Domain:** Digital Forensics / Cryptography
- **Author:** MD.SYFUL HAQUE
- **Tools Used:** `impacket-secretsdump`, `hashcat`, `impacket-dpapi` / `dpapick3`, `cryptsetup` / `VeraCrypt`

---

## 📋 Executive Summary

Following an early checkout at *The Byte Lotus Hotel*, housekeeping recovered an abandoned laptop from Room 214 registered to a guest named **Vera**. Before wiping the device, IT captured a full KAPE forensic triage image.

The goal of this investigation is to reconstruct Vera's activities and uncover exfiltrated data by following Windows' cryptographic trust chain:

1. **Registry Extraction:** Dumped local account NTLM hashes from offline `SAM`, `SYSTEM`, and `SECURITY` registry hives.
2. **Credential Recovery:** Cracked Vera's local Windows password from the extracted NTLM hash.
3. **DPAPI Unlocking:** Used the recovered password and SID to decrypt Vera's Windows Data Protection API (DPAPI) Master Key.
4. **Browser Forensics:** Decrypted Chrome's AES master key (`Local State`) via DPAPI to extract saved passwords from the `Login Data` database.
5. **Container Decryption:** Mounted a disguised VeraCrypt volume (`backup`) using the recovered browser credentials to retrieve the exfiltrated invoice and flag.

> **Key Takeaway:** Offline access to Windows registry hives compromises the entire DPAPI dependency chain, allowing deterministic decryption of browser-stored secrets and secondary encrypted containers.

---

## 🔍 Walkthrough

## 1. Initial Triage & Directory Enumeration

First, inspect the extracted challenge archive and navigate into the KAPE triage directory (`KAPE/C`) to locate the target Windows file system (`Users` and `Windows` directories).

```bash
unzip  management-wants-a-word-forensics-hh-day-14-1785854680266.zip
ls
cd management-wants-a-word-forensics-hh-day-14
ls
cd KAPE
ls
cd C
ls
```

* **Challenge Archive:** `management-wants-a-word-forensics-hh-day-14-1785854680266.zip`
* **Triage Root Path:** `management-wants-a-word-forensics-hh-day-14/KAPE/C/`
* **Key Directories Discovered:**
  * `Users/` — Contains local user profiles (`vera`) and browser/app data.
  * `Windows/` — Contains system registry hives (`System32/config/`) for credential extraction.


#### 📸 Proof of Concept (PoC):

![Directory Navigation](PoC/Screenshot_62.png)
**Figure 1.1: Extracting the Forensics Challenge Archive (`management-wants-a-word-forensics-hh-day-14-1785854680266.zip`)**

![Directory Navigation](PoC/Screenshot_25.png)
![Directory Navigation](PoC/Screenshot_26.png)

**Figure 1.1: Navigating the KAPE Triage Directory (`KAPE/C`) to Locate Target Windows Files**


### 2. Extracting Local Password Hashes (SAM & SYSTEM)
Navigate to the registry hives inside the KAPE triage folder (`Windows/System32/config/`) and dump the local NTLM hashes using `impacket-secretsdump`:

```bash
impacket-secretsdump -sam Windows/System32/config/SAM \
  -security Windows/System32/config/SECURITY \
  -system Windows/System32/config/SYSTEM \
  LOCAL
```

- **Target User:** `vera`
- **LM Hash:** `aad3b435b51404eeaad3b435b51404ee` (empty/blank password placeholder)
- **NTLM Hash:** `1241186a4aac4f34f4bf7ace71b396a8`

---

#### 📸 Proof of Concept (PoC):

![Secretsdump Output](PoC/Screenshot_21.png)

**Figure 2.1: Dumping Local SAM Hashes and LSA Secrets with `impacket-secretsdump`**


### 3. Cracking Vera's Windows Password
Use `hashcat` with `rockyou.txt` to crack the extracted NTLM hash:

```bash
hashcat -m 1000 hash.txt /usr/share/wordlists/rockyou.txt
```

- **Recovered Windows Password:** `minivera`

---

#### 📸 Proof of Concept (PoC):

![Hashcat Cracked Password](PoC/Screenshot_22.png)
![Hashcat Cracked Password](PoC/Screenshot_24.png)


**Figure 3.1: Cracking Vera's Extracted NTLM Hash Using Hashcat and `rockyou.txt`**


### 4.Identifying Vera's Security Identifier (VERA_SID)

Before decrypting the DPAPI Master Key, navigate into Vera's `AppData\Roaming\Microsoft\Protect` directory to retrieve her full Windows SID from the folder name:

```bash
cd Users/vera/AppData/Roaming/Microsoft/Protect
ls
```

* **Target User:** `vera`
* **Protect Directory Path:** `Users/vera/AppData/Roaming/Microsoft/Protect/`
* **Discovered User SID:** `S-1-5-21-2529683458-431225740-1723070931-1000`

#### 📸 Proof of Concept (PoC):

![Navigating to Protect Directory](PoC/Screenshot_27.png)

**Figure 4.1: Navigating to `AppData/Roaming/Microsoft/Protect` to Identify Vera's SID**


### 5. Finding the DPAPI Masterkey (MASTERKEY_GUID)

To decrypt user credentials or browser data from the KAPE triage image, we first need to locate the target user's DPAPI Master Key file inside the `Protect` directory.

#### Command Used:
```bash
find . -path "*Protect/S-1-5-*" -type f
```

#### Output:

```bash
./management-wants-a-word-forensics-hh-day-14/KAPE/C/Users/vera/AppData/Roaming/Microsoft/Protect/S-1-5-21-2529683458-431225740-1723070931-1000/Preferred
./management-wants-a-word-forensics-hh-day-14/KAPE/C/Users/vera/AppData/Roaming/Microsoft/Protect/S-1-5-21-2529683458-431225740-1723070931-1000/c90719ef-5b98-474e-b934-136d606a702a
```

#### Extracted Details:
* **Target User:** `vera`
* **User SID:** `S-1-5-21-2529683458-431225740-1723070931-1000`
* **Master Key GUID:** `c90719ef-5b98-474e-b934-136d606a702a`
* **Full Path:** `./management-wants-a-word-forensics-hh-day-14/KAPE/C/Users/vera/AppData/Roaming/Microsoft/Protect/S-1-5-21-2529683458-431225740-1723070931-1000/c90719ef-5b98-474e-b934-136d606a702a`

> **Note:** The `Preferred` file indicates the currently active master key, while `c90719ef-5b98-474e-b934-136d606a702a` is the actual encrypted DPAPI Master Key file.


#### 📸 Proof of Concept (PoC):

![DPAPI Master Key Location](PoC/Screenshot_28.png)

*Figure 5.1: Locating the DPAPI Master Key (`c90719ef-5b98-474e-b934-136d606a702a`) inside the KAPE triage directory.*



### 6. Decrypting the DPAPI Master Key
Using the user's password (`minivera`) along with the User SID and Master Key file, we can decrypt the DPAPI Master Key using `impacket-dpapi`.

```bash
impacket-dpapi masterkey \
  -file "Users/vera/AppData/Roaming/Microsoft/Protect/<VERA_SID>/<MASTERKEY_GUID>" \
  -sid "<VERA_SID>" \
  -password "<CRACKED_PASSWORD>"
```
```bash
impacket-dpapi masterkey \
-file "Users/vera/AppData/Roaming/Microsoft/Protect/S-1-5-21-2529683458-431225740-1723070931-1000/c90719ef-5b98-474e-b934-136d606a702a" \
-sid "S-1-5-21-2529683458-431225740-1723070931-1000" \
-password "minivera"
```

#### Output:

```bash
[MASTERKEYFILE]
Version     :        2 (2)
Guid        : c90719ef-5b98-474e-b934-136d606a702a
Flags       :        5 (5)
Policy      :        0 (0)
MasterKeyLen: 000000b0 (176)
BackupKeyLen: 00000090 (144)
CredHistLen : 00000014 (20)
DomainKeyLen: 00000000 (0)

Decrypted key with User Key (SHA1)
Decrypted key: 0x5e5715ec9b6df5a86e97902692a66d28e691f05d5bc1e04d0159cfe960e94c978c07e5004a0179d3a96df2468885a28175b0b02cc064445f116a752d2b3e9d40
```

- **Decrypted Master Key:** `0x5e5715ec9b6df5a86e97902692a66d28e691f05d5bc1e04d0159cfe960e94c978c07e5004a0179d3a96df2468885a28175b0b02cc064445f116a752d2b3e9d40`

---


#### 📸 Proof of Concept (PoC):

![Decrypting the DPAPI Master Key using impacket-dpapi](PoC/Screenshot_29.png)

*Figure 6.1: Successfully decrypting the DPAPI Master Key for user `vera` using `impacket-dpapi`.*



### 7. Extracting Chrome Saved Credentials
Locate Chrome's User Data directory (`Users/vera/AppData/Local/Google/Chrome/User Data/`):

```bash
cd management-wants-a-word-forensics-hh-day-14/KAPE/C
find . -type f -iname "Login Data" 2>/dev/null
```
1. Extract the `encrypted_key` from the `Local State` JSON file.
2. Decrypt the `encrypted_key` using the DPAPI Master Key to obtain the AES-256-GCM key.
3. Decrypt the `password_value` blobs stored inside the `Default/Login Data` SQLite database:

```bash
cd ../../..
python3 chrome_decrypt6.py
```
```python
import base64, json, sqlite3
from impacket.dpapi import DPAPI_BLOB
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

master_key = bytes.fromhex("5e5715ec9b6df5a86e97902692a66d28e691f05d5bc1e04d0159cfe960e94c978c07e5004a0179d3a96df2468885a28175b0b02cc064445f116a752d2b3e9d40")

local_state_path = "./management-wants-a-word-forensics-hh-day-14/KAPE/C/Users/vera/AppData/Local/Google/Chrome For Testing/User Data/Local State"
login_data_path = "./management-wants-a-word-forensics-hh-day-14/KAPE/C/Users/vera/AppData/Local/Google/Chrome For Testing/User Data/Default/Login Data"

with open(local_state_path, "r", encoding="utf-8") as f:
    encrypted_key_b64 = json.load(f)["os_crypt"]["encrypted_key"]

dpapi_blob = DPAPI_BLOB(base64.b64decode(encrypted_key_b64)[5:])
aes_key = dpapi_blob.decrypt(master_key)
print(f"[+] Chrome AES Key (64-char): {aes_key.hex()}\n")

conn = sqlite3.connect(login_data_path)
cursor = conn.cursor()
cursor.execute("SELECT origin_url, username_value, password_value FROM logins")

aesgcm = AESGCM(aes_key)
for url, user, enc_pass in cursor.fetchall():
    if enc_pass.startswith(b"v10") or enc_pass.startswith(b"v11"):
        iv = enc_pass[3:15]
        ciphertext_and_tag = enc_pass[15:]
        decrypted_pass = aesgcm.decrypt(iv, ciphertext_and_tag, None).decode("utf-8")
        print(f"[+] URL: {url}\n    User: {user}\n    Password: {decrypted_pass}\n")

conn.close()
```

#### Extracted Credentials:

* **URL:** `http://bytelotus.thm:8080/`
* **Username:** `VeraSecretVault`
* **Password:** `Wh4t1sV3raD0inG0nTh1sH0st`

---

#### 📸 Proof of Concept (PoC):

![Chrome Saved Credentials Decrypted](PoC/Screenshot_30.png)

*Figure 7.1: Executing `chrome_decrypt6.py` to decrypt Chrome's `Login Data` and recover the `VeraSecretVault` password.*



### 8. Mounting the VeraCrypt Volume
Inside `Users/vera/Documents/`, there is a 100 MB file named `backup` with no file extension—identifying it as an encrypted **VeraCrypt** volume.

1. Unlock the VeraCrypt container using `cryptsetup` and enter the password recovered from Chrome:

```bash
cd management-wants-a-word-forensics-hh-day-14/KAPE/C
```
```bash
sudo cryptsetup open --type tcrypt --veracrypt Users/vera/Documents/backup vaaault
```

2. Mount the mapped device as read-only and inspect the contents:

```bash
sudo mkdir -p /mnt/v
```
```bash
sudo mount -o ro /dev/mapper/vaaault /mnt/v
```
```bash
cd /mnt/v/secret_financial_documents
```
```bash
ls -la
```

3. Open the exfiltrated invoice PDF to retrieve the flag:

```bash
xdg-open important_invoice_byte_lotus.pdf
```

---

## 🚩 Flag
```text
THM{1t_w4s_--------------------}
```

#### 📸 Proof of Concept (PoC):

![Mounting VeraCrypt Volume](PoC/Screenshot_31.png)

Figure 8.1: Unlocking and mounting the encrypted VeraCrypt volume (backup) via cryptsetup to access hidden financial documents `important_invoice_byte_lotus.pdf`.


![Retrieved Flag from PDF](PoC/Screenshot_32.png)


*Figure 8.2: Viewing `important_invoice_byte_lotus.pdf` via `xdg-open` to reveal the final flag in the invoice description.*





## ⚠️ Disclaimer
> This write-up is documented strictly for educational purposes and authorized security research within the TryHackMe lab environment.











