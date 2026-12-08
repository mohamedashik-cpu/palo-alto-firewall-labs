# Monitoring and Analysis

## 1. Objective
Monitor active sessions, traffic patterns, and firewall system/resource health on `PA-FW01` (PAN-OS 11.0.0) using ACC, Session Browser, and CLI operational commands.

## 2. Monitoring Tools & CLI Commands

| View / Command | Location | Purpose |
| :--- | :--- | :--- |
| ACC | Top tab: `ACC` | Visual overview of applications, zones, IP talkers, and traffic trends |
| Session Browser | `MONITOR > Session Browser` | Live view of active sessions, matched rules, applications, and byte/packet counters |
| `show session info` / `show session all` | CLI operational mode | Displays session table capacity, active/TCP/UDP/ICMP session counts, and per-session flow details |
| `show system info` / `show system resources` | CLI operational mode | Shows PAN-OS version, management/data-plane details, uptime, CPU/memory, and process load |

## 3. Steps
1. Open **ACC** to review traffic and application summaries, then open **MONITOR > Session Browser** to inspect live session entries.
2. Run CLI commands to check session counters, filtered/active sessions, system info, and resource utilization.

![Monitoring and Analysis GUI](./01-monitoring-analysis-gui.png)

## 4. CLI Verification

```text
set cli pager off
show session info
show session all filter source 192.168.20.10
show system info
show system resources
```

![Monitoring and Analysis CLI Verification](./02-monitoring-analysis-cli.png)

## 5. Summary
* Historical logs (`Traffic`, `Threat`, `System`, `Config`) show past events, whereas **Session Browser** and `show session` commands reveal live in-flight sessions and session-table utilization.
* Combining traffic/session visibility with `show system info` and `show system resources` helps distinguish network/policy issues from control-plane or resource bottlenecks.