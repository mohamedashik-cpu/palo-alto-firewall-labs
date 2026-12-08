# GlobalProtect

## 1. Module Overview
Configure and secure GlobalProtect remote-access VPN components on `PA-FW01` (PAN-OS 11.0.0), covering portal/gateway setup, certificate/authentication profiles, client IP pooling, split-tunnel routing, and `VPN` -> `Trust` security policy enforcement.

## 2. Lab Topology & Parameters
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **External Interface:** `ethernet1/1` (`Untrust` zone)
* **Tunnel Interface & Zone:** `tunnel.2` (`VPN` zone, `default` Virtual Router)
* **Certificate & Auth:** `GP-Lab-Cert`, `GP-SSL-Profile`, local user `gpuser`, `GP-Local-Auth`
* **Client Pool & Split Tunnel:** `172.16.90.10-172.16.90.50` / `192.168.20.0/24`

## 3. Labs in This Module

| Folder | Lab | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Portal-and-Gateway` | GlobalProtect Portal and Gateway | `GP-Portal-Lab01`, `GP-Gateway-Lab01` on `tunnel.2`, IP pool & split-tunnel route committed, `01-gp-portal-gateway-gui.png`, `02-gp-portal-gateway-cli.png` |
| `02-Remote-Access-Security` | Remote Access Security | `Allow-GP-VPN-to-Trust` (`VPN` -> `Trust`, `Strict-Security-Group`), `VPN` zone & VPN system logs verified, `01-gp-remote-access-security-gui.png`, `02-gp-remote-access-security-cli.png` |

## 4. Lab Environment Notes
* **MONITOR > Logs > GlobalProtect** remains empty until an active GlobalProtect client/agent initiates a portal or gateway session.
* Expected standalone VM warnings (missing subscription licenses, IPv6 disabled on `tunnel.2`, User-ID disabled on `VPN` zone) do not block lab configuration commits.