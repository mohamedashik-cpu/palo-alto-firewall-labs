# NAT Policies

## 1. Module Overview
Configure, validate, and troubleshoot Source NAT (DIPP), Static Destination NAT (DNAT), and NAT session/pool diagnostics on `PA-FW01` (PAN-OS 11.0.0) across `Trust`, `DMZ`, and `Untrust` zones.

## 2. Lab Topology & Addressing
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Untrust / WAN (`ethernet1/1`):** `192.168.30.131/24` (gateway `192.168.30.2`)
* **DMZ (`ethernet1/2`):** `192.168.10.1/24` (`DMZ-PC`: `192.168.10.10`)
* **Trust / LAN (`ethernet1/3`):** `192.168.20.1/24` (`LAN-PC` / `VPCS`: `192.168.20.10`)

## 3. Topics in This Module

| Folder | Topic | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Source-NAT` | Source NAT | `SNAT-Trust-to-Untrust-DIPP` (`192.168.20.0/24` -> `192.168.30.131`), `show running nat-policy`, `show session all` (`NS` flag), `01-source-nat-gui.png`, `02-source-nat-cli.png` |
| `02-Destination-NAT` | Destination NAT | `DNAT-Untrust-to-DMZ-Server` (`192.168.30.131` -> `192.168.10.10`), `/32` range match fix, post-NAT zone (`DMZ`) with pre-NAT IP (`192.168.30.131`), `test nat-policy-match`, `01-destination-nat-gui.png`, `02-destination-nat-cli.png` |
| `03-NAT-Troubleshooting` | NAT Troubleshooting | `show running ippool`, `show session all filter nat source`, `show session id <id>`, `show counter global filter category nat delta yes` (`nat_dynamic_port_xlat` / `nat_dynamic_port_release`), `01-nat-troubleshooting-gui.png`, `02-nat-troubleshooting-cli.png` |

## 4. Core Operational Commands
```text
set cli pager off
show running nat-policy
show running ippool
show session all filter nat source
show counter global filter category nat delta yes