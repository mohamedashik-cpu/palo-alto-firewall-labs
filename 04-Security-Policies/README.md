# Security Policies

## 1. Module Overview
Configure, order, log, and troubleshoot PAN-OS Security Policies on `PA-FW01` (PAN-OS 11.0.0) across `Trust`, `DMZ`, and `Untrust` security zones using explicit allow/deny rules, top-to-bottom rule evaluation, Traffic Logs, and packet-filter global counters.

## 2. Lab Topology & Security Zones
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Untrust / WAN (`ethernet1/1`):** `192.168.30.131/24` (connected to `WAN-Cloud`, gateway `192.168.30.2`)
* **DMZ (`ethernet1/2`):** `192.168.10.1/24` (connected to `DMZ-PC`, `192.168.10.10`)
* **Trust / LAN (`ethernet1/3`):** `192.168.20.1/24` (connected to `LAN-PC` / `VPCS`, `192.168.20.10`)

## 3. Topics in This Module

| Folder | Topic | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Policy-Basics` | Policy Basics | Built-in `intrazone-default` vs. `interzone-default` rules, `Allow-Trust-to-DMZ` rule creation, `show running security-policy`, `show session all`, `01-policy-basics-gui.png`, `02-policy-basics-cli.png` |
| `02-Rule-Order-and-Matching` | Rule Order and Matching | Top-to-bottom first-match evaluation (`Allow-Trust-to-DMZ` vs. `Block-Trust-to-DMZ-Host`), rule shadowing verification via `show running security-policy`, `01-rule-order-gui.png`, `02-rule-order-cli.png` |
| `03-Policy-Logging-and-Troubleshooting` | Policy Logging and Troubleshooting | `Log at Session End` in **MONITOR > Logs > Traffic**, `show session all`, and `show counter global filter packet-filter yes delta yes` (`appid_ident_by_icmp` / `flow_policy_deny`), `01-policy-traffic-logs-gui.png`, `02-policy-troubleshooting-cli.png` |

## 4. Core Operational Commands
```text
set cli pager off
show running security-policy
show session all
show counter global filter packet-filter yes delta yes