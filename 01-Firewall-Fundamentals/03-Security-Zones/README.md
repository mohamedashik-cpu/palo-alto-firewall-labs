---

#### 3. `03-Security-Zones\README.md`
```markdown
# 03 - Security Zones

## 1. Objective
Create core Layer 3 Security Zones (`Untrust`, `Trust`, `DMZ`) on `PA-FW01` to establish security boundaries before attaching interfaces and policies.

---

## 2. Configured Zones

| Zone Name | Zone Type | Intended Role |
| :--- | :--- | :--- |
| `Untrust` | Layer3 | External / WAN / untrusted network side |
| `Trust` | Layer3 | Internal / LAN / user network side |
| `DMZ` | Layer3 | Demilitarized zone for exposed internal services |

---

## 3. Step-by-Step Configuration
1. Navigate to **Network > Zones**.
2. Click **Add**, enter **Name** (`Untrust`, `Trust`, `DMZ`), keep **Type** as `Layer3`, and click **OK**.
3. Click **Commit** and wait for commit completion.
4. Verify zones in **Network > Zones** and via CLI (`configure` -> `show network profiles zone`).

---

## 4. Screenshots
* `01-security-zones.png`
* `02-cli-show-zone.png`

---

## 5. Key Takeaway
In PAN-OS, Security Policies are **zone-based**, and traffic between different zones is denied by default (`interzone-default`) until explicitly permitted.