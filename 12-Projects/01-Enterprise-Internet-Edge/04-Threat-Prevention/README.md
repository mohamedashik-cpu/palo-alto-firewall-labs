# Threat Prevention Profile Configuration

## Objective

Configure a Palo Alto Networks Security Profile Group and attach it to the outbound Internet security policy to demonstrate centralized threat-prevention profile management.

This lab also documents the licensing limitations of the PA-VM environment and distinguishes profile configuration from actual threat-signature detection.

## Requirements

- Palo Alto PA-VM running PAN-OS 11.0.0.
- Existing Enterprise Internet Edge lab topology.
- Configured Trust and Untrust security zones.
- Existing outbound security policy: `Allow-Trust-to-Untrust`.
- Available default Security Profiles.
- Administrative access to the Palo Alto WebUI and CLI.

## Design

This task uses the existing Enterprise Internet Edge topology without introducing additional network devices or changing IP addressing.

The existing outbound security policy controls traffic from the Trust zone to the Untrust zone.

The Security Profile Group `TP-Enterprise-Profile-Group` is attached to the existing `Allow-Trust-to-Untrust` security policy.

## Security Profile Group

Created the following Security Profile Group:

**Group Name:** `TP-Enterprise-Profile-Group`

| Security Profile | Selected Configuration |
|---|---|
| Antivirus | default |
| Anti-Spyware | default |
| Vulnerability Protection | default |
| URL Filtering | default |
| File Blocking | Not configured |
| Data Filtering | Not configured |
| WildFire Analysis | default |

File Blocking and Data Filtering were left unconfigured because the corresponding default profiles were not available in this lab environment.

## Configuration Steps

### 1. Inspect Available Security Profiles

Navigated to:

`Objects → Security Profiles`

Verified that default profiles were available for Antivirus, Anti-Spyware, Vulnerability Protection, URL Filtering and WildFire Analysis.

### 2. Create Security Profile Group

Navigated to:

`Objects → Security Profile Groups`

Created the group:

`TP-Enterprise-Profile-Group`

Selected the available default profiles and saved the group.

### 3. Attach Profile Group to Security Policy

Navigated to:

`Policies → Security`

Edited the existing policy:

`Allow-Trust-to-Untrust`

Under the Actions tab, selected the Group profile setting and attached:

`TP-Enterprise-Profile-Group`

### 4. Commit Configuration

Committed the configuration successfully.

The firewall reported the following relevant licensing warnings:

- No Valid Threat License.
- No valid URL Filtering license.
- No Valid DNS Security License.

The commit completed successfully despite these warnings.

## CLI Verification

### Profile Group Configuration

Command:

```bash
show config running | match TP-Enterprise-Profile-Group
```

Observed output:

```text
                    group TP-Enterprise-Profile-Group;
            TP-Enterprise-Profile-Group {
```

This confirms that the profile group reference and group configuration are present in the running configuration.

### Firewall System and License Information

Command:

```bash
show system info
```

Relevant observed values:

| Parameter | Observed Value |
|---|---|
| Firewall Model | PA-VM |
| PAN-OS Version | 11.0.0 |
| VM License | none |
| Antivirus Version | 0 |
| Threat Version | 0 |
| WildFire Runtime | Disabled |
| URL Filtering Version | 0000.00.00.000 |

These values indicate that the lab does not have the subscription and signature database availability required to demonstrate actual signature-based threat detection.

## Traffic Flow and Testing

The profile group was attached to the existing outbound Trust-to-Untrust security policy.

Configuration validation confirmed:

- The profile group was created.
- The profile group was attached to the outbound security policy.
- The configuration was committed successfully.
- The running configuration contains the profile group reference.

Actual Antivirus, Anti-Spyware, Vulnerability Protection, URL Filtering and WildFire detection tests were not performed because the required licensed services and signature updates were unavailable.

No threat detection or prevention result is claimed by this lab.

## Troubleshooting

### Issue: Threat Prevention License Warning

**Observed:** Commit displayed `No Valid Threat License`.

**Cause:** The PA-VM lab environment does not have a valid Threat Prevention subscription.

**Resolution:** Continued with license-independent profile group configuration and documented the limitation.

### Issue: URL Filtering License Warning

**Observed:** Commit displayed `No valid URL filtering license`.

**Cause:** The URL Filtering subscription was unavailable.

**Resolution:** Configured the available default URL Filtering profile in the profile group but did not claim actual URL categorization or filtering validation.

## Evidence

### 1. Security Profile Group

Shows the configured Security Profile Group and selected default profiles.

![Security Profile Group](01-security-profile-group.png)

### 2. Security Policy Profile Attachment

Shows `TP-Enterprise-Profile-Group` attached to `Allow-Trust-to-Untrust`.

![Security Policy Profile Attachment](02-security-policy-profile-attachment.png)

### 3. Commit Status

Shows successful configuration commit and the relevant licensing warnings.

![Commit Success](03-commit-success.png)

### 4. CLI Profile Group Verification

Shows the profile group reference in the running configuration.

![CLI Profile Group Verification](04-cli-profile-group-verification.png)

### 5. CLI License Status

Shows the PA-VM model, PAN-OS version and unavailable threat-prevention signature information.

![CLI License Status](05-cli-license-status.png)

## Result

Successfully created and committed the `TP-Enterprise-Profile-Group` and attached it to the existing `Allow-Trust-to-Untrust` security policy.

Verified the profile group configuration through the Palo Alto CLI.

The lab demonstrates Security Profile Group configuration and policy attachment. Actual threat detection validation remains outside the scope of this environment because the required subscriptions and signature databases are unavailable.

## Notes and Limitations

- This lab uses a virtual Palo Alto firewall (PA-VM).
- No valid VM license or Threat Prevention subscription was available during testing.
- Antivirus and threat signature versions were reported as zero.
- WildFire runtime was disabled.
- URL Filtering database version was reported as `0000.00.00.000`.
- File Blocking and Data Filtering profiles were not configured.
- Default profile availability does not imply that licensed inspection services are operational.
- Actual malware, vulnerability, URL-category or WildFire detection results were not tested or claimed.
