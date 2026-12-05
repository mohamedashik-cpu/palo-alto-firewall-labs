# Policy Logging and Troubleshooting

## 1. Objective
Validate security policy logging and structured troubleshooting on `PA-FW01` using **MONITOR > Logs > Traffic**, session table inspection (`show session all`), and packet-filter global counters (`show counter global`) to confirm policy enforcement.

## 2. Live Troubleshooting & Counter Findings

| Verification Step | Command / View | Observed Output on `PA-FW01` | Meaning |
| :--- | :--- | :--- | :--- |
| Disable CLI Pager | `set cli pager off` | Pager disabled | Prints full CLI outputs without `less` pagination |
| Session Table Check | `show session all` | `No Active Sessions` | Denied traffic is dropped during session setup before an active session is created |
| App-ID Counter | `show counter global filter packet-filter yes delta yes` | `appid_ident_by_icmp`: `11` | PAN-OS identified 11 incoming ICMP ping packets |
| Policy Drop Counter | `show counter global filter packet-filter yes delta yes` | `flow_policy_deny`: `11` (`Session setup: denied by policy`) | All 11 ICMP packets were explicitly dropped by the matching Security Policy (`Block-Trust-to-DMZ-Host`) |
| Traffic Logs | `MONITOR > Logs > Traffic` | Logged `deny` entries (`ping`) | Confirms source/destination zones, rule match, and drop action |

## 3. Step-by-Step Verification
1. Confirm **Log at Session End** is enabled on the security rules in **POLICIES > Security** and committed.
2. Generate ICMP ping traffic from `VPCS` (`192.168.20.10`) toward `DMZ-PC` (`192.168.10.10`) and inspect **MONITOR > Logs > Traffic**.

![Policy Traffic Logs GUI](./01-policy-traffic-logs-gui.png)

3. Run operational troubleshooting commands in the `PA-FW01` CLI (`admin@PA-FW01>`):

```text
set cli pager off
show session all
show counter global filter packet-filter yes delta yes