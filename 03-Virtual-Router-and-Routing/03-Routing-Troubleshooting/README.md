# Routing Troubleshooting

## 1. Objective
Validate a structured PAN-OS routing troubleshooting workflow on `PA-FW01` using `test routing fib-lookup`, FIB inspection (`show routing fib`), ARP next-hop checks (`show arp all`), and session/global counter verification.

## 2. Troubleshooting Scenarios & Findings

| Scenario | Test / Command | Observed Result on `PA-FW01` |
| :--- | :--- | :--- |
| Specific Static Route Lookup | `test routing fib-lookup virtual-router default ip 10.10.10.50` | Matches `10.10.10.0/24` via `192.168.10.254` (`ethernet1/2`, metric `10`) |
| Default Route Fallback | `test routing fib-lookup virtual-router default ip 172.16.99.10` | Matches `0.0.0.0/0` via `192.168.30.2` (`ethernet1/1`, flags `ug`) |
| ARP Next-Hop Check | `show arp all` | Active complete (`c`) ARP entries for `192.168.10.10` (`ethernet1/2`) and `192.168.20.10` (`ethernet1/3`); no ARP reply from `192.168.10.254` |
| FIB & Counter Inspection | `show routing fib` / `show counter global filter packet-filter yes delta yes` | 8 IPv4 FIB entries (`MTU 1500`); counters show `session_installed` (`1`), `flow_fwd_l3_mcast_drop` (`8`), and `flow_host_service_deny` (`10`) |

## 3. CLI Verification

### FIB Lookup Testing (Static Route vs. Default Route Fallback)
```text
test routing fib-lookup virtual-router default ip 10.10.10.50
test routing fib-lookup virtual-router default ip 172.16.99.10

ARP Table, FIB Entries & Global Counters

show arp all
show routing fib
show session all
show counter global filter packet-filter yes delta yes