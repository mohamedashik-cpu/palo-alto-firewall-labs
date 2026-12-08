# IKE and IPsec Crypto Profiles

## 1. Objective
Create and verify IKE Crypto (Phase 1) and IPsec Crypto (Phase 2) profiles on `PA-FW01` (PAN-OS 11.0.0) in preparation for IPsec VPN tunneling.

## 2. Live CLI & Configuration Findings

| Profile / Check | Observed Configuration on `PA-FW01` | What It Shows |
| :--- | :--- | :--- |
| IKE Crypto (`IKE-Crypto-Lab01`) | `hash sha256`, `dh-group group14`, `encryption aes-256-cbc`, `lifetime hours 8` | Defines Phase 1 IKE SA cryptographic parameters and 8-hour key lifetime |
| IPsec Crypto (`IPsec-Crypto-Lab01`) | `esp` with `authentication sha256` and `encryption aes-256-cbc`, `dh-group group14`, `lifetime hours 1` | Defines Phase 2 ESP protection, DH group 14, and 1-hour lifetime |

## 3. Steps
1. Create `IKE-Crypto-Lab01` under **NETWORK > Network Profiles > IKE Crypto**.
2. Create `IPsec-Crypto-Lab01` under **NETWORK > Network Profiles > IPsec Crypto**.
3. **Commit** the configuration and verify both profiles via GUI and CLI.

![IKE and IPsec Crypto GUI](./01-ike-ipsec-crypto-gui.png)

## 4. CLI Verification

```text
set cli pager off
configure
show network ike crypto-profiles ike-crypto-profiles IKE-Crypto-Lab01
show network ike crypto-profiles ipsec-crypto-profiles IPsec-Crypto-Lab01
exit
```

![IKE and IPsec Crypto CLI Verification](./02-ike-ipsec-crypto-cli.png)

## 5. Summary
* `IKE-Crypto-Lab01` and `IPsec-Crypto-Lab01` establish strong baseline cryptography (`aes-256-cbc`, `sha256`, `group14`) for Phase 1 and Phase 2 negotiations.
* CLI verification confirms exact profile parameters committed on `PA-FW01` before building the VPN tunnel.