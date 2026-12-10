# Logging and Troubleshooting

## Objective

Analyze Palo Alto firewall traffic logs, verify security policy decisions, and review session status to demonstrate practical firewall monitoring and troubleshooting.

The task focuses on identifying allowed and denied traffic, validating policy matches, and interpreting firewall log and session information.

## Requirements

- Palo Alto PA-VM firewall running PAN-OS 11.0.0.
- Existing Enterprise Internet Edge lab topology.
- EXT-PC in the Untrust zone.
- LAN-PC in the Trust zone.
- DMZ-PC and Ubuntu Web Server in the DMZ zone.
- Configured security policies with traffic logging enabled.
- Existing NAT and security policy configuration from previous tasks.

## Design

This task reuses the Enterprise Internet Edge topology.

| Device | Zone / Network | IP Address |
|---|---|---|
| EXT-PC | Untrust | 10.0.137.101 |
| PA ethernet1/1 | Untrust | 10.0.137.2/24 |
| PA ethernet1/2 | DMZ | 192.168.10.1/24 |
| DMZ-PC | DMZ | 192.168.10.10 |
| Ubuntu Web Server | DMZ | 192.168.10.20 |
| PA ethernet1/3 | Trust | 192.168.20.1/24 |
| LAN-PC | Trust | 192.168.20.10 |

## Configuration Steps

No additional firewall configuration changes were required for this task.

The existing security policies and logging configuration from previous tasks were reused.

The following existing policies were analyzed:

- `Allow-Untrust-to-DMZ-DNAT` – permits external HTTP traffic to the published DMZ web server.
- `Block-Trust-to-DMZ-Host` – denies Trust-to-DMZ traffic matching the configured rule.
- `Allow-Trust-to-DMZ` – permits other matching Trust-to-DMZ traffic according to its policy conditions.

## CLI Verification

The following CLI commands were used:

1. Query traffic logs for EXT-PC source traffic.
2. Query denied traffic events.
3. Test the Trust-to-DMZ ICMP security policy match.
4. Check active sessions between EXT-PC and the DMZ web server.

Actual commands and observed CLI outputs are documented in:

- `cli-commands.txt`
- `cli-output.txt`

### Allowed Traffic Log Analysis

The traffic log query for EXT-PC (`10.0.137.101`) showed successful external HTTP traffic.

Observed details:

- Source zone: Untrust
- Destination zone: DMZ
- Destination address in the log: `10.0.137.2`
- Destination port: TCP/80
- Action: Allow
- Security policy: `Allow-Untrust-to-DMZ-DNAT`
- Session end reason: `tcp-fin`

The `tcp-fin` end reason indicates that the TCP session ended through normal FIN termination.

![CLI Allowed Traffic Logs](01-cli-allowed-traffic-logs.png)

### Denied Traffic Log Analysis

The denied traffic query returned four recorded deny events.

Observed details:

- Source: `192.168.20.10` (LAN-PC)
- Destination: `192.168.10.10` (DMZ-PC)
- Source zone: Trust
- Destination zone: DMZ
- Application: ping
- Action: Deny
- Security policy: `Block-Trust-to-DMZ-Host`
- Session end reason: `policy-deny`

These events demonstrate that the firewall correctly enforced the configured Trust-to-DMZ restriction.

![CLI Denied Traffic Logs](02-cli-denied-traffic-logs.png)

### Security Policy Match Verification

The `test security-policy-match` command was used to verify the expected ICMP policy decision.

The firewall matched:

- Rule: `Block-Trust-to-DMZ-Host`
- Rule index: 6
- Source zone: Trust
- Destination zone: DMZ
- Action: Deny

This confirms that the configured security policy blocks the tested traffic.

![CLI Security Policy Match](03-cli-security-policy-match.png)

### Session Status Verification

The session query for EXT-PC and the DMZ web server returned:

`No Active Sessions`

This indicates that no matching active session existed at the time of the query. It does not indicate a connectivity failure; the earlier HTTP connectivity test was successful.

![CLI Session Status](04-cli-session-status.png)

## Traffic Flow and Testing

| Test | Source | Destination | Expected / Observed Result |
|---|---|---|---|
| External HTTP access | EXT-PC | DMZ Web Server | Allowed |
| Trust-to-DMZ ICMP | LAN-PC | DMZ-PC | Denied |
| Security policy match | Trust | DMZ | Block rule matched |
| Active session lookup | EXT-PC | DMZ Web Server | No active session at query time |

### GUI Traffic Log Analysis

The Palo Alto WebUI was used to review the recorded traffic events.

The denied traffic filter showed the four Trust-to-DMZ deny events.

![GUI Denied Traffic Logs](05-gui-denied-traffic-logs.png)

The EXT-PC source filter showed the external HTTP traffic records, including the successful allow events.

![GUI Allowed HTTP Traffic Logs](06-gui-allowed-http-traffic-logs.png)

## Troubleshooting

During the earlier NAT and security policy implementation, external HTTP traffic required correction of the security policy destination matching.

The destination in the Untrust-to-DMZ security rule was corrected to the original pre-NAT public address `10.0.137.2`, while retaining the DMZ destination zone.

After committing the correction:

- NAT policy matching identified the destination translation to `192.168.10.20`.
- Security policy matching permitted the external HTTP traffic.
- The EXT-PC TCP port 80 test succeeded.
- Traffic logs recorded the allowed HTTP sessions.

The Trust-to-DMZ ICMP deny events were also reviewed. These were expected policy decisions, not firewall failures.

## Result

Successfully completed traffic log analysis and policy troubleshooting using Palo Alto CLI and WebUI.

The task demonstrated:

- Identification of allowed and denied traffic.
- Verification of security policy decisions.
- Analysis of traffic log fields and session end reasons.
- Review of active session status.
- Correlation of CLI verification with GUI traffic logs.

## Notes and Limitations

- The task reused the existing Enterprise Internet Edge configuration without introducing additional policy changes.
- The traffic logs include previously recorded events; historical events may reflect earlier policy configurations.
- The active session query represents the state at the time it was executed.
- Application identification appeared as `unknown-tcp` in the observed external HTTP traffic logs.
- This task validates firewall policy enforcement and log analysis; it does not demonstrate licensed threat-signature detection.