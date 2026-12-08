# Connectivity Troubleshooting

## 1. Objective
Verify interface link/IP state, ARP resolution, zone/VR mappings, and ICMP reachability on `PA-FW01` (PAN-OS 11.0.0) using WebUI and CLI operational commands.

## 2. Verified Connectivity Findings (`PA-FW01`)

| Check | Observed Output | Diagnostic Meaning |
| :--- | :--- | :--- |
| `ping count 3 host 192.168.30.2` | 3 transmitted, 3 received, `0%` packet loss (`avg 0.846 ms`) | Reachability to `192.168.30.2` is healthy with low round-trip latency |
| `ping count 3 source 192.168.20.1 host 192.168.30.2` | 3 transmitted, 3 received, `0%` packet loss (`avg 6.826 ms`) | Data-plane sourced ICMP from `192.168.20.1` (`ethernet1/3`) to `192.168.30.2` succeeds cleanly |
| `show arp all` | 4 complete (`c`) entries: `192.168.30.2` & `192.168.30.254` on `ethernet1/1`, `192.168.10.10` on `ethernet1/2`, `192.168.20.10` on `ethernet1/3` | Layer 2 ARP resolution is active across `Untrust`, `DMZ`, and `Trust` segments |
| `show interface all` | `ethernet1/1` (`1000/full/up`, `Untrust`, `vr:default`, `192.168.30.131/24`), `ethernet1/2` (`1000/full/up`, `DMZ`, `vr:default`, `192.168.10.1/24`), `ethernet1/3` (`1000/full/up`, `Trust`, `vr:default`, `192.168.20.1/24`), `tunnel.1` & `tunnel.2` (`VPN`, `vr:default`) | All physical and tunnel interfaces are up and mapped to their expected zones and `vr:default` |

## 3. Steps
1. Inspect interface status and Virtual Router bindings in the WebUI (**NETWORK > Interfaces** and **NETWORK > Virtual Routers**).
2. Run CLI `ping`, `show arp all`, and `show interface all` commands to verify reachability, ARP entries, and interface/zone state.

![Connectivity Troubleshooting GUI](./01-connectivity-troubleshooting-gui.png)

## 4. CLI Verification

```text
set cli pager off
ping count 3 host 192.168.30.2
ping count 3 source 192.168.20.1 host 192.168.30.2
show arp all
show interface all
```

![Connectivity Troubleshooting CLI Verification](./02-connectivity-troubleshooting-cli.png)

## 5. Summary
* Source-specific `ping` (`source 192.168.20.1`) combined with `show arp all` and `show interface all` confirms Layer 1/2/3 readiness across `Untrust`, `DMZ`, `Trust`, and `VPN` interfaces.
* All four observed ARP entries (`192.168.30.2`, `192.168.30.254`, `192.168.10.10`, and `192.168.20.10`) are in complete (`c`) state with active TTLs.