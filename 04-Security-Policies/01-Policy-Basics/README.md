# Policy Basics

## 1. Objective
Examine PAN-OS default security policy behavior (`intrazone-default` and `interzone-default`), configure an explicit `Allow-Trust-to-DMZ` security rule on `PA-FW01`, and verify active inter-zone session creation via CLI.

## 2. Security Policy Summary

| Rule Name | Source Zone | Source Address | Destination Zone | Destination Address | Application / Service | Action | Logging |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Allow-Trust-to-DMZ` | `Trust` | `192.168.20.0/24` | `DMZ` | `192.168.10.0/24` | `any` / `application-default` | `Allow` | Session End |
| `intrazone-default` | `any` | `any` | `any` | `any` | `any` / `any` | `Allow` | Disabled |
| `interzone-default` | `any` | `any` | `any` | `any` | `any` / `any` | `Deny` | Disabled |

## 3. Step-by-Step Configuration
1. Navigate to **POLICIES > Security** and inspect the default `intrazone-default` (allow) and `interzone-default` (deny) rules.
2. Click **Add** to create a new rule named `Allow-Trust-to-DMZ`.
3. Set **Source Zone** to `Trust` (`192.168.20.0/24`) and **Destination Zone** to `DMZ` (`192.168.10.0/24`).
4. Leave **Application** as `any` and **Service** as `application-default`.
5. Under **Actions**, set **Action** to `Allow`, enable **Log at Session End**, click **OK**, and **Commit**.

![Security Policy Basics GUI](./01-policy-basics-gui.png)

## 4. Verification

Generate ICMP traffic from `LAN-PC` (`192.168.20.10`) to `DMZ-PC` (`192.168.10.10`) and run the following operational commands on `PA-FW01`:

```text
show running security-policy
show session all