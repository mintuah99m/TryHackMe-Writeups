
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

### 1. Reconnaissance & Initial Open Ports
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

### 2. User Enumeration & Foothold Account

Inspecting SMB/Kerberos/HTTP traffic reveals valid domain usernames tested by the attacker. Using `Krb5RoastParser` on the captured PCAP file (`traffic-1725627206938.pcap`), an AS-REP hash was extracted for the foothold account.

* **Valid Usernames Found:** `larry.doe`, `john.doe`, `ranith.kays`, `joan.ray`
* **Foothold Account (`directory.thm\username`):** `directory.thm\larry.doe`

#### Command Used (Kerberos AS-REP Extraction)
```bash
python3 krb5_roast_parser.py ../traffic-1725627206938.pcap as_rep
```

#### 📸 Proof of Concept (PoC):


![Foothold User Screenshot](PoC/Screenshot_3.png)

![Foothold User Screenshot](PoC/Screenshot_4.png)

---

### 3. AS-REP Hash Cracking & Password Recovery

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

#### Proof of Concept (PoC)
![Hashcat Cracked Password Screenshot](PoC/step3_hashcat_crack.png)




### 4. Post-Exploitation & Executed Commands
Following the TCP/SMB/WinRM/HTTP streams after authentication reveals the commands executed by the attacker on the compromised host.

* **Command 1:** `[First Command]`
* **Command 2:** `[REDACTED_SECOND_COMMAND]`
* **Command 3:** `[REDACTED_THIRD_COMMAND]`

![Executed Commands Screenshot](PoC/04_commands.png)

---

### 5. Flag Retrieval
Tracing the final data exfiltration or command output stream reveals the hidden flag left by the attacker.

* **Flag:** `THM{[REDACTED]}`

![Flag Screenshot](PoC/05_flag.png)

---

## 🛡️ Mitigation & Recommendations
1. **Disable NTLMv1/NTLMv2 Relay & Enforce SMB Signing:** Prevent credential interception and relay attacks across the internal network.
2. **Enforce Strong Password Policies:** Implement complex passwords and account lockout policies to prevent offline dictionary attacks.
3. **Network Segmentation & Monitoring:** Deploy an EDR/SIEM solution alongside firewalls to detect and block anomalous port scanning and lateral movement.
