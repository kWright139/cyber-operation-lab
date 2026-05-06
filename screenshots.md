# Screenshot Guide

This file lists the screenshots included in the project and explains why each one matters.

---

## Reconnaissance

### Nmap Scan Results

During the reconnaissance phase, Nmap was used to enumerate hosts and identify exposed services across the target network.

The screenshot below shows the Nmap scan results identifying open ports and running services within the target subnet. This information was used to guide vulnerability analysis.

![Nmap Scan](screenshots/recon/recon-nmap-subnet-scan.png)

## CVE Mapping

After identifying services, vulnerability research was conducted to map exposed software to known CVEs and assess risk using CVSS scoring.

The screenshot below shows the mapping of identified services to known vulnerabilities using CPE, CVE, and CVSS scoring.

![CVE Mapping](screenshots/recon/recon-cve-mapping.png)

**Why it matters:**
Shows how identified services were mapped to known vulnerabilities, enabling prioritized targeting and risk assessment.

---

## Initial Access

### Linux Access

After identifying a vulnerable service, exploitation was performed to gain access to the Linux target system.

The screenshot below shows successful command execution on the Linux system, confirming initial access.

![Linux Access](screenshots/access/access-linux-shell.png)

**Why it matters:**
Shows verified access to the Linux target.

---

### Windows Exploitation (Meterpreter Access)

After identifying the SMB vulnerability, exploitation was performed using Metasploit to gain access to the Windows system.

The screenshot below shows a successful Meterpreter session on the Windows target, with SYSTEM-level privileges verified using system commands.

![Windows Meterpreter](screenshots/access/access-windows-meterpreter.png)

**Why it matters:**
Shows verified SYSTEM-level access on the Windows target.

---

## Defense Evasion

### Linux Defense Evasion

After gaining access, steps were taken to reduce forensic artifacts on the Linux system.

The screenshot below demonstrates command history clearing, representing an attempt to remove traces of attacker activity.

![Linux Evasion](screenshots/evasion/evasion-linux-history-clearing.png)

---

### Windows Defense Evasion

Following exploitation, log clearing techniques were used to reduce visibility of malicious activity on the Windows system.

The screenshot below shows Windows event log clearing, demonstrating an attacker technique used to remove indicators of compromise.

![Windows Log Clearing](screenshots/evasion/evasion-windows-log-clearing.png)

**Why it matters:**
Shows understanding of attacker anti-forensic techniques and how evidence can be intentionally removed to evade detection.

---

## Persistence

### Linux Persistence (Cron Job)

After initial access was established, persistence mechanisms were configured to maintain access to the Linux system.

The screenshot below shows a cron job configured to execute a script at system startup, enabling persistent access.

![Linux Persistence](screenshots/persistence/persistence-linux-cron.png)

**Why it matters:**
Shows how attackers use cron jobs to maintain persistence on Linux systems and highlights a common mechanism defenders must monitor for unauthorized scheduled executions.

---

### Windows Persistence (Scheduled Task)

Persistence was established on the Windows system to allow access to be regained without re-exploitation.

The screenshot below shows a scheduled task configured to execute automatically, maintaining persistent access.

![Windows Persistence](screenshots/persistence/persistence-windows-schtask.png)

**Why it matters:**
Shows how scheduled tasks can be abused for persistence on Windows systems and emphasizes the importance of detecting unauthorized task creation and execution during incident response.

---

## Execution

### Linux Execution (Artifact Retrieval)

After persistence was established, the system was enumerated to locate and extract target artifacts.

The screenshot below shows successful retrieval of files from the Linux system, demonstrating completion of the objective.

![Linux Execution](screenshots/execution/execution-linux-flag-retrieval.png)

---

### Windows Execution (Artifact Retrieval)

Post-exploitation enumeration was performed on the Windows system to identify and extract relevant artifacts.

The screenshot below shows artifact retrieval from the Windows system, including downloaded files identified during enumeration.

![Windows Execution](screenshots/execution/execution-windows-artifact.png)

**Why it matters:**
Shows successful objective completion through artifact discovery and validation, demonstrating effective post-exploitation enumeration.

---

## Detection

### Security Onion Alert

During defensive analysis, Security Onion was used to monitor network activity and identify potential indicators of compromise.

The screenshot below shows Security Onion alert data highlighting suspicious network activity, including attacker source IP, destination host, and targeted ports.

![Security Onion Alert](screenshots/detection/detection-securityonion-alert.png)

---

### EternalBlue Detection (SMB Exploitation Alerts)

Further analysis of SIEM data was performed to identify specific exploit activity targeting the Windows system.

The screenshot below shows multiple EternalBlue-related alerts triggered in the SIEM, indicating repeated SMB exploitation attempts.

![EternalBlue Alerts](screenshots/detection/detection-eternalblue-alerts.png)

**Why it matters:**
Shows how SIEM tools can detect and correlate attacker activity, supporting effective incident analysis and response.