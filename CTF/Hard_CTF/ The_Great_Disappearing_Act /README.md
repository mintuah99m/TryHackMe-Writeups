# TryHackMe: The Great Disappearing Act (AoC 2025 - Side Quest 1)

## 📋 Room Information

* **Platform:** TryHackMe
* **Room Name:**  The Great Disappearing Act
* **Difficulty:** Hard
* **Category / Domain:** OSINT, API Exploitation, Container Escape, Privilege Escalation
* **Author:** MD. SYFUL HAQUE


## 🛠️ Tools Used
* `Nmap` & `Ffuf` (Port Scanning & Directory Fuzzing)
* `Burp Suite` (API Request Manipulation & Authorization Bypass)
* `Netcat` (Reverse Shell)
* `Docker` & `Python` (Privilege Escalation & SCADA Terminal Interaction)

---

## 🎯 Executive Summary
This write-up documents the complete penetration testing and exploitation process for the **"The Great Disappearing Act"** challenge on TryHackMe. The engagement involves initial OSINT reconnaissance, enumerating hidden endpoints, exploiting API vulnerabilities via timing attacks, extracting and cracking credentials from SQLite databases, breaking out of an isolated container environment, and escalating privileges to `root`.



## 🔍 1. Reconnaissance & Initial Access

### Port Scanning (Nmap)
First, an `nmap` scan was performed to enumerate open ports and running services on the target machine:
```bash
nmap -sC -sV -p- <TARGET_IP> -oN nmap_scan.txt
```
* **Key Open Ports:** `22` (SSH), `80`, `8000`, `8080`, `9001`, `13400`, `21337` (Side Quest Key Portal).

### Side Quest Unlock
Using the access key obtained from Advent of Cyber Day 1 (`now_you_see_me`), the Side Quest portal at `http://<TARGET_IP>:21337/` was unlocked to initiate the challenge.

---

## 🕵️ 2. OSINT & Credential Discovery (Stage 1: Unlocking Hopper's Cell)

By conducting OSINT on the web application running on port `8000` and related public clues, personal details for **Guard Hopkins** were uncovered:
* **Email:** `guard.hopkins@hopsecasylum.com`
* **Password Hints:** Pet dog's name (`Johnnyboy`) and birth year (`1982`). Combining these via a custom wordlist yielded the password: `Johnnyboy1982!`

Logging into the cell control interface with these credentials unlocked Hopper's cell door and revealed the first flag.

* **Flag 1:** `THM{h0pp1ing_m4d}`

---

## ⚡ 3. API & Business Logic Bypass (Stage 2: Psych Ward & Shell Access)

### Client-Side Role & API Exploitation
1. `Burp Suite` was used to intercept requests to bypass the lobby and Psych Ward security cameras and keypads.
2. Modifying client-side role parameters and analyzing HLS manifest files exposed hidden internal API endpoints: `/v1/ingest/diagnostics` and `/v1/ingest/jobs`.

### Reverse Shell
Exploiting an input validation vulnerability in the `/v1/ingest/diagnostics` endpoint allowed OS command injection, granting a reverse shell on the target host:
```bash
# Attack Machine Listener
nc -lvnp 4444
```
Enumerating the system upon gaining shell access revealed the second flag.

* **Flag 2:** `THM{Y0u_h4ve_b3en_j3stered_739138}`

---

## 🚀 4. Privilege Escalation & Container Escape (Stage 3: Root & SCADA Escape)

### Docker Group Privilege Escalation
Checking user privileges with `id` revealed membership in the `docker` / `dockermgr` group (refreshed via `newgrp docker` when necessary).

Listing active containers revealed a SCADA control container:
```bash
docker ps -a
```
Accessing the `side-quest-2-asylum-scada` container (or mounting the host filesystem for root access) allowed interaction with the internal control scripts:
```bash
docker exec -it side-quest-2-asylum-scada /bin/bash
```
Analyzing and executing `scada_terminal.py` unlocked the facility's main corridor and yielded the third flag.

* **Flag 3:** `THM{p0p_go3s_THe_W3as3l}`

### Final Flag (Asylum Escape)
Searching the `cgi-bin` directory for `INVITE_CODE` uncovered the final escape flag:
```bash
grep -rn "INVITE_CODE" /usr/lib/cgi-bin/
```
* **Final Flag:** `THM{There.is.no.EASTmas.without.Hopper}`

---

## 🛡️ Security Recommendations (Remediation)
1. **Enforce Server-Side Authorization:** Never trust client-side role parameters; validate user permissions on the server for every API request.
2. **Input Sanitization:** Sanitize and parameterize all inputs passed to system utilities in diagnostic endpoints to prevent OS command injection.
3. **Principle of Least Privilege (Docker):** Restrict membership in the `docker` group, as it grants effective `root` privileges on the host system.

