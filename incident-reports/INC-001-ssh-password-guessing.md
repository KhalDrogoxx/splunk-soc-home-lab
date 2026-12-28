# INC-001 — SSH Password Guessing

## Incident Overview

- Incident ID: INC-001
- Detection Rule: SOC-001
- Date: 28 December 2026
- Severity: Medium
- Classification: True Positive (Authorised Simulation)
- Status: Closed
- Analyst: Akapo Semasa Enoch

## Executive Summary

A controlled SSH password-guessing simulation was conducted
from a Kali Linux virtual machine against an Ubuntu server.

Splunk Enterprise successfully collected authentication
logs, identified repeated failed login attempts and
generated an automated security alert.

Investigation found no evidence of successful password
or public-key authentication from the source IP within
the investigated time range.

## Incident Details

| Field | Value |
|---|---|
| Source IP | 192.168.56.102 |
| Source Machine | Kali Linux |
| Destination IP | 192.168.56.101 |
| Destination Host | splunk-server |
| Target Username | fakeuser |
| Protocol | SSH |
| Destination Port | 22 |
| Log Source | /var/log/auth.log |
| Splunk Index | soc_lab |
| Failed Attempts in Alert | 3 |
| Related Log Events | 14 |
| Successful Logins Found | 0 |

## MITRE ATT&CK Mapping

- Tactic: Credential Access (TA0006)
- Technique: Brute Force (T1110)
- Sub-technique: Password Guessing (T1110.001)

Reference:
https://attack.mitre.org/techniques/T1110/001/

## Detection Logic

The detection identifies three or more failed SSH
authentication attempts from the same source IP
against the same username and host.

```spl
index=soc_lab source="/var/log/auth.log" "Failed password"
| rex "Failed password for (?:invalid user )?(?<username>\S+) from (?<src_ip>\S+)"
| stats count AS failed_attempts by src_ip, username, host
| where failed_attempts >= 3
| sort - failed_attempts
```

## Alert Configuration

- Alert Name: SOC-001 - Repeated SSH Authentication Failures
- Alert Type: Scheduled
- Execution Frequency: Every 5 minutes
- Search Window: Last 15 minutes
- Trigger Condition: Number of results greater than 0
- Throttling: 15 minutes
- Severity: Medium

## Investigation

The investigation involved:

1. Reviewing the triggered alert.
2. Identifying the source IP and targeted username.
3. Examining raw Linux authentication logs.
4. Reconstructing the authentication timeline.
5. Searching for successful SSH authentication.
6. Determining the incident outcome.

## Findings

- Repeated failed SSH authentication attempts were detected.
- The attempted username was invalid.
- The source IP belonged to the Kali Linux lab machine.
- The initial SSH connection closed before authentication.
- No successful password or public-key authentication
  was found during the four-hour investigation window.

## Recommended Mitigation

- Disable SSH password authentication where appropriate.
- Implement SSH key-based authentication.
- Restrict SSH access to authorised IP addresses.
- Implement authentication rate limiting.
- Monitor repeated authentication failures.
- Tune detection thresholds to reduce false positives.

## Evidence

### Failed SSH Authentication

<img width="960" height="540" alt="07-linux-auth-in-splunk" src="https://github.com/user-attachments/assets/0868710a-b62b-4173-a7f4-8d35dd7a1df2" />

### SPL Detection Rule

<img width="960" height="540" alt="10-ssh-failure-detection-query" src="https://github.com/user-attachments/assets/3d994c56-24a4-4de1-a176-091844048121" />

### Automated Alert

<img width="960" height="540" alt="11-ssh-authentication-alert-triggered" src="https://github.com/user-attachments/assets/09bd1252-03a0-4931-ac2b-0a8630d8e6d6" />

### Alert Investigation

<img width="1920" height="1080" alt="12-ssh-alert-investigation" src="https://github.com/user-attachments/assets/fa9943bd-d9fc-4cbe-a085-e4666bb3537e" />

### Successful Login Investigation

<img width="960" height="540" alt="13-ssh-successful-login-check" src="https://github.com/user-attachments/assets/a02d7faf-177d-45f8-b6a2-c55d698d0c26" />

### Incident Timeline

<img width="960" height="540" alt="14-ssh-incident-timeline" src="https://github.com/user-attachments/assets/35bd5641-c630-4ef3-9b68-e228dd73097f" />

## Conclusion

The simulated password-guessing activity was successfully
detected and investigated using Splunk Enterprise.

No successful authentication was observed in the
investigated logs. The incident was closed as an
authorised security simulation.

This exercise demonstrated an end-to-end SOC workflow,
including log ingestion, detection engineering,
automated alerting, incident triage and reporting.
