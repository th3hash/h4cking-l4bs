# 🛡️ Hacking Labs — by [@th3hash](https://github.com/th3hash)

> A curated collection of hands-on hacking labs, writeups, and platform guides for beginners and intermediate security enthusiasts.

[![Website](https://img.shields.io/badge/Website-hackproofhacks.com-00C853?style=flat&logo=googlechrome&logoColor=white)](https://hackproofhacks.com)
[![GitHub](https://img.shields.io/badge/GitHub-th3hash-181717?style=flat&logo=github)](https://github.com/th3hash)
[![YouTube](https://img.shields.io/badge/YouTube-trickyhash-FF0000?style=flat&logo=youtube)](https://youtube.com/@trickyhash)
[![Instagram](https://img.shields.io/badge/Instagram-trickyhash-E4405F?style=flat&logo=instagram)](https://instagram.com/trickyhash)

---

## 👋 Welcome

Hey! I'm **th3hash** — a cybersecurity enthusiast sharing practical, beginner-friendly hacking labs, platform walkthroughs, and CTF writeups to help you build real skills in ethical hacking and penetration testing.

This repo covers everything from structured platforms like **TryHackMe** and **HackTheBox** to live **CTF competitions** — all in one place.

🌐 Visit my website for articles, writeups & more: **[hackproofhacks.com](https://hackproofhacks.com)**
📺 Watch video walkthroughs on **YouTube [@trickyhash](https://youtube.com/@trickyhash)**

---

## ⚠️ Legal Disclaimer

> **All labs and techniques in this repository are strictly for educational purposes.**
> Only practice on systems you own or have **explicit written permission** to test.
> Unauthorized hacking is **illegal** and can result in criminal charges.
> The author takes no responsibility for misuse of any content in this repo.

---

## 📚 Table of Contents

- [Getting Started](#-getting-started)
- [Prerequisites](#-prerequisites)
- [Platform Guides & Writeups](#-platform-guides--writeups)
  - [TryHackMe](#-tryhackme)
  - [HackTheBox](#-hackthebox)
  - [CTF Competitions](#-ctf-competitions)
  - [PortSwigger Web Academy](#-portswigger-web-academy)
  - [OverTheWire](#-overthewire)
  - [PicoCTF](#-picoctf)
  - [VulnHub](#-vulnhub)
  - [DVWA & Local Labs](#-dvwa--local-labs)
  - [Root-Me](#-root-me)
  - [Blue Team Labs Online](#-blue-team-labs-online)
- [Custom Hacking Labs](#-custom-hacking-labs)
- [Recommended Tools](#-recommended-tools)
- [Setting Up Your Lab Environment](#-setting-up-your-lab-environment)
- [Learning Roadmap](#-learning-roadmap)
- [Useful Resources](#-useful-resources)
- [Contributing](#-contributing)
- [Connect With Me](#-connect-with-me)

---

## 🚀 Getting Started

If you're brand new to ethical hacking, here's where to start:

1. **Set up a safe lab environment** → see [Setting Up Your Lab Environment](#-setting-up-your-lab-environment)
2. **Start with TryHackMe** → structured paths, browser-based, zero setup
3. **Try a beginner CTF** → PicoCTF or OverTheWire Bandit
4. **Move to HackTheBox** → once you're comfortable with the basics
5. **Watch walkthroughs** on [YouTube @trickyhash](https://youtube.com/@trickyhash) when you're stuck
6. **Read writeups & articles** at [hackproofhacks.com](https://hackproofhacks.com)

---

## 🧰 Prerequisites

You don't need to be an expert, but these basics will help a lot:

| Topic | Why It Matters |
|---|---|
| Basic Linux commands | Most tools & targets run on Linux |
| Networking fundamentals | Understanding IPs, ports, protocols, DNS |
| How the web works | HTTP, requests, responses, cookies, headers |
| Basic scripting (Python/Bash) | Automating tasks, modifying exploits |

**New to Linux?** → Start with [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) — it's free and perfect for absolute beginners.

---

## 🧩 Platform Guides & Writeups

This repo contains notes, hints, and full writeups organized by platform. Each platform folder has its own `README.md` explaining how to get started there.

---

### 🟩 TryHackMe

> **Best for: Absolute beginners — guided, structured, browser-based**

[TryHackMe](https://tryhackme.com) is the most beginner-friendly platform. You get guided "rooms" with tasks, hints, and a browser-based AttackBox so you don't even need to install anything.

📁 Folder: `tryhackme/`

| Room | Difficulty | Category | Writeup |
|---|---|---|---|
| `Pre-Security Path` | ⭐ Beginner | Networking, Linux, Web basics | [View](tryhackme/pre-security/) |
| `Introduction to Cybersecurity` | ⭐ Beginner | Concepts & careers | [View](tryhackme/intro-cybersecurity/) |
| `Jr Penetration Tester Path` | ⭐⭐ Intermediate | Full pentesting methodology | [View](tryhackme/jr-pentester/) |
| `Blue` | ⭐ Beginner | EternalBlue, MS17-010 | [View](tryhackme/blue/) |
| `Ice` | ⭐ Beginner | Windows exploitation, Icecast | [View](tryhackme/ice/) |
| `Pickle Rick` | ⭐ Beginner | Web + Linux basics | [View](tryhackme/pickle-rick/) |
| `Mr Robot CTF` | ⭐⭐ Intermediate | Web, Brute force, Privesc | [View](tryhackme/mr-robot/) |
| `Advent of Cyber` | ⭐ Beginner | Annual beginner event (December) | [View](tryhackme/advent-of-cyber/) |
| `RootMe` | ⭐ Beginner | Web exploitation, Privesc | [View](tryhackme/rootme/) |
| `Brooklyn Nine Nine` | ⭐ Beginner | FTP, SSH, Privesc | [View](tryhackme/brooklyn99/) |

**How to get started on TryHackMe:**
1. Sign up free at [tryhackme.com](https://tryhackme.com)
2. Start with the **Pre-Security** learning path
3. Use the browser-based AttackBox (no install needed) or connect via VPN
4. Follow my video guides on [YouTube @trickyhash](https://youtube.com/@trickyhash)

---

### 🟥 HackTheBox

> **Best for: Intermediate to advanced — realistic, less guided, more rewarding**

[HackTheBox](https://hackthebox.com) has realistic machines that mimic real-world pentesting. Less hand-holding than TryHackMe — you'll need to think for yourself.

📁 Folder: `hackthebox/`

| Machine | OS | Difficulty | Category | Writeup |
|---|---|---|---|---|
| `Lame` | Linux | ⭐ Easy | SMB exploitation | [View](hackthebox/lame/) |
| `Legacy` | Windows | ⭐ Easy | MS08-067, MS17-010 | [View](hackthebox/legacy/) |
| `Blue` | Windows | ⭐ Easy | EternalBlue | [View](hackthebox/blue/) |
| `Jerry` | Windows | ⭐ Easy | Tomcat default creds | [View](hackthebox/jerry/) |
| `Bashed` | Linux | ⭐ Easy | Web shell, Privesc | [View](hackthebox/bashed/) |
| `Nibbles` | Linux | ⭐ Easy | Web exploitation | [View](hackthebox/nibbles/) |
| `Beep` | Linux | ⭐ Easy | Elastix, LFI | [View](hackthebox/beep/) |
| `Shocker` | Linux | ⭐ Easy | Shellshock | [View](hackthebox/shocker/) |
| `Valentine` | Linux | ⭐ Easy | Heartbleed | [View](hackthebox/valentine/) |
| `Grandpa` | Windows | ⭐ Easy | WebDAV, IIS exploitation | [View](hackthebox/grandpa/) |

**How to get started on HackTheBox:**
1. Sign up at [hackthebox.com](https://hackthebox.com) (free tier available)
2. Download the VPN pack and connect: `sudo openvpn your.ovpn`
3. Start with **Easy** rated retired machines (free with account)
4. Check [HackTheBox Academy](https://academy.hackthebox.com) for guided learning modules

> 💡 **Important:** Writeups for **active (non-retired)** machines are against HackTheBox rules. All writeups in this repo are for **retired machines only**.

---

### 🏁 CTF Competitions

> **Best for: Applying skills, competing, learning fast under pressure**

CTF (Capture The Flag) competitions are timed hacking events where you solve challenges to capture "flags" — secret strings that prove you pwned the target. They're one of the fastest ways to level up.

📁 Folder: `ctf/`

#### What is a CTF?

CTFs usually have challenge categories like:

| Category | What You Do |
|---|---|
| **Web** | XSS, SQLi, SSRF, deserialization exploits |
| **Pwn** | Binary exploitation, buffer overflows |
| **Crypto** | Breaking weak cryptography |
| **Forensics** | Analyzing files, network captures, memory dumps |
| **Reverse Engineering** | Disassembling and understanding binaries |
| **OSINT** | Finding information from public sources |
| **Misc** | Steganography, programming, trivia |

#### CTF Writeups in This Repo

| CTF Event | Year | My Writeups | Difficulty |
|---|---|---|---|
| `PicoCTF` | 2024 | [View](ctf/picoctf-2024/) | ⭐ Beginner |
| `CTFLearn Challenges` | Ongoing | [View](ctf/ctflearn/) | ⭐ Beginner |
| `HackTheBox CTF` | 2024 | [View](ctf/htb-ctf-2024/) | ⭐⭐ Intermediate |
| `TryHackMe CTF Events` | Ongoing | [View](ctf/thm-ctf/) | ⭐ Beginner |
| `NahamCon CTF` | 2024 | [View](ctf/nahamcon-2024/) | ⭐⭐ Intermediate |
| `CyberApocalypse CTF` | 2024 | [View](ctf/cyber-apocalypse-2024/) | ⭐⭐ Intermediate |

#### Where to Find Live CTFs
- [CTFtime.org](https://ctftime.org) — The definitive worldwide calendar of upcoming CTF events
- [PicoCTF](https://picoctf.org) — Always-on beginner CTF by Carnegie Mellon University
- [CTFLearn](https://ctflearn.com) — Beginner-friendly individual challenges, no time pressure

---

### 🕷️ PortSwigger Web Academy

> **Best for: Web application hacking — completely free, world-class content**

[PortSwigger Web Security Academy](https://portswigger.net/web-security) is arguably the best free web hacking resource ever made. Created by the makers of Burp Suite — it covers every major web vulnerability with interactive labs.

📁 Folder: `portswigger/`

| Topic | Labs | Writeup |
|---|---|---|
| SQL Injection | 18 labs | [View](portswigger/sqli/) |
| Cross-Site Scripting (XSS) | 30 labs | [View](portswigger/xss/) |
| CSRF | 12 labs | [View](portswigger/csrf/) |
| SSRF | 7 labs | [View](portswigger/ssrf/) |
| XXE Injection | 9 labs | [View](portswigger/xxe/) |
| Insecure Deserialization | 10 labs | [View](portswigger/deserialization/) |
| Authentication Vulnerabilities | 14 labs | [View](portswigger/authentication/) |
| Access Control | 13 labs | [View](portswigger/access-control/) |
| File Upload Vulnerabilities | 7 labs | [View](portswigger/file-upload/) |
| JWT Attacks | 8 labs | [View](portswigger/jwt/) |
| Business Logic Vulnerabilities | 12 labs | [View](portswigger/business-logic/) |
| HTTP Request Smuggling | 20 labs | [View](portswigger/request-smuggling/) |

**How to get started:**
1. Go to [portswigger.net/web-security](https://portswigger.net/web-security) — 100% free, no credit card
2. Download [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)
3. Start with **SQL Injection** → **XSS** → **Authentication**

---

### 🐚 OverTheWire

> **Best for: Linux skills and command line mastery — free, no account needed**

[OverTheWire](https://overthewire.org) wargames teach Linux, networking, and exploitation through progressively harder SSH-based challenges. Perfect for total beginners to Linux.

📁 Folder: `overthewire/`

| Wargame | Levels | What You Learn | Writeup |
|---|---|---|---|
| `Bandit` | 34 levels | Linux basics, file permissions, networking | [View](overthewire/bandit/) |
| `Natas` | 34 levels | Web security basics (PHP, SQLi, LFI) | [View](overthewire/natas/) |
| `Leviathan` | 8 levels | Linux privilege escalation basics | [View](overthewire/leviathan/) |
| `Krypton` | 7 levels | Cryptography & classical ciphers | [View](overthewire/krypton/) |
| `Narnia` | 9 levels | Binary exploitation introduction | [View](overthewire/narnia/) |
| `Behemoth` | 8 levels | Intermediate binary exploitation | [View](overthewire/behemoth/) |

**How to play — no setup needed:**
```bash
# Start Bandit Level 0 (the very beginning)
ssh bandit0@bandit.labs.overthewire.org -p 2220
# Password: bandit0
```

---

### 🟦 PicoCTF

> **Best for: Students and beginners — free, always available, well-explained**

[PicoCTF](https://picoctf.org) is run by Carnegie Mellon University. Challenges stay live year-round and are perfect for complete beginners with no prior experience.

📁 Folder: `picoctf/`

| Category | What You Practice | Writeup |
|---|---|---|
| General Skills | Terminal basics, encoding, file tools | [View](picoctf/general-skills/) |
| Web Exploitation | SQLi, XSS, cookies, path traversal | [View](picoctf/web/) |
| Cryptography | Caesar, Vigenère, RSA basics | [View](picoctf/crypto/) |
| Forensics | File analysis, steganography, PCAP | [View](picoctf/forensics/) |
| Reverse Engineering | Basic disassembly, Ghidra intro | [View](picoctf/reversing/) |
| Binary Exploitation | Buffer overflow basics | [View](picoctf/pwn/) |

---

### 📦 VulnHub

> **Best for: Offline practice — download vulnerable VMs and hack them locally**

[VulnHub](https://vulnhub.com) provides free downloadable vulnerable virtual machines you can hack completely offline, with no internet connection required after download.

📁 Folder: `vulnhub/`

| Machine | Difficulty | Topics | Writeup |
|---|---|---|---|
| `Mr-Robot: 1` | ⭐⭐ Intermediate | Web, WordPress, Privesc | [View](vulnhub/mr-robot-1/) |
| `DC: 1` | ⭐ Beginner | Drupal, SUID exploitation | [View](vulnhub/dc-1/) |
| `Kioptrix Level 1` | ⭐ Beginner | Samba, Apache exploitation | [View](vulnhub/kioptrix-1/) |
| `Basic Pentesting: 1` | ⭐ Beginner | FTP, SSH, Privilege escalation | [View](vulnhub/basic-pentesting-1/) |
| `SickOs 1.1` | ⭐⭐ Intermediate | Proxy abuse, Shellshock | [View](vulnhub/sickos-1/) |
| `FristiLeaks 1.3` | ⭐⭐ Intermediate | Web, Python-based Privesc | [View](vulnhub/fristileaks/) |

**How to use VulnHub:**
1. Download a VM from [vulnhub.com](https://www.vulnhub.com)
2. Import into VirtualBox or VMware
3. Set both your Kali VM and the target to **Host-Only** networking
4. Scan for the target: `sudo netdiscover` or `nmap -sn 192.168.56.0/24`

---

### 💀 DVWA & Local Labs

> **Best for: Safe, repeatable, offline web practice on your own machine**

These are intentionally vulnerable applications you run locally — great for learning specific techniques without worrying about rules or timeouts.

📁 Folder: `local-labs/`

| App | What You Practice | Setup Guide |
|---|---|---|
| **DVWA** (Damn Vulnerable Web App) | SQLi, XSS, CSRF, File Upload, Command Injection | [View](local-labs/dvwa/) |
| **bWAPP** | 100+ web vulnerability types | [View](local-labs/bwapp/) |
| **OWASP WebGoat** | Interactive Java-based web lessons | [View](local-labs/webgoat/) |
| **Metasploitable 2** | Network & service exploitation | [View](local-labs/metasploitable2/) |
| **Vulhub** | Docker-based real-world CVE labs | [View](local-labs/vulhub/) |
| **HackMe Bank** | Banking application attacks | [View](local-labs/hackme-bank/) |

**Quick DVWA setup with Docker:**
```bash
docker run -d -p 80:80 vulnerables/web-dvwa
# Open browser → http://localhost
# Login: admin / password
# Click: Setup / Reset DB → then start hacking
```

---

### 🌐 Root-Me

> **Best for: Huge variety of challenges — 500+ across all categories**

[Root-Me](https://root-me.org) has over 500 challenges across web, network, cryptography, forensics, reverse engineering, and more. Great for steady, ongoing skill-building.

📁 Folder: `root-me/`

| Category | Topics | Writeup |
|---|---|---|
| Web - Client Side | XSS, CSRF, CORS exploitation | [View](root-me/web-client/) |
| Web - Server Side | SQLi, LFI, RFI, SSTI | [View](root-me/web-server/) |
| Network | Packet capture analysis, protocols | [View](root-me/network/) |
| Cryptography | Classical ciphers, RSA, hashing | [View](root-me/crypto/) |
| Forensics | File carving, steganography | [View](root-me/forensics/) |
| App - Script | Python, PHP, JS code analysis | [View](root-me/app-script/) |

---

### 🔵 Blue Team Labs Online

> **Best for: Defensive security — detection, analysis, incident response**

Not all security is about attacking. [Blue Team Labs Online](https://blueteamlabs.online) teaches the defensive side: log analysis, threat hunting, malware analysis, and incident response. Essential if you want to understand the full picture.

📁 Folder: `blueteam/`

| Lab | Skill | Writeup |
|---|---|---|
| `The Report` | Log analysis & SIEM | [View](blueteam/the-report/) |
| `Phishing Analysis` | Email forensics | [View](blueteam/phishing/) |
| `Network Analysis - Ransomware` | Wireshark & PCAP analysis | [View](blueteam/ransomware-network/) |
| `Malware Analysis - Strings` | Static malware analysis | [View](blueteam/malware-strings/) |
| `Disgruntled` | Insider threat hunting | [View](blueteam/disgruntled/) |

---

## 🔬 Custom Hacking Labs

Self-contained labs built and hosted in this repo. Each includes a Docker setup, clear objective, hints, and a solution folder.

📁 Folder: `custom-labs/`

### 🌐 Web Application Labs

| Lab | Difficulty | Topics Covered |
|---|---|---|
| `web/01-sql-injection` | ⭐ Beginner | SQLi basics, UNION attacks |
| `web/02-xss` | ⭐ Beginner | Reflected & Stored XSS |
| `web/03-file-upload` | ⭐⭐ Intermediate | Unrestricted upload, MIME bypass |
| `web/04-idor` | ⭐ Beginner | Insecure Direct Object Reference |
| `web/05-command-injection` | ⭐⭐ Intermediate | OS command injection, filter bypass |
| `web/06-ssrf` | ⭐⭐ Intermediate | Server-Side Request Forgery |

### 🖥️ Network Labs

| Lab | Difficulty | Topics Covered |
|---|---|---|
| `network/01-nmap-basics` | ⭐ Beginner | Port scanning, service detection |
| `network/02-ftp-smb` | ⭐ Beginner | Anonymous FTP, SMB enumeration |
| `network/03-metasploit-intro` | ⭐⭐ Intermediate | Metasploit framework basics |
| `network/04-pivoting` | ⭐⭐⭐ Advanced | Tunneling, internal network access |

### 🐚 Linux Privilege Escalation

| Lab | Difficulty | Topics Covered |
|---|---|---|
| `privesc/01-suid-binaries` | ⭐⭐ Intermediate | SUID abuse, GTFOBins |
| `privesc/02-cron-jobs` | ⭐⭐ Intermediate | Writable cron scripts |
| `privesc/03-kernel-exploits` | ⭐⭐⭐ Advanced | Dirty COW, kernel CVEs |
| `privesc/04-sudo-misconfig` | ⭐ Beginner | Sudo -l, LD_PRELOAD |

### 🪟 Windows Privilege Escalation

| Lab | Difficulty | Topics Covered |
|---|---|---|
| `windows/01-service-misconfig` | ⭐⭐ Intermediate | Unquoted service paths |
| `windows/02-registry-abuse` | ⭐⭐ Intermediate | Writable registry keys |
| `windows/03-mimikatz-basics` | ⭐⭐ Intermediate | Credential dumping |

### 🔐 Password & Authentication

| Lab | Difficulty | Topics Covered |
|---|---|---|
| `auth/01-hydra-brute` | ⭐ Beginner | Brute force with Hydra |
| `auth/02-hash-cracking` | ⭐ Beginner | Hashcat, John the Ripper |
| `auth/03-jwt-attacks` | ⭐⭐ Intermediate | JWT manipulation, algorithm confusion |

**Run any custom lab instantly:**
```bash
git clone https://github.com/th3hash/hacking-labs.git
cd hacking-labs/custom-labs/web/01-sql-injection
docker-compose up -d
# Target running at http://localhost:8080
```

---

## 🛠️ Recommended Tools

### Reconnaissance
| Tool | Use |
|---|---|
| **Nmap** | Port scanning, service/version detection |
| **Gobuster / Feroxbuster** | Directory and file brute forcing |
| **Subfinder / Amass** | Subdomain enumeration |
| **Shodan** | Internet-connected device search engine |
| **theHarvester** | Email, domain, IP OSINT gathering |

### Web Testing
| Tool | Use |
|---|---|
| **Burp Suite Community** | Intercept, modify, replay HTTP requests |
| **SQLMap** | Automated SQL injection |
| **ffuf** | Fast web fuzzer for directories & parameters |
| **Nikto** | Web server vulnerability scanner |
| **WhatWeb** | Web technology fingerprinting |

### Exploitation
| Tool | Use |
|---|---|
| **Metasploit Framework** | Exploit modules, payloads, post-exploitation |
| **Searchsploit** | Offline ExploitDB search |
| **Hydra / Medusa** | Brute force login portals |
| **CrackMapExec** | Network pentesting (SMB, WinRM, LDAP) |

### Post-Exploitation
| Tool | Use |
|---|---|
| **LinPEAS / WinPEAS** | Automated privilege escalation enumeration |
| **GTFOBins** | Unix binary abuse for privesc |
| **Mimikatz** | Windows credential dumping |
| **BloodHound** | Active Directory attack path visualization |

### Utility
| Tool | Use |
|---|---|
| **Netcat / Ncat** | Catching reverse shells |
| **Python3** | Scripting, quick HTTP servers, exploit mods |
| **tmux** | Terminal multiplexer — run multiple sessions |
| **Wireshark** | Packet capture and network analysis |

---

## 🖥️ Setting Up Your Lab Environment

> ⚠️ **Never practice on live/real systems without permission. Always use a controlled environment.**

### Option 1: Kali Linux (Recommended for Beginners)

The industry-standard pentesting distro with 600+ tools pre-installed.

```bash
# After installing Kali, update everything first
sudo apt update && sudo apt upgrade -y

# Install some extra goodies
sudo apt install -y gobuster feroxbuster ffuf seclists
```

Download at [kali.org/get-kali](https://www.kali.org/get-kali/) → import into VirtualBox or VMware → set network to **Host-Only** or **NAT**

### Option 2: Parrot OS

Lighter and privacy-focused. Great for older hardware.
Download at [parrotsec.org](https://www.parrotsec.org/)

### Option 3: Docker Labs (Fastest Setup)

```bash
git clone https://github.com/th3hash/hacking-labs.git
cd hacking-labs/custom-labs/web/01-sql-injection
docker-compose up -d
# That's it. Target is live at http://localhost:8080
```

### Option 4: Online Platforms (Zero Setup)

| Platform | Free? | Best For |
|---|---|---|
| [TryHackMe](https://tryhackme.com) | ✅ Free tier | Absolute beginners, guided paths |
| [HackTheBox](https://hackthebox.com) | ✅ Free tier | Intermediate, realistic machines |
| [PicoCTF](https://picoctf.org) | ✅ Free | CTF challenges, students |
| [OverTheWire](https://overthewire.org) | ✅ Free | Linux skills, no account needed |
| [PortSwigger Academy](https://portswigger.net/web-security) | ✅ Free | Web hacking, best in class |
| [Root-Me](https://root-me.org) | ✅ Free | 500+ challenges, all categories |
| [Blue Team Labs Online](https://blueteamlabs.online) | ✅ Free tier | Defensive/blue team skills |
| [CTFtime](https://ctftime.org) | ✅ Free | Live CTF competition calendar |
| [VulnHub](https://vulnhub.com) | ✅ Free | Offline VM-based practice |
| [CTFLearn](https://ctflearn.com) | ✅ Free | Beginner CTF challenges |

---

## 🗺️ Learning Roadmap

```
ABSOLUTE BEGINNER
      │
      ▼
 🐚 Linux Basics
 └─ OverTheWire: Bandit (Levels 0–15)
      │
      ▼
 🌐 Networking 101
 └─ TCP/IP, DNS, HTTP, Wireshark basics
 └─ TryHackMe: Pre-Security Path
      │
      ▼
 🔍 Recon & Scanning
 └─ custom-labs: network/01-nmap-basics
 └─ TryHackMe: Nmap room
      │
      ▼
 🌐 Web Hacking Fundamentals
 └─ PortSwigger: SQL Injection → XSS → Auth
 └─ TryHackMe: OWASP Top 10 room
 └─ custom-labs: web/01 → web/04
      │
      ▼
 🔐 Password Attacks
 └─ custom-labs: auth/01-hydra-brute
 └─ custom-labs: auth/02-hash-cracking
      │
      ▼
 🐚 Linux Privilege Escalation
 └─ TryHackMe: Linux PrivEsc room
 └─ custom-labs: privesc/04 → privesc/01
      │
      ▼
 🏁 First CTF
 └─ PicoCTF General Skills & Web
 └─ TryHackMe: Pickle Rick, Blue
 └─ CTFLearn beginner challenges
      │
      ▼
 📦 Full Machines (Beginner)
 └─ HackTheBox: Lame, Legacy, Blue
 └─ VulnHub: Kioptrix Level 1, DC: 1
      │
      ▼
 📦 Full Machines (Intermediate)
 └─ HackTheBox: Bashed, Nibbles, Shocker
 └─ VulnHub: Mr-Robot: 1
 └─ TryHackMe: Mr Robot CTF, Jr Pentester Path
      │
      ▼
    INTERMEDIATE ✅
      │
      ▼
 🔵 Specialise: AD / Web / Pwn / RE / Blue Team
      │
      ▼
    ADVANCED 🔥
```

---

## 📖 Useful Resources

### My Content
- 🌐 [hackproofhacks.com](https://hackproofhacks.com) — Writeups, tutorials & articles
- 📺 [YouTube @trickyhash](https://youtube.com/@trickyhash) — Video walkthroughs
- 📸 [Instagram @trickyhash](https://instagram.com/trickyhash) — Tips & quick content
- 🐙 [GitHub @th3hash](https://github.com/th3hash) — All my code & writeups

### Cheat Sheets & References
- [GTFOBins](https://gtfobins.github.io/) — Unix binary abuse for privilege escalation
- [LOLBAS](https://lolbas-project.github.io/) — Windows living-off-the-land binaries
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) — Comprehensive payload reference
- [HackTricks](https://book.hacktricks.xyz/) — Pentesting notes for everything
- [RevShells](https://www.revshells.com/) — Reverse shell one-liner generator
- [CyberChef](https://gchq.github.io/CyberChef/) — Encoding, decoding, decryption tool

### Must-Read
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — The 10 most critical web vulnerabilities
- [ExploitDB](https://www.exploit-db.com/) — Public exploit archive
- [CVEdetails.com](https://cvedetails.com) — CVE vulnerability database
- [Mitre ATT&CK](https://attack.mitre.org/) — Adversary tactics and techniques framework

### Books
- *The Web Application Hacker's Handbook* — Stuttard & Pinto
- *Hacking: The Art of Exploitation* — Jon Erickson
- *Penetration Testing* — Georgia Weidman
- *The Hacker Playbook 3* — Peter Kim

### YouTube Channels
- 📺 [@trickyhash](https://youtube.com/@trickyhash) — That's me! Walkthroughs & labs 😄
- IppSec — HackTheBox machine walkthroughs (legendary)
- John Hammond — CTF & malware analysis
- NetworkChuck — Beginner-friendly networking & hacking
- LiveOverflow — Deep-dive binary exploitation & CTF

---

## 🤝 Contributing

Want to add a writeup, fix something, or contribute a lab? You're welcome!

1. Fork this repository
2. Create a branch: `git checkout -b writeup/platform-machine-name`
3. Add your content with a proper `README.md`
4. Submit a Pull Request with a clear description

**Writeup folder structure:**
```
platform/machine-name/
├── README.md        # Objective, approach, step-by-step solution
├── screenshots/     # Evidence of exploitation
└── files/           # Scripts, payloads, or supporting files
```

**Contribution rules:**
- ✅ Writeups for **retired** HackTheBox machines only
- ✅ CTF writeups allowed after the event ends
- ✅ Educational content only
- ❌ No writeups for currently active HackTheBox machines
- ❌ No malware, live exploits, or illegal content

---

## 🌟 Star This Repo

If this helped you learn something new, **drop a ⭐ star** — it helps others discover the repo!

---

## 📲 Connect With Me

| Platform | Link |
|---|---|
| 🌐 Website | [hackproofhacks.com](https://hackproofhacks.com) |
| 🐙 GitHub | [@th3hash](https://github.com/th3hash) |
| 📺 YouTube | [@trickyhash](https://youtube.com/@trickyhash) |
| 📸 Instagram | [@trickyhash](https://instagram.com/trickyhash) |

> *"The best way to learn hacking is to hack (legally)."* — th3hash

---

<div align="center">
  Made with ❤️ by <a href="https://github.com/th3hash">th3hash</a> &nbsp;·&nbsp;
  <a href="https://hackproofhacks.com">hackproofhacks.com</a> &nbsp;·&nbsp;
  <a href="https://youtube.com/@trickyhash">@trickyhash</a>
</div>
