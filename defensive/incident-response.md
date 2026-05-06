# Incident Response Summary

## Incident Overview
A simulated attacker compromised Linux and Windows hosts in a controlled cyber range environment. Activity included reconnaissance, exploitation, defense evasion, persistence, and objective execution.

## Affected Systems
- Linux target host
- Windows Server target host

## Indicators of Compromise
Examples of observed indicators included:
- Attacker source IP
- Victim destination IPs
- TCP port 445 SMB activity
- TCP port 6667 UnrealIRCd activity
- EternalBlue-related alert signatures
- Suspicious scheduled tasks
- Suspicious cron entries

## Response Actions
Recommended response actions include:
1. Isolate affected hosts.
2. Preserve logs and evidence.
3. Review persistence mechanisms.
4. Remove unauthorized scheduled tasks or cron jobs.
5. Patch vulnerable services.
6. Reset compromised credentials.
7. Monitor for recurring attacker activity.

## Lessons Learned
This lab showed the importance of correlating offensive activity with defensive logs. A complete investigation should include both host-based and network-based evidence.