# EternalBlue (MS17-010) — Exploitation & Analysis

**Cybersecurity Lab | TryHackMe – Blue Room**

A hands-on cybersecurity project focused on vulnerability assessment, controlled exploitation, SMB traffic analysis, detection engineering, and remediation of the EternalBlue vulnerability.

---

## 1. Project Overview

EternalBlue is a Windows SMB vulnerability addressed by Microsoft's MS17-010 security update. This project explores the security risks associated with SMBv1 and demonstrates how the vulnerability can be investigated in an authorized practice environment.

The practical combines offensive security techniques with defensive analysis to understand the attack process and identify effective security measures.

## 2. Objectives

- Identify exposed services using Nmap.
- Assess the target for MS17-010.
- Perform controlled exploitation using Metasploit.
- Examine post-exploitation access and privilege context.
- Analyze SMB traffic using Wireshark.
- Develop a basic Suricata detection rule.
- Document remediation and verification strategies.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and vulnerability assessment |
| Metasploit | Controlled exploitation |
| Wireshark | SMB traffic analysis |
| Suricata | Network detection rule development |

## 4. Practical Activities

### A. Reconnaissance & Vulnerability Assessment
Identified exposed Windows services, including SMB on TCP port 445. Nmap's MS17-010 vulnerability script reported the target as vulnerable.

### B. Exploitation & Post-Exploitation
Used Metasploit in the assigned lab environment to successfully establish a Meterpreter session. Examined process information and demonstrated access to a high-privilege Windows process running as `NT AUTHORITY\SYSTEM`.

### C. Network Traffic Analysis
Analyzed SMB and SMB2 negotiation, session setup, IPC$ activity, and NT Transaction packets using Wireshark.

### D. Detection Engineering
Developed a proposed Suricata rule to alert on SMBv1 NT Transaction activity and considered potential false-positive scenarios.

### E. Remediation Planning
Documented security measures including MS17-010 patching, disabling SMBv1 where unnecessary, and restricting TCP port 445 to trusted networks.

## 5. Key Learnings

- Understanding SMBv1 security risks.
- Performing network reconnaissance and vulnerability assessment.
- Understanding the impact of successful exploitation.
- Identifying suspicious SMB network activity.
- Developing basic intrusion detection logic.
- Applying vulnerability remediation and verification practices.

## 6. Project Report

The accompanying report contains detailed methodology, screenshots, vulnerability assessment results, exploitation evidence, Wireshark analysis, the proposed Suricata rule, and remediation recommendations.

## 7. Disclaimer

All activities were conducted within the authorized TryHackMe practice environment for educational purposes.

No unauthorized systems or networks were tested.

---

**Platform:** TryHackMe  
**Room:** Blue  
**Focus Areas:** Ethical Hacking | Vulnerability Assessment | Network Security | Detection Engineering | Remediation
