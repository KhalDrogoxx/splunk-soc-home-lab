# Splunk SOC Home Lab

A beginner SOC lab built in VirtualBox to practice log collection, detection
and incident analysis with Splunk.

## Architecture

| Machine | Role | Network |
|---|---|---|
| Ubuntu Server 25.04 | Splunk Enterprise server | NAT + Host-only |
| Windows | Victim endpoint (Sysmon + Universal Forwarder) | Host-only |
| Kali Linux | Attacker | Host-only |
note: monitored windows machine is my laptop, cause the windows VM didn't run.

## Progress

## Progress

- [x] VirtualBox installed, Kali VM configured
- [x] Splunk Enterprise installed on Ubuntu Server
- [x] Splunk running as a systemd service (auto-starts on boot)
- [x] `soc_lab` index created, receiving port 9997 enabled
- [x] Windows host with Sysmon and Splunk Universal Forwarder
- [x] Linux authentication log monitoring
- [x] Kali host-only network configuration
- [x] Attack simulations from Kali
  - [x] SSH password guessing
  - [x] Network reconnaissance
- [x] Detection searches, alerts and dashboard
  - [x] SSH detection search
  - [x] Automated SSH alert
  - [x] Network reconnaissance detection
  - [x] Automated network port scan alert
  - [x] SOC monitoring dashboard
- [x] Incident reports with MITRE ATT&CK mapping
  - [x] INC-001 - SSH Password Guessing
  - [x] INC-002 - Network Reconnaissance

  ## Detection Rules

| Rule ID | Detection Name | Severity | MITRE ATT&CK |
|---|---|---|---|
| SOC-001 | Repeated SSH Authentication Failures | Medium | T1110.001 |
| SOC-002 | Potential Network Port Scan | Medium | T1046 |
| SOC-003 | Suspicious PowerShell Execution | Medium | T1059.001 |

## SOC Monitoring Dashboard

A centralized Splunk dashboard was developed to monitor
security-related events across Windows and Linux endpoints.

The dashboard contains six monitoring panels:

- Total Security Events
- Events by Log Source
- Security Events Over Time
- SSH Authentication Failures
- Potential Network Port Scans
- Suspicious PowerShell Execution

During validation, the dashboard displayed 126,958
collected log events across six log sources.

<img width="960" height="540" alt="soc-monitoring-dashboard" src="https://github.com/user-attachments/assets/a270a10e-9485-466c-baef-8ca9895860d2" />
<img width="960" height="540" alt="soc-monitoring-dashboard 1" src="https://github.com/user-attachments/assets/07025724-ab8b-4c92-95d2-aa96309a2799" />



## Skills Demonstrated

- SIEM deployment and configuration
- Windows and Linux log ingestion
- Splunk Search Processing Language (SPL)
- Regular expression field extraction
- Security event monitoring
- Detection engineering
- Automated alert configuration
- Network traffic analysis
- Endpoint process monitoring
- Incident investigation and documentation
- MITRE ATT&CK mapping
- SOC dashboard development

## Project Status

Completed - Version 1.0

This project was developed in a controlled home lab
environment for educational and defensive cybersecurity
purposes.

## Setup screenshots

<img width="960" height="540" alt="06-soc-lab-index" src="https://github.com/user-attachments/assets/7c1ffb92-cb5d-43e3-b52c-ff3de0937165" />
<img width="960" height="540" alt="05-splunk-home" src="https://github.com/user-attachments/assets/cc8fee1f-2b61-40cb-8f91-f412c39a1556" />
<img width="1280" height="800" alt="02-splunkd-service-active" src="https://github.com/user-attachments/assets/ce2d9077-13f8-435e-945d-e9c21f47c605" />
<img width="960" height="540" alt="01-virtualbox-vms" src="https://github.com/user-attachments/assets/0a763f0c-7e04-4df2-8864-17bb67fcee55" /><img width="960" height="540" alt="06-sysmon-in-splunk" src="https://github.com/user-attachments/assets/290a857f-1c96-4c37-b763-41f518d3fc18" />
<img width="960" height="540" alt="05-sysmon-installed" src="https://github.com/user-attachments/assets/415d374c-6136-430d-aba2-47b590678df5" />
<img width="960" height="540" alt="08-kali-network-verification" src="https://github.com/user-attachments/assets/b6baa218-6d53-4799-8d40-f4abdbcbcd87" />
<img width="960" height="540" alt="07-linux-auth-in-splunk" src="https://github.com/user-attachments/assets/b744c9b7-6712-4d1c-ba8f-dffc0b54c8dc" />
<img width="960" height="540" alt="10-ssh-failure-detection-query" src="https://github.com/user-attachments/assets/42913e5f-d2df-497e-b9c4-93164152cf27" />
<img width="960" height="540" alt="11-ssh-authentication-alert-triggered" src="https://github.com/user-attachments/assets/a32723e9-3f9a-48f7-ae0e-8f3e524b9ee8" />
<img width="960" height="540" alt="13-ssh-successful-login-check" src="https://github.com/user-attachments/assets/ec0c4c66-2ce9-41f0-96e3-80b96087192e" />
<img width="960" height="540" alt="14-ssh-incident-timeline" src="https://github.com/user-attachments/assets/edda2e50-24eb-4bf4-bab6-34dfbf282029" />
<img width="960" height="540" alt="15-ubuntu-firewall-configuration" src="https://github.com/user-attachments/assets/2cc32581-40bf-4ae2-93ec-b94a209e5735" />
<img width="960" height="540" alt="16-ubuntu-firewall-log-validation" src="https://github.com/user-attachments/assets/cac5fb09-c200-430b-bc82-af5d5b9130f1" />
<img width="960" height="540" alt="17-firewall-log-ingestion" src="https://github.com/user-attachments/assets/c2bd85dd-2bb4-4b82-9efa-6a89b31c1367" />
<img width="558" height="503" alt="18-kali-network-reconnaissance" src="https://github.com/user-attachments/assets/8e9bc328-a530-4c44-bade-11d47caf9e7a" />
<img width="960" height="540" alt="19-ubuntu-firewall-blocked-traffic" src="https://github.com/user-attachments/assets/0d8e7392-e04a-4e91-87d4-8e95696ae6c6" />
<img width="960" height="540" alt="20-splunk-network-reconnaissance-events" src="https://github.com/user-attachments/assets/08a85c7c-3615-4c76-9dad-2189badad7fa" />
<img width="960" height="540" alt="21-splunk-port-scan-detection" src="https://github.com/user-attachments/assets/2940a72e-0db2-46fa-b9b5-2ba6e02f24b5" />
<img width="960" height="540" alt="16-port-scan-alert-triggered" src="https://github.com/user-attachments/assets/dbf9c248-9f30-4b43-b5c0-7ba62e950cc4" />













