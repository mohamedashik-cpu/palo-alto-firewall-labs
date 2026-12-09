# NAT and Public Server

## Objective

Configure Destination Network Address Translation (DNAT) on a Palo Alto firewall to publish an internal DMZ web server through the firewall's Untrust interface.

The objective is to allow external clients to access the internal HTTP server using the firewall's Untrust IP address while enforcing security policy between the Untrust and DMZ zones.

## Requirements

- Palo Alto firewall with Untrust and DMZ Layer 3 interfaces.
- External client connected to the simulated WAN network.
- Ubuntu web server connected to the DMZ network.
- HTTP service listening on TCP port 80.
- DNAT configuration and an Untrust-to-DMZ security policy.
- PNETLab and VMware virtual lab environment.

## Design

### Network Topology

The lab contains the following components:

- EXT-PC: External test client.
- PA-FW01: Palo Alto firewall.
- Ubuntu DMZ Server: Internal HTTP server.
- DMZ-PC: DMZ-side connectivity test client.
- LAN-PC: Internal Trust-side client.

### Interface and IP Addressing

| Device / Interface | Zone / Network | IP Address |
|---|---|---|
| PA ethernet1/1 | Untrust | 10.0.137.2/24 |
| PA ethernet1/2 | DMZ | 192.168.10.1/24 |
| PA ethernet1/3 | Trust | 192.168.20.1/24 |
| PA Management | Management | 192.168.30.150/24 |
| EXT-PC | Untrust | 10.0.137.101/24 |
| Ubuntu DMZ Server | DMZ | 192.168.10.20/24 |
| DMZ-PC | DMZ | 192.168.10.10/24 |
| LAN-PC | Trust | 192.168.20.10/24 |

### Server Configuration

- Server IP: `192.168.10.20/24`
- Default Gateway: `192.168.10.1`
- DNS: `8.8.8.8`
- HTTP Port: TCP 80

The Ubuntu server uses Python's built-in HTTP server for lab testing.

## Configuration Steps

### 1. Configure the Ubuntu DMZ Web Server

Configure the Ubuntu VM with:

- Static IP address: `192.168.10.20/24`
- Default gateway: `192.168.10.1`

Start the HTTP service:

```bash
sudo python3 -m http.server 80 --bind 192.168.10.20
```

Verify the local HTTP service:

```bash
curl -I --connect-timeout 5 http://192.168.10.20:80
```

Observed result: HTTP `200 OK`.

### 2. Configure Destination NAT

Create the Palo Alto NAT rule:

**Rule Name:** `DNAT-Untrust-to-DMZ-Server`

| Setting | Configuration |
|---|---|
| NAT Type | IPv4 |
| Source Zone | Untrust |
| Destination Zone | Untrust |
| Destination Interface | ethernet1/1 |
| Original Destination | 10.0.137.2 |
| Destination Translation | 192.168.10.20 |
| Service | Any |

The firewall translates incoming connections addressed to `10.0.137.2` on TCP port 80 to the internal server `192.168.10.20`.

### 3. Configure the Security Policy

Create the security policy:

**Rule Name:** `Allow-Untrust-to-DMZ-DNAT`

| Setting | Configuration |
|---|---|
| Source Zone | Untrust |
| Source Address | Any |
| Destination Zone | DMZ |
| Destination Address | 10.0.137.2 |
| Application | Any |
| Service | application-default |
| Action | Allow |
| Log | Enabled |

**Important:** The security policy uses the original pre-NAT destination address (`10.0.137.2`) and the post-NAT destination zone (`DMZ`).

Commit the configuration after verifying the NAT and Security Policy settings.

## CLI Verification

The following commands were used to verify NAT and Security Policy matching.

See [`cli-commands.txt`](cli-commands.txt) for the command list and [`cli-output.txt`](cli-output.txt) for the actual verification outputs.

### 1. NAT Policy Match

```text
test nat-policy-match from Untrust to Untrust source 10.0.137.101 destination 10.0.137.2 destination-port 80 protocol 6
```

Observed result:

```text
Destination-NAT: Rule matched: DNAT-Untrust-to-DMZ-Server
10.0.137.2:80 => 192.168.10.20:80
```

### 2. Security Policy Match

```text
test security-policy-match from Untrust to DMZ source 10.0.137.101 destination 10.0.137.2 protocol 6 destination-port 80
```

Observed result:

