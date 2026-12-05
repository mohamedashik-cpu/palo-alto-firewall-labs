# Virtual Router and Routing

## 1. Module Overview
Configure and verify virtual router forwarding on `PA-FW01` (PAN-OS 11.0.0) across static/default routing, OSPF dynamic routing, and data-plane routing troubleshooting.

## 2. Lab Topology & Interfaces
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0) using the `default` virtual router
* **WAN (`ethernet1/1`):** DHCP client (`192.168.30.131/24`, gateway `192.168.30.2`) connected to `WAN-Cloud`
* **DMZ (`ethernet1/2`):** `192.168.10.1/24` connected to `DMZ-PC` (`192.168.10.10`)
* **LAN (`ethernet1/3`):** `192.168.20.1/24` connected to `LAN-PC` (`192.168.20.10`)

## 3. Topics in This Module

| Folder | Topic | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Static-and-Default-Routes` | Static and Default Routes | `show routing route`, `test routing fib-lookup` (`10.10.10.0/24` via `192.168.10.254` on `ethernet1/2`), `01-routing-table.png`, `02-static-route-fib-lookup.png` |
| `02-Dynamic-Routing` | Dynamic Routing | OSPF Router ID `1.1.1.1`, Area `0.0.0.0` on `ethernet1/2`, `show routing protocol ospf summary` / `interface` / `neighbor`, `01-ospf-config.png`, `02-ospf-cli-verification.png` |
| `03-Routing-Troubleshooting` | Routing Troubleshooting | `test routing fib-lookup` (specific route vs. `0.0.0.0/0` fallback), `show arp all`, `show routing fib`, `show session all`, `show counter global`, `01-fib-lookup-troubleshooting.png`, `02-arp-and-fib-table.png` |

## 4. Core Operational Commands
```text
show routing route
test routing fib-lookup virtual-router default ip <destination-ip>
show routing fib
show arp all
show routing protocol ospf summary
show routing protocol ospf interface
show session all
show counter global filter packet-filter yes delta yes