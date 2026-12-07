# Application-Based Policies

## 1. Objective
Configure an Application-ID based security policy (`Allow-Trust-to-Untrust-Ping`) on `PA-FW01` (PAN-OS 11.0.0), position it above broader rules, and verify policy matching via GUI and CLI.

## 2. Live Verification Findings

| Check | Observed Result on `PA-FW01` | Key Takeaway |
| :--- | :--- | :--- |
| Policy Index Ordering (`show running security-policy`) | `Allow-Trust-to-Untrust-Ping` at `index: 1`; `Allow-Trust-to-Untrust` at `index: 4` | Specific App-ID rules should sit above broader `any`-application rules |
| Policy Match Test (`test security-policy-match ... protocol 1 application ping`) | Matched `"Allow-Trust-to-Untrust-Ping; index: 1"` (`0:ping/icmp/any/any`, `action allow`) | Passing `protocol 1` (ICMP) tests exact zone, IP, protocol, and App-ID match |

## 3. Steps
1. Navigate to **POLICIES > Security** and create `Allow-Trust-to-Untrust-Ping` (`Trust` -> `Untrust`, `application: ping`, `action: allow`).
2. Move `Allow-Trust-to-Untrust-Ping` above `Allow-Trust-to-Untrust` (`index: 1`) and **Commit**.
3. Verify rule index and test matching traffic on `PA-FW01` CLI.

![Application-Based Policy GUI](./01-app-based-policy-gui.png)

## 4. CLI Verification

```text
set cli pager off
show running security-policy
test security-policy-match from Trust to Untrust source 192.168.20.10 destination 192.168.30.2 protocol 1 application ping
```

![Application-Based Policy CLI Verification](./02-app-based-policy-cli.png)

## 5. Summary
* PAN-OS evaluates security policies top-to-bottom, so placing specific App-ID rules (`index: 1`) ahead of broader rules prevents shadowing.
* `test security-policy-match` with `protocol 1` confirms that `Allow-Trust-to-Untrust-Ping` matches `ping` traffic from `192.168.20.10` (`Trust`) to `192.168.30.2` (`Untrust`).