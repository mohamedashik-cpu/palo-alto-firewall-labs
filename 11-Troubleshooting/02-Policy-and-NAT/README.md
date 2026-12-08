# Policy and NAT Troubleshooting

## 1. Objective
Simulate packet lookups against Security and NAT rulebases on `PA-FW01` (PAN-OS 11.0.0) using WebUI **Test Policy Match** and CLI `test security-policy-match` / `test nat-policy-match` commands.

## 2. Verified Policy & NAT Match Results (`PA-FW01`)

| Test Flow | Command / Check | Matched Rule & Result |
| :--- | :--- | :--- |
| `Trust` -> `Untrust` (`192.168.20.10` -> `8.8.8.8`, TCP `443`) | `test security-policy-match` | `"Allow-Trust-to-Untrust; index: 4"` -> `action allow` |
| `Trust` -> `DMZ` (`192.168.20.10` -> `192.168.10.10`, ICMP) | `test security-policy-match` | `"Block-Trust-to-DMZ-Host; index: 6"` -> `action deny` (evaluated ahead of `Allow-Trust-to-DMZ` at index 7) |
| `Trust` -> `Untrust` (`192.168.20.10` -> `8.8.8.8`, TCP `443`) | `test nat-policy-match` | `SNAT-Trust-to-Untrust-DIPP` (index 1) -> `192.168.20.10:0 => 192.168.30.131:35818 (6), ethernet1/1` |
| `Untrust` -> `Untrust` (`8.8.8.8` -> `192.168.30.131`, TCP `80`) | `test nat-policy-match` | `DNAT-Untrust-to-DMZ-Server` (index 2) -> `192.168.30.131:80 => 192.168.10.10:80` |

## 3. Steps
1. Open **POLICIES > Security** (and **POLICIES > NAT**), click **Test Policy Match**, and run simulated lookups for `Trust` -> `Untrust` and `Untrust` -> `DMZ` flows.
2. Execute CLI `test security-policy-match`, `test nat-policy-match`, and `show running nat-policy` commands to confirm rule ordering and translations.

![Policy and NAT Troubleshooting GUI](./01-policy-nat-troubleshooting-gui.png)

## 4. CLI Verification

```text
set cli pager off
test security-policy-match from Trust to Untrust source 192.168.20.10 destination 8.8.8.8 protocol 6 destination-port 443
test security-policy-match from Trust to DMZ source 192.168.20.10 destination 192.168.10.10 protocol 1
test nat-policy-match from Trust to Untrust source 192.168.20.10 destination 8.8.8.8 protocol 6 destination-port 443
test nat-policy-match from Untrust to Untrust source 8.8.8.8 destination 192.168.30.131 protocol 6 destination-port 80
show running nat-policy
```

![Policy and NAT Troubleshooting CLI Verification](./02-policy-nat-troubleshooting-cli.png)

## 5. Summary
* **Rule Order Verification:** `Block-Trust-to-DMZ-Host` (index 6) matches before `Allow-Trust-to-DMZ` (index 7), confirming top-down rule evaluation.
* **NAT vs. Security Zone Logic:** Outbound SNAT translates `192.168.20.10` to `192.168.30.131` via `SNAT-Trust-to-Untrust-DIPP`, while inbound DNAT matches `from Untrust to Untrust` on `192.168.30.131` and translates the destination to `192.168.10.10`.