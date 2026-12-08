# Packet Capture and Session Flow

## 1. Objective
Configure filtered dataplane packet captures across PAN-OS capture stages (`receive`, `transmit`, `drop`, `firewall`) and inspect session flow and dataplane counters on `PA-FW01` (PAN-OS 11.0.0).

## 2. Observed CLI & Capture Findings (`PA-FW01`)

| Command / View | Key Observations | Diagnostic Meaning |
| :--- | :--- | :--- |
| `show session info` & `show session all` | `1` allocated session (`0%` of `500,000`), `5,058` sessions since boot; session `4993` (`ipsec-esp`, `ACTIVE`, `TUNN`, `192.168.30.131` `VPN` -> `192.168.30.254` `Untrust`) | Session table is healthy with an active IPsec ESP tunnel session |
| `debug dataplane packet-diag show setting` | Filter Index 1 (`192.168.20.1/32->192.168.30.2/32`, proto `1`, ingress `ethernet1/3`); `rx.pcap` (`10` pkts / `980` bytes), `fw.pcap` (`5` pkts / `490` bytes), `tx.pcap` (`0` pkts), `drop.pcap` (`0` pkts) | Confirms ingress and firewall-stage packet capture activity matching the ICMP filter before capture was disabled |
| `show counter global filter delta yes` | `pkt_recv` (`432`), `pkt_sent` (`108`), `45` sessions allocated/installed/freed, `appid_ident_by_icmp` (`44`), `nat_dynamic_port_xlat`/`release` (`44`), and isolated `1`-count parse/drop counters | Reflects normal packet processing, App-ID ICMP identification, dynamic IP-port NAT allocation/release, and minor edge-case packet drops |

## 3. Steps
1. Open **MONITOR > Packet Capture**, configure filter `192.168.20.1` -> `192.168.30.2` (protocol `1`), add capture stages (`receive`, `transmit`, `drop`, `firewall`), toggle capture on/off during ICMP testing, and review generated `.pcap` files.
2. Run CLI `show session info`, `show session all`, `debug dataplane packet-diag show setting`, and `show counter global filter delta yes` to verify session state, capture counters, and dataplane global counters.

![Packet Capture and Session Flow GUI](./01-packet-capture-session-flow-gui.png)

## 4. CLI Verification

```text
set cli pager off
show session info
show session all
debug dataplane packet-diag show setting
show counter global filter delta yes
```

![Packet Capture and Session Flow CLI Verification](./02-packet-capture-session-flow-cli.png)

## 5. Summary
* Packet capture stage statistics (`rx.pcap`, `fw.pcap`, `tx.pcap`, `drop.pcap`) paired with `debug dataplane packet-diag show setting` clarify which dataplane stage observed filtered packets.
* Combining `show session all` with `show counter global filter delta yes` connects live session entries to App-ID, NAT, and dataplane counter behavior.