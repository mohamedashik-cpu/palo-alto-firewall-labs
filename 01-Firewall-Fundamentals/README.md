# Module 01: Firewall Fundamentals

## 1. Module Overview
This module establishes the architectural foundation and initial operational setup of a Palo Alto Networks Next-Generation Firewall (**PA-VM running PAN-OS 11.0**) deployed in a virtualized PNETLab environment. It covers control/data plane separation, Single-Pass Parallel Processing (SP3) packet flow, Layer 3 security zone boundaries, and day-one management operations.

---

## 2. Lab Index & Completion Status

| Lab Folder | Topic Covered | Key Deliverables | Status |
| :--- | :--- | :--- | :--- |
| [**01-Firewall-Basics**](./01-Firewall-Basics/) | Control Plane vs. Data Plane, SP3 Architecture | System info CLI verification & Dashboard overview | ✅ Completed |
| [**02-Packet-Flow**](./02-Packet-Flow/) | Slow Path vs. Fast Path, Session & Counter Inspection | Session table & global counter verification | ✅ Completed |
| [**03-Security-Zones**](./03-Security-Zones/) | Layer 3 Zone Boundaries (`Untrust`, `Trust`, `DMZ`) | Zone configuration GUI & CLI verification | ✅ Completed |
| [**04-Management-and-Operations**](./04-Management-and-Operations/) | Static Mgmt IP, Hostname, DNS/NTP, RBAC, Config Backup | Exported `lab01-mgmt-ops.xml` & commit proofs | ✅ Completed |

---

## 3. Environment & Baseline Specifications
* **Firewall Platform:** Palo Alto Networks `PA-VM` (`vm_series-4.0.0` / PAN-OS `11.0.0`)
* **Management IP:** `192.168.30.150/24` (Gateway: `192.168.30.2`)
* **Configured Zones:** `Untrust` (Layer3), `Trust` (Layer3), `DMZ` (Layer3)
* **Configuration Snapshot:** [`lab01-mgmt-ops.xml`](./04-Management-and-Operations/lab01-mgmt-ops.xml)

---

## 4. Key Engineering Takeaways
* **Plane Separation:** Isolating the Management Plane (`sysd`, logging, commits) from the Data Plane ensures consistent packet inspection throughput under management load.
* **Zone-Based Architecture:** Interfaces cannot pass traffic until bound to a Security Zone, and inter-zone traffic is blocked by default until permitted by explicit Security Policies.
* **Operational Hygiene:** Always validate candidate configurations via `commit` and export named XML snapshots before progressing to network and policy changes.