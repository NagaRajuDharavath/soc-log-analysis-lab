SOC Home Lab – Attack Simulation & Detection with Splunk SIEM

Simulated real-world attacks (SSH & FTP brute force) and built detection rules in Splunk to generate actionable SOC alerts.

This project demonstrates an end-to-end SOC workflow:

Attack Simulation → Log Generation → Log Forwarding → SIEM Analysis → Alert Creation → Investigation

The goal was to understand how SOC analysts detect attacks using log data and SIEM tools.

##Lab Environment

| Component | Role |
|-----------|------|
| Kali Linux | Attacker machine |
| Ubuntu Server | Target machine (SSH & FTP services) |
| Windows  | Splunk Enterprise SIEM |
| VirtualBox | Virtualized lab environment |


## Simulated Attacks

### SSH Brute Force
- Tool: Hydra
- Target: SSH service (port 22)
- Goal: Generate failed authentication logs

### FTP Brute Force
- Tool: Hydra
- Target: vsftpd service (port 21)
- Goal: Detect FAIL_LOGIN events

### FTP File Activity
- Upload and download operations used to generate monitoring alerts

## Log Forwarding

Logs forwarded using Splunk Universal Forwarder:

- /var/log/auth.log  → SSH activity
- /var/log/vsftpd.log → FTP activity


Index used:
- ssh_home_lab_logs
- ftp_home_lab_logs
## Detection & Analysis Queries

### SSH Failed Logins
index=ssh_home_lab_logs "Failed password"

### Top Targeted Users
index=ssh_home_lab_logs "Failed password"
| stats count by user_name

### FTP Failed Login Detection
index=ftp_home_lab_logs "FAIL LOGIN"


## SOC Investigation Workflow

1. Attack executed from Kali
2. Logs generated on Ubuntu
3. Logs forwarded to Splunk
4. SPL queries used for analysis
5. Alert triggered
6. Analyst investigates source IP, username, and event pattern


## Screenshots

- Attack simulation (Hydra terminal)
- SSH logs in Splunk
- FTP FAIL_LOGIN analysis
- Statistics view
- Triggered alerts dashboard



## Key Learnings

- Understanding SIEM data flow
- Writing detection rules in SPL
- Log parsing and normalization
- Alert tuning to reduce false positives
- SOC analyst investigation process

## Future Improvements

- Add MITRE ATT&CK mapping
- Create correlation searches
- Add dashboard visualizations
- Integrate Sysmon logs
- Simulate web attack detections

## Tools Used

- Splunk Enterprise
- Splunk Universal Forwarder
- Kali Linux
- Ubuntu Server
- Hydra
- Nmap
- VirtualBox
