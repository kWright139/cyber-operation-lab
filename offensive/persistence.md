# Persistence

## Objective
The goal of this phase was to demonstrate how an attacker could regain access to compromised systems without repeating the original exploit.

## Methodology
Persistence mechanisms were configured in the controlled lab environment.

On Linux, persistence was demonstrated through a startup-based mechanism using a scheduled cron entry.

On Windows, persistence was demonstrated through a scheduled task configured to execute at startup.

## Results
Both persistence mechanisms demonstrated how access could potentially be maintained after initial compromise.

## MITRE ATT&CK Mapping
- T1053: Scheduled Task/Job
- T1053.003: Cron
- T1053.005: Scheduled Task

## Defensive Takeaway
Persistence mechanisms should be reviewed during incident response. Defenders should inspect cron jobs, scheduled tasks, startup folders, services, and other autostart locations.

## Skills Demonstrated
- Linux cron review
- Windows scheduled task review
- Persistence analysis
- Incident response thinking