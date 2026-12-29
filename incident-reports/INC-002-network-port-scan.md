# INC-002 — Network Port Scan Detection

## Incident Overview

- Incident ID: INC-002
- Alert ID: SOC-002
- Date: 29 December 2026
- Severity: Medium
- Classification: True Positive (Authorized Simulation)
- Status: Closed
- SIEM: Splunk Enterprise

## Executive Summary

A simulated network reconnaissance activity was conducted
from a Kali Linux virtual machine against an Ubuntu Server
within a controlled SOC home lab environment.

The Ubuntu UFW firewall blocked unauthorized connection
attempts and generated logs that were ingested into Splunk.

A scheduled detection rule successfully identified the
port scanning activity and triggered an automated alert.

## Indicators of Compromise

| Indicator | Value |
|---|---|
| Source IP | 192.168.56.102 |
| Destination IP | 192.168.56.101 |
| Target Host | splunk-server |
| Protocol | TCP |
| Total Logged Blocked Events | 20 |
| Unique Ports in Triggered Alert | 10 |
| Log Source | /var/log/ufw.log |

## Detection Logic

The detection rule identifies five or more unique
blocked destination ports from the same source IP
against the same destination within a one-minute bucket.

```spl
index=soc_lab source="/var/log/ufw.log" "UFW BLOCK"
| rex "SRC=(?<src_ip>\S+)"
| rex "DST=(?<dest_ip>\S+)"
| rex "DPT=(?<dest_port>\d+)"
| bin _time span=1m
| stats count AS blocked_attempts dc(dest_port) AS unique_ports values(dest_port) AS targeted_ports by _time, src_ip, dest_ip, host
| where unique_ports >= 5
| sort - unique_ports
```

## Incident Timeline (UTC)

| Time | Activity |
|---|---|
| 16:39 | Initial port scan simulation |
| 16:57 | Second port scan simulation |
| 17:00 | SOC-002 automated alert triggered |
| 17:04 | Alert results reviewed |
| 17:07 | Firewall event timeline investigated |

## MITRE ATT&CK Mapping

- Tactic: Discovery (TA0007)
- Technique: Network Service Discovery (T1046)
- Reference: https://attack.mitre.org/techniques/T1046/

## Investigation Findings

- Multiple destination ports were targeted.
- The triggered alert identified 10 unique blocked ports.
- The broader investigation returned 20 blocked events.
- The source IP was identified as the authorized Kali VM.
- The activity was consistent with network reconnaissance.
- No compromise was established by the reviewed evidence.

## Recommended Response

- Validate the source IP and asset ownership.
- Investigate successful connections from the source.
- Review firewall rules and exposed services.
- Block unauthorized sources where appropriate.
- Continue monitoring for suspicious follow-up activity.

## Evidence

### Triggered Alert

<img width="960" height="540" alt="16-port-scan-alert-triggered" src="https://github.com/user-attachments/assets/ddfefc9c-2c9c-4419-a9c6-75a8e6e4c48b" />

### Alert Investigation

<img width="960" height="540" alt="17-port-scan-alert-investigation" src="https://github.com/user-attachments/assets/5ccffe12-4e90-4ef8-be58-24c81a008530" />

### Investigation Timeline

<img width="960" height="540" alt="18-port-scan-investigation-timeline" src="https://github.com/user-attachments/assets/21cfff6d-0700-44d6-848c-a181630ded12" />

## Conclusion

The simulated network reconnaissance activity was
successfully detected and investigated using Splunk.

This exercise demonstrated firewall log ingestion,
SPL detection engineering, automated alerting,
incident triage and MITRE ATT&CK mapping.
