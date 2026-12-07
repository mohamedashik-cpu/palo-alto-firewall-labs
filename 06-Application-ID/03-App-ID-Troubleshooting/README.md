# App-ID Troubleshooting

## 1. Objective
Troubleshoot and verify Application-ID classification, matched security policy rules, and App-ID engine counters on `PA-FW01` (PAN-OS 11.0.0) using Traffic Logs and CLI diagnostics.

## 2. Live Verification Findings

| Diagnostic Check | Observed Result on `PA-FW01` | What It Confirms |
| :--- | :--- | :--- |
| Traffic Log Inspection (**MONITOR > Logs > Traffic**) | `Application: ping`, `Rule: Allow-Trust-to-Untrust-Ping`, `Action: allow` | App-ID classified the traffic and matched the top App-ID security policy |
| Filtered Session Table (`show session all filter application ping`) | Active sessions `2078`–`2084` (`ACTIVE`, `FLOW`, `NS`), `192.168.20.10` -> `192.168.30.2` | Active flows are tracked as `ping` with Source NAT applied (`192.168.30.131`) |
| App-ID Global Counter (`show counter global filter category appid delta yes`) | `appid_ident_by_icmp = 140` (`info`, `pktproc`, over `318.966s`) | App-ID engine actively identified `140` ICMP sessions without unknown/drop anomalies |

## 3. Steps
1. Generate continuous ICMP traffic (`ping 192.168.30.2 -t`) from `VPCS` (`192.168.20.10`).
2. Open **MONITOR > Logs > Traffic** on `PA-FW01` and inspect the session log details for `ping` and `Allow-Trust-to-Untrust-Ping`.
3. Run filtered session and App-ID counter diagnostics on `PA-FW01` CLI.

![App-ID Troubleshooting GUI](./01-appid-troubleshooting-gui.png)

## 4. CLI Verification

```text
set cli pager off
show session all filter application ping
show counter global filter category appid delta yes
```

![App-ID Troubleshooting CLI Verification](./02-appid-troubleshooting-cli.png)

## 5. Summary
* Combining **MONITOR > Logs > Traffic** with `show session all filter application <app>` confirms both the resolved App-ID and the exact security policy hit.
* `show counter global filter category appid delta yes` isolates App-ID engine counters (`appid_ident_by_icmp = 140`) to verify healthy application classification.
