
# TryHackMe: Event Horizon — Writeup
![Room Banner](PoC/618b3fa52f0acc0061fb0172-1749651774451.png)


## 📋 Room Information
- **Platform:** TryHackMe
- **Room Name:** Event Horizon
- **Difficulty:** Hard
- **Category / Domain:** Digital Forensics & Incident Response (DFIR) / Network Analysis
- **Author:** MD.SYFUL HAQUE
- **Tools Used:**  `Wireshark`, `CyberChef`, `ILSpy (or VS Code C# Decompiler)`, `Python 3` (`CovenantDecryptor`)
---

## Scenario & Initial Artifacts
The provided archive contains two forensic artifacts from a compromised environment:
1. `traffic.pcapng` — Network packet capture containing SMTP/POP3 traffic, malicious payload delivery, and Covenant C2 communications.
2. `powershell.DMP` — Memory minidump of the compromised PowerShell process executing the C2 implant.

> **Security Note:** Always analyze untrusted forensic captures and memory dumps inside an isolated virtual machine.

---

## Evidence Acquisition & Extraction ##

Upon downloading the challenge archive (evidence-1724741326043.zip), the contents were extracted inside a dedicated working directory to begin the investigation.

```bash
unzip evidence-1724741326043.zip
ls -la
```

#### 📸 Proof of Concept (PoC):

![SMTP Authentication Stream](./PoC/Screenshot_1.png)

Figure 1: Extracting the provided forensic evidence archive (evidence-1724741326043.zip), revealing the network packet capture (traffic.pcapng) and PowerShell process memory dump (powershell.DMP).


## Task 1: The Event Horizon

### 1. Recovering Email Service Credentials
Filtering for `smtp` or `pop` traffic in Wireshark reveals a brute-force attack against the mail service. Following the TCP stream of the successful authentication session (around packet `4665`) exposes the Base64-encoded login credentials.

* **Wireshark Filter:**
  ```text
  smtp 
  ```
* **Findings:** Decoding the Base64 authentication strings reveals the valid username and password pair (`dom.tho@eventhorizon.thm:password` / `tom.dom@eventhorizon.thm:password`).

#### 📸 Proof of Concept (PoC):



![SMTP Authentication Stream](./PoC/Screenshot_2.png)

Figure 1.1: Filtering for smtp traffic in Wireshark (`traffic.pcapng`), revealing unencrypted AUTH LOGIN credentials (Base64-encoded username and password) transmitted during an email session.

![SMTP Authentication Stream](./PoC/Screenshot_7.png)

Figure 1.2: Following the SMTP TCP stream in Wireshark, exposing the Base64-encoded AUTH LOGIN credentials (`dG9tLmRvbUBldmVudGhvcml6b24udGht and cGFzc3dvcmQ=`) along with the full email headers and message body sent from `tom.dom@eventhorizon.thm` to `dom.mark@eventhorizon.thm.`


![SMTP Authentication Stream](./PoC/Screenshot_3.png)

Figure 1.3: Decoding the captured Base64 string (dG9tLmRvbUBldmVudGhvcml6b24udGht) using CyberChef's From Base64 operation, revealing the plaintext email username (`tom.dom@eventhorizon.thm`).

![SMTP Authentication Stream](./PoC/Screenshot_4.png)

Figure 1.4: Decoding the SMTP server challenge string (`UGFzc3dvcmQ6`) in CyberChef using From Base64, confirming the server prompt (`Password:`) prior to receiving the client's Base64-encoded password (`cGFzc3dvcmQ=`).

---

### 2. Identifying the Sent Email Body
Continuing down the same authenticated SMTP TCP stream reveals a phishing email sent from `dom.tho@eventhorizon.thm` to `tom.dom@eventhorizon.thm` with the subject `Discovery!`.

* **Findings:** The plain-text body inside the `multipart/mixed` MIME payload contains the attacker's message persuading the victim to inspect the attached file.

#### 📸 Proof of Concept (PoC):

![SMTP Authentication Stream](./PoC/Screenshot_27.png)

**Figure 2.1: Raw email MIME source revealing the social engineering lure in the plain-text body and the Base64-encoded malicious attachment (eventhorizon.ps1).**

---



### 3. Malicious Script Download Command
The phishing email includes an attached PowerShell script (`eventhorizon.ps1`) encoded in Base64. Decoding this attachment in CyberChef reveals a benign-looking script designed to calculate the mass of a black hole, with a malicious stager hidden at the bottom.

* **CyberChef Recipe:** `From Base64`
* **Findings:** At the end of the decoded script, an `Invoke-WebRequest` / `IEX` download cradle fetches the next-stage payload (`radius.ps1`) from the attacker's server.


#### 📸 Proof of Concept (PoC):

