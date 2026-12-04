# Lab 02.1: Multi-Zone Topology & Layer 3 Interface Configuration

## 1. Lab Objective
Build a three-zone firewall topology in PNETLab (`Untrust`, `DMZ`, `Trust`) and configure Layer 3 Ethernet interfaces (`ethernet1/1`, `ethernet1/2`, `ethernet1/3`) on `PA-FW01` bound to the `default` Virtual Router.

## 2. Lab Topology & Addressing Plan

![PNETLab Multi-Zone Topology](./01-pnetlab-topology.png)

| Firewall Interface | Interface Type | Connected Node | Security Zone | IPv4 Assignment | Virtual Router |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ethernet1/1` | Layer3 | `WAN-Cloud` | `Untrust` | Dynamic (DHCP Client) | `default` |
| `ethernet1/2` | Layer3 | `DMZ-PC` (`eth0`) | `DMZ` | `192.168.10.1/24` | `default` |
| `ethernet1/3` | Layer3 | `LAN-PC` (`eth0`) | `Trust` | `192.168.20.1/24` | `default` |

## 3. Step-by-Step Configuration (Web GUI)

### Step 1: Configure `ethernet1/1` (Untrust / WAN)
1. Navigate to **Network > Interfaces > Ethernet** and click **`ethernet1/1`**.
2. Set **Interface Type** to **`Layer3`**.
3. Under **Config** tab, set **Virtual Router** to `default` and **Security Zone** to `Untrust`.
4. Under **IPv4** tab, select **`DHCP Client`** and click **OK**.

### Step 2: Configure `ethernet1/2` (DMZ)
1. Click **`ethernet1/2`** and set **Interface Type** to **`Layer3`**.
2. Under **Config** tab, assign **Virtual Router** `default` and **Security Zone** `DMZ`.
3. Under **IPv4** tab, click **Add**, enter **`192.168.10.1/24`**, and click **OK**.

### Step 3: Configure `ethernet1/3` (Trust / LAN)
1. Click **`ethernet1/3`** and set **Interface Type** to **`Layer3`**.
2. Under **Config** tab, assign **Virtual Router** `default` and **Security Zone** `Trust`.
3. Under **IPv4** tab, click **Add**, enter **`192.168.20.1/24`**, and click **OK**.

### Step 4: Commit & Verify Interface Status
Click **Commit** at the top-right to push the candidate configuration to the running configuration.

![Configured Layer 3 Ethernet Interfaces](./02-ethernet-interfaces.png)

## 4. CLI Verification
Run the following command in PAN-OS operational mode (`admin@PA-FW01>`):

```text
show interface all
* Inter-zone traffic is denied by default (`interzone-default`) until security policies are explicitly configured.
