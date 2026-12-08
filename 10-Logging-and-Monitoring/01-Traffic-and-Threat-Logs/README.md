# Traffic and Threat Logs

## 1. Objective
Inspect and filter session traffic logs and security threat logs on `PA-FW01` (PAN-OS 11.0.0) using both the WebUI log viewer and CLI operational commands.

## 2. Observed CLI Log Findings (`PA-FW01`)

| Log Stream | Observed Output | Diagnostic Meaning |
| :--- | :--- | :--- |
| `show log traffic direction equal backward` | `ping` sessions from `192.168.20.10` (`Trust`) to `192.168.30.2` (`Untrust`, `Allow-Trust-to-Untrust`, `allow`, `aged-out`) and `192.168.10.10` (`DMZ`, `Allow-Trust-to-DMZ` `aged-out` and `Block-Trust-to-DMZ-Host` `deny`, `policy-deny`) | Shows App-ID (`ping`), matched security policy rules, allow/deny actions, and session end reasons (`aged-out` vs `policy-deny`) |
| `show log threat direction equal backward` | Header returned with no log entries | No threat signature or security profile violations triggered in this standalone lab environment |

## 3. Steps
1. Open **MONITOR > Logs > Traffic** and apply filter expressions (such as `( action eq allow )` or `( from eq Trust )`) to inspect session records.
2. Check **MONITOR > Logs > Threat** and verify traffic and threat logs from the CLI.

![Traffic and Threat Logs GUI](./01-traffic-threat-logs-gui.png)

## 4. CLI Verification

```text
set cli pager off
show log traffic direction equal backward
show log threat direction equal backward
```

![Traffic and Threat Logs CLI Verification](./02-traffic-threat-logs-cli.png)

## 5. Summary
* Traffic logs confirm policy hits, application identification (`ping`), allowed vs. denied actions, and session termination reasons (`aged-out` or `policy-deny`).
* Threat logs remain empty when no threat signatures or active threat/URL inspection events are triggered on the lab firewall.