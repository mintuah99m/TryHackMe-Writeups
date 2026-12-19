
# TryHackMe: Directory — Network Forensics & DFIR Writeup

![Room Banner](PoC/banner.png)

## 📌 Room Information
* **Room Name:** Directory
* **Platform:** TryHackMe
* **Difficulty:** Hard
* **Category:** Digital Forensics & Incident Response (DFIR) / Network Forensics
* **Room Link:** `https://tryhackme.com`

---

## 📖 Scenario
A small music company suffered a cyberattack. Art Director **Larry** reported finding a suspicious ransom/random note on his Desktop. Because the IT team lacked dedicated monitoring tools, they only managed to capture network traffic using Wireshark before shutting down systems. 

Our goal is to analyze the provided packet capture (`traffic.pcap`) to reconstruct the attack chain, identify the initial foothold, extract compromised credentials, and uncover the attacker's executed commands.

* **Artifact:** `traffic.pcap`
* **MD5 Checksum:** `23393189b3cb22f7ac01ce10427886de`

---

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
ip.src == 10.0.2.74 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

* **Open Ports Identified:** `[Insert Open Ports, e.g., 21, 80, 135, 139, 445, ...]`

![Open Ports Screenshot](PoC/01_open_ports.png)

---

### 2. User Enumeration & Foothold Account
Inspecting SMB/Kerberos/HTTP traffic reveals valid domain usernames tested by the attacker. Out of the four valid usernames discovered, one was successfully used to gain an initial foothold.

* **Valid Usernames Found:** `user1`, `user2`, `user3`, `larry` *(Update with actual names)*
* **Foothold Account (`Domain.TLD\username`):** `[REDACTED_DOMAIN\REDACTED_USER]`

![Foothold User Screenshot](PoC/02_foothold_user.png)

---

### 3. Credential Capture & Hash Cracking
Analyzing the authentication handshake (such as NTLMSSP over SMB/HTTP) exposes a captured challenge-response hash for the compromised user.

* **Captured Hash (Last 30 Characters):** `...[REDACTED_LAST_30_CHARS]`

Using **Hashcat** (Mode `5600` for NetNTLMv2) with `rockyou.txt`:

```bash
hashcat -m 5600 captured_hash.txt /usr/share/wordlists/rockyou.txt
```

* **Cracked Password:** `[REDACTED_PASSWORD]`

![Hash Cracking Screenshot](PoC/03_hash_cracked.png)

---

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
