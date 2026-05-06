# Initial Access

## Objective
The goal of this phase was to validate whether identified vulnerabilities could be used to gain access to the target systems in the controlled lab environment.

## Methodology
Initial access was performed using Metasploit modules selected based on reconnaissance findings.

The Linux target was exploited using a vulnerable service identified during enumeration. The Windows target was exploited through SMB using the MS17-010/EternalBlue vulnerability.

## Results
Access was successfully obtained on both target systems.

For the Linux host, command execution was confirmed by validating the active user and system information.

For the Windows host, Meterpreter access was established, and privilege level was verified as SYSTEM.

## Skills Demonstrated
- Metasploit module selection
- Payload configuration
- Reverse shell handling
- Meterpreter usage
- Privilege verification