# Security Profiles

## 1. Module Overview
Configure and bind content-inspection security profiles and reusable Security Profile Groups on `PA-FW01` (PAN-OS 11.0.0) across `Trust`, `DMZ`, and `Untrust` zones to inspect traffic permitted by `Allow` security policies.

## 2. Lab Topology & Addressing
* **Firewall:** `PA-FW01` (PAN-OS 11.0.0)
* **Untrust / WAN (`ethernet1/1`):** `192.168.30.131/24` (gateway `192.168.30.2`)
* **DMZ (`ethernet1/2`):** `192.168.10.1/24` (`DMZ-PC`: `192.168.10.10`)
* **Trust / LAN (`ethernet1/3`):** `192.168.20.1/24` (`LAN-PC` / `VPCS`: `192.168.20.10`)

## 3. Topics in This Module

| Folder | Topic | Key Verification & Artifacts |
| :--- | :--- | :--- |
| `01-Threat-Prevention` | Threat Prevention | `AV-Strict-Profile` (decoders), `AS-Strict-Profile` (`Block-High-Critical-Spyware` `reset-both`, DNS sinkhole), `VP-Strict-Profile` (`Block-Critical-High-Vuln` `reset-both`), policy attachment on `Allow-Trust-to-Untrust`, `01-threat-prevention-gui.png`, `02-threat-prevention-cli.png` |
| `02-URL-and-File-Security` | URL and File Security | `URL-Filter-Profile` (`alert` on `[ adult command-and-control malware nudity phishing ]`), `File-Block-Profile` (`Block-Risky-Files` on `[ apk bat msi PE vbs ]`, `direction both`, `action block`), `Allow-Trust-to-Untrust` binding, `01-url-file-security-gui.png`, `02-url-file-security-cli.png` |
| `03-Security-Profile-Groups` | Security Profile Groups | `Strict-Security-Group` bundling `AV-Strict-Profile`, `AS-Strict-Profile`, `VP-Strict-Profile`, `URL-Filter-Profile`, and `File-Block-Profile`, applied via `Group` mode on `Allow-Trust-to-Untrust`, `01-profile-group-gui.png`, `02-profile-group-cli.png` |

## 4. Lab Environment Notes
* Unlicensed PAN-OS lab VMs may log license warnings during commit (such as missing Threat, DNS Security, or URL filtering licenses) while still allowing profile creation, policy attachment, commit completion, and CLI verification.
* Any `Rule Shadow` warning during commit indicates overlapping or broader rules above a more specific rule in **POLICIES > Security** and should be reviewed for intended evaluation order.

## 5. Core Verification Commands
```text
set cli pager off
configure
show profiles virus AV-Strict-Profile
show profiles spyware AS-Strict-Profile
show profiles vulnerability VP-Strict-Profile
show profiles url-filtering URL-Filter-Profile
show profiles file-blocking File-Block-Profile
show profile-group Strict-Security-Group
show rulebase security rules Allow-Trust-to-Untrust profile-setting
exit
```