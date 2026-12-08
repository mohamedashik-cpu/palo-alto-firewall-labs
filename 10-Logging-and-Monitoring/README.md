# Logging and Monitoring

## 1. Module Overview
Inspect historical firewall logs (`Traffic`, `Threat`, `System`, `Configuration`) and perform real-time session and system monitoring on `PA-FW01` (PAN-OS 11.0.0) using both the WebUI (`MONITOR` / `ACC`) and CLI operational commands.

## 2. Lab Environment
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Management Interface:** `192.168.30.150`
* **Monitored Zones & Interfaces:** `Untrust` (`ethernet1/1`), `DMZ` (`ethernet1/2`), `Trust` (`ethernet1/3`), `VPN` (`tunnel.1`, `tunnel.2`)

## 3. Labs in This Module

| Folder | Lab | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Traffic-and-Threat-Logs` | Traffic and Threat Logs | Verified `ping` session logs (`Allow-Trust-to-Untrust`, `Allow-Trust-to-DMZ` `aged-out` vs `Block-Trust-to-DMZ-Host` `policy-deny`) and threat log query, `01-traffic-threat-logs-gui.png`, `02-traffic-threat-logs-cli.png` |
| `02-System-and-Config-Logs` | System and Config Logs | Inspected device/VPN daemon events and administrative config/commit audit logs via WebUI and CLI, `01-system-config-logs-gui.png`, `02-system-config-logs-cli.png` |
| `03-Monitoring-and-Analysis` | Monitoring and Analysis | Reviewed ACC, Session Browser, active session counters (`show session info`), and system/resource health (`show system info` / `show system resources`), `01-monitoring-analysis-gui.png`, `02-monitoring-analysis-cli.png` |

## 4. Key Takeaways
* **Log Separation:** `Traffic` logs track session policy matches and termination reasons, `Threat` logs track security profile detections, `System` logs track daemon and control-plane health, and `Configuration` logs audit admin edits and commits.
* **Live vs. Historical Visibility:** Combining WebUI views (`MONITOR` and `ACC`) with CLI `show log` and `show session` commands enables fast verification of both past flows and active sessions.