- Matched rule: `Allow-Untrust-to-DMZ-DNAT`
- Source Zone: Untrust
- Destination Zone: DMZ
- Destination Address: 10.0.137.2
- Action: Allow

### 3. Traffic Log Verification

The traffic log was checked using:

```text
show log traffic query equal "( addr.src in 10.0.137.101 )"
```

The latest relevant entry showed:

- Source: `10.0.137.101`
- From Zone: Untrust
- To Zone: DMZ
- Matched Rule: `Allow-Untrust-to-DMZ-DNAT`
- Action: allow
- Destination Port: 80
- End Reason: tcp-fin

## Traffic Flow and Testing

### Expected Traffic Flow

1. EXT-PC initiates an HTTP connection to `10.0.137.2:80`.
2. The Palo Alto firewall receives the connection on ethernet1/1.
3. The DNAT rule translates the destination to `192.168.10.20:80`.
4. The Untrust-to-DMZ security policy permits the traffic.
5. The Ubuntu DMZ server receives the HTTP request.
6. The server responds through the Palo Alto firewall.

### Test Cases and Results

| Test | Expected Result | Observed Result |
|---|---|---|
| Ubuntu local HTTP test | HTTP 200 OK | Passed |
| DMZ-PC to server TCP port 80 | TCP connection succeeds | Passed |
| NAT policy match | DNAT rule matches | Passed |
| Security policy match | Allow rule matches | Passed |
| EXT-PC to firewall IP TCP port 80 | TCP connection succeeds | Passed |
| Traffic log verification | Correct security rule and allow action | Passed |

### External Connectivity Test

From EXT-PC:

```text
ping 10.0.137.2 -3 -p 80 -c 1
```

Observed result:

```text
Connect   80@10.0.137.2 seq=1 ttl=63
SendData  80@10.0.137.2 seq=1 ttl=63
Close     80@10.0.137.2 seq=1 ttl=63
```

The successful TCP connection confirms that the external client can reach the internal DMZ HTTP server through DNAT.

## Troubleshooting

### Issue: External TCP Connection Initially Timed Out

**Symptoms:**
- EXT-PC could reach the simulated WAN gateway.
- TCP port 80 connection to `10.0.137.2` timed out.
- NAT policy simulation matched the DNAT rule.

**Investigation:**
- Checked the NAT policy.
- Checked the Security Policy.
- Reviewed firewall traffic logs.
- Identified that the Security Policy destination address was configured with the post-NAT server IP.

**Root Cause:**

The inbound DNAT security policy used `192.168.10.20` instead of the original destination IP `10.0.137.2`.

**Resolution:**

Changed the destination address in `Allow-Untrust-to-DMZ-DNAT` to `10.0.137.2` and committed the configuration.

**Final Result:**

The external TCP port 80 connectivity test succeeded, and the traffic log showed the intended `Allow-Untrust-to-DMZ-DNAT` rule with action `allow`.

## Evidence

All screenshots are stored in this project folder.

### 1. Topology Overview

![Enterprise Internet Edge Topology](01-topology-overview.png)

### 2. DMZ Server IP Configuration

![DMZ Server IP Configuration](02-dmz-server-ip-configuration.png)

### 3. GUI DNAT Configuration

![DNAT Configuration](03-gui-dnat-configuration.png)

### 4. GUI Untrust-to-DMZ Security Policy

![Untrust to DMZ Security Policy](04-gui-untrust-to-dmz-policy.png)

### 5. CLI NAT Policy Verification

![NAT Policy Verification](05-cli-nat-session-verification.png)

### 6. GUI Inbound Traffic Log

![Inbound Traffic Log](06-gui-inbound-traffic-log.png)

### 7. Public Server Connectivity Test

![External TCP Connectivity Test](07-public-server-connectivity-test.png)

## Result

Successfully implemented and tested Destination NAT on the Palo Alto firewall.

The external client accessed the internal Ubuntu DMZ web server through the firewall's Untrust IP address using TCP port 80.

NAT policy matching, Security Policy matching, external TCP connectivity and traffic log verification were successful.

## Notes and Limitations

- This project uses a simulated WAN environment in PNETLab.
- The Untrust address `10.0.137.2` is a private lab address, not a publicly routable Internet IP.
- The Ubuntu server uses Python's built-in HTTP server for demonstration purposes.
- This project validates inbound DNAT and firewall security policy behavior; it does not represent a production public web-server deployment.
