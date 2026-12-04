
# Module 02: Interfaces and Zones

## 1. Module Overview
This module builds a three-zone enterprise firewall topology in PNETLab (`Untrust`, `DMZ`, `Trust`) connected to `PA-FW01` (`ethernet1/1`, `ethernet1/2`, `ethernet1/3`), configures Layer 3 interfaces and security zones, enables ICMP ping verification via an Interface Management Profile, and validates default inter-zone blocking (`interzone-default`).

## 2. Lab Topology & Addressing Summary

| Interface | Role / Zone | Connected Endpoint | IPv4 Address | Virtual Router |
| :--- | :--- | :--- | :--- | :--- |
| `ethernet1/1` | `Untrust` (WAN) | `WAN-Cloud` | DHCP Client | `default` |
| `ethernet1/2` | `DMZ` | `DMZ-PC` (`eth0`) | `192.168.10.1/24` | `default` |
| `ethernet1/3` | `Trust` (LAN) | `LAN-PC` (`eth0`) | `192.168.20.1/24` | `default` |

## 3. Labs in This Module

| Lab Subfolder | Topic | Key Artifacts |
| :--- | :--- | :--- |
| [01-Interface-Types](./01-Interface-Types/) | Multi-zone topology & Layer 3 interface configuration | Topology, GUI & `show interface all` screenshots |
| [02-Zone-Configuration](./02-Zone-Configuration/) | Security zone binding, endpoint IPs & inter-zone block test | Zone mapping, ping proofs & `lab02-interfaces-zones.xml` |
| [03-Interface-Management](./03-Interface-Management/) | Interface Management Profile (`Allow-Ping`) on L3 interfaces | Mgmt profile & interface assignment screenshots |

## 4. Key Takeaways
* A Layer 3 interface in PAN-OS requires an IP/DHCP setting, a Virtual Router (`default`), and a Security Zone to route traffic.
* Data interfaces block ICMP ping by default; an Interface Management Profile (`Allow-Ping`) allows controlled ping testing without exposing management services.
* Traffic between different zones (`Trust` to `DMZ`) is denied by default (`interzone-default`) until an explicit Security Policy rule permits it.
