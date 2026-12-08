# System and Config Logs

## 1. Objective
Inspect and verify firewall operational system logs and administrative configuration change logs on `PA-FW01` (PAN-OS 11.0.0) via WebUI and CLI.

## 2. Log Types Overview

| Log Type | WebUI Path | CLI Command | Key Information Captured |
| :--- | :--- | :--- | :--- |
| System | `MONITOR > Logs > System` | `show log system direction equal backward` | Daemon status, VPN/IKE events, license/update notices, and firewall health events |
| Configuration | `MONITOR > Logs > Configuration` | `show log config direction equal backward` | Admin user, client IP/type, configuration path modified, and commit/edit activity |

## 3. Steps
1. Open **MONITOR > Logs > System** and **MONITOR > Logs > Configuration** in the WebUI to review recent firewall events and configuration changes.
2. Run CLI operational commands to query system and config logs in reverse chronological order.

![System and Config Logs GUI](./01-system-config-logs-gui.png)

## 4. CLI Verification

```text
set cli pager off
show log system direction equal backward
show log config direction equal backward
```

![System and Config Logs CLI Verification](./02-system-config-logs-cli.png)

## 5. Summary
* System logs help administrators track device health, daemon reloads, and control-plane events such as VPN negotiation.
* Configuration logs establish an audit trail of who changed what configuration path and when.