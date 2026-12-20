# nmap‑cybersecurity‑portofolio

## 🎯 Project Description
This portfolio documents my self‑study journey in cybersecurity and ethical network scanning using Nmap / Zenmap. This project is built to strengthen my portfolio for IT‑major university applications (Ritsumeikan University / Kyoto University) and the MEXT scholarship selection. All scanning activities will be performed only on my own local‑host lab (127.0.0.1) to follow ethical‑hacking principles. I will never scan external IP‑addresses or servers without written permission.

## 🛠️ Tools Used
‑ Nmap (Zenmap GUI) – Network port scanner
‑ Windows Command Prompt / Zenmap terminal output

## 🔍 Scan Information
✅ Scan Target: 127.0.0.1 (Own Lab Environment)
✅ Scan Command: nmap ‑sV 127.0.0.1
✅ Scan Goal: Identify open ports, detect running services & service versions, analyze basic network‑security status

## 📊 Scan Result Summary
✅ Host Status: Host is Up
✅ Open Ports & Services:
1. 135/tcp open ‑ msrpc (Microsoft RPC)
2. 445/tcp open ‑ microsoft‑ds (SMB File Sharing)
3. 5357/tcp open ‑ wsdapi (Windows Web‑Services‑on‑Devices)
✅ Scan Duration: 12,50 seconds

