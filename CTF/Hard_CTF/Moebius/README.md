# TryHackMe: Moebius — Walkthrough & Writeup

![Room Banner](PoC/618b3fa52f0acc0061fb0172-1745604689231.png)

## 📋 Room Information
- **Platform:** TryHackMe
- **Room Name:**  Moebius
- **Difficulty:** Hard
- **Category / Domain:**  Web Exploitation, Privilege Escalation, Container Escape
- **Author:** MD.SYFUL HAQUE
- **Tools Used:** `RustScan`, `Nmap`, `Python`, `php_filter_chain_generator.py`, `GCC`, `Netcat`, `SSH`, `and MySQL`

---

## 🛠️ Tools Used & Environment

* **Reconnaissance & Scanning:**
  * `rustscan` / `nmap` — Fast port discovery and service enumeration.
  * `curl` / Web Browser — Inspecting HTTP endpoints, parameters, and responses.
* **Web Exploitation & RCE:**
  * `xxd` / Python — Hex-encoding Nested SQL Injection payloads and generating valid HMAC-SHA256 signatures.
  * `php_filter_chain_generator.py` — Generating PHP filter chain payloads for arbitrary code execution via LFI.
  * `gcc` — Compiling the custom malicious shared object (`shell.so`) for the `LD_PRELOAD` `disable_functions` bypass.
  * `netcat` (`nc`) — Catching the incoming reverse shell connection.
* **Privilege Escalation & Post-Exploitation:**
  * `sudo` & `mount` — Escalating privileges inside the Docker container and mounting the host disk partition (`/dev/nvme0n1p1`).
  * `ssh-keygen` & `ssh` — Generating an SSH key pair to inject into the host's `authorized_keys` and logging in as `root`.
  * `mysql` — Querying the backend database on the host to retrieve the final root flag.


## 📌 Executive Summary

**Moebius** is a hard-difficulty boot-to-root challenge demonstrating how chained web vulnerabilities and misconfigured container privileges can lead to a full host compromise. 

The attack path begins with a **Nested SQL Injection** in a PHP photo gallery application (`album.php`), allowing arbitrary file read via PHP filters. Extracting the application source code exposes an internal `$SECRET_KEY`, which is used to forge valid HMAC-SHA256 signatures for `image.php` and achieve **Remote Code Execution (RCE)** through PHP filter chains. Because standard OS execution functions are restricted via `disable_functions`, a custom shared library is loaded using `putenv()` and `mail()` (`LD_PRELOAD` bypass) to establish a reverse shell inside a Docker container. Finally, leveraging passwordless `sudo` and elevated container capabilities, the host filesystem is mounted directly into the container to inject an SSH key, gain host `root` access, and recover the final flag from the backend MySQL database.



## 🔍 1. Reconnaissance & Enumeration

We begin by scanning the target machine for open ports and running services using `rustscan` and `nmap`.

```bash
rustscan -a 10.49.160.99 --ulimit 5000 -- -A -sS -sV -sC -oN scan_results.txt
```

### Scan Results

```bash
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 62 OpenSSH 8.9p1 (protocol 2.0)
80/tcp open  http    syn-ack ttl 61 Apache httpd 2.4.62 ((Debian))
|_http-server-header: Apache/2.4.62 (Debian)
| http-methods: 
|_  Supported Methods: GET HEAD POST OPTIONS
|_http-title: Image Grid
```

#### 📸 Proof of Concept (PoC):

![RustScan Output](PoC/Screenshot_1.png)


![RustScan Output](PoC/Screenshot_2.png)


Visiting the web application on port 80 reveals a photo album gallery utilizing URL parameters such as `album.php?short_tag=` and `image.php?hash=&path=`.


#### 📸 Proof of Concept (PoC):


![Web Enumeration](PoC/Screenshot_3.png)

---


## 💉 2. Web Exploitation (Nested SQLi & LFI)

### Nested SQL Injection (`album.php`)
Testing the `short_tag` parameter in `album.php` with a single quote (`'`) triggers a database error. To bypass input filters blocking characters like `/` and `;`, we construct a hex-encoded **Nested UNION SELECT** payload.

* **Payload Example (Reading source code via `php://filter`):**
```sql
' UNION SELECT "0 UNION SELECT 1,2,0x<HEX_ENCODED_PHP_FILTER>-- -"-- -
```

Using this technique, we extract and base64-decode the source code of `album.php`, `image.php`, and `dbconfig.php`. From `dbconfig.php`, we retrieve the database credentials along with the `$SECRET_KEY` used to generate HMAC-SHA256 signatures in `image.php`.

![SQLi Source Code Leak](PoC/02_sqli_leak.png)

---

## 🐚 3. Remote Code Execution (RCE & Shell Access)

With the leaked `$SECRET_KEY`, we can forge valid HMAC signatures for `image.php`. Using `php_filter_chain_generator.py`, we generate a PHP Filter Chain payload to achieve arbitrary PHP code execution.

### Bypassing `disable_functions` (`LD_PRELOAD`)
Standard command execution functions (`system`, `exec`, `shell_exec`, etc.) are restricted via `disable_functions`. However, `putenv()` and `mail()` remain enabled, allowing an `LD_PRELOAD` bypass:

1. Compile a malicious shared object (`shell.so`) and upload it to `/tmp/shell.so`.
2. Execute a PHP payload that sets `LD_PRELOAD=/tmp/shell.so` via `putenv()` and invokes `mail()` to trigger a reverse shell.

```bash
nc -lvnp 4444
```

![Reverse Shell](PoC/03_reverse_shell.png)

---

## 🚀 4. Privilege Escalation & Container Escape

Once connected, enumeration reveals that we are inside a Docker container.

1. **Container Root:** Checking `sudo -l` reveals passwordless `sudo` privileges, granting immediate `root` access inside the container.
2. **Mounting the Host Filesystem (Container Escape):** Leveraging the container's elevated capabilities, we mount the host's primary disk partition (`/dev/nvme0n1p1`) to `/mnt`.

```bash
sudo mount /dev/nvme0n1p1 /mnt
```

3. We inject our SSH public key into `/mnt/root/.ssh/authorized_keys` and SSH directly into the host machine as `root` to capture the **User Flag**.

![Container Escape](PoC/04_container_escape.png)

---

## 🏁 5. Root Flag

Following the room's theme (*"go back to where you began"*), we inspect the application directory on the host filesystem and locate the MySQL root credentials inside `db/db.env`.

Logging into the MySQL instance and querying the `secrets` table inside the `secret` database reveals the final **Root Flag**.

```bash
mysql -u root -p
```

![Root Flag](PoC/05_root_flag.png)

---

## 🏆 Flag Summary
* **User Flag:** `THM{********************************}`
* **Root Flag:** `THM{********************************}`

---

## 🛡️ Key Takeaways
* Unsanitized user input in secondary queries can lead to Nested SQL Injection, exposing sensitive application source code and cryptographic keys.
* Even with strict `disable_functions` rules, leaving `putenv()` and `mail()` enabled permits arbitrary native code execution via `LD_PRELOAD`.
* Granting excessive Linux capabilities or privileged device access to Docker containers enables trivial host filesystem mounts and full system compromise.

