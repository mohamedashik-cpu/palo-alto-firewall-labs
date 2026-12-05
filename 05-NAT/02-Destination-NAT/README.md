# Destination NAT

## 1. Objective
Configure a static Destination NAT (DNAT) policy (`DNAT-Untrust-to-DMZ-Server`) on `PA-FW01` (PAN-OS 11.0.0) to translate inbound `Untrust` traffic destined for `192.168.30.131` (`ethernet1/1`) to `DMZ` server `192.168.10.10`, and verify policy matching via CLI.

## 2. Live Verification Findings

| Verification Check | Command | Observed Output on `PA-FW01` |
| :--- | :--- | :--- |
| Running NAT Policy | `show running nat-policy` | `DNAT-Untrust-to-DMZ-Server; index: 2` (`from Untrust`, `to Untrust`, `destination 192.168.30.131`, `translate-to "dst: 192.168.10.10"`) |
| NAT Policy Match Test | `test nat-policy-match from Untrust to Untrust source 192.168.30.2 destination 192.168.30.131 protocol 1` | `Destination-NAT: Rule matched: DNAT-Untrust-to-DMZ-Server` (`192.168.30.131:0 => 192.168.10.10:0`) |
| Security Policy Match Test | `test security-policy-match from Untrust to DMZ source 192.168.30.2 destination 192.168.30.131 protocol 1` | Matched `Allow` policy targeting post-NAT destination zone `DMZ` and pre-NAT IP `192.168.30.131` |

## 3. Step-by-Step Configuration
1. Under **POLICIES > Security**, create `Allow-Untrust-to-DMZ-DNAT` with **Source Zone** `Untrust`, **Destination Zone** `DMZ` (post-NAT zone), **Destination Address** `192.168.30.131` (pre-NAT IP), and **Action** `Allow`.
2. Navigate to **POLICIES > NAT** and click **Add** to create `DNAT-Untrust-to-DMZ-Server`.
3. Under **Original Packet**, set **Source Zone** to `Untrust`, **Destination Zone** to `Untrust`, **Destination Interface** to `ethernet1/1`, and **Destination Address** to `192.168.30.131` (exact host `/32` match required for static IP translation).
4. Under **Translated Packet** (Destination Address Translation), select **Static IP** and set **Translated Address** to `192.168.10.10`.
5. Click **OK** and **Commit** the configuration.

![Destination NAT Policy GUI](./01-destination-nat-gui.png)

## 4. Verification

```text
set cli pager off
show running nat-policy
test nat-policy-match from Untrust to Untrust source 192.168.30.2 destination 192.168.30.131 protocol 1
test security-policy-match from Untrust to DMZ source 192.168.30.2 destination 192.168.30.131 protocol 1