# Troubleshooting

## 1. Module Overview
Diagnose network reachability, security/NAT policy evaluation, packet capture stages, session flow, and dataplane counters on `PA-FW01` (PAN-OS 11.0.0) using WebUI workflows and CLI operational commands.

## 2. Lab Environment
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Management / Untrust Interface:** `ethernet1/1` (`192.168.30.131/24`, `Untrust`, `vr:default`; management `192.168.30.150`)
* **DMZ & Trust Interfaces:** `ethernet1/2` (`192.168.10.1/24`, `DMZ`), `ethernet1/3` (`192.168.20.1/24`, `Trust`)
* **VPN Tunnel Interfaces:** `tunnel.1`, `tunnel.2` (`VPN`, `vr:default`)

## 3. Labs in This Module

| Folder | Lab | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Connectivity` | Connectivity Troubleshooting | Verified `ping` (`0%` loss), `4` complete ARP entries, and interface/zone/VR status (`ethernet1/1`–`1/3`, `tunnel.1`–`2`), `01-connectivity-troubleshooting-gui.png`, `02-connectivity-troubleshooting-cli.png` |
| `02-Policy-and-NAT` | Policy and NAT Troubleshooting | Verified `test security-policy-match` (`Allow-Trust-to-Untrust` allow, `Block-Trust-to-DMZ-Host` deny), `test nat-policy-match` (`SNAT-Trust-to-Untrust-DIPP`, `DNAT-Untrust-to-DMZ-Server`), and `show running nat-policy`, `01-policy-nat-troubleshooting-gui.png`, `02-policy-nat-troubleshooting-cli.png` |
| `03-Packet-Capture-and-Session-Flow` | Packet Capture and Session Flow | Configured packet capture stages (`rx.pcap`, `fw.pcap`, `tx.pcap`, `drop.pcap`), inspected `show session info`/`all`, `debug dataplane packet-diag show setting`, and `show counter global filter delta yes`, `01-packet-capture-session-flow-gui.png`, `02-packet-capture-session-flow-cli.png` |

## 4. Key Takeaways
* **Structured Isolation Order:** Verify Layer 1–3 connectivity (`ping`, ARP, interfaces/routing) first, validate Security and NAT policy match order next, and use packet capture plus session/global counters for packet-level root cause analysis.
* **Operational Hygiene:** Disable active packet capture stages and filters after collecting `.pcap` evidence so dataplane resources remain free.