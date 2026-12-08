# GlobalProtect Portal and Gateway

## 1. Objective
Configure and commit a GlobalProtect Portal (`GP-Portal-Lab01`) and GlobalProtect Gateway (`GP-Gateway-Lab01`) on `PA-FW01` (PAN-OS 11.0.0) using `ethernet1/1`, `tunnel.2`, SSL/TLS service profile, local user authentication, client IP pool, and split-tunnel routing.

## 2. Verified Configuration (`PA-FW01`)

| Component | Name | Key Settings Observed |
| :--- | :--- | :--- |
| Tunnel Interface | `tunnel.2` | Bound to `default` Virtual Router and `VPN` Layer 3 security zone |
| Portal | `GP-Portal-Lab01` | Interface `ethernet1/1`, SSL/TLS profile `GP-SSL-Profile`, client auth `Client-Auth-Lab` (`GP-Local-Auth`), agent config `GP-Agent-Config` (`GP-Gateway-Ext` -> `192.168.30.131`, root CA `GP-Lab-Cert`) |
| Gateway | `GP-Gateway-Lab01` | Interface `ethernet1/1`, `tunnel-mode yes`, `remote-user-tunnel tunnel.2`, SSL/TLS profile `GP-SSL-Profile`, client auth `GW-Client-Auth` (`GP-Local-Auth`), IP pool `172.16.90.10-172.16.90.50`, split-tunnel access route `192.168.20.0/24` |

## 3. Steps
1. Create `tunnel.2` in the `VPN` zone and `default` Virtual Router, plus self-signed certificate `GP-Lab-Cert`, SSL/TLS service profile `GP-SSL-Profile`, local user `gpuser`, and authentication profile `GP-Local-Auth`.
2. Configure `GP-Portal-Lab01` on `ethernet1/1` with server/client authentication, agent configuration (`GP-Agent-Config`), and external gateway `192.168.30.131`.
3. Configure `GP-Gateway-Lab01` on `ethernet1/1` bound to `tunnel.2` with IP pool `172.16.90.10-172.16.90.50` and split-tunnel access route `192.168.20.0/24`, then **Commit**.

![GlobalProtect Portal and Gateway GUI](./01-gp-portal-gateway-gui.png)

## 4. CLI Verification

```text
set cli pager off
configure
show global-protect global-protect-portal GP-Portal-Lab01
show global-protect global-protect-gateway GP-Gateway-Lab01
exit
```

![GlobalProtect Portal and Gateway CLI Verification](./02-gp-portal-gateway-cli.png)

## 5. Summary
* GlobalProtect separates configuration distribution (`GP-Portal-Lab01`) from remote-access tunnel termination and IP/route assignment (`GP-Gateway-Lab01` on `tunnel.2`).
* On PAN-OS CLI, GlobalProtect portal and gateway configurations reside under `global-protect global-protect-portal` and `global-protect global-protect-gateway`.