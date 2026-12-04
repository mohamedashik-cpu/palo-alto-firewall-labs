# Module 02: Interfaces and Zones

## 1. Module Overview
This module builds the multi-zone lab topology in PNETLab (`WAN-Cloud`, `LAN-PC`, `DMZ-PC` connected to `PA-FW01` `ethernet1/1`–`ethernet1/3`), configures Layer 3 interfaces and zones, enables ICMP verification via an Interface Management Profile, and validates default inter-zone isolation.

---

## 2. Lab Index & Completion Status

| Lab Folder | Topic Covered | Key Deliverables | Status |
| :--- | :--- | :--- | :--- |
| [**01-Interface-Types**](./01-Interface-Types/) | PNETLab topology & L3 Ethernet interfaces (`e1/1`–`e1/3`) | Topology, GUI & `show interface all` screenshots | ✅ Completed |
| [**02-Zone-Configuration**](./02-Zone-Configuration/) | Zone-interface binding, VPCS addressing & inter-zone block test | Zone mapping, ping proofs & `lab02-interfaces-zones.xml` | ✅ Completed |
| [**03-Interface-Management**](./03-Interface-Management/) | Interface Management Profile (`Allow-Ping`) on data interfaces | Mgmt profile & interface assignment screenshots | ✅ Completed |

---

## 3. Key Takeaways
* Data interfaces require Layer 3 configuration, a Virtual Router (`default`), and a Security Zone to pass routed traffic.
* Interface Management Profiles control management/diagnostic responses (such as `Ping`) directly on interface IPs.
* Inter-zone traffic is denied by default (`interzone-default`) until security policies are explicitly configured.