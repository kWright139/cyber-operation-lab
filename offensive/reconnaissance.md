# Reconnaissance

## Objective
The goal of this phase was to identify active hosts, open services, operating systems, and potential vulnerabilities within the assigned target network.

## Methodology
Reconnaissance was performed from a Kali Linux attacker machine using Nmap. Scans were used to identify open ports, service versions, and operating system information.

Example scan types included:
- TCP SYN scanning
- Service version detection
- Operating system fingerprinting
- Port range enumeration

## Findings
The Linux target exposed services such as FTP, SSH, HTTP, SMB, and other network services. Vulnerability research identified potentially exploitable services, including ProFTPD and UnrealIRCd.

The Windows target exposed SMB services and was identified as a Windows Server system vulnerable to MS17-010/EternalBlue.

## Skills Demonstrated
- Nmap scanning
- Service enumeration
- CPE to CVE mapping
- CVSS interpretation
- Exploit research