
#### 2. `02-Interfaces-and-Zones\02-Zone-Configuration\README.md`
```markdown
# Lab 02.2: Security Zone Mapping & Inter-Zone Isolation Verification

## 1. Lab Objective
Verify that data interfaces are properly bound to `Untrust`, `DMZ`, and `Trust` security zones, assign static IP/gateway settings on `LAN-PC` and `DMZ-PC`, confirm intra-zone gateway reachability, and prove default inter-zone blocking (`interzone-default`).

---

## 2. Endpoint & Zone Test Matrix

| Host / Test Case | Zone | IP Address / Mask | Default Gateway | Target Tested | Expected Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `LAN-PC` | `Trust` | `192.168.20.10/24` | `192.168.20.1` | `192.168.20.1` (FW Trust IP) | ✅ Reply received |
| `DMZ-PC` | `DMZ` | `192.168.10.10/24` | `192.168.10.1` | `192.168.10.1` (FW DMZ IP) | ✅ Reply received |
| Cross-Zone Test | `Trust` -> `DMZ` | `192.168.20.10` | `192.168.20.1` | `192.168.10.10` (`DMZ-PC`) | ❌ Blocked (`interzone-default`) |

---

## 3. Step-by-Step Verification

### Step 1: Verify Zone-to-Interface Mapping in Web GUI
Navigate to **Network > Zones** and confirm each Layer 3 zone lists its assigned data interface (`ethernet1/1` in `Untrust`, `ethernet1/2` in `DMZ`, `ethernet1/3` in `Trust`).

![Security Zones with Bound Interfaces](./01-zones-with-interfaces.png)

### Step 2: Configure Endpoint IPs & Run Ping Tests (VPCS)
On **`LAN-PC`** console:
```text
ip 192.168.20.10/24 192.168.20.1
save
ping 192.168.20.1
ping 192.168.10.10