# Static and Default Routes

## 1. Objective
Inspect the `default` Virtual Router routing table, configure a static IPv4 route (`10.10.10.0/24`) via `ethernet1/2` (`192.168.10.254`), and verify RIB route installation (`A S`) and FIB forwarding lookup (`test routing fib-lookup`) on `PA-FW01`.

## 2. Static Route & Lookup Summary

| Parameter | Value |
| :--- | :--- |
| Virtual Router | `default` (id 1) |
| Destination Prefix | `10.10.10.0/24` |
| Next Hop | `192.168.10.254` |
| Egress Interface | `ethernet1/2` (`DMZ`) |
| Source IP | `192.168.10.1` |
| Route Flags & Metric | `A` (Active), `S` (Static), Metric `10` |

## 3. Step-by-Step Configuration
1. Navigate to **NETWORK > Virtual Routers** and select **`default`**.
2. Open **Static Routes > IPv4** and click **Add**.
3. Configure **Name:** `Static-DMZ-Test`, **Destination:** `10.10.10.0/24`, **Interface:** `ethernet1/2`, **Next Hop:** `192.168.10.254`, **Admin Distance:** `10`, and **Metric:** `10`.
4. Click **OK** and **Commit** the configuration.

## 4. Verification

### Routing Table Inspection
```text
show routing route
