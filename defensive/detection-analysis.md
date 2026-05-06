# Detection and Analysis

## Objective
The goal of this phase was to analyze attacker activity from a defensive perspective using Security Onion and Kibana/Discover.

## Methodology
Security Onion logs were reviewed to identify indicators of compromise related to scanning, exploitation, persistence, and suspicious network activity.

Analysis focused on:
- Source and destination IP addresses
- Destination ports
- Alert signatures
- Zeek connection logs
- Suricata alerts
- Time correlation with known lab activity

## Findings
Scanning activity was visible through repeated connection attempts and service probing.

Linux exploitation activity was associated with suspicious traffic to services such as UnrealIRCd.

Windows exploitation activity was associated with SMB traffic on TCP port 445 and EternalBlue-related alerts.

## Defensive Takeaway
Even when host-level artifacts are modified or removed, network-based detection can still provide valuable evidence of attacker behavior.

## Skills Demonstrated
- SIEM investigation
- Security Onion usage
- Kibana/Discover filtering
- Zeek log review
- Suricata alert review
- IOC documentation