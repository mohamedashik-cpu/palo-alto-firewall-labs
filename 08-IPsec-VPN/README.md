# IPsec VPN

## 1. Module Overview
Configure route-based Site-to-Site IPsec VPN cryptographic profiles, IKE gateway, IPsec tunnel interface, routing/policy bindings, and operational troubleshooting on `PA-FW01` (PAN-OS 11.0.0).

## 2. Lab Topology & Parameters
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Local WAN (`ethernet1/1`):** `192.168.30.131/24` (`Untrust` zone)
* **Simulated Remote Peer IP:** `192.168.30.254`
* **Tunnel Interface & Zone:** `tunnel.1` (`VPN` zone, `default` Virtual Router)
* **Crypto Profiles:** `IKE-Crypto-Lab01` (`aes-256-cbc`, `sha256`, `group14`, 8h) and `IPsec-Crypto-Lab01` (`esp`, `aes-256-cbc`, `sha256`, `group14`, 1h)

## 3. Labs in This Module

| Folder | Lab | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-IKE-and-IPsec` | IKE and IPsec Crypto Profiles | `IKE-Crypto-Lab01` and `IPsec-Crypto-Lab01` verified in config mode, `01-ike-ipsec-crypto-gui.png`, `02-ike-ipsec-crypto-cli.png` |
| `02-Site-to-Site-VPN` | Site-to-Site IPsec VPN | `IKE-GW-Branch` (`IKEv2`), `IPsec-Tunnel-Branch` on `tunnel.1`, static route `Route-to-Branch-VPN`, `Trust` <-> `VPN` policy, `01-site-to-site-vpn-gui.png`, `02-site-to-site-vpn-cli.png` |
| `03-VPN-Troubleshooting` | IPsec VPN Troubleshooting | `show vpn flow`, `show vpn gateway`, SA checks, `test vpn` initiation, `subtype eq vpn` logs, `01-vpn-troubleshooting-gui.png`, `02-vpn-troubleshooting-cli.png` |

## 4. Lab Environment Notes
* In a single-firewall lab without a live peer at `192.168.30.254`, `PA-FW01` loads Phase 1 and Phase 2 configurations cleanly and initiates outbound IKEv2 negotiation, while tunnel status remains `init` / red without peer replies.

## 5. Core Verification Commands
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