![Decoded PowerShell Attachment](./PoC//Screenshot_25.png)

*Figure 3.1: Base64-encoded PowerShell payload (`eventhorizon.ps1`) extracted from the email's MIME attachment section prior to decoding.*


![Decoded PowerShell Attachment](./PoC//Screenshot_6.png)

*Figure 3.2: Decoding the Base64 payload (`eventhorizon.ps1`) in CyberChef to uncover the hidden PowerShell download cradle (`IEX`) fetching `radius.ps1`.*


---



### 4. Extracting the Initial AES Key for C2 Traffic
Inspecting the HTTP traffic in `traffic.pcapng` (around packet `4722`) shows the download of `radius.ps1`. Inside `radius.ps1`, a compressed and Base64-encoded .NET assembly (`evidence.exe`) is loaded reflectively into memory.
```bash
tshark -r traffic.pcapng -Y 'http.request.uri contains "radius"' -T fields -e tcp.stream | head -n 1 | xargs -I {} tshark -r traffic.pcapng -q -z follow,tcp,raw,{} | python3 -c 'import sys, re, base64, zlib; raw_hex = "".join(line.strip() for line in sys.stdin if re.fullmatch(r"[0-9a-fA-F]+", line.strip())); text = bytes.fromhex(raw_hex).decode("latin1"); b64 = max(re.findall(r"[A-Za-z0-9+/=]{100,}", text), key=len); open("evidence.exe", "wb").write(zlib.decompress(base64.b64decode(b64), -zlib.MAX_WBITS))'
```
```bash
strings -el evidence.exe | grep -E "^[A-Za-z0-9+/]{43}=$"
```


1. **Extract & Decompress:** Copy the Base64 blob from `radius.ps1` into CyberChef using `From Base64` followed by `Raw Inflate`, then save the output as `evidence.exe`.
2. **Decompile Assembly:** Open `evidence.exe` in **ILSpy** (or JetBrains dotPeek / VS Code ILSpy extension).
3. **Locate AES Key:** Navigate to the `GruntStager` class inside the decompiled C# code to find the hardcoded Base64 initial AES key (`SetupAESKey`) used to encrypt the initial C2 key exchange.


#### 📸 Proof of Concept (PoC):

![ILSpy GruntStager AES Key](./PoC/Screenshot_12.png)

*Figure 4.1: Extracting and decompressing the `radius` TCP stream from `traffic.pcapng` into `evidence.exe` via `tshark` and Python, followed by isolating the embedded Base64 string using `strings`.*


---

### 5. Decrypting Covenant C2 Traffic & Administrator NTLM Hash
Covenant C2 uses an initial AES key for Stage 0 negotiation, followed by RSA-encrypted session key exchange, and finally an AES session key for ongoing tasking. Using [CovenantDecryptor](https://github.com/naacbin/CovenantDecryptor) alongside `powershell.DMP` and the HTTP POST traffic (`traffic.pcapng`), we can decrypt the entire C2 session:


1. **Export HTTP Traffic:** Export the HTTP C2 POST requests and responses from Wireshark into a text file (`traffic.txt`).

#### 📸 Proof of Concept (PoC):

![Decrypted C2 Administrator NTLM Hash](./PoC/Screenshot_15.png)

*Figure 5.1: Following `tcp.stream eq 1490` in Wireshark to inspect the Covenant C2 HTTP traffic and exporting the stream content to `traffic.txt`.*



2. **Extract RSA Modulus:** Run `decrypt_covenant_traffic.py` against the Stage 0 POST request (packet `4742`) using the initial AES key to retrieve the RSA `modulus`.

 ```bash
grep -Po '^i=.*|(?<=// Hello World! ).*' traffic.txt > data.txt
```
```bash
nano data.txt
```
```bash
python3 decrypt_covenant_traffic.py modulus -i data.txt -k "l86TfRDvvJMtXWxr1PSoh1QlXHnZnLwn+wz+aYy3/s8=" -t base64
```


#### 📸 Proof of Concept (PoC):

![Decrypted C2 Administrator NTLM Hash](./PoC/Screenshot_16.png)

*Figure 5.2: Executing `decrypt_covenant_traffic.py` with the extracted Base64 AES key to recover the RSA modulus and exponent from the Stage 0 traffic (`data.txt`).*


3. **Carve RSA Private Key from Memory Dump:** Use `extract_privatekey.py` with the extracted modulus against `powershell.DMP`.

```bash
mkdir keys
python3 extract_privatekey.py -i powershell.DMP -m $(cat modulus.txt) -o keys
```
Or

```bash
python3 -c '
import sys
from Crypto.PublicKey import RSA

m = 23598357097748257459001522193279615790098243077434211990285035650037416854557487153041543839145873504364661260258258145982196047593600838968159942365710600229632038220683588355292857269827627629441531340138232479903170003517767232123855669480549375585351505061932112537018789849920931902515457411383729548626578732241492884821081722304066739713444522472711666829494339384950114089265103461609246287186252423812353162901012416073979549058886567219773030354506671620340699367692331670894450508006473829709777633739780055057830160764952533106717565747524530416092939471839209977509379614466680479399437631716767966582109
data = open("powershell.DMP", "rb").read()
for end in ["little", "big"]:
    bm = m.to_bytes(256, end)
    idx = 0
    while True:
        idx = data.find(bm, idx)
        if idx == -1: break
        print(f"Found modulus ({end}) at {hex(idx)}")
        for offset in range(256, 2048, 4):
            p = int.from_bytes(data[idx+offset:idx+offset+128], end)
            if p > 1 and m % p == 0:
                q = m // p
                d = pow(65537, -1, (p-1)*(q-1))
                key = RSA.construct((m, 65537, d, p, q))
                open("keys/privkey1.pem", "wb").write(key.export_key())
                print("[+] SUCCESS! Saved keys/privkey1.pem")
                sys.exit(0)
        idx += 256
'
```
***Output***
```bash
Found modulus (little) at 0x245708b
Found modulus (little) at 0x25dcb53
Found modulus (little) at 0x2606d2f
Found modulus (little) at 0x2610d6f
[+] SUCCESS! Saved keys/privkey1.pem
```

#### 📸 Proof of Concept (PoC):

![Decrypted C2 Administrator NTLM Hash](./PoC/Screenshot_18.png)

*Figure 5.3: Carving `powershell.DMP` using a custom Python script to locate the RSA modulus and prime factors (`p` and `q`), reconstructing and exporting the RSA private key to `keys/privkey1.pem`.*



4. **Recover Session Key:** Decrypt the Stage 0 server response (packet `4745`) using the recovered private key (`keys/privkey1.pem`).
   ```bash
   python3 decrypt_covenant_traffic.py key -i data.txt -k "l86TfRDvvJMtXWxr1PSoh1QlXHnZnLwn+wz+aYy3/s8=" -t base64 -r keys/privkey1.pem -s 1
   ```

#### 📸 Proof of Concept (PoC):

![Decrypted C2 Administrator NTLM Hash](./PoC/Screenshot_17.png)

*Figure 5.4: Executing `decrypt_covenant_traffic.py` with the recovered RSA private key (`keys/privkey1.pem`) to extract the new AES session key from `stream_1490.txt`.*




5. **Decrypt C2 Communications:** Use the recovered hex `SessionKey` to decrypt all subsequent C2 messages.
   ```bash
   python3 decrypt_covenant_traffic.py decrypt -i data.txt -k "17cd8c53d0b0646186818913c140a201bb5cafee871e9e61ad94cb56614b2751" -t hex -s 2 > decrypted_c2.txt
   ```
6. **Findings:** Reviewing `decrypted_c2.txt` reveals the output of a credential dumping module (`LogonPasswords` / `DCSync` / `SAM`), exposing the `Administrator` NTLM hash (`13b1e64400203ecf38b1fdea2b11a09f`).


#### 📸 Proof of Concept (PoC):

![Decrypted C2 Administrator NTLM Hash](./PoC/Screenshot_21.png)

*Figure 5.6: Decrypted Covenant C2 traffic (`Response message 13`) revealing the Mimikatz `lsadump::sam` execution output and the recovered Administrator NTLM hash (`13b1e64400203ecf38b1fdea2b11a09f`).*


---


### 6. Capturing the Flag
Further down in `decrypted_c2.txt` (around Message 8 / Message 15 depending on stream parsing), the attacker executed a desktop screenshot capture task (`ScreenShot`), returning a large Base64-encoded PNG image.

1. Copy the Base64 string from the decrypted C2 output.
2. Decode it in CyberChef using `From Base64` and render the image (or save it as `flag.png`).
3. Read the flag displayed on the captured desktop screen.

#### 📸 Proof of Concept (PoC):


![Decrypted Desktop Screenshot Flag](./PoC/Screenshot_29.png)

*Figure 6.1: Creating and saving the extracted flag into `flag.txt` using the `nano` text editor in the working directory.*

![Decrypted Desktop Screenshot Flag](./PoC/Screenshot_28.png)

*Figure 6.2: Decoding and rendering the Base64-encoded PNG screenshot from C2 Response message 15 in CyberChef (`From Base64` -> `Render Image`) to reveal the final flag.*


---


## Summary of Findings

| Artifact / Question | Finding / Value |
| :--- | :--- |
| **Compromised Protocol** | SMTP / POP3 (Brute Force) |
| **Malicious Attachment** | `eventhorizon.ps1` (loads `radius.ps1` -> `evidence.exe`) |
| **C2 Framework** | Covenant (`GruntStager`) |
| **Administrator NTLM Hash** | `13b1e64400203ecf38b1fdea2b11a09f` |
| **Exfiltrated Flag Location** | Base64-encoded desktop screenshot inside decrypted C2 stream |





## ⚠️ Disclaimer
> This write-up is documented strictly for educational purposes and authorized security research within the TryHackMe lab environment.












