


# Wazuh Detection Lab

A hands-on detection engineering lab. Goal: write custom Wazuh rules mapped to MITRE ATT&CK, trigger them with real attacks from Kali, and document each detection (log source, test, false positives, limitations).

## Lab environment
- Host: Windows 11 mini PC, 32 GB RAM, VirtualBox
- `wazuh-server`: Ubuntu Server 24.04, Wazuh 4.14 all-in-one (manager, indexer, dashboard), 8 GB RAM, 4 vCPU
- `ubuntu-agent`: Ubuntu Server (planned Wazuh agent)
- Kali Linux (planned, attacker VM)
- Network: NAT for internet, host-only network for lab traffic

## Milestones
| # | Milestone | Status |
|---|-----------|--------|
| 1 | Wazuh server installed, dashboard reachable | done |
| 2 | One agent connected and sending logs | planned |
| 3 | Custom rule: SSH brute force (MITRE ATT&CK T1110), triggered with Hydra | planned |
| 4 | Second custom rule (new user creation / sudo abuse) | planned |
| 5 | Mosquitto with TLS, ESP32 publishing | planned |

## Milestone 1: Wazuh server
Installed Wazuh 4.14 with the official installation assistant. The dashboard is reachable over HTTPS on the host-only network.

![Wazuh dashboard](screenshots/01-wazuh-dashboard.png)

**Problems met and how I solved them**
- Hyper-V's VM console kept crashing on the host (a .NET Framework error in the Windows event log). I moved the lab to VirtualBox.
- The first Ubuntu ISO failed the installer's checksum check. I verified the download with SHA256 against Canonical's published checksums and re-downloaded it.
- Ubuntu 26.04 is not an officially supported OS for Wazuh 4.x, so I rebuilt the server on 24.04 LTS.

## Roadmap
Planned after the detection work: Mosquitto with TLS and ESP32 telemetry, Ansible baseline hardening, Prometheus and Grafana monitoring.