## 🖼️ Screenshot of Nmap Scan
![Nmap Localhost Scan Result]
(https://github.com/pertofolionmap/nmap-cybersecurity-portofolio/raw/main/Cuplikan%20layar%202026-11-17%20205630.png)

## 📚 Learning Outcomes
1. Understand the basic concept of port scanning
2. Learn how to interpret Nmap output, open ports, and service‑version data
3. Understand ethical‑hacking boundaries and cybersecurity legal rules
4. Build analytical thinking required for university‑level IT‑engineering studies

## 🎓 Portfolio Goal
Develop fundamental cybersecurity knowledge to prepare for IT‑major admission and MEXT scholarship requirements
Nmap Scan Phases Lab: Target Enumeration to Version Detection                                                                               ---

                   # 📑 Phase 2 & Phase 3 ‑ Detailed Port Analysis & Security‑Risk Assessment 
                                                                                     
                                                📌 Project Overview
                                                                                                                              
This repository documents my practical lab on understanding the fundamental phases of an Nmap scan, as part of my self-study journey in cybersecurity. The objective of this lab is to demonstrate the step-by-step workflow of Nmap, starting from discovering targets to identifying open ports and running services.

⚠️ Ethical Disclaimer: All scanning activities in this lab were strictly performed on my own local machine (127.0.0.1). No external IP addresses or unauthorized networks were scanned, adhering to ethical hacking principles.                     
🛠️ Tools Used
Nmap (Network Mapper) version 7.993
Windows PowerShell (Command-line interface)
🔬 Lab Execution & Results
Phase 1: Target Enumeration
In this phase, the goal is to identify the target without sending aggressive packets. I used the list scan method to enumerate the localhost IP.

Command executed: nmap -sL -n 127.0.0.1
Explanation: The -sL flag performs a list scan (simply listing targets), and -n disables reverse DNS resolution to speed up the process. This is the most stealthy phase.
(Insert your Phase 1 Screenshot Here)

Phase 2: Host Discovery
Before scanning ports, Nmap checks if the target is actually online.

Command executed: nmap -sn 127.0.0.1
Explanation: The -sn flag tells Nmap to perform a ping scan (host discovery) only, without doing a port scan. The output confirmed that the host is "up" with a latency of 0.00032s.
(Insert your Phase 2 Screenshot Here)

Phase 3: Port Scanning & Version Detection
This is the core phase. I performed a SYN scan to find open ports and combined it with version detection to identify the software running on those ports.

Command executed: nmap -sS -sV 127.0.0.1
Explanation:
-sS: Executes a TCP SYN (half-open) scan for speed and stealth.
-sV: Probes the open ports to determine the application name and version.
Findings:
Port 135/tcp (msrpc): Microsoft Windows RPC.
Port 445/tcp (microsoft-ds): SMB File Sharing (this is a critical port often targeted by attackers, e.g., EternalBlue exploit).
Port 5357/tcp (wsdapi): Web Services on Devices API.
Other open ports: 5906/tcp, 5907/tcp.
Service Info: Nmap accurately detected the OS as Microsoft Windows based on the TCP/IP fingerprints.                                             
*(Insert your Phase 3 Screenshot Here)*https://github.com/pertofolionmap/nmap-cybersecurity-portofolio/blob/main/phases-lab/Cuplikan%20layar%202026-11-18%20110618.png?raw=true

🧠 Learning Outcomes
Understanding the Workflow: I now understand that an Nmap scan is not just a single action, but a sequence of logical phases (Enumeration -> Discovery -> Port Scan -> Version Detection).
Reading the Output: Learned how to interpret the Nmap output, specifically understanding the difference between "open", "closed", and "filtered" states, and identifying high-risk ports like 445 (SMB).
Command Proficiency: Gained practical experience in using essential Nmap flags (-sL, -n, -sn, -sS, -sV) and understanding their impact on the scan results.
Ethical Boundaries: Reinforced the importance of conducting scans only on authorized environments (localhost) to avoid legal consequences.
---                                                                                                                                              
     ### 🔬 Phase 4: OS Detection : In this phase, I used the OS detection flag to perform TCP/IP stack fingerprinting. 
    
                                                                                                           
*(Note: I would like to apologize in advance. The terminal screenshots for these phases are provided below and may appear slightly cropped due to terminal scrolling. However, I have documented the executed commands and their corresponding outputs clearly in the text to ensure full clarity).*🙏
                                                                                                                                                                    
*   **Command executed:** `nmap -O 127.0.0.1`
*   **Result:** Nmap successfully identified the target operating system as **Microsoft Windows 11** (OS CPE: cpe:/o:microsoft:windows_11) with high accuracy (Network Distance: 0 hops).

### 🛡️ Phase 5: Script Scanning (NSE)
The Nmap Scripting Engine (NSE) was used to run default scripts against specific high-risk ports (135 and 445) to gather deeper security insights.

*   **Command executed:** `nmap -sC -p 135,445 127.0.0.1`

**Result & Security Insight:**

| Port | State | Service | Script Output | Security Implication |
| :--- | :--- | :--- | :--- | :--- |
| **135/tcp** | Open | msrpc | *(No specific script output)* | Exposes Microsoft RPC interface. Needs strict firewall rules. |
| **445/tcp** | Open | microsoft-ds | `smb2-security-mode: Message signing enabled and required` | **Good posture.** Prevents SMB relay attacks. The `smb2-time` script also retrieved the system date/time. |

*Conclusion:* The OS detection successfully confirmed the target, and the NSE script proved that the SMB service is securely configured against common MITM attacks.

<details>
  <summary>📸 <b>Click to view Phase 4 & 5 Screenshot</b></summary>
  <br>
  
  ![Phase 4 & 5 Screenshot]([LINK_GAMBAR_SS_KAMU]https://github.com/pertofolionmap/nmap-cybersecurity-portofolio/blob/main/phases-lab/Cuplikan%20layar%202026-11-22%20210544.png?raw=true
  
</details>
                                                                                                                                        ## Phase 6: Safe & Ethical Scanning (Crash-Risk Mitigation)

Based on *Nmap Network Scanning* Chapter 1.4.2 ("Can Port Scanning Crash 
the Target Computer/Networks?"), I practiced low-impact scanning techniques 
to minimize crash risk on fragile devices while staying within ethical 
boundaries. All scans were performed on localhost (127.0.0.1).

### Command 1 — SYN Scan with Polite Timing
**Command executed:**
`nmap -sS -T2 -p 135,445 127.0.0.1`

**Result:**
- Host: `127.0.0.1` (localhost, up, latency 0.00088s)
- Open ports:
  - `135/tcp` — msrpc
  - `445/tcp` — microsoft-ds
- Scan duration: 1.18 seconds

### Command 2 — Lightweight Service Version Detection
**Command executed:**
`nmap -sV --version-light -p 135,445 127.0.0.1`

**Result:**
- `135/tcp` — msrpc — Microsoft Windows RPC
- `445/tcp` — microsoft-ds?
- Service Info OS: Windows
- CPE: `cpe:/o:microsoft:windows`
- Scan duration: 7.35 seconds

### Security Analysis — Phase 6
- `-sS` (SYN scan) is lighter than `-sT` (connect scan), reducing the risk 
  of overwhelming fragile TCP/IP stacks.
- `-T2` (polite timing) slows packet sending, following the book's 
  recommendation to avoid crashing legacy or embedded devices.
- `-p 135,445` limits the scan scope to specific high-risk SMB/RPC ports 
  instead of a full 1–65535 range.
- `--version-light` performs minimal service fingerprinting, avoiding the 
  heavier probes that can crash poorly written applications.
- Target `127.0.0.1` ensures all activity stays inside my own lab, with 
  no unauthorized external scanning.

### Reflection
This phase taught me that ethical scanning is not only about permission, 
but also about minimizing impact on the target. Using `-sS`, `-T2`, 
limited port ranges, and `--version-light` follows the book's mitigation 
guidelines and keeps the scan safe for both my own machine and future 
research environments.

### 📸 Screenshot — Phase 6
![Phase 6 Safe Scanning]https://github.com/pertofolionmap/nmap-cybersecurity-portofolio/blob/main/phases-lab/Cuplikan%20layar%202026-12-19%20193853.png?raw=true

### Command 3 — Host Discovery (Minimal Scan)
**Command executed:**
`nmap -sn 127.0.0.1`

**Result:**
Host `127.0.0.1` is up (localhost); scan completed in 0.13 seconds. 
No port scanning performed — minimal-impact reconnaissance.

### Command 4 — Saving Full Output to File
**Command executed:**
`nmap -sS -sV -p 135,445 127.0.0.1 -oN phase6-output.txt`

**Result:**
- `135/tcp` open — msrpc — Microsoft Windows RPC
- `445/tcp` open — microsoft-ds?
- Service Info OS: Windows; CPE: `cpe:/o:microsoft:windows`
- Scan duration: 6.52 seconds
- Full output saved to `phase6-output.txt`

### Command 5 — Paginated Output (`| more`)
**Command executed:**
`nmap -sS -T2 -p 135,445 127.0.0.1 | more`

**Result:**
- Host `127.0.0.1` up (latency 0.0010s)
- `135/tcp` open — msrpc
- `445/tcp` open — microsoft-ds
- Scan duration: 0.97 seconds
- Output displayed page-by-page; full result fit on one screen.

### Command 6 — Copy Output to Clipboard (`| clip`)
**Command executed:**
`nmap -sS -T2 -p 135,445 127.0.0.1 | clip`

**Result:**
Scan output copied to the system clipboard. No terminal output is 
expected; the result can be pasted into Notepad or documentation 
with `Ctrl+V`.

### 📸 Screenshot — Phase 6 (Commands 3–6)
![Phase 6 Commands 3-6]https://github.com/pertofolionmap/nmap-cybersecurity-portofolio/blob/main/phases-lab/Cuplikan%20layar%202026-12-19%20202815.png?raw=true
                                                                                                                                
  ---

# Theoretical Notes & Ethical Guidelines

## 1. Legal & Ethical Guidelines (Ch. 1.4.1)
Based on *Nmap Network Scanning* Chapter 1.4.1 ("Is Unauthorized Port Scanning a Crime?"):

- Port scanning is not inherently illegal under US federal law, but may violate ISP Acceptable Use Policies (AUP).
- Always obtain **written authorization** before scanning networks you do not own.
- Relevant cases:
  - **Scott Moulton (1999)** — scanned Cherokee County E911 network; civil case dismissed, criminal charges dropped, but costly legal battle.
  - **Finland (2004)** — 17-year-old convicted for scanning a bank.
  - **Israel (2004)** — Avi Mizrahi acquitted for vulnerability scanning Mossad; scanning viewed as public good when non-malicious.
- Practical suggestions:
  - Always have a legitimate reason for scanning.
  - Never scan from work/school ISP; use personal/home connection.
  - Port scans are rarely prosecuted alone; intent and follow-up actions matter.
  - Legal test target: `scanme.nmap.org` (Nmap scans only, max ~12 scans/day, no exploits/DoS).

## 2. Crash Risk & Mitigation (Ch. 1.4.2)
Based on *Nmap Network Scanning* Chapter 1.4.2 ("Can Port Scanning Crash the Target Computer/Networks?"):

- Nmap does not intentionally crash targets; it slows down on dropped packets.
- Crashes are rare and usually involve unstable legacy devices or buggy TCP/IP stacks.
- Mitigation:
  - `-sS` (SYN scan) — handled in kernel space, less likely to crash user-mode apps.
  - Avoid `-sV` and `-O` on sensitive hosts.
  - Use `-T2`/`-T1`/`-T0` for fragile devices (slow, last resort).
  - Limit ports/hosts scanned to reduce state-table exhaustion.

## 3. Nmap Copyright & History (Ch. 1.4.3 & 1.5)
- Nmap is open source (GPL), but name/logo/documentation are protected.
- Commercial products bundling Nmap must respect license (Section 15.19 Legal Notices).
- First released September 1, 1997 by Fyodor (Gordon Lyon) in *Phrack Magazine Issue 51*.
- December 12, 1998: Nmap 2.00 released with OS detection.
- Related tools: Nessus, Wireshark, Snort, Netcat, tcpdump, John the Ripper.

  ### Nmap Development Timeline (1999–2008) — Key Milestones

- **1999** — Nmap 2.11BETA1: first graphical interface (NmapFE).
- **2000** — Nmap 2.50: timing modes (`-T`), SunRPC scanning, Window/ACK scan; Nmap 2.54BETA16: first official Windows build.
- **2001** — Nmap 2.54BETA26: IP ID idle scan (`-sI`).
- **2002** — Nmap 3.00: Mac OS X support, XML output, uptime detection; converted to C++, IPv6 support.
- **2003** — Nmap featured in *The Matrix Reloaded*; service/version detection (`-sV`) introduced (Nmap 3.45).
- **2004** — Nmap 3.50; SCO banned from redistributing Nmap for GPL violation; Nmap 3.70: rewritten scanning engine (`ultra_scan`).
- **2005** — Google Summer of Code sponsorship; raw Ethernet frame support, ARP scan (`-PR`), MAC spoofing (Nmap 3.90).
- **2006** — Nmap 4.00 (runtime interaction, Windows installer); 2nd-gen OS detection (4.20ALPHA1); Nmap Scripting Engine (NSE) released (4.21ALPHA1); SVN repository opened.
- **2007** — Nmap 4.50 (10th anniversary); Umit GUI renamed to Zenmap; Nmap 4.65: 41 NSE scripts, 1,307 OS fingerprints, 4,706 version signatures.
- **2008** — Nmap 4.75: Zenmap network topology & scan aggregation.

### Future Direction (as of the book)
- Focus on stability and usability of Zenmap and NSE.
- Possible built-in web scanning support (URL-based).
- Continued secret development of new features (OS detection, version scanning).
                                                                                                                            
### Command 1 — Locating Nmap Executable
**Command executed:**
`where.exe nmap`

**Result:**
`C:\Program Files (x86)\Nmap\nmap.exe`

**Analysis:**
Confirms Nmap is registered in the Windows PATH and can be executed from any working directory.

### Command 2 — Reviewing CLI Options (`nmap --help`)

**Command executed:**
`nmap --help`

**Result:**
Displays the full command-line help page for Nmap 7.99, organized by option categories.

The output is divided into four screenshots:

- **Screenshot 1** — Target Specification, Host Discovery, Scan Techniques: covers target input formats (hostnames, IPs, CIDR, ranges, `-iL`), host discovery (`-sn`, `-Pn`, `-PS/PA/PU/PY`, `-PE/PP/PM`, `-PO`, `--traceroute`), and scan techniques (`-sS`, `-sT`, `-sA`, `-sW`, `-sM`, `-sU`, `-sN`, `-sF`, `-sX`, `-sI`, `-sY`, `-sZ`, `-sO`, `-b`).
- **Screenshot 2** — Port Specification, Service Detection, Script Scan, OS Detection, Timing: covers port selection (`-p`, `-F`, `--top-ports`, `--port-ratio`), service/version detection (`-sV`, `--version-light`, `--version-all`), NSE script scan (`-sC`, `--script`), OS detection (`-O`, `--osscan-limit`, `--osscan-guess`), and timing/performance (`-T0-5`, `--min-hostgroup`, `--max-parallelism`).
- **Screenshot 3** — Timing/Performance, Firewall/IDS Evasion, Output: covers timing fine-tuning (`--min-rtt-timeout`, `--max-retries`, `--scan-delay`, `--min-rate`, `--max-rate`), firewall/IDS evasion (`-f`, `-D`, `-S`, `-e`, `-g`, `--proxies`, `--data`, `--ttl`, `--spoof-mac`, `--badsum`), and output formats (`-oN`, `-oX`, `-oS`, `-oG`, `-oA`, `-v`, `-d`, `--reason`, `--open`, `--packet-trace`, `--iflist`, `--append-output`, `--resume`, `--stylesheet`).
- **Screenshot 4** — Misc & Examples: covers miscellaneous options (`-6`, `-A`, `--datadir`, `--send-eth/--send-ip`, `--privileged`, `--unprivileged`, `-V`, `-h`) and example invocations (`nmap -v -A scanme.nmap.org`, `nmap -v -sn 192.168.0.0/16 10.0.0.0/8`, `nmap -v -iR 10000 -Pn -p 80`).

**Analysis:**
This confirms Nmap's command-line nature (Ch. 2.1.2). The help page shows that Nmap options are grouped by function—target specification, host discovery, scan techniques, port specification, service/version detection, script scanning, OS detection, timing, evasion, and output. Understanding these categories is essential before moving to Chapter 3 (host discovery and port scanning), and confirms that my earlier Phase 4–6 commands (`-O`, `-sC`, `-sS`, `-T2`, `-sn`, `-oN`) match the official option groups.

**Reflection:**
Reviewing the help output helped me map each option I used in previous phases to its category. It also reinforced why CLI is preferred for reproducible and scriptable scanning.

**Screenshots:**

**Screenshot 1 — Target Specification, Host Discovery, Scan Techniques**
![Chapter 2 Help 1]  https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/6a99770e2bfbe6732fd4337a220e5eb1f7337076/phases-lab/Cuplikan%20layar%202026-12-20%20154704.png                                                                                                                             
**Screenshot 2 — Port Specification, Service Detection, Script Scan, OS Detection, Timing**
![Chapter 2 Help 2] https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/3f3d1a458ff569cb28a4c85281ae32723eb0d98a/phases-lab/Cuplikan%20layar%202026-12-20%20154733.png                                                                                                                              
**Screenshot 3 — Timing/Performance, Firewall/IDS Evasion, Output**
![Chapter 2 Help 3]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/95d90cc516a7d694f2b2545dae70f3fa1f5b6a5e/phases-lab/Cuplikan%20layar%202026-12-20%20154825.png

**Screenshot 4 — Misc & Examples**
![Chapter 2 Help 4]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/d7c6f5f259bfdbe48ed29831737f94110245b0d5/phases-lab/Cuplikan%20layar%202026-12-20%20154953.png

### Windows Execution, PATH, Packet Driver & Removal Check

**Commands executed:**
```powershell
$env:Path -split ";" | Select-String "Nmap"
Get-Service npcap,npf -ErrorAction SilentlyContinue | Select-Object Name,Status
nmap -V
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" | ? {$_.DisplayName -like "*Nmap*"} | Select DisplayName,DisplayVersion,UninstallString
```

**Result:**
- **PATH check:** `C:\Program Files (x86)\Nmap` is listed in the Windows PATH.
- **Packet driver:** `npcap` service status is `Running`.
- **Version:** `Nmap version 7.993 ( https://nmap.org )`, Platform: `i686-pc-windows-windows`, compiled with libpcap, OpenSSL, libssh2, libz, libpcre, Npcap, libdnet, IPv6.
- **Uninstall entry:** No output returned from the registry query.

**Analysis:**
- Nmap is registered in the Windows PATH, allowing the `nmap` command to be executed from any working directory without manually navigating to the installation folder.
- The `npcap` service is installed and running, confirming that the packet capture driver required for Nmap's scanning capabilities is available on the system.
- The installed version is Nmap 7.993, built with libpcap, OpenSSL, libssh2, libz, libpcre, Npcap, libdnet, and IPv6 support. Knowing the exact version and build libraries is important for reproducibility and for matching documentation or source packages during maintenance.
- The registry uninstall query returned no output. This is not an error; the installer may register the uninstall entry under a different registry path (such as `WOW6432Node`) or use an MSI-based registration. On Windows, removal remains available through Control Panel → Add or Remove Programs.

**Reflection:**
These read-only verification steps confirm that the local Windows environment is properly configured for network scanning: Nmap is accessible via PATH, the required packet capture driver is active, and the installed version is identifiable. The empty uninstall registry result also demonstrated that Windows installers do not all register in the same location, reinforcing the importance of checking the official removal method through the operating system's application management interface.

**Screenshot:**
![Windows Execution, PATH and Driver Check]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/2ce707196eae68e65b495f6a6e326fa9c39724b4/phases-lab/Cuplikan%20layar%202026-12-20%20164622.png

### Phase 7: Host Discovery & Target Specification

**Commands executed:**
```powershell
nmap -sL -n 127.0.0.0/30
nmap -sn 127.0.0.0/30
nmap -sn 127.0.0.0/30 --exclude 127.0.0.2
```

**Result:**
- `nmap -sL -n 127.0.0.0/30` — lists 4 IP addresses (`127.0.0.0`–`127.0.0.3`), reports 4 IP addresses (0 hosts up), scanned in 0.01 seconds.
- `nmap -sn 127.0.0.0/30` — reports all 4 loopback hosts are up (`127.0.0.0`, `127.0.0.1`, `127.0.0.2`, `127.0.0.3`), scanned in 0.66 seconds.
- `nmap -sn 127.0.0.0/30 --exclude 127.0.0.2` — reports 3 hosts up (excluding `127.0.0.2`), scanned in 0.64 seconds.

**Analysis:**
- List scan (`-sL`) enumerates targets without sending any probes, confirming the `/30` block contains four addresses. `-n` disables reverse DNS resolution for clean, fast output.
- Host discovery (`-sn`) performs ping scan only—no port scanning—and shows that all loopback addresses respond as up.
- `--exclude 127.0.0.2` successfully skips the specified host, reducing the discovered set from 4 to 3 hosts.
- All targets are loopback addresses (`127.0.0.0/30`), fully authorized within the local lab environment.

**Reflection:**
This phase demonstrates how target specification affects scanning scope. A list scan previews the targets safely, CIDR notation defines a compact address block, and `--exclude` protects specific hosts from being touched. These controls are essential for authorized, low-impact reconnaissance.

**Screenshot:**
![Phase 7 Host Discovery]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/178cbb2bad4311ed19c32a9f65f18d14a7e7d1b0/phases-lab/Cuplikan%20layar%202026-12-20%20171955.png

### Phase 7: Host Discovery Controls & Scan Behaviour Comparison

**Commands executed:**
```powershell
"127.0.0.1`n127.0.0.2" | Out-File -Encoding ascii targets.txt; nmap -sn -iL targets.txt
nmap -Pn -p 135,445 127.0.0.1
nmap -sn 127.0.0.1
nmap -p 135,445 127.0.0.1
```

**Result:**
- `targets.txt` created with `127.0.0.1` and `127.0.0.2`; `nmap -sn -iL targets.txt` — 2 IP addresses (2 hosts up) in 0.69 seconds: `127.0.0.1` (localhost) and `127.0.0.2`.
- `nmap -Pn -p 135,445 127.0.0.1` — host is up (0.0010s latency); `135/tcp` open (msrpc), `445/tcp` open (microsoft-ds); 1 host up scanned in 0.21 seconds.
- `nmap -sn 127.0.0.1` — host is up; 1 host up scanned in 0.14 seconds (host discovery only, no port scan).
- `nmap -p 135,445 127.0.0.1` — host is up (0.00088s latency); `135/tcp` open (msrpc), `445/tcp` open (microsoft-ds); 1 host up scanned in 0.20 seconds.

**Analysis:**
- `-iL` reads targets from a file. The file was generated with `Out-File`, and `nmap -sn -iL targets.txt` confirmed both loopback hosts are up.
- `-Pn` skips host discovery and immediately scans the specified ports; the target responded as up because it is localhost.
- `-sn` performs host discovery only—no port scanning—confirming the target is up in 0.14 seconds.
- Running `-p` without `-sn`/`-Pn` still performs host discovery first, then scans only the specified ports.
- All targets are loopback addresses, fully authorized within the local lab environment.

**Reflection:**
This set of commands clarified how Nmap decides whether to perform host discovery before scanning. It also showed the importance of verifying file paths for `-iL` and how port selection (`-p`) interacts with host discovery options.

**Screenshot:**
![Phase 7 Host Discovery Part 2]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/0619c38e0500fa4c9831b053bf4c83e3d70d4c2a/phases-lab/Cuplikan%20layar%202026-12-20%20173620.png

### Phase 8: Host Discovery Probes (UDP, ICMP, IP Protocol & Range Specification)

**Commands executed:**
```powershell
nmap -sL -n 127.0.0.1-3
nmap -sn "-PU53,161" 127.0.0.1
nmap -sn -PE 127.0.0.1
nmap -sn -PP 127.0.0.1
nmap -sn -PM 127.0.0.1
nmap -sn "-PO1,2,4" 127.0.0.1
```

**Result:**
- `nmap -sL -n 127.0.0.1-3` — lists 3 IP addresses (`127.0.0.1`–`127.0.0.3`), 0 hosts up, scanned in 0.01 seconds.
- `nmap -sn "-PU53,161" 127.0.0.1` — host is up; scanned in 0.15 seconds.
- `nmap -sn -PE 127.0.0.1` — host is up; scanned in 0.14 seconds.
- `nmap -sn -PP 127.0.0.1` — host is up; scanned in 0.14 seconds.
- `nmap -sn -PM 127.0.0.1` — host is up; scanned in 0.13 seconds.
- `nmap -sn "-PO1,2,4" 127.0.0.1` — host is up; scanned in 0.14 seconds.

**Analysis:**
- `-sL -n 127.0.0.1-3` uses octet range notation without sending probes; `-n` disables DNS resolution.
- `-PU53,161` sends UDP probes to ports 53 and 161; the loopback host responded as up.
- `-PE` sends an ICMP echo request (standard ping) and confirms the host is up.
- `-PP` (ICMP timestamp) and `-PM` (ICMP address mask) are alternative ICMP probe types that also confirmed the host is up.
- `-PO1,2,4` sends IP protocol pings (ICMP=1, IGMP=2, IP-in-IP=4) and still detected the host as up.
- The double quotes around arguments containing commas (`-PU53,161`, `-PO1,2,4`) are required in PowerShell so the comma is not parsed as a PowerShell parameter separator.
- All targets are loopback addresses, fully authorized within the local lab.

**Reflection:**
This phase showed that host discovery is not limited to ICMP echo—Nmap can probe via UDP, alternate ICMP types, and raw IP protocols. Each probe type confirms the same loopback host here, but in real networks different probes behave differently depending on firewall rules.

**Screenshot:**
![Phase 8 Host Discovery Probes Part 1]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/32aad517303279bf9d81bb67d301d521eb12beea/phases-lab/Cuplikan%20layar%202026-12-20%20180211.png

### Phase 8: Host Discovery Probes — Part 2 (ARP, Verbose Reason, Packet Trace & Combined Probes)

**Commands executed:**
```powershell
nmap -sn -PR 127.0.0.1
nmap -sn -v --reason 127.0.0.1
nmap -sn --packet-trace 127.0.0.1
nmap -sn "-PS21,22,23,25,80,113,31339" "-PA80,113,443,10042" "-PU53,161" 127.0.0.1
```

**Result:**
- `nmap -sn -PR 127.0.0.1` — host is up; scanned in 0.14 seconds.
- `nmap -sn -v --reason 127.0.0.1` — host is up, received localhost-response; raw packets sent: 0 (0B), received: 0 (0B); scanned in 0.14 seconds.
- `nmap -sn --packet-trace 127.0.0.1` — host is up; scanned in 0.14 seconds.
- `nmap -sn "-PS21,22,23,25,80,113,31339" "-PA80,113,443,10042" "-PU53,161" 127.0.0.1` — host is up; scanned in 0.14 seconds.

**Analysis:**
- `-PR` performs an ARP scan. On loopback it still reports the host as up; on a local Ethernet LAN, ARP is the default and most reliable discovery method.
- `-v --reason` adds verbose output and explains why the host is considered up (`received localhost-response`). Raw packets 0/0 confirms that Nmap did not need to send raw packets for loopback discovery.
- `--packet-trace` shows packet-level details when needed; on loopback the response is immediate.
- The combined probe command sends TCP SYN probes (`-PS`) to ports 21,22,23,25,80,113,31339, TCP ACK probes (`-PA`) to 80,113,443,10042, and UDP probes (`-PU`) to 53,161—following the strategy of combining diverse probes to maximize host detection.
- Double quotes around comma-separated arguments are required in PowerShell to prevent the comma from being parsed as a PowerShell separator.
- All targets are loopback addresses, fully authorized within the local lab.

**Reflection:**
This phase demonstrated how ARP, verbose reasoning, packet tracing, and combined TCP/UDP probes work together in host discovery. On localhost all probes confirm the host is up, but the real value is understanding how each probe type behaves differently behind firewalls and how combining probes improves detection reliability.

**Screenshot:**
![Phase 8 Host Discovery Probes Part 2]https://raw.githubusercontent.com/pertofolionmap/nmap-cybersecurity-portofolio/2acace62114034217a17f2df246cadbb0551450e/phases-lab/Cuplikan%20layar%202026-12-20%20181921.png
