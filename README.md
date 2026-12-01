 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071B2D,50:073B50,100:087E8B&height=180&section=header&text=MUHAMMAD%20ZUBAIR&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=CYBERSECURITY%20%7C%20SOC%20%7C%20BLUE%20TEAM%20%7C%20DFIR&descSize=14&descAlignY=62&descColor=8FE3E0" width="100%"/>

### Cybersecurity Student | SOC Analyst Intern | Blue Team

**Understand. Detect. Investigate. Defend.**

[![GitHub](https://img.shields.io/badge/GitHub-phantomroot0x-102A43?style=flat-square&logo=github)](https://github.com/phantomroot0x)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/muhammad-zubair-a30395309)
[![Profile Views](https://komarev.com/ghpvc/?username=phantomroot0x&color=087E8B&style=flat-square)](https://github.com/phantomroot0x)

</div>

---

## `01 // ABOUT ME`

```bash
┌──(phantomroot0x㉿kali)-[~]
└─$ whoami

Muhammad Zubair
```

I'm a **Computer Science student at the University of Buner** with a strong interest in cybersecurity, particularly Security Operations (SOC), Blue Team engineering, Network Security, and Digital Forensics and Incident Response (DFIR).

I develop my skills through practical security labs, investigation exercises, technical projects, and continuous learning.

My primary interest is understanding how security events are detected, correlated, investigated, and handled in real-world environments.

**Current Professional Focus:**

- Security Operations Center (SOC)
- SIEM Monitoring and Alert Investigation
- Network Security Monitoring
- Malware Analysis and DFIR
- Threat Intelligence
- Security Automation with Python

---

## `02 // TECHNICAL FOCUS`

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ SOC & BLUE TEAM

- Security Monitoring
- Alert Investigation
- Threat Detection
- Incident Response
- SIEM Operations

</td>
<td width="50%" valign="top">

### 🌐 NETWORK SECURITY

- Network Traffic Analysis
- IDS / IPS
- DNS / HTTP / TLS Analysis
- PCAP Investigation
- Network Event Correlation

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦠 MALWARE ANALYSIS

- Static Analysis
- PE Investigation
- File Hashing
- Entropy Analysis
- Threat Intelligence

</td>
<td width="50%" valign="top">

### 🔎 DFIR

- Evidence Collection
- IOC Extraction
- Incident Investigation
- Technical Documentation
- Investigation Methodology

</td>
</tr>
</table>

---

## `03 // FEATURED PROJECTS`

---

### 01. 🛡️ Wazuh SOC Detection & Monitoring Lab

**Project:** Personal SOC Monitoring & Detection Engineering Lab  
**Repository:** [soc-lab](https://github.com/phantomroot0x/Virtual-Lab-Setup-Security-Monitoring-Fundamental-Wazuh-Rules-Decoders)

Built a virtual SOC monitoring environment using Wazuh SIEM, Kali Linux, and VirtualBox to practice endpoint monitoring, security-event investigation, and custom detection engineering.

**Key Implementations:**

- Deployed Wazuh Manager, Indexer, and Dashboard
- Integrated Kali Linux as a monitored Wazuh Agent
- Validated endpoint-to-manager communication
- Generated and investigated authentication-failure events
- Tested File Integrity Monitoring (FIM)
- Performed Nmap reconnaissance and analyzed monitoring visibility
- Developed a custom Wazuh decoder and detection rule
- Mapped failed-login detection to MITRE ATT&CK T1110
- Validated detection logic using `wazuh-logtest`
- Verified live alerts in the Wazuh Dashboard
- Created saved searches and security visualizations
- Configured read-only SOC Analyst access using RBAC

**Technology Stack:** Wazuh | Kali Linux | VirtualBox | Linux | Nmap | XML | MITRE ATT&CK | RBAC

**Focus:** SIEM Deployment | Endpoint Monitoring | Detection Engineering | Log Analysis | SOC Operations

---

### 02. 🦠 Windows Malware Analysis & Incident Response

**Repository:** [windows-malware-analysis-ir](https://github.com/phantomroot0x/windows-malware-analysis-ir)

A practical malware investigation project focused on examining suspicious Windows PE executables through static analysis and threat intelligence enrichment.

**Investigation Activities:**

- PE structure and metadata analysis
- File hashing and identification
- String extraction and investigation
- Section and overlay entropy analysis
- Digital signature verification
- VirusTotal intelligence enrichment
- MalwareBazaar sample investigation
- IOC extraction and documentation
- Incident response methodology

**Tools:** PEStudio, Detect It Easy, TrID, Strings, CertUtil, VirusTotal, MalwareBazaar.

[![Explore Repository](https://img.shields.io/badge/EXPLORE%20PROJECT-087E8B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/phantomroot0x/windows-malware-analysis-ir)

---

### 03. 🛡️ Suricata + Zeek Network Security Monitoring

**Repository:** [suricata-zeek-network-security-monitoring](https://github.com/phantomroot0x/suricata-zeek-network-security-monitoring)

A hands-on Network Security Monitoring lab combining Suricata IDS/IPS and Zeek to investigate network traffic and identify suspicious activities.

**Implemented Activities:**

- Suricata IDS/IPS deployment
- Emerging Threats rule management
- Custom detection rule development
- TLS-SNI detection
- NFQUEUE-based IPS testing
- `fast.log` investigation
- `eve.json` event analysis
- Zeek HTTP analysis
- DNS and TLS traffic investigation
- PCAP analysis
- Nmap traffic investigation
- Suricata and Zeek event correlation

**Tools:** Suricata, Zeek, Wireshark, Nmap, Linux.

[![Explore Repository](https://img.shields.io/badge/EXPLORE%20PROJECT-087E8B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/phantomroot0x/suricata-zeek-network-security-monitoring)

---

### 04. 🔍 IBM QRadar Manual Offense & Log Analysis

**Project:** Week 6 — SOC Analyst Training  
**Repository:** [qradar-manual-offense-analysis](https://github.com/phantomroot0x/qradar-manual-offense-analysis)

A scenario-based SIEM investigation exercise focused on manually analyzing IBM QRadar offenses, correlating security events, and assessing potential threats.

**Investigation Scenarios:**

- Repeated authentication failures followed by a successful login
- Low-and-slow Command and Control (C2) beaconing
- Sequential port scanning followed by SQL injection attempts
- High-entropy DNS queries indicating suspected DNS tunneling

**Analytical Activities:**

- Applied a five-question investigation methodology
- Reconstructed event timelines
- Correlated events, source IPs, and destination entities
- Mapped observed behaviors to MITRE ATT&CK
- Classified incidents and assessed investigation confidence
- Identified missing telemetry and evidence gaps
- Developed incident response recommendations
- Prepared Tier-2 escalation documentation

**Focus:** IBM QRadar | SIEM Offense Analysis | Log Investigation | MITRE ATT&CK | Incident Triage

*This project uses sample offense scenarios for analytical training. It demonstrates manual investigation methodology rather than a live or production QRadar deployment.*

---

### 05. 🔐 PhishGuard

**Repository:** [phishguard](https://github.com/phantomroot0x/phishguard)

A Python-based phishing analysis project designed to evaluate suspicious messages and URLs using sender information, suspicious keywords, URL characteristics, and risk scoring.

**Key Concepts:**

- Phishing indicators
- Suspicious URL analysis
- Sender analysis
- Keyword-based detection
- Risk scoring
- Basic security automation

[![Explore Repository](https://img.shields.io/badge/EXPLORE%20PROJECT-087E8B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/phantomroot0x/phishguard)

---

### 06. 🔑 Password Strength Checker

**Repository:** [password-strength-checker](https://github.com/phantomroot0x/password-strength-checker)

A Python security utility that evaluates password strength through entropy calculations, password length, and character diversity.

**Key Concepts:**

- Password entropy
- Character diversity
- Strength evaluation
- Python CLI development
- Basic cryptographic concepts

[![Explore Repository](https://img.shields.io/badge/EXPLORE%20PROJECT-087E8B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/phantomroot0x/password-strength-checker)

---


## `05 // TECHNICAL ARSENAL`

### 💻 Programming & Development

![Python](https://img.shields.io/badge/Python-183A52?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-183A52?style=flat-square&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-183A52?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-183A52?style=flat-square&logo=github&logoColor=white)

### 🐧 Operating Systems

![Kali Linux](https://img.shields.io/badge/Kali_Linux-183A52?style=flat-square&logo=kalilinux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-183A52?style=flat-square&logo=linux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-183A52?style=flat-square&logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-183A52?style=flat-square&logo=windows&logoColor=white)

### 🛡️ Security Tools

![Wazuh](https://img.shields.io/badge/Wazuh-183A52?style=flat-square)
![IBM QRadar](https://img.shields.io/badge/IBM_QRadar-183A52?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-183A52?style=flat-square)
![Zeek](https://img.shields.io/badge/Zeek-183A52?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-183A52?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-183A52?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-183A52?style=flat-square)
![Metasploit](https://img.shields.io/badge/Metasploit-183A52?style=flat-square)

### 🧠 Security Concepts

![TCP/IP](https://img.shields.io/badge/TCP%2FIP-183A52?style=flat-square)
![DNS](https://img.shields.io/badge/DNS-183A52?style=flat-square)
![HTTP/HTTPS](https://img.shields.io/badge/HTTP%2FHTTPS-183A52?style=flat-square)
![TLS](https://img.shields.io/badge/TLS-183A52?style=flat-square)
![PCAP](https://img.shields.io/badge/PCAP_Analysis-183A52?style=flat-square)
![IDS/IPS](https://img.shields.io/badge/IDS%2FIPS-183A52?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-183A52?style=flat-square)
![IOC Analysis](https://img.shields.io/badge/IOC_Analysis-183A52?style=flat-square)

---

## `06 // CERTIFICATIONS & TRAINING`

| Credential / Training | Organization |
|:---|:---|
| ISO/IEC 27001 Information Security Associate™ | SkillFront |
| Google Foundations of Cybersecurity | Coursera |
| Ethical Hacking Training | Zynex Solutions |
| SOC Training | Secure Dev Labs |
| SOC Internship Program — Batch III | Secure Dev Labs |

**Credential Verification:**

- [ISO/IEC 27001 — SkillFront Badge](https://www.skillfront.com/Badges/07151420182791)
- [Google Cybersecurity — Coursera Certificate](https://www.coursera.org/account/accomplishments/verify/ZIT667WM1XEN)

---

## `07 // PROFESSIONAL EXPERIENCE`

### 🏢 SOC INTERN — SECURE DEV LABS

**Duration:** One Month

Completed a SOC internship involving practical security operations training and cybersecurity fundamentals.

**Areas of Exposure:**

- SOC operations fundamentals
- Security monitoring concepts
- Threat detection
- Security event investigation
- SIEM fundamentals

[View Internship Completion Letter](https://lnkd.in/p/dhGmchiH)

---

## `08 // HANDS-ON CYBERSECURITY LABS`

### ⚔️ HACK THE BOX

**Machine:** CAP — Completed

Practical experience involving:

- Nmap enumeration
- PCAP analysis
- Credential reuse investigation
- Linux privilege escalation
- Linux `cap_setuid` capability exploitation

[View HTB Achievement](https://labs.hackthebox.com/achievement/machine/3046138/351)

### 🔎 TRYHACKME

| Room | Achievement |
|:---|:---|
| Defensive Security Intro | [View Room](https://tryhackme.com/room/defensivesecurityintroexp) |
| Junior Security Analyst Intro | [View Room](https://tryhackme.com/room/jrsecanalystintrouxo) |

---

## `09 // CURRENT DEVELOPMENT`

I'm currently focusing on strengthening my practical SOC skills and developing security automation capabilities.

| Project / Learning Area | Domain | Status |
|:---|:---|:---:|
| Windows Malware Analysis & IR | Malware / DFIR | Completed |
| Suricata + Zeek NSM | Network Security | Completed |
| QRadar Manual Offense Analysis | SIEM / SOC | Completed |
| Wazuh Detection & Enrichment Pipeline | SOC Automation | Developing |
| Threat Intelligence Analysis | CTI | Developing |
| Web Security Labs | Application Security | Developing |
| Linux Malware Analysis | Malware / DFIR | Planned |

**Learning Approach:**

`LEARN → BUILD → TEST → INVESTIGATE → DOCUMENT → IMPROVE`

---

## `10 // GITHUB ACTIVITY`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=phantomroot0x&show_icons=true&hide_border=true&bg_color=071B2D&title_color=42D6C5&icon_color=42D6C5&text_color=D6E5F0" height="165"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=phantomroot0x&layout=compact&hide_border=true&bg_color=071B2D&title_color=42D6C5&text_color=D6E5F0" height="165"/>

<img src="https://streak-stats.demolab.com?user=phantomroot0x&hide_border=true&background=071B2D&ring=42D6C5&fire=42D6C5&currStreakLabel=42D6C5&sideLabels=D6E5F0&dates=D6E5F0" width="80%"/>

</div>

---

## `11 // CONNECT`

<div align="center">

**Interested in cybersecurity, SOC operations, Blue Team engineering, and technical collaboration.**

[![GitHub](https://img.shields.io/badge/GitHub-phantomroot0x-102A43?style=for-the-badge&logo=github)](https://github.com/phantomroot0x)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/muhammad-zubair-a30395309)

[![Email](https://img.shields.io/badge/Email-Contact-183A52?style=for-the-badge&logo=gmail)](mailto:phantomroot0x@gmail.com)

<br>

**PHANTOMROOT0X**

*Understand. Detect. Investigate. Defend.*

`[ SYSTEM STATUS: CONTINUOUSLY LEARNING ]`

</div>
