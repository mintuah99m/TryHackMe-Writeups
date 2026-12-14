# TryHackMe: Scheme Catcher (Advent of Cyber Side Quest 2)

## 📋 Room Information

* **Platform:** TryHackMe
* **Room Name:** Scheme Catcher (Advent of Cyber 2025 - Side Quest 2)
* **Difficulty:** Insane
* **Category / Domain:** Reverse Engineering / Binary Exploitation (Pwn) / Privilege Escalation
* **Author:** MD.SYFUL HAQUE
* **Tools Used:** `nmap`, `gobuster`, `strings`, `file`, `checksec`, `readelf`, `objdump`, `gdb`, `tcpdump`, `nc`, `python3` (`pwntools`), `gcc`


## Room Overview

"Scheme Catcher" is an Insane-level Side Quest challenge from TryHackMe's Advent of Cyber event. The objective involves reverse engineering an encrypted ELF binary (`beacon.bin`), uncovering hidden web directories, exploiting a custom network service on port `9004` via heap overflow, and escaping a privileged Docker container to obtain root access.

---

## 1. Reconnaissance & Enumeration

### Port Scan
Run an `nmap` and `rustscan` scan to identify open ports and running services:

```bash
nmap -sS -sV -sC -vv -T5 10.48.172.244 -oN scan.txt -A
```
```bash
rustscan -a 10.48.172.244 --ulimit 5000 -- -A -sS -sV -sC -oN scan_results.txt
```


**Discovered Ports:**

`22/tcp   open  ssh     syn-ack ttl 62 OpenSSH 9.6p1 Ubuntu 3ubuntu13.14 (Ubuntu Linux; protocol 2.0)`

`80/tcp   open  http    syn-ack ttl 62 Apache httpd 2.4.58 ((Ubuntu))`
 
`9004/tcp open  unknown syn-ack ttl 61`

`21337/tcp– Custom service`


### Directory Fuzzing
Enumerate hidden directories on the web server using `gobuster`:

```bash
gobuster dir -u http://10.48.172.244 -w /usr/share/wordlists/dirb/common.txt -x zip,bin,txt
```

- Found `/dev/` containing a downloadable archive with the first binary: `beacon.bin`.




## 2. Reverse Engineering (`beacon.bin`)

### File & Security Check
Inspect the binary architecture and protections:
* Found `/dev/` containing a downloadable archive with the first binary: `beacon.bin`.

Navigate to the discovered web directory

```text
curl http://10.48.172.24/dev
or
http://10.48.172.244/dev
unzip 4.2.0.zip
ls
cd latest
ls
beacon.bin
strings beacon.bin
```
 - `beacon.bin` – Contains the first flag `THM{byp4ss_**********}`

When you run strings Command you will get first flag here



---

Execute the binary locally to observe its behavior

```bash
./beacon.bin
Enter key: EastMass
```

Start Local HTTP Server

Host files locally on the loopback interface:

```bash
python3 -m http.server --bind 127.0.0.1
```
***output***

`Serving HTTP on 127.0.0.1 port 80 (http://127.0.0.1:80/) ...`

`127.0.0.1 - - [13/Dec/2026 16:21:40] code 404, message File not found`

`127.0.0.1 - - [13/Dec/2026 16:21:40] "GET /7ln6Z1X9EF HTTP/1.1" 404 -`



 Start Netcat Listener



Listen for incoming connections on port `4444`:

```bash
nc 127.0.0.1 444
2
```

---

## 3. Initial Foothold

Navigate to the newly discovered web directory:

```bash
curl http://10.48.172.24/7ln6Z1X9EF
or
http://10.48.172.244/7ln6Z1X9EF
```

**Directory Contents:**
 - `foothold.txt` – Contains the second flag `THM{byp4ss_**********}`

