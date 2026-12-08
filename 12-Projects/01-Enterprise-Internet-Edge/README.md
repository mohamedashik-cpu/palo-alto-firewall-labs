# Enterprise Internet Edge

## Overview
Design and implement an enterprise internet edge using a Palo Alto PA-VM firewall in PNETLab.

## Business Scenario
A simulated enterprise network where internal users access the internet through a centrally managed Palo Alto firewall. The firewall provides network segmentation, security policy enforcement and Network Address Translation (NAT).

## Architecture and IP Plan

| Component | Interface / Network | IP Address |
|---|---|---|
| PA-FW01 WAN | ethernet1/1 | 10.0.137.2/24 |
| PA-FW01 DMZ | ethernet1/2 | 192.168.10.1/24 |
| PA-FW01 Trust | ethernet1/3 | 192.168.20.1/24 |
| LAN-PC | Trust LAN | 192.168.20.10/24 |
| WAN Gateway | PNETLab NAT | 10.0.137.1 |
| Firewall Management | Management | 192.168.30.150/24 |

### Security Zones
- Trust: Internal LAN network.
- Untrust: External/WAN network.
- DMZ: Public-facing server network.

## Prerequisites
- PNETLab.
- Palo Alto PA-VM running PAN-OS 11.0.0.
- WAN NAT connectivity.
- LAN and DMZ test endpoints.

## Implementation Tasks

- [x] 01-Architecture-and-Design
- [x] 02-Outbound-Internet-Security
- [ ] 03-NAT-and-Public-Server
- [ ] 04-Threat-Prevention
- [ ] 05-Logging-and-Troubleshooting

## Validation and Evidence

Verified:
- WAN interface link status.
- WAN gateway reachability.
- Firewall internet connectivity.
- Trust LAN gateway connectivity.
- LAN-PC internet connectivity.
- DNS resolution from LAN-PC.
- Trust-to-Untrust security policy.
- Dynamic IP and Port (DIPP) Source NAT using session inspection.
- Traffic log showing allowed outbound traffic.

## Limitations
- PA-VM is running without valid Threat Prevention, DNS Security and URL Filtering licenses.
- Threat prevention features have not been validated.
- Public server DNAT configuration exists but end-to-end access testing is pending.
- Lab uses simulated virtual endpoints and PNETLab networking.

## Project Status
In Progress - Architecture and outbound internet connectivity have been implemented and verified. Remaining tasks include public server DNAT validation, threat prevention review, and final logging and troubleshooting documentation.
