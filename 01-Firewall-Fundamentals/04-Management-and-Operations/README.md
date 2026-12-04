# 04 - Management and Operations

## 1. Lab Objective
Configure core management plane parameters on a Palo Alto Networks PAN-OS 11.0 Next-Generation Firewall (`PA-VM`), establish Role-Based Access Control (RBAC), verify operational status via CLI/Web GUI, and export a named configuration snapshot for disaster recovery and version control.

---

## 2. System & Management Parameters

| Parameter | Configured Value | Navigation Path / Interface |
| :--- | :--- | :--- |
| **Platform / Version** | PAN-OS 11.0 (`vm_series-4.0.0`) | Virtualized KVM / PNETLab |
| **Management IP** | `192.168.30.150/24` | `mgmt` Interface (Static) |
| **Default Gateway** | `192.168.30.2` | Management Plane |
| **Hostname** | `PA-FW01` | `Device > Setup > Management` |
| **Domain** | `lab.local` | `Device > Setup > Management` |
| **Time Zone** | `Asia/Kolkata` | `Device > Setup > Management` |
| **Primary / Secondary DNS** | `8.8.8.8` / `1.1.1.1` | `Device > Setup > Services` |
| **Primary NTP Server** | `pool.ntp.org` | `Device > Setup > Services` |
| **Custom RBAC Role** | `NOC-Monitor` (Monitor-only) | `Device > Admin Roles` |
| **Config Snapshot** | `lab01-mgmt-ops.xml` | `Device > Setup > Operations` |

---

## 3. Step-by-Step Configuration

### A. CLI Management Interface Setup
```text
configure
set deviceconfig system type static
set deviceconfig system ip-address 192.168.30.150 netmask 255.255.255.0 default-gateway 192.168.30.2
commit
exit