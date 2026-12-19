
# TryHackMe: Directory — Network Forensics & DFIR Writeup

![Room Banner](PoC/618b3fa52f0acc0061fb0172-1747083914218.png)


## 📋 Room Information
- **Platform:** TryHackMe
- **Room Name:** Directory
- **Difficulty:** Hard
- **Category / Domain:** Digital Forensics & Incident Response (DFIR) / Network Forensics
- **Author:** MD.SYFUL HAQUE
- **Tools Used:** `Wireshark` | `Tshark` | `Hashcat` | `Python (decrypt_winrm.py)` | `CyberChef`

---

## 📖 Scenario
A small music company suffered a cyberattack. Art Director **Larry** reported finding a suspicious ransom/random note on his Desktop. Because the IT team lacked dedicated monitoring tools, they only managed to capture network traffic using Wireshark before shutting down systems. 

Our goal is to analyze the provided packet capture (`traffic.pcap`) to reconstruct the attack chain, identify the initial foothold, extract compromised credentials, and uncover the attacker's executed commands.

* **Artifact:** `traffic.pcap`
* **MD5 Checksum:** `23393189b3cb22f7ac01ce10427886de`

---

## 📋 Executive Summary

An incident response investigation was conducted following a suspected security breach at a small music company, where Art Director Larry discovered an unauthorized note on his desktop. Due to the absence of endpoint detection tools, forensic analysis relied entirely on a captured network packet trace (`traffic.pcap`) collected prior to system isolation.

### Key Findings & Attack Chain
1. **Reconnaissance:** The threat actor initiated the attack by performing a network port scan against the target Domain Controller/server (`10.0.2.74`) to map exposed Active Directory and remote management services.
2. **User Enumeration & AS-REP Roasting:** By querying the Kerberos service, the attacker enumerated four valid domain accounts and identified an account (`directory.thm\larry.doe`) vulnerable to **AS-REP Roasting** (Kerberos pre-authentication disabled).
3. **Credential Compromise:** The attacker captured the encrypted AS-REP ticket hash from the network traffic and cracked it offline to obtain the user's plaintext password.
4. **Remote Execution & Post-Exploitation:** Leveraging the compromised credentials, the attacker established an authenticated **Windows Remote Management (WinRM)** session over HTTP (`port 5985`) and executed Base64-encoded PowerShell commands to enumerate the system and drop the final artifact.

### Impact & Remediation Priority
The compromise of a valid domain user account allowed the threat actor to achieve remote code execution via WinRM. Immediate remediation requires enforcing **Kerberos Pre-Authentication** across all Active Directory accounts, resetting compromised credentials, enforcing strong password policies, and restricting WinRM access to authorized administrative subnets.


## 🛠️ Tools Used
* **Wireshark** – Packet inspection, stream following, and traffic filtering
* **Tshark** – Command-line packet parsing and data extraction
* **NetworkMiner / Brim** – Artifact extraction and session overview
* **Hashcat / John the Ripper** – Cracking captured NTLM/NetNTLMv2 hashes

---

## 🔍 Investigation & Walkthrough

### 🚩 First Flag 1. Reconnaissance & Initial Open Ports
Filtering out the initial SYN scan noise in Wireshark (`tcp.flags.syn == 1 and tcp.flags.ack == 1`) reveals the open ports on the target machine (`10.0.2.74`):

```text
# Example Wireshark Display Filter
ip.src == 10.0.2.74 && tcp.flags.syn && tcp.flags.ack
```
```bash
# Terminal
tshark -r traffic-1725627206938.pcap -c 4000 -T fields -e tcp.srcport -Y "tcp.flags.syn == 1 && tcp.flags.ack == 1" | sort -n | uniq | paste -sd ','
```


* **Open Ports Identified:** `[53,80,88,135,139,389,443,445,464,593,636,3268,3269,5357]`

#### 📸 Proof of Concept (PoC):


![Open Ports Screenshot](PoC/Screenshot_2.png)

![Open Ports Screenshot](PoC/Screenshot_1.png)

---

### 🚩 2nd Flag 2. User Enumeration & Foothold Account

Inspecting SMB/Kerberos/HTTP traffic reveals valid domain usernames tested by the attacker. Using `Krb5RoastParser` on the captured PCAP file (`traffic-1725627206938.pcap`), an AS-REP hash was extracted for the foothold account.

* **Valid Usernames Found:** `larry.doe`, `john.doe`, `ranith.kays`, `joan.ray`
* **Foothold Account (`directory.thm\username`):** `directory.thm\larry.doe`

#### Command Used (Kerberos AS-REP Extraction)
```bash
python3 krb5_roast_parser.py ../traffic-1725627206938.pcap as_rep
```
```bash
#Terminal Command
tshark -r traffic-1725627206938.pcap -Y "kerberos" -T fields -e kerberos.CNameString -e kerberos.crealm
```

#### 📸 Proof of Concept (PoC):


![Foothold User Screenshot](PoC/Screenshot_3.png)

![Foothold User Screenshot](PoC/Screenshot_4.png)

![Foothold User Screenshot](PoC/Screenshot_20.png)

---


### 🚩 3rd Flag 3: AS-REP Roasting Hash Extraction

The packet capture file (`traffic-1725627206938.pcap`) was analyzed to extract **AS-REP Roasting** hashes.

#### 🔍 Command Used:
```bash
python3 krb5_roast_parser.py ../traffic-1725627206938.pcap as_rep
```

#### 📄 Extracted Hashes:

```bash
$krb5asrep$23$larry.doe@DIRECTORY.THM:9599e2beedd8cf7a66b7503ecdd8766c$8c768439deb9f6a20a27b8a0ab448f32f85eff02728223adee0b6012932b4476970897de488f5ada58aaef2e84cc0bec94627507f5c3b0757eda541bda3d74103371f5fcc66d89b8451ca9d9a533f70f972f3beab974340bf2c3b50c8e2adb3a68a2b80ad7998ba9a79d7471a96449011231589d9e4fbb2babcf479c369d607c31725a5c22593f98364ed816e140f1ec7c62bce3f6d4edbf93f0073d633000a12c6f158a980be55ee4154c6aed6550458fd6f357648811a4a55c1189c652b8fc203104be9494913fd8ca9b3189b9e113bd62e76eb8bf2e7cdbd6aeacb1112e2070087fb820f2f0a04c5e6162d76a6e4b756bfa9ff98953c790b12c7408ff56678493
$krb5asrep$23$larry.doe@DIRECTORY.THM:f8716efbaa984508ddde606756441480$805ab8be8cfb018a282718f7c040cd43924c6f9afeb6171230bbd3dccc79294dcf2f877a44c1a0981aadb7bb7a9510dd52d8dda4039ef4dcb444f18c9902be1623035e10aebf16ce4bdf5f7064f480e67e96ec2eb32bad95c5a1247bd7a241273fe80e281f4e6a99926f7969fcf803190c7096b947a33407f8578d4c0fb8b52d2aa8d0405a44b72bd21e014563cb71e82aee0e12538d0d440c930b98abf766e18ddc99a964e6e812ecf8dc8994a912a02074d40e5e6906915c1d216653d45df88636b51656f2c37de2020a2fd86ee7ecf6f0afe3f509fd31144e1573f9587155616532b664cd0b50cda8d4ba469f
```

***Flag*** 3 : `55616532b664cd0b50cda8d4ba469f`


#### 📸 Proof of Concept (PoC):

![AS-REP Roasting Hash Extraction](PoC/Screenshot_11.png)



### 🚩 4th Flag 4. AS-REP Hash Cracking & Password Recovery

After extracting the Kerberos AS-REP hash (`$krb5asrep$23$`) for the `larry.doe` account, an offline dictionary attack was performed using `Hashcat` (or `John the Ripper`) with the `rockyou.txt` wordlist to recover the plaintext password.

* **Target Account:** `directory.thm\\larry.doe`
* **Hash Type:** Kerberos 5, etype 23, AS-REP (Hashcat Mode: `18200`)
* **Recovered Password:** `Password1!` *(Update with cracked password)*

#### Command Used (Hashcat)

```bash
python3 krb5_roast_parser.py ../traffic-1725627206938.pcap as_rep > larry_asrep.hash
```
Then
```bash
hashcat -m 18200 larry_asrep.hash /usr/share/wordlists/rockyou.txt
```
or
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt larry_asrep.hash 
```

#### Proof of Concept (PoC):

![Hashcat Cracked Password Screenshot](PoC/Screenshot_5.png)

![Hashcat Cracked Password Screenshot](PoC/Screenshot_6.png)

![John the Ripper Cracked Password Screenshot](PoC/Screenshot_9.png)


### 5. Post-Exploitation & Executed Commands
Following the TCP/SMB/WinRM/HTTP streams after authentication reveals the commands executed by the attacker on the compromised host.

### Decrypting WinRM Traffic

```bash
python3 winrm_decrypt.py -p 'Password1!' traffic-1725627206938.pcap > output.txt
cat output.txt
head output.txt
tail output.txt
```

#### Proof of Concept (PoC):

![Decrypt WinRM Traffic](PoC/Screenshot_19.png)


#### Extracting Encoded Arguments

```bash
grep -oP '(?<=<rsp:Arguments>).*?(?=</rsp:Arguments>)' output.txt > encoded_arguments.txt
cat encoded_arguments.txt
head encoded_arguments.txt
tail encoded_arguments.txt
```

#### Proof of Concept (PoC):

![Extract Encoded Arguments](PoC/Screenshot_17.png)

![Extract Encoded Arguments](PoC/Screenshot_18.png)

#### Decoding Base64 Arguments

```bash
while read line; do
  echo "\$line" | base64 --decode >> arguments.txt
  echo "" >> arguments.txt
done < encoded_arguments.txt
```

#### Proof of Concept (PoC):

![Decode Base64 Arguments](PoC/Screenshot_16.png)


#### Extracting Decoded Values

```bash
grep -a '<S N="V">' arguments.txt | awk -F'[<>]' '{print \$3}'
```

#### Proof of Concept (PoC):

![Extract Decoded Values](PoC/Screenshot_15.png)



* **Command 1:** `reg save HKLM\SYSTEM C:\SYSTEM`
* **Command 2:** `reg save HKLM\SAM C:\SAM`
* **Command 3:** `reg save HKLM\SECURITY C:\SECURITY`


#### Proof of Concept (PoC):

![Executed Commands Screenshot](PoC/Screenshot_13.png)

---

### 6. Flag Retrieval
Tracing the final data exfiltration or command output stream reveals the hidden flag left by the attacker.

* **Flag:** `THM{Ya_G0t_*******}`


#### Proof of Concept (PoC):

![Flag Screenshot](PoC/Screenshot_14.png)

---

## 🛡️ Mitigation & Recommendations
1. **Disable NTLMv1/NTLMv2 Relay & Enforce SMB Signing:** Prevent credential interception and relay attacks across the internal network.
2. **Enforce Strong Password Policies:** Implement complex passwords and account lockout policies to prevent offline dictionary attacks.
3. **Network Segmentation & Monitoring:** Deploy an EDR/SIEM solution alongside firewalls to detect and block anomalous port scanning and lateral movement.



## ⚠️ Disclaimer
> This write-up is documented strictly for educational purposes and authorized security research within the TryHackMe lab environment.










