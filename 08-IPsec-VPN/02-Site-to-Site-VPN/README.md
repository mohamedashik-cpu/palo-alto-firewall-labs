# Site-to-Site IPsec VPN

## 1. Objective
Configure a route-based Site-to-Site IPsec VPN tunnel on `PA-FW01` (PAN-OS 11.0.0) using `tunnel.1`, `IKE-GW-Branch`, `IPsec-Tunnel-Branch`, static routing, and zone-based security policy.

## 2. Live CLI & Configuration Findings

| Component / Check | Observed Configuration on `PA-FW01` | What It Shows |
| :--- | :--- | :--- |
| IKE Gateway (`IKE-GW-Branch`) | `version ikev2`, `ike-crypto-profile IKE-Crypto-Lab01`, interface `ethernet1/1`, peer `192.168.30.254`, PSK configured | Phase 1 gateway parameters are defined for `IKEv2` toward `192.168.30.254` |
| IPsec Tunnel (`IPsec-Tunnel-Branch`) | `ike-gateway IKE-GW-Branch`, `ipsec-crypto-profile IPsec-Crypto-Lab01`, `tunnel-interface tunnel.1` | Phase 2 auto-key tunnel is bound to `tunnel.1` and the Phase 1 gateway |
| Static Route (`Route-to-Branch-VPN`) | `interface tunnel.1`, `metric 10`, `destination Route-to-Branch` | Route points to `tunnel.1` (ensure `destination` is set to target prefix `192.168.50.0/24` before live routing) |
| IKE SA Status (`show vpn ike-sa`) | `IKE SA for gateway ID 1 not found.` | Expected in a single-node lab without an active remote VPN peer negotiating IKE |

## 3. Steps
1. Create the `VPN` Layer 3 zone and `tunnel.1` interface under **NETWORK**.
2. Create `IKE-GW-Branch` under **NETWORK > Network Profiles > IKE Gateways** referencing `IKE-Crypto-Lab01`.
3. Create `IPsec-Tunnel-Branch` under **NETWORK > IPsec Tunnels** referencing `tunnel.1`, `IKE-GW-Branch`, and `IPsec-Crypto-Lab01`.
4. Add static route `Route-to-Branch-VPN` via `tunnel.1` and security policy `Allow-Trust-VPN`, then **Commit** and verify via CLI.

![Site-to-Site VPN GUI](./01-site-to-site-vpn-gui.png)

## 4. CLI Verification

```text
set cli pager off
configure
show network ike gateway IKE-GW-Branch
show network tunnel ipsec IPsec-Tunnel-Branch
show network virtual-router default routing-table ip static-route Route-to-Branch-VPN
exit
show vpn ike-sa gateway IKE-GW-Branch
show vpn ipsec-sa tunnel IPsec-Tunnel-Branch
```

![Site-to-Site VPN CLI Verification](./02-site-to-site-vpn-cli.png)

## 5. Summary
* Palo Alto Networks implements route-based IPsec VPNs by binding an IPsec tunnel to a logical `tunnel` interface in a dedicated security zone (`VPN`).
* Verifying gateway, tunnel, route, and SA operational state confirms configuration syntax and highlights when no remote peer is actively bringing up tunnels.