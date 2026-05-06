# Defense Evasion

## Objective
The goal of this phase was to understand how attackers attempt to reduce forensic visibility after gaining access.

## Methodology
Defense evasion activity included reviewing and reducing command history or event artifacts in the controlled lab environment.

On Linux, shell history and accessible artifacts were reviewed.

On Windows, Meterpreter was used to demonstrate event log clearing behavior.

## MITRE ATT&CK Mapping
- T1070: Indicator Removal
- T1070.001: Clear Windows Event Logs
- T1070.003: Clear Command History

## Defensive Takeaway
Log clearing and artifact removal are important indicators of compromise. Even when attackers remove local evidence, SIEM tools and network logs may still preserve useful detection data.

## Skills Demonstrated
- Understanding attacker tradecraft
- Windows event log awareness
- Linux shell history awareness
- MITRE ATT&CK mapping