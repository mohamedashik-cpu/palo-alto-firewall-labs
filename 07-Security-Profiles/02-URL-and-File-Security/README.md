# URL and File Security

## 1. Objective
Configure URL Filtering and File Blocking security profiles on `PA-FW01` (PAN-OS 11.0.0), attach them to `Allow-Trust-to-Untrust`, and verify configuration via GUI and CLI.

## 2. Live CLI & Configuration Findings

| Component / Check | Observed Configuration on `PA-FW01` | What It Shows |
| :--- | :--- | :--- |
| URL Filtering Profile (`URL-Filter-Profile`) | `alert` on `[ adult command-and-control malware nudity phishing ]`; `credential-enforcement` mode `disabled` (`log-severity medium`, `alert adult`) | Generates alerts on targeted web categories without blocking on an unlicensed lab VM |
| File Blocking Profile (`File-Block-Profile`) | Rule `Block-Risky-Files` with `application any`, `file-type [ apk bat msi PE vbs ]`, `direction both`, `action block` | Blocks risky executable/script/package file types in both upload and download directions |
| Security Policy Binding (`Allow-Trust-to-Untrust`) | `profile-setting` binds `virus AV-Strict-Profile`, `spyware AS-Strict-Profile`, `vulnerability VP-Strict-Profile`, `url-filtering URL-Filter-Profile`, and `file-blocking File-Block-Profile` | Applies full Threat Prevention, URL Filtering, and File Blocking inspection to `Allow-Trust-to-Untrust` |

## 3. Steps
1. Create `URL-Filter-Profile` under **OBJECTS > Security Profiles > URL Filtering**.
2. Create `File-Block-Profile` under **OBJECTS > Security Profiles > File Blocking**.
3. Attach both profiles to `Allow-Trust-to-Untrust` under **POLICIES > Security**, **Commit**, and verify via CLI.

![URL and File Security GUI](./01-url-file-security-gui.png)

## 4. CLI Verification

```text
set cli pager off
configure
show profiles url-filtering URL-Filter-Profile
show profiles file-blocking File-Block-Profile
show rulebase security rules Allow-Trust-to-Untrust profile-setting
exit
```

![URL and File Security CLI Verification](./02-url-file-security-cli.png)

## 5. Summary
* Combining URL Filtering and File Blocking profiles with Threat Prevention extends inspection from network/threat signatures to web categories and file transfers.
* CLI verification confirms both individual profile rules and the complete five-profile binding under `Allow-Trust-to-Untrust`.