# Threat Prevention

## 1. Objective
Configure custom Antivirus, Anti-Spyware, and Vulnerability Protection security profiles on `PA-FW01` (PAN-OS 11.0.0), attach them to `Allow-Trust-to-Untrust`, and verify configuration and commit behavior.

## 2. Live CLI & Configuration Findings

| Component / Check | Observed Configuration on `PA-FW01` | What It Shows |
| :--- | :--- | :--- |
| Antivirus Profile (`AV-Strict-Profile`) | Decoders (`smtp`, `smb`, `pop3`, `imap`, `http2`, `http`, `ftp`) set to `default`; `packet-capture no` | Baseline antivirus inspection configured across mail, file, and web decoders |
| Anti-Spyware Profile (`AS-Strict-Profile`) | Rule `Block-High-Critical-Spyware` (`severity [ medium critical high]`, `action reset-both`, `packet-capture single-packet`); DNS sinkhole (`pan-sinkhole-default-ip`) | Blocks medium/high/critical spyware/C2 traffic and enables sinkhole handling |
| Vulnerability Protection Profile (`VP-Strict-Profile`) | Rule `Block-Critical-High-Vuln` (`severity [ critical high]`, `action reset-both`); MICA SQL/Command injection detectors set to `alert` | Blocks critical/high vulnerabilities and inspects for injection patterns |
| Security Policy Binding (`Allow-Trust-to-Untrust`) | `profile-setting` binds `virus AV-Strict-Profile`, `spyware AS-Strict-Profile`, and `vulnerability VP-Strict-Profile` | Active threat inspection applied to `Allow-Trust-to-Untrust` traffic |
| Session & Commit Status | `show session all` shows `No Active Sessions`; commit succeeded with license warnings and rule-shadow notice | Configuration commits cleanly on lab VM despite missing threat/DNS licenses |

## 3. Steps
1. Create `AV-Strict-Profile`, `AS-Strict-Profile`, and `VP-Strict-Profile` under **OBJECTS > Security Profiles**.
2. Attach all three profiles under **POLICIES > Security > Allow-Trust-to-Untrust > Actions > Profile Setting**.
3. Resolve any rule shadowing, **Commit**, and verify profile settings via CLI.

![Threat Prevention GUI](./01-threat-prevention-gui.png)

## 4. CLI Verification

```text
set cli pager off
configure
show profiles virus AV-Strict-Profile
show profiles spyware AS-Strict-Profile
show profiles vulnerability VP-Strict-Profile
show rulebase security rules Allow-Trust-to-Untrust profile-setting
exit
```

![Threat Prevention CLI Verification](./02-threat-prevention-cli.png)

## 5. Summary
* Threat Prevention profiles (`Antivirus`, `Anti-Spyware`, `Vulnerability Protection`) add content-layer inspection on top of `Allow` security policies.
* Lab commits succeed even when Threat/DNS Security license warnings appear on evaluation/lab VMs, while `Rule Shadow` warnings highlight policy ordering issues to fix.