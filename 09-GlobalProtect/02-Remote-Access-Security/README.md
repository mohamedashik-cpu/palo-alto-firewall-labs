# Remote Access Security

## 1. Objective
Enforce zone-based security policy controls and security profile inspection for GlobalProtect remote-access traffic (`VPN` zone) on `PA-FW01` (PAN-OS 11.0.0).

## 2. Verified Configuration & Log Findings (`PA-FW01`)

| Control / Check | Observed State on `PA-FW01` | Purpose |
| :--- | :--- | :--- |
| Security Policy | `Allow-GP-VPN-to-Trust` (`from VPN`, `to Trust`, `source any`, `destination any`, `application any`, `service application-default`, `action allow`) | Permits remote VPN client traffic toward internal `Trust` network segments |
| Security Profile Group | `Strict-Security-Group` attached to `Allow-GP-VPN-to-Trust` | Applies antivirus, anti-spyware, vulnerability protection, URL filtering, and file blocking inspection |
| Zone Membership | `VPN` zone bound to `layer3 [ tunnel.1 tunnel.2 ]` | Groups site-to-site IPsec (`tunnel.1`) and GlobalProtect (`tunnel.2`) tunnel interfaces under the `VPN` zone |
| VPN System Logs | `ike-config-p1-success` and `ike-config-p2-success` at `2026/12/08 14:13:12` / `14:13:25`; earlier `13:06:20` retransmission limit / stale SA cleanup for `192.168.30.254` | Confirms daemon reload after commit and expected peer timeout behavior in a standalone lab |

## 3. Steps
1. Create security policy `Allow-GP-VPN-to-Trust` from `VPN` to `Trust` with `application-default` and `Strict-Security-Group`, then **Commit**.
2. Inspect **MONITOR > Logs > GlobalProtect** (empty until an active GlobalProtect client connects) and verify policy, `VPN` zone, and VPN system logs via CLI.

![Remote Access Security GUI](./01-gp-remote-access-security-gui.png)

## 4. CLI Verification

```text
configure
show rulebase security rules Allow-GP-VPN-to-Trust
show zone VPN
exit
show log system subtype equal vpn direction equal backward
```

![Remote Access Security CLI Verification](./02-gp-remote-access-security-cli.png)

## 5. Summary
* Remote access security requires explicit inter-zone security rules (`VPN` -> `Trust`) rather than relying solely on GlobalProtect Portal and Gateway setup.
* Attaching `Strict-Security-Group` enforces layered threat prevention on allowed `VPN` -> `Trust` traffic while system VPN logs confirm clean post-commit daemon loading.