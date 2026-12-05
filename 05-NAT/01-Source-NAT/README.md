# Source NAT

## 1. Objective
Configure a Dynamic IP and Port (DIPP) Source NAT policy (`SNAT-Trust-to-Untrust-DIPP`) on `PA-FW01` (PAN-OS 11.0.0) to translate `Trust` (`192.168.20.0/24`) source traffic exiting `ethernet1/1` (`Untrust`) to `192.168.30.131`, and verify live session translation via CLI.

## 2. Live Source NAT & Session Verification

| Verification Check | Observed Output on `PA-FW01` |
| :--- | :--- |
| Running NAT Policy | `SNAT-Trust-to-Untrust-DIPP; index: 1` (`source 192.168.20.0/24`, `to Untrust`, `to-interface ethernet1/1`, `dynamic-ip-and-port`) |
| Translated Source | `src: ethernet1/1 192.168.30.131(*)` (`pool idx: 1`) |
| Active Session Example | `192.168.20.10[12344]/Trust/1` translated to `(192.168.30.131[12344])` toward `192.168.30.2[35]/Untrust` (`ACTIVE`, `FLOW`, `NS`) |

## 3. Step-by-Step Configuration
1. Ensure a Security Policy allows `Trust` (`192.168.20.0/24`) to `Untrust` traffic under **POLICIES > Security**.
2. Navigate to **POLICIES > NAT** and click **Add** to create `SNAT-Trust-to-Untrust-DIPP`.
3. Set **Source Zone** to `Trust`, **Source Address** to `192.168.20.0/24`, **Destination Zone** to `Untrust`, **Destination Interface** to `ethernet1/1`, and **Destination Address** to `any`.
4. Under **Translated Packet** (Source Address Translation), set **Translation Type** to **Dynamic IP and Port**, **Address Type** to **Interface Address**, and select `ethernet1/1` (`192.168.30.131`).
5. Click **OK** and **Commit** the configuration.

![Source NAT Policy GUI](./01-source-nat-gui.png)

## 4. Verification

Generate continuous ICMP traffic from `VPCS` (`192.168.20.10`) to `192.168.30.2` and run:

```text
set cli pager off
show running nat-policy
show session all