---

#### 2. `02-Packet-Flow\README.md`
```markdown
# 02 - Packet Flow

## 1. Objective
Learn how PAN-OS processes packets using **Single-Pass Parallel Processing (SP3)** and inspect live session/counter state from the CLI.

---

## 2. High-Level Packet Processing Flow
1. **Ingress & Zone Lookup:** Packet enters a data interface mapped to a Security Zone.
2. **Session Lookup:** Checks existing session table; if found, skips slow-path policy lookup and uses fast-path inspection.
3. **Slow Path (New Sessions):** Evaluates ingress/egress zones, virtual router lookup, NAT rules, and Security Policies.
4. **Fast Path & Content Inspection:** Performs App-ID, User-ID, Content-ID (AV, AS, Vulnerability, URL filtering), and forwards packet to egress interface.

---

## 3. CLI Verification
Run in operational mode (`admin@PA-FW01>`):
```text
show session info
show counter global filter delta yes