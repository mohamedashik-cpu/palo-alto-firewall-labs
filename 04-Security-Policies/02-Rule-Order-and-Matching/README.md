# Rule Order and Matching

## 1. Objective
Observe top-to-bottom first-match rule evaluation in PAN-OS Security Policies on `PA-FW01`, identify how a broader `Allow` rule above a `Deny` rule shadows the `Deny` rule, and verify policy order via CLI.

## 2. Observed Running Policy Order

| Index | Rule Name | From / Source | To / Destination | Action | Observed Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `Allow-Trust-to-DMZ` | `any` / `any` | `DMZ` / `any` | `allow` | Matches first; `VPCS` ping to `192.168.10.10` succeeds |
| `2` | `Block-Trust-to-DMZ-Host` | `Trust` / `any` | `DMZ` / `any` | `deny` | Shadowed when placed below `Allow-Trust-to-DMZ` |
| `3` | `intrazone-default` | `any` / `any` | `any` / `any` | `allow` | Built-in intrazone default rule |
| `4` | `interzone-default` | `any` / `any` | `any` / `any` | `deny` | Built-in interzone default rule |

## 3. Step-by-Step Configuration & Test
1. Navigate to **POLICIES > Security** and create `Block-Trust-to-DMZ-Host` (`From: Trust`, `To: DMZ`, `Action: Deny`).
2. Test ping from `VPCS` to `192.168.10.10` while `Allow-Trust-to-DMZ` sits at `index: 1` above `Block-Trust-to-DMZ-Host` (`index: 2`) — traffic is allowed because first match wins.
3. Move `Block-Trust-to-DMZ-Host` above `Allow-Trust-to-DMZ` and **Commit** to enforce the `Deny` rule first.

![Security Rule Order GUI](./01-rule-order-gui.png)

## 4. Verification

```text
show running security-policy