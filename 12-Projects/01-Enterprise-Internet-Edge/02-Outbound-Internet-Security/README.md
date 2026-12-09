# Outbound Internet Security

## Objective

Configure and validate secure outbound internet access from the internal Trust network through the Palo Alto firewall.

The objective is to allow authorized LAN traffic to reach external networks while applying source NAT (Dynamic IP and Port) and verifying traffic through firewall sessions and traffic logs.

## Requirements

- Palo Alto VM-Series firewall running PAN-OS 11.0.0.
- PNETLab environment with WAN and LAN connectivity.
- Configured Trust and Untrust security zones.
- Configured outbound security policy.
- Configured Dynamic IP and Port source NAT.
- LAN-PC connected to the Trust network.
- Internet reachability through the WAN interface.

## Design

### Network Architecture

The LAN-PC sends outbound traffic through the Palo Alto firewall. The firewall evaluates the security policy, translates the source IP using Dynamic IP and Port NAT, and forwards permitted traffic through the Untrust interface.

### Interface and IP Addressing

| Interface | Zone | IP Address | Purpose |
|---|---|---|---|
| ethernet1/1 | Untrust | 10.0.137.2/24 | WAN / Internet |
| ethernet1/2 | DMZ | 192.168.10.1/24 | DMZ network |
| ethernet1/3 | Trust | 192.168.20.1/24 | Internal LAN |

### LAN-PC Configuration

| Parameter | Value |
|---|---|
| IP Address | 192.168.20.10/24 |
| Default Gateway | 192.168.20.1 |
| DNS Server | 8.8.8.8 |

## Configuration Steps

### 1. Interface and Zone Configuration

Verified the Layer 3 interfaces and their associated security zones.

- ethernet1/1 – Untrust
- ethernet1/2 – DMZ
- ethernet1/3 – Trust

All three physical interfaces were verified as operational.

### 2. Outbound Security Policy

Existing security policy:

`Allow-Trust-to-Untrust`

| Parameter | Configuration |
|---|---|
| Source Zone | Trust |
| Destination Zone | Untrust |
| Action | Allow |
| Purpose | Permit authorized outbound traffic |

The existing policy was used for outbound connectivity validation.

### 3. Source NAT Configuration

Existing NAT rule:

`SNAT-Trust-to-Untrust-DIPP`

| Parameter | Configuration |
|---|---|
| Source Zone | Trust |
| Destination Zone | Untrust |
| Source Network | 192.168.20.0/24 |
| NAT Type | Dynamic IP and Port |
| Translated Interface | ethernet1/1 |
| Translated IP | 10.0.137.2 |

This configuration translates internal LAN source addresses to the WAN interface IP for outbound internet communication.

## CLI Verification

### 1. Interface Verification

Command:

```text
show interface all
```

Verified:
- ethernet1/1 – 10.0.137.2/24 – Untrust
- ethernet1/2 – 192.168.10.1/24 – DMZ
- ethernet1/3 – 192.168.20.1/24 – Trust

All three interfaces reported 1000/full/up.

### 2. Source NAT Session Verification

Command:

```text
show session all filter source 192.168.20.10
```

Observed session details:

- Original source: 192.168.20.10
- Translated source: 10.0.137.2
- Destination: 8.8.8.8
- Application: ping
- Session state: ACTIVE
- Traffic direction: Trust to Untrust

The session output confirms successful source NAT translation.

Refer to `cli-commands.txt` and `cli-output.txt` for the commands and actual CLI outputs.

## Traffic Flow and Testing

### Expected Traffic Flow

```text
LAN-PC
192.168.20.10
     |
     v
Palo Alto Firewall
Trust - ethernet1/3
     |
     v
Security Policy
Allow-Trust-to-Untrust
     |
     v
Source NAT (DIPP)
192.168.20.10 -> 10.0.137.2
     |
     v
Untrust - ethernet1/1
     |
     v
Internet
```

### Test Results

| Test | Expected Result | Observed Result |
|---|---|---|
| LAN-PC to firewall gateway | Successful | Passed |
| LAN-PC to 8.8.8.8 | Successful | Passed |
| LAN-PC DNS resolution | Domain resolves | Passed |
| LAN-PC to google.com | Successful | Passed |
| Security policy | Traffic allowed | Verified |
| Source NAT session | Source translated to WAN IP | Verified |
| Traffic log | Outbound traffic allowed | Verified |

### DNS Verification

LAN-PC DNS server was configured as `8.8.8.8`.

The command `ping google.com` successfully resolved the domain to `192.178.211.139` and received ICMP replies.

## Troubleshooting

### Initial Session Verification

The first session lookup returned:

`No Active Sessions`

Fresh outbound traffic was generated from the LAN-PC by pinging `8.8.8.8`. The session lookup was then repeated and active sessions were displayed with the translated source IP.

### DNS Configuration

The LAN-PC DNS setting was verified using the VPCS `show` command.

DNS server:

`8.8.8.8`

Domain resolution and connectivity were subsequently verified using `ping google.com`.

## Evidence

### 1. Network Topology

![Outbound Internet Security Topology](./01-topology-overview.png)

### 2. Interface and Zone Configuration

![Interface Configuration](./02-gui-interface-configuration.png)

### 3. Outbound Security Policy

![Outbound Security Policy](./03-gui-security-policy.png)

### 4. Source NAT Configuration

![Source NAT Configuration](./04-gui-source-nat-configuration.png)

### 5. CLI Interface Verification

![CLI Interface Verification](./05-cli-interface-verification.png)

### 6. CLI Source NAT Session Verification

![CLI SNAT Session Verification](./06-cli-snat-session-verification.png)

### 7. Outbound Traffic Logs

![Outbound Traffic Log](./07-gui-outbound-traffic-log.png)

### 8. LAN-PC DNS Connectivity Test

![LAN-PC DNS Connectivity](./08-lan-pc-dns-connectivity-test.png)

## Result

Outbound internet connectivity from the internal Trust network was successfully configured and validated.

The Palo Alto firewall permitted authorized outbound traffic, translated the internal source IP using Dynamic IP and Port NAT, and successfully forwarded traffic to external destinations.

CLI session verification, traffic logs, IP connectivity, and DNS resolution provided validation of the outbound internet security implementation.

## Notes and Limitations

- The lab uses a simulated PNETLab environment.
- PAN-OS version used: 11.0.0.
- Threat Prevention, URL Filtering, and DNS Security license-dependent features were not validated as part of this task.
- The implementation focuses on outbound security policy and source NAT validation.