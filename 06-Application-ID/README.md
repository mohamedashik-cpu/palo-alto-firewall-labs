# Application-ID

## 1. Module Overview
Inspect Application-ID (App-ID) definitions, configure and order application-based security policies, and troubleshoot live App-ID classification and session behavior on `PA-FW01` (PAN-OS 11.0.0) across `Trust`, `DMZ`, and `Untrust` zones.

## 2. Lab Topology & Addressing
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Untrust / WAN (`ethernet1/1`):** `192.168.30.131/24` (gateway `192.168.30.2`)
* **DMZ (`ethernet1/2`):** `192.168.10.1/24` (`DMZ-PC`: `192.168.10.10`)
* **Trust / LAN (`ethernet1/3`):** `192.168.20.1/24` (`LAN-PC` / `VPCS`: `192.168.20.10`)

## 3. Topics in This Module

| Folder | Topic | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Application-Identification` | Application Identification | **OBJECTS > Applications** (`ping-tunnel`, Risk `4`, `Proxy Avoidance`), `show session all` (`ping`), `show counter global filter packet-filter yes delta yes` (`appid_ident_by_icmp = 19`, `ctd_process = 19`, `dfa_sw = 38`), `01-app-identification-gui.png`, `02-app-identification-cli.png` |
| `02-Application-Based-Policies` | Application-Based Policies | `Allow-Trust-to-Untrust-Ping` (`index: 1`, `application: ping`, `action: allow`), rule ordering above `Allow-Trust-to-Untrust` (`index: 4`), `test security-policy-match ... protocol 1 application ping`, `01-app-based-policy-gui.png`, `02-app-based-policy-cli.png` |
| `03-App-ID-Troubleshooting` | App-ID Troubleshooting | **MONITOR > Logs > Traffic** inspection, `show session all filter application ping` (`2078`–`2084`), `show counter global filter category appid delta yes` (`appid_ident_by_icmp = 140`), `01-appid-troubleshooting-gui.png`, `02-appid-troubleshooting-cli.png` |

## 4. Core Operational Commands
```text
set cli pager off
show running security-policy
test security-policy-match from Trust to Untrust source 192.168.20.10 destination 192.168.30.2 protocol 1 application ping
show session all filter application ping
show counter global filter category appid delta yes
```