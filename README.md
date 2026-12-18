


# Wazuh Detection Lab

A hands-on detection engineering lab. Goal: write custom Wazuh rules mapped to MITRE ATT&CK, trigger them with real attacks from Kali, and document each detection (log source, test, false positives, limitations).

## Lab environment
- Host: Windows 11 mini PC, 32 GB RAM, VirtualBox
- `wazuh-server`: Ubuntu Server 24.04, Wazuh 4.14 all-in-one (manager, indexer, dashboard), 8 GB RAM, 4 vCPU
- `ubuntu-agent`: Ubuntu Server (Wazuh agent)
- Kali Linux (Attacker VM)
- Network: NAT for internet, host-only network for lab traffic

## Milestones
| # | Milestone | Status |
|---|-----------|--------|
| 1 | Wazuh server installed, dashboard reachable | ✅ Done |
| 2 | One agent connected and sending logs | ✅ Done |
| 3 | Custom rules: SSH brute force (T1110.001) & password spray (T1110.003), triggered with Hydra | ✅ Done |
| 4 | Custom rules: New user creation / sudo abuse | ongoing |
| 5 | Mosquitto with TLS, ESP32 publishing | planned |

## Milestone 1: Wazuh server
Installed Wazuh 4.14 with the official installation assistant. The dashboard is reachable over HTTPS on the host-only network.

![Wazuh dashboard](screenshots/01-wazuh-dashboard.png)

## Milestone 2: Ubuntu agent
Installed the Wazuh agent (4.14.11) on a second Ubuntu VM via the official APT repo and registered it with the manager. Confirmed agent connected with intentional failed SSH login, and it appears in the dashboard as sshd alert.

![Agent event in Threat Hunting](screenshots/02-agent-connected.png)

## Milestone 3: SSH brute-force detection

**Lab setup for this milestone:**
- Attacker: Kali Linux VM (host-only network, isolated from the internet)
- Target: ubuntu-agent VM (Wazuh agent installed, milestone 2)
- Tool: Hydra (SSH brute-force/password-spray tool)
- Wordlist: a curated 44-entry sample pulled from rockyou.txt
  (Kali's bundled leaked-password list), taken from several different points in the file rather than the top, to get realistic variety instead of the most common/lazy passwords.

**Testing plan:**

1. **Classic brute force** (T1110.001 - Password Guessing): many failed logins, same username, same source IP, within a short window. Tests a noisy attacker hammering one account. Limitation: this lab host has no account lockout configured, so detection is the only defense against this pattern here.
   > hydra -l <username> -P my-wordlist.txt ssh://<target-ip>

2. **Password spray** (T1110.003 - Password Spraying): many failed logins, different usernames, same source IP, within a short window. This is a more realistic attacker behavior, since it avoids triggering per-account alerting or lockouts. I tested this in two variants: spraying a list of non-existent usernames, and spraying a list of valid usernames with one wrong password — since Wazuh's decoder labels these two cases differently internally (`srcuser` vs `dstuser`), and I ended up writing a separate custom rule for each. Limitation: Will not catch a spray spread across multiple source IPs (distributed/botnet-style), which would need IP reputation or longer correlation windows.
   > hydra -L spray-usernames.txt -p <common-password> ssh://<target-ip>

*All attacks in this lab are run against VMs I own, on an isolated host-only virtual network with no route to the internet or any other network.*

**Detection results**

| Attack type | Rule(s) fired | Evidence |
|---|---|---|
| Classic brute force (one user, many passwords) | 5712 — level 10, built-in Wazuh rule | `screenshots/03-spraytest-18attempts.png` |
| Password spray — non-existent usernames | 100101 — custom rule | `screenshots/03-mixed-test-100101-fired.png` |
| Password spray — valid usernames, wrong password | 100102 — custom rule | `screenshots/03-legituser-test-100102-fired.png` |

**Custom detection rules**

Wazuh's default ruleset detects repeated SSH failures from one source IP,
but doesn't distinguish *how* an attacker is failing — one account being
hammered (classic brute force) versus many different accounts being tried
once each (password spray), which is the more realistic, stealthier
technique. I wrote two custom rules to close that gap, using Wazuh's
`different_user`/`different_srcuser` correlation tags, which no default
rule in this ruleset uses:

\`\`\`xml
<rule id="100101" level="10" frequency="4" timeframe="120">
  <if_matched_sid>5710</if_matched_sid>
  <same_source_ip />
  <different_srcuser />
  <description>SSH password spray: multiple different (non-existent) usernames attempted from the same source IP</description>
  <mitre><id>T1110.003</id></mitre>
  <group>authentication_failures,</group>
</rule>

<rule id="100102" level="10" frequency="4" timeframe="120">
  <if_matched_sid>5760</if_matched_sid>
  <same_source_ip />
  <different_user />
  <description>SSH password spray: multiple different valid usernames attempted (wrong password) from the same source IP</description>
  <mitre><id>T1110.003</id></mitre>
  <group>authentication_failures,</group>
</rule>
\`\`\`

Both were tested against live Hydra attacks and confirmed firing with
real dashboard/alerts.json evidence, not just loaded without error.


**Problems encountered and solutions**
| Milestone | Problems Encountered | Solution |
|:---------:|----------------------|----------|
| 01 | Hyper-V VM console crashed due to a .NET Framework error. | Migrated the lab to VirtualBox. |
| 01 | Ubuntu ISO failed the checksum check. | Verified SHA256 against Canonical's checksums and re-downloaded the ISO. |
| 01 | Ubuntu 26.04 was not officially supported by Wazuh. | Rebuilt the server on Ubuntu 24.04 LTS. |
| 02 | Agent deployment wizard returned a permission error. | Installed the agent manually via the official APT repository after verifying version compatibility. |
| 02 | Admin password change caused `401 Unauthorized`. | Generated a working password, then configured a custom password using a quoted Bash variable. |
| 02 | Dashboard API connection timed out after 20 seconds. | Verified API connectivity, service status and logs, then refreshed the dashboard. |
| 03 | First test of rule 100102 only partially matched — Hydra's single-threaded rate (~2 tries/min) meant the 4 attempts spread across more than 120 seconds, so by the time the 4th fired, the 1st had already aged out of the rule's timeframe window. | Understood `frequency`/`timeframe` as a sliding window, not a simple attempt counter; re-ran the test with attempts close enough together to land inside the 120s window. |
| 03 | Custom rule 100102 chained from the wrong base rule (5716) and used an invalid correlation tag (`different_dstuser`). | Found the real firing rule (5760) and the real field name (`dstuser`) via live `wazuh-logtest` output instead of trusting a static decoder file; after ruling out two other approaches, the built-in `different_user` tag turned out to be correct all along. |
| 03 | OpenSSH's `PerSourcePenalties` (enabled by default since 9.8) blocked repeated test attempts from Kali's IP after enough failed logins. | Temporarily exempted Kali's IP via `PerSourcePenaltyExemptList`, reverted after testing. |
| 03 | A VirtualBox e1000 NIC driver bug (`NETDEV WATCHDOG`) froze the target VM's network mid-test, even across a reboot. | Switched the VM's network adapter type to Paravirtualized Network (virtio-net). |

## Roadmap
Planned after the detection work: Mosquitto with TLS and ESP32 telemetry, Ansible baseline hardening, Prometheus and Grafana monitoring.


