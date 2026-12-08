# Enterprise Internet Edge – Architecture and Design

## 1. Project Overview

This task covers the architecture and design of an enterprise internet-edge network using a Palo Alto VM-Series firewall in a PNETLab virtual environment.

The firewall provides Layer 3 connectivity between the internal LAN, DMZ, and external WAN networks. Separate security zones and virtual routing are used to organize network traffic and establish the foundation for security policy enforcement.

**Firewall:** PA-FW01
**Platform:** Palo Alto VM-Series
**PAN-OS Version:** 11.0.0
**Lab Environment:** PNETLab

## 2. Objectives

- Design an enterprise internet-edge network topology.
- Configure WAN, LAN (Trust), and DMZ interfaces.
- Assign IP addresses and security zones.
- Associate interfaces with the default virtual router.
- Configure and verify the default route.
- Verify interface status and routing information using CLI.
- Document the architecture with GUI and CLI evidence.

## 3. Lab Requirements

| Component | Details |
|---|---|
| Firewall | Palo Alto VM-Series |
| Firewall Hostname | PA-FW01 |
| PAN-OS | 11.0.0 |
| Lab Platform | PNETLab |
| External Network | WAN-NAT cloud |
| Internal Endpoint | LAN-PC |
| DMZ Endpoint | DMZ-PC |
| Virtual Router | default |
| Security Zones | Untrust, Trust, DMZ, VPN |

## 4. Network Topology

The enterprise network is divided into three primary security zones:

- **Untrust:** External network connected through the PNETLab WAN-NAT cloud.
- **Trust:** Internal LAN network connected to the enterprise firewall.
- **DMZ:** Separate network intended to host publicly accessible services.

The Palo Alto firewall acts as the Layer 3 gateway between these network segments.

### Topology Diagram

![Enterprise Internet Edge Topology](./01-topology-overview.png)

## 5. IP Addressing Plan

| Device / Interface | Network Role | IP Address | Subnet |
|---|---|---|---|
| PA-FW01 ethernet1/1 | WAN | 10.0.137.2 | /24 |
| PA-FW01 ethernet1/2 | DMZ Gateway | 192.168.10.1 | /24 |
| PA-FW01 ethernet1/3 | LAN Gateway | 192.168.20.1 | /24 |
| PA-FW01 Management | Management | 192.168.30.150 | /24 |
| PNETLab WAN-NAT Gateway | WAN Gateway | 10.0.137.1 | /24 |
| PNETLab Management Gateway | Management Gateway | 192.168.30.2 | /24 |
| LAN-PC | Internal Endpoint | 192.168.20.10 | /24 |

## 6. Interface Configuration

The firewall uses three physical Layer 3 data interfaces.

| Interface | Mode | IP Address | Zone | Virtual Router |
|---|---|---|---|---|
| ethernet1/1 | Layer 3 | 10.0.137.2/24 | Untrust | default |
| ethernet1/2 | Layer 3 | 192.168.10.1/24 | DMZ | default |
| ethernet1/3 | Layer 3 | 192.168.20.1/24 | Trust | default |

All three physical data interfaces were verified in an operational UP state.

### GUI Interface and Zone Configuration

![GUI Interface and Zone Configuration](./02-gui-interface-zone-configuration.png)

## 7. Security Zone Design

Security zones provide logical separation between network segments and are used by security policies to control inter-zone traffic.

| Security Zone | Interface | Purpose |
|---|---|---|
| Untrust | ethernet1/1 | External WAN connectivity |
| DMZ | ethernet1/2 | Demilitarized network |
| Trust | ethernet1/3 | Internal LAN connectivity |
| VPN | tunnel.1, tunnel.2 | Existing VPN tunnel interfaces |

## 8. Virtual Router and Routing Design

The firewall uses the `default` virtual router to maintain routing information for the connected network segments.

### Default Route

| Destination | Next Hop | Interface | Metric | Status |
|---|---|---|---|---|
| 0.0.0.0/0 | 10.0.137.1 | ethernet1/1 | 10 | Active |

The default route forwards traffic destined for external networks to the PNETLab WAN-NAT gateway.

Connected routes for the WAN, DMZ, and Trust networks are also present in the routing table.

Existing static routes and VPN-related routes were retained during this architecture task.

### GUI Virtual Router and Static Route Evidence

![Virtual Router and Static Routes](./03-gui-virtual-router-static-routes.png)

## 9. CLI Verification

The following Palo Alto CLI commands were used to verify interface status and routing information.

### Commands Executed

```text
show interface all
show routing route
```

### Interface Verification

The `show interface all` command confirmed:

- ethernet1/1 – 1000/full/up
- ethernet1/2 – 1000/full/up
- ethernet1/3 – 1000/full/up
- WAN IP – 10.0.137.2/24
- DMZ IP – 192.168.10.1/24
- Trust IP – 192.168.20.1/24

![CLI Interface Verification](./04-cli-interface-verification.png)

### Routing Table Verification

The `show routing route` command confirmed:

- Virtual Router: default
- Default Destination: 0.0.0.0/0
- Next Hop: 10.0.137.1
- Outgoing Interface: ethernet1/1
- Route Metric: 10
- Route Status: Active and Static

![CLI Routing Table Verification](./05-cli-routing-table-verification.png)

### CLI Supporting Files

| File | Description |
|---|---|
| `cli-commands.txt` | Actual CLI commands executed |
| `cli-output.txt` | Captured CLI command outputs |

## 10. Traffic Flow Design

### Outbound Traffic

The expected outbound traffic path is:

**LAN-PC → Trust Interface → Palo Alto Firewall → Untrust Interface → WAN-NAT Gateway → Internet**

The Trust interface acts as the default gateway for the internal LAN endpoint.

### DMZ Traffic

The DMZ is connected to ethernet1/2 and uses the separate network `192.168.10.0/24`.

The DMZ is designed to host services that may require controlled access from external networks.

### WAN Traffic

The Untrust interface connects to the PNETLab WAN-NAT network through gateway `10.0.137.1`.

## 11. Connectivity and Validation Results

The following tests were performed during the lab implementation.

| Test Case | Expected Result | Observed Result |
|---|---|---|
| Firewall to WAN gateway (10.0.137.1) | Reachable | Successful |
| Firewall to Internet IP (8.8.8.8) | Reachable | Successful |
| Firewall DNS resolution (google.com) | Successful | Successful |
| LAN-PC to Trust gateway (192.168.20.1) | Reachable | Successful |
| LAN-PC to Internet IP (8.8.8.8) | Reachable | Successful |
| LAN-PC DNS resolution (google.com) | Successful | Successful |

Outbound LAN connectivity and source NAT were also validated during the broader project implementation.

## 12. Troubleshooting

During the lab setup, WAN connectivity and routing were checked through the firewall CLI.

The active default route was verified to use the PNETLab WAN-NAT gateway `10.0.137.1` through `ethernet1/1`.

The Trust interface and LAN gateway were also checked to validate internal connectivity.

Existing routes were retained to avoid unnecessarily modifying the pre-existing VPN-related configuration.

## 13. Evidence Summary

The following evidence files are included in this task folder.

| Evidence File | Description |
|---|---|
| `01-topology-overview.png` | Complete PNETLab network topology |
| `02-gui-interface-zone-configuration.png` | Firewall interface and zone configuration |
| `03-gui-virtual-router-static-routes.png` | Virtual router and static route configuration |
| `04-cli-interface-verification.png` | CLI interface status and IP verification |
| `05-cli-routing-table-verification.png` | CLI routing table verification |
| `cli-commands.txt` | Commands used for verification |
| `cli-output.txt` | Actual CLI outputs |

## 14. Result

The enterprise internet-edge architecture was designed and implemented successfully in the PNETLab environment.

The following items were verified:

- WAN, Trust, and DMZ Layer 3 interface configuration.
- Interface IP addressing and operational status.
- Security zone assignments.
- Default virtual router association.
- Active default route through the WAN gateway.
- Firewall and LAN endpoint connectivity to the internet.
- GUI and CLI evidence documentation.

## 15. Limitations and Notes

- The implementation uses a virtual Palo Alto VM-Series firewall in PNETLab.
- PAN-OS version used: 11.0.0.
- The firewall VM is unlicensed.
- Threat Prevention subscription-dependent features are not validated in this task.
- Public-server DNAT end-to-end validation is covered separately in the NAT and Public Server task.
- Existing VPN-related configuration and routes are retained as part of the lab environment.

---

**Project:** Enterprise Internet Edge
**Task:** 01 – Architecture and Design
**Status:** Architecture implementation and verification documented.
