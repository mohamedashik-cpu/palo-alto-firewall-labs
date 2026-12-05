# Application Identification

## 1. Objective
Observe how PAN-OS Application-ID (App-ID) categorizes applications in **OBJECTS > Applications** and verify live application identification on `PA-FW01` via active sessions and data-plane counters.

## 2. Live Verification Findings

| Check / Counter | Observed Value on `PA-FW01` | What It Shows |
| :--- | :--- | :--- |
| GUI App Search (`ping-tunnel`) | Category `networking`, Subcategory `encrypted-tunnel`, Risk `4`, Tag `Proxy Avoidance` | App-ID classifies evasive/tunneling applications by risk and behavior |
| Active Sessions (`show session all`) | Sessions `173`–`179` (`ACTIVE`, `FLOW`, `NS`), `192.168.20.10` -> `192.168.30.2` | PAN-OS identified the active traffic application as `ping` |
| `appid_ident_by_icmp` | `19` (over `412.447s`) | `19` sessions identified as ICMP by App-ID (`session_allocated` = `19`, `session_installed` = `19`) |
| `ctd_process` / `dfa_sw` | `ctd_process` = `19`, `dfa_sw` = `38` | Content/App-ID processing and DFA signature matching executed on the traffic |

## 3. Steps
1. Open **OBJECTS > Applications** and inspect `ping-tunnel` to view its category, subcategory, risk, and characteristics.
2. Start continuous ping (`ping 192.168.30.2 -t`) from `VPCS` (`192.168.20.10`).
3. Run the CLI verification commands on `PA-FW01`.

![Application Identification GUI](./01-app-identification-gui.png)

## 4. CLI Verification

```text
set cli pager off
show session all
show counter global filter packet-filter yes delta yes
```

![Application Identification CLI Verification](./02-app-identification-cli.png)

## 5. Summary
* PAN-OS App-ID identifies applications dynamically (shown as `ping` in `show session all` and tracked by `appid_ident_by_icmp` = `19`).
* GUI inspection under **OBJECTS > Applications** reveals risk ratings (`1`–`5`), categories, and behavioral characteristics such as `Evasive` and `Tunnels Other Apps`.