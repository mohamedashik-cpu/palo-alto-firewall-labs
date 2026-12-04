# 01 - Firewall Basics

## 1. Objective
Understand Palo Alto Networks Next-Generation Firewall (PAN-OS 11.0) architecture, specifically the separation between the **Control/Management Plane** and the **Data Plane**, and verify base system details via Web GUI and CLI.

---

## 2. Control Plane vs. Data Plane

| Aspect | Management / Control Plane | Data Plane |
| :--- | :--- | :--- |
| **Core Role** | Configuration, logging, reporting, routing updates, management access | High-speed packet inspection, forwarding, NAT, App-ID, Threat prevention |
| **Key Processes / Engine** | `sysd`, `mgmtsrvr`, routing daemons | SP3 (Single-Pass Parallel Processing) architecture |
| **Access** | Dedicated `mgmt` interface (`192.168.30.150`) | Data interfaces (`ethernet1/1` – `ethernet1/N`) |

---

## 3. CLI & GUI Verification
Run in operational mode (`admin@PA-FW01>`):
```text
show system info
show system resources