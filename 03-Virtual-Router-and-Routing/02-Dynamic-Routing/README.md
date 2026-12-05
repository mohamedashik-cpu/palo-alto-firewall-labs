# Dynamic Routing

## 1. Objective
Configure OSPF inside the `default` Virtual Router on `PA-FW01`, bind Area `0.0.0.0` to `ethernet1/2`, and verify OSPF protocol status, interface participation, and neighbor state via CLI.

## 2. OSPF Configuration Summary

| Parameter | Value |
| :--- | :--- |
| Virtual Router | `default` |
| Routing Protocol | OSPFv2 |
| Router ID | `1.1.1.1` |
| OSPF Area | `0.0.0.0` (Backbone / Normal) |
| Participating Interface | `ethernet1/2` (`192.168.10.1/24` — `DMZ`) |

## 3. Step-by-Step Configuration
1. Navigate to **NETWORK > Virtual Routers** and select **`default`**.
2. Open the **OSPF** tab, check **Enable**, and set **Router ID** to `1.1.1.1`.
3. Under **Areas**, click **Add** and create Area `0.0.0.0` (`Normal`).
4. Inside the area **Interfaces** tab, add `ethernet1/2`, check **Enable**, and click **OK**.
5. Click **Commit** to apply the OSPF configuration.

![OSPF Virtual Router Configuration](01-ospf-config.png)

## 4. Verification

Run the following commands in PAN-OS operational mode (`admin@PA-FW01>`):

```text
show routing protocol ospf summary
show routing protocol ospf interface
show routing protocol ospf neighbor