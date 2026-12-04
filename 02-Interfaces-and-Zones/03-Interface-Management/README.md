---

#### 3. `02-Interfaces-and-Zones\03-Interface-Management\README.md`
```markdown
# Lab 02.3: Interface Management Profile Configuration

## 1. Lab Objective
Create an Interface Management Profile (`Allow-Ping`) permitting ICMP echo requests and attach it to `ethernet1/2` (`DMZ`) and `ethernet1/3` (`Trust`) so internal endpoints can verify gateway reachability without exposing management protocols (`HTTP`, `HTTPS`, `SSH`).

---

## 2. Step-by-Step Configuration

### Step 1: Create the Interface Management Profile
1. Navigate to **Network > Network Profiles > Interface Mgmt**.
2. Click **Add** at the bottom.
3. Set **Name** to **`Allow-Ping`**.
4. Under **Permitted Services**, check **Ping** only and click **OK**.

![Interface Management Profile Configuration](./01-interface-mgmt-profile.png)

### Step 2: Attach Profile to Data Interfaces
1. Navigate to **Network > Interfaces > Ethernet**.
2. Open **`ethernet1/2`** -> **Advanced** tab -> set **Management Profile** to **`Allow-Ping`** -> click **OK**.
3. Open **`ethernet1/3`** -> **Advanced** tab -> set **Management Profile** to **`Allow-Ping`** -> click **OK**.
4. Click **Commit** to apply the changes.

![Ethernet Interfaces with Management Profile Applied](./02-interfaces-with-mgmt-profile.png)

---

## 3. Key Engineering Takeaways
* **Default Data-Plane Hardening:** By default, PAN-OS data interfaces do not respond to ICMP ping or management connections targeting the interface IP itself.
* **Attack Surface Reduction:** Enabling only `Ping` on internal/DMZ data interfaces aids connectivity troubleshooting while keeping Web UI and SSH administrative access isolated to the dedicated `mgmt` port.
