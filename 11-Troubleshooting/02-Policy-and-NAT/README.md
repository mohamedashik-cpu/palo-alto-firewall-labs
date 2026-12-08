# Policy and NAT Troubleshooting

## 1. Objective
Simulate packet lookups against Security and NAT rulebases on `PA-FW01` (PAN-OS 11.0.0) using WebUI **Test Policy Match** and CLI `test security-policy-match` / `test nat-policy-match` commands.

## 2. Diagnostic Tools & Commands

| Check | WebUI / CLI Command | Purpose |
| :--- | :--- | :--- |
| Security Policy Match | `POLICIES > Security > Test Policy Match` / `test security-policy-match` | Identifies which security rule and action (`allow`/`deny`) a test packet matches |
| NAT Policy Match | `POLICIES > NAT > Test Policy Match` / `test nat-policy-match` | Verifies source/destination NAT rule matching and translated IP address |
| Active NAT Policy Table | `show running nat-policy` | Displays active dataplane NAT rules and zone mappings |

## 3. Steps
1. Minimize Policy Optimizer if needed, click **Test Policy Match** under **POLICIES > Security**, and test a `Trust` -> `Untrust` flow (`192.168.20.10` -> `8.8.8.8`, TCP `443`).
2. Run **Test Policy Match** under **POLICIES > NAT** for the same flow to verify source NAT translation, then run the matching CLI `test` and `show running nat-policy` commands.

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
* **Test Policy Match** lets you verify rule order, zone selection, and NAT translations immediately without waiting for live traffic.
* Checking both Security Policy and NAT Policy matches prevents misunderstandings around pre-NAT vs. post-NAT zones and IP translations.