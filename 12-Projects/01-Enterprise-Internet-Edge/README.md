# Enterprise Internet Edge

## Project Overview

Designed, configured, and validated a simulated enterprise internet-edge network using a Palo Alto PA-VM firewall in PNETLab. The project demonstrates network segmentation, security policy enforcement, source and destination NAT, threat-prevention profile configuration, and traffic-log analysis.

## Business Scenario

An enterprise uses a centrally managed firewall to control communication between its internal users, the public internet, and a DMZ-hosted web server. The firewall separates these networks into security zones and applies policies to permit or deny traffic according to the intended access requirements.

## Lab Architecture

![Enterprise Internet Edge Topology](01-Architecture-and-Design/01-topology-overview.png)

### Security Zones and IP Addressing

| Component | Zone / Interface | IP Address |
|---|---|---|
| PA-FW01 WAN | Untrust / ethernet1/1 | 10.0.137.2/24 |
| WAN Gateway | External network | 10.0.137.1 |
| PA-FW01 DMZ | DMZ / ethernet1/2 | 192.168.10.1/24 |
| DMZ-PC | DMZ endpoint | 192.168.10.10/24 |
| Ubuntu Web Server | DMZ server | 192.168.10.20/24 |
| PA-FW01 Trust | Trust / ethernet1/3 | 192.168.20.1/24 |
| LAN-PC | Trust endpoint | 192.168.20.10/24 |
| PA-FW01 Management | Management | 192.168.30.150/24 |

### Security Zones

- **Trust:** Internal user network.
- **Untrust:** External/WAN network.
- **DMZ:** Network hosting the public-facing web server.

## Technologies and Tools

- Palo Alto PA-VM – PAN-OS 11.0.0
- PNETLab
- Security zones and inter-zone security policies
- Virtual Router and static routing
- Dynamic IP and Port (DIPP) Source NAT
- Destination NAT (DNAT)
- Traffic monitoring and CLI policy verification
- Ubuntu Server and Python HTTP server for DMZ web testing

## Implementation Tasks

All five implementation tasks are completed and documented with configuration evidence, CLI commands, and observed outputs.

| Task | Scope | Documentation |
|---|---|---|
| 01 | Architecture and Design | [View task](01-Architecture-and-Design/README.md) |
| 02 | Outbound Internet Security | [View task](02-Outbound-Internet-Security/README.md) |
| 03 | NAT and Public Server | [View task](03-NAT-and-Public-Server/README.md) |
| 04 | Threat Prevention | [View task](04-Threat-Prevention/README.md) |
| 05 | Logging and Troubleshooting | [View task](05-Logging-and-Troubleshooting/README.md) |

## Key Implementation and Validation

- Configured firewall interfaces, security zones, virtual router, and routing.
- Implemented Trust-to-Untrust security policy and DIPP source NAT for outbound access.
- Configured destination NAT to publish the DMZ Ubuntu web server through the firewall's WAN address.
- Validated external HTTP access to the published server at `10.0.137.2:80`, translating to `192.168.10.20:80`.
- Configured a Threat Prevention Security Profile Group and attached it to the outbound security policy.
- Analyzed allowed and denied traffic logs using the WebUI and CLI.
- Verified the Trust-to-DMZ ICMP deny policy using a security policy match test.
- Reviewed session status and documented the observed result.

## Security Policy Highlights

- Trust-to-Untrust traffic is permitted according to the configured outbound policy.
- Outbound source NAT translates Trust network traffic using the WAN interface address.
- External HTTP traffic is permitted to the DMZ web server through the DNAT rule and matching security policy.
- The configured Trust-to-DMZ host restriction denies the tested ICMP traffic from LAN-PC to DMZ-PC.

## Limitations

- The PA-VM has no valid Threat Prevention, DNS Security, or URL Filtering licenses.
- Threat-prevention profiles were configured and attached, but licensed signature-based threat detection could not be validated in this lab.
- The environment uses virtual endpoints and simulated networking in PNETLab; results demonstrate lab behaviour rather than a production deployment.

## Project Status

**Completed** – All five tasks have been implemented, tested to the extent supported by the lab environment, and documented with screenshots, CLI commands, and actual outputs.
