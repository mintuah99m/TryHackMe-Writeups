# TryHackMe: Hamlet Room Write-up

* **Platform:** TryHackMe
* **Difficulty:** Medium / Easy (রুমের ধরন লিখুন)
* **Topics:** Enumeration, Web Exploitation, Privilege Escalation

---

## ১. রিকন এবং স্ক্যানিং (Enumeration)
প্রথমে টার্গেট মেশিনের ওপেন পোর্ট এবং সার্ভিসগুলো খুঁজে বের করতে Nmap ব্যবহার করা হয়েছে:

```bash
nmap -sC -sV -oN nmap_scan.txt <Target-IP>
```
**ফলাফল:** পোর্ট 22 (SSH) এবং পোর্ট 80 (HTTP) ওপেন পাওয়া গেছে।

---

## ২. ওয়েব অ্যাপ্লিকেশন এনালাইসিস (Web Enumeration)
ওয়েবসাইটের হিডেন ডিরেক্টরি বের করতে Gobuster চালানো হয়েছে:

```bash
gobuster dir -u http://<Target-IP> -w /usr/share/wordlists/dirb/common.txt
```
*(এখানে আপনি কোন ডিরেক্টরি বা কোন দুর্বলতা পেলেন তা ২-৩ লাইনে লিখুন)*

---

## ৩. সিস্টেমে প্রবেশ (Initial Access / Foothold)
কীভাবে শেল (Reverse Shell) বা ইউজার অ্যাক্সেস পেলেন, তার কমান্ড বা পে-লোড এখানে দিন:

```bash
# আপনার ব্যবহৃত এক্সপ্লয়েট বা কমান্ড এখানে লিখুন
```

---

## ৪. প্রিভিলেজ এসকেলেশন (Privilege Escalation)
সাধারণ ইউজার থেকে কীভাবে `root` ইউজার হলেন, তা ধাপে ধাপে লিখুন:

```bash
sudo -l
```
**Root Flag:** `THM{******}` *(নিরাপত্তার স্বার্থে ফ্ল্যাগের মূল অংশ স্টার চিহ্ন দিয়ে ঢেকে রাখা ভালো)*

---

## ৫. এই ল্যাব থেকে যা শিখলাম (Key Takeaways)
* এই রুম থেকে নতুন কোন টুল বা কৌশল শিখলেন, তা এখানে বুলেট পয়েন্ট আকারে লিখে রাখুন।
