# Security Profile Groups

## 1. Objective
Create a reusable Security Profile Group (`Strict-Security-Group`) on `PA-FW01` (PAN-OS 11.0.0), apply it to a security policy rule using `Group` mode, and verify the configuration via GUI and CLI.

## 2. Security Profile Group Mapping

| Profile Slot | Assigned Profile |
| :--- | :--- |
| Antivirus | `AV-Strict-Profile` |
| Anti-Spyware | `AS-Strict-Profile` |
| Vulnerability Protection | `VP-Strict-Profile` |
| URL Filtering | `URL-Filter-Profile` |
| File Blocking | `File-Block-Profile` |
| Policy Attachment | `Allow-Trust-to-Untrust` (`group: Strict-Security-Group`) |

## 3. Steps
1. Navigate to **OBJECTS > Security Profile Group** and click **+ Add** to create `Strict-Security-Group`.
2. Assign `AV-Strict-Profile`, `AS-Strict-Profile`, `VP-Strict-Profile`, `URL-Filter-Profile`, and `File-Block-Profile`.
3. Open **POLICIES > Security > Allow-Trust-to-Untrust > Actions > Profile Setting**, set **Profile Type** to `Group`, select `Strict-Security-Group`, **Commit**, and verify via CLI.

![Security Profile Group GUI](./01-profile-group-gui.png)

## 4. CLI Verification

```text
set cli pager off
configure
show profile-group Strict-Security-Group
show rulebase security rules Allow-Trust-to-Untrust profile-setting
exit
```

![Security Profile Group CLI Verification](./02-profile-group-cli.png)

## 5. Summary
* A Security Profile Group centralizes multiple security profiles into a single reusable object for cleaner policy management across rules.
* Switching `profile-setting` from `profiles` to `group` in CLI confirms that `Allow-Trust-to-Untrust` references `Strict-Security-Group`.