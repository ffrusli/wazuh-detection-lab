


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
| 2 | One agent connected and sending logs | done |
| 3 | Custom rule: SSH brute force (MITRE ATT&CK T1110), triggered with Hydra | planned |
| 4 | Second custom rule (new user creation / sudo abuse) | planned |
| 5 | Mosquitto with TLS, ESP32 publishing | planned |

## Milestone 1: Wazuh server
Installed Wazuh 4.14 with the official installation assistant. The dashboard is reachable over HTTPS on the host-only network.

![Wazuh dashboard](screenshots/01-wazuh-dashboard.png)

## Milestone 2: Ubuntu agent
Installed the Wazuh agent (4.14.11) on a second Ubuntu VM via the official APT repo and registered it with the manager. Confirmed agent connected with intentional failed SSH login, and it appears in the dashboard as sshd alert.

![Agent event in Threat Hunting](screenshots/02-agent-connected.png)

**Problems encountered and solutions**
| Milestone | Problems Encountered | Solution |
|:---------:|----------------------|----------|
| 01 | Hyper-V VM console crashed due to a .NET Framework error. | Migrated the lab to VirtualBox. |
| 01 | Ubuntu ISO failed the checksum check. | Verified SHA256 against Canonical's checksums and re-downloaded the ISO. |
| 01 | Ubuntu 26.04 was not officially supported by Wazuh. | Rebuilt the server on Ubuntu 24.04 LTS. |
| 02 | Agent deployment wizard returned a permission error. | Installed the agent manually via the official APT repository after verifying version compatibility. |
| 02 | Admin password change caused `401 Unauthorized`. | Generated a working password, then configured a custom password using a quoted Bash variable. |
| 02 | Dashboard API connection timed out after 20 seconds. | Verified API connectivity, service status and logs, then refreshed the dashboard. |

## Roadmap
Planned after the detection work: Mosquitto with TLS and ESP32 telemetry, Ansible baseline hardening, Prometheus and Grafana monitoring.


