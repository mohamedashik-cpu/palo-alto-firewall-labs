# IPsec VPN Troubleshooting

## 1. Objective
Diagnose Phase 1 (IKE) and Phase 2 (IPsec) tunnel state on `PA-FW01` (PAN-OS 11.0.0) using GUI status monitors, System VPN logs, and CLI operational/test commands.

## 2. Diagnostic Checklist & Commands

| Layer / Check | GUI Location | CLI Command | Purpose |
| :--- | :--- | :--- | :--- |
| Tunnel & Gateway State | **NETWORK > IPSec Tunnels** (`IKE Info` / `Tunnel Info`) | `show vpn flow name IPsec-Tunnel-Branch` | Verifies tunnel interface binding, encapsulation, and active flow state |
| Phase 1 (IKE SA) | **NETWORK > IPSec Tunnels > IKE Info** | `show vpn ike-sa gateway IKE-GW-Branch` | Checks whether Phase 1 IKE Security Association is established |
| Phase 2 (IPsec SA) | **NETWORK > IPSec Tunnels > Tunnel Info** | `show vpn ipsec-sa tunnel IPsec-Tunnel-Branch` | Checks active ESP SPIs, encryption, and packet counters |
| Manual SA Initiation | N/A (CLI / GUI Test) | `test vpn ike-sa gateway IKE-GW-Branch` / `test vpn ipsec-sa tunnel IPsec-Tunnel-Branch` | Manually triggers Phase 1 and Phase 2 negotiation without waiting for interesting traffic |
| VPN System Logs | **MONITOR > Logs > System** (`subtype eq vpn`) | `show log system subtype equal vpn direction equal backward` | Identifies root cause (peer unreachable, PSK mismatch, crypto mismatch, or Proxy ID mismatch) |

## 3. Steps
1. Inspect `IKE Info` and `Tunnel Info` under **NETWORK > IPSec Tunnels** and filter **MONITOR > Logs > System** with `( subtype eq vpn )`.
2. Run `show vpn` and `test vpn` operational commands in CLI to trigger negotiation and inspect SA state and VPN system logs.

![VPN Troubleshooting GUI](./01-vpn-troubleshooting-gui.png)

## 4. CLI Verification

```text
set cli pager off
show vpn flow name IPsec-Tunnel-Branch
show vpn gateway name IKE-GW-Branch
show vpn ike-sa gateway IKE-GW-Branch
show vpn ipsec-sa tunnel IPsec-Tunnel-Branch
test vpn ike-sa gateway IKE-GW-Branch
test vpn ipsec-sa tunnel IPsec-Tunnel-Branch
show log system subtype equal vpn direction equal backward
```

![VPN Troubleshooting CLI Verification](./02-vpn-troubleshooting-cli.png)

## 5. Summary
* Separating Phase 1 (`show vpn ike-sa`) from Phase 2 (`show vpn ipsec-sa`) isolates whether failures occur during peer authentication/crypto negotiation or traffic-selector/ESP setup.
* In a single-firewall lab without an active peer at `192.168.30.254`, `test vpn` initiates negotiation attempts while system VPN logs confirm peer unreachability rather than configuration syntax errors.