# NAT Troubleshooting

## 1. Objective
Troubleshoot and verify NAT policy evaluation, DIPP pool capacity, active source-NAT sessions, and NAT global counters on `PA-FW01` (PAN-OS 11.0.0).

## 2. Live NAT Troubleshooting Findings

| Diagnostic Check | Command | Observed Output on `PA-FW01` | Finding |
| :--- | :--- | :--- | :--- |
| DIPP Pool State | `show running ippool` | `SNAT-Trust-to-Untrust-DIPP` (`Dynamic IP/Port`): `129024` available, `Mem Size` `20344`, `Ratio` `2` | Healthy translation port pool capacity |
| Active Source NAT Sessions | `show session all filter nat source` | Sessions `132`–`138` (`ACTIVE`, `FLOW`, `NS`): `192.168.20.10` -> `192.168.30.131` toward `192.168.30.2` | Active ICMP sessions confirmed with `NS` flag |
| NAT Global Counters | `show counter global filter category nat delta yes` | Over `265.446s`: `nat_dynamic_port_xlat` (`25`), `nat_dynamic_port_release` (`18`) | Dynamic ports are allocated on session setup and released on session teardown |
| Single Session Detail | `show session id 137` | Pass numeric ID directly without angle brackets (`< >`) | Displays full bidirectional flow (`c2s` / `s2c`) and matched NAT rule |

## 3. Step-by-Step Verification

1. Generate continuous ICMP traffic from `VPCS` (`192.168.20.10`) to `192.168.30.2` and inspect NAT translation details in **MONITOR > Logs > Traffic**.

![NAT Troubleshooting Traffic Log GUI](./01-nat-troubleshooting-gui.png)

2. Run NAT troubleshooting commands on `PA-FW01` (`admin@PA-FW01>`):

```text
set cli pager off
show running ippool
show session all filter nat source
show counter global filter category nat delta yes
show session id 137