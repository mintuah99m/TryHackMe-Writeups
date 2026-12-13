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

Navigation  

```bash
http://10.48.172.244/dev
```
---

## 2. Reverse Engineering (`beacon.bin`)

### File & Security Check
Inspect the binary architecture and protections:

```bash
file beacon.bin
checksec --file=beacon.bin
strings beacon.bin
```

- **Architecture:** 64-bit ELF (`x86-64`)
- **Protections:** NX Enabled, No Canary, No PIE
- **Hidden Flag 1:** Found inside the binary strings/encrypted section (`THM{Welcom3_to_th3_eastmass_pwnland}`).

### Dynamic Analysis with GDB
Disassembling `main` reveals a self-decrypting stub in the `.easter` section (`0x401370` to `0x401bc4`) that XORs each byte with the key `0x0D` at runtime.

1. Launch `beacon.bin` in GDB and set a breakpoint right after the decryption loop (`*0x804027`):
   ```bash
   gdb ./beacon.bin
   (gdb) break *0x804027
   (gdb) run
   ```
2. Disassemble the newly decrypted `payload_load()` function:
   ```bash
   (gdb) disas payload_load
   ```
3. Inspect the hardcoded hex values constructed for the HTTP `GET` request (`0x58315a366e6c372f` and `0x464539`). Decoding them from little-endian reveals a hidden endpoint:
   ```python
   import struct
   path = struct.pack('<Q', 0x58315a366e6c372f) + struct.pack('<I', 0x464539)[:3]
   print(path.decode()) # Output: /7ln6Z1X9EF
   ```

---

## 3. Initial Foothold

Navigate to the newly discovered web directory:

```bash
curl http://<TARGET_IP>/7ln6Z1X9EF/
```

**Directory Contents:**
- `foothold.txt` – Contains the second flag (`THM{byp4ss_and_pack_is_p

