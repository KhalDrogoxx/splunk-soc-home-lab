# Splunk SOC Home Lab

A beginner SOC lab built in VirtualBox to practice log collection, detection
and incident analysis with Splunk.

## Architecture

| Machine | Role | Network |
|---|---|---|
| Ubuntu Server 25.04 | Splunk Enterprise server | NAT + Host-only |
| Windows | Victim endpoint (Sysmon + Universal Forwarder) | Host-only |
| Kali Linux | Attacker | Host-only |

## Progress

- [x] VirtualBox installed, Kali VM configured
- [x] Splunk Enterprise installed on Ubuntu Server
- [x] Splunk running as a systemd service (auto-starts on boot)
- [x] `soc_lab` index created, receiving port 9997 enabled
- [ ] Windows VM with Sysmon and Splunk Universal Forwarder
- [ ] Linux log forwarding
- [ ] Attack simulations from Kali
- [ ] Detection searches, alerts and dashboard
- [ ] Incident reports with MITRE ATT&CK mapping

## Setup screenshots

![VirtualBox VMs](screenshots/01-virtualbox-vms.png)
![Splunk service running](screenshots/02-splunkd-service-active.png)
![Splunk home](screenshots/05-splunk-home.png)
![soc_lab index](screenshots/06-soc-lab-index.png)
