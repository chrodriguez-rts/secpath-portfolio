# Lab: Brute Force Detection with Wazuh

**Date:** 2026-05-29
**Platform:** Wazuh 4.14.5 — All-in-One (Ubuntu Server 22.04)
**Hypervisor:** Microsoft Hyper-V (Windows 11 Pro)
**MITRE ATT&CK:** T1110 — Brute Force / T1110.001 — Password Guessing

---

## Objective

Build a custom two-stage Wazuh detection rule set that identifies SMB brute force
attacks against a Windows Server 2022 endpoint, correlates events by source IP,
and maps confirmed attacks to MITRE ATT&CK T1110.001.

---

## Environment

| Role | VM | IP |
|---|---|---|
| Attacker | Kali Linux | 172.16.10.10 |
| SIEM | Wazuh 4.14.5 — Ubuntu 22.04 | 172.16.10.20 (lab) / 192.168.100.20 (mgmt) |
| Target / Agent | Windows Server 2022 Standard Eval | 172.16.10.30 |
| Vulnerable Target | Metasploitable 2 | 172.16.10.40 |

### Network Design

| Switch | Subnet | Purpose |
|---|---|---|
| SecPath-Private | 172.16.10.0/24 | Isolated lab traffic — no internet, no host access |
| SecPath-Internal | 192.168.100.0/24 | Host browser → Wazuh dashboard only |
| SecPath-External | DHCP | Internet access for package installs during setup |

Wazuh agent on Windows communicates with the manager exclusively over the
Private network (172.16.10.20:1514/1515). The Internal network is for
dashboard access from the host only.

---

## Detection Logic

### Rule 100001 — Single Failed Windows Login

Fires at level 5 on every Windows Event ID 4625 (failed logon) forwarded
from the monitored Windows Server agent.

```xml
<rule id="100001" level="5">
  <if_group>windows</if_group>
  <field name="win.system.eventID">^4625$</field>
  <description>Windows: Failed logon attempt - $(win.eventdata.targetUserName)</description>
  <mitre>
    <id>T1110</id>
  </mitre>
</rule>
```

### Rule 100002 — Brute Force Composite Alert

Escalates to level 12 when rule 100001 fires 5+ times within 60 seconds
from the same source IP. Uses `win.eventdata.ipAddress` — the field where
Windows 4625 events store the attacker IP — rather than the standard
`<same_source_ip />` tag which does not decode this Windows-specific field.

```xml
<rule id="100002" level="12" frequency="5" timeframe="60">
  <if_matched_sid>100001</if_matched_sid>
  <same_field>win.eventdata.ipAddress</same_field>
  <description>Windows: Brute force detected - 5+ failed logons in 60s from $(win.eventdata.ipAddress)</description>
  <mitre>
    <id>T1110.001</id>
  </mitre>
</rule>
```

> **Note on syntax:** In Wazuh 4.x, `frequency` and `timeframe` are attributes
> on the `<rule>` element, not child XML elements. Using them as child elements
> produces `ERROR: Invalid option 'frequency'` and prevents the rule from loading.

---

## Attack Simulation

**Tool:** NetExec (`nxc`) — required because Hydra's SMB module is incompatible
with the SMBv3 mandatory signing enforced by Windows Server 2022 by default.
Hydra returns `invalid reply from target` against modern Windows SMB.

```bash
# SMB brute force from Kali against Windows Server
nxc smb 172.16.10.30 -u Administrator -p /usr/share/wordlists/rockyou.txt
```

Each password attempt generates a `STATUS_LOGON_FAILURE` response and writes
Event ID 4625 to the Windows Security event log, which the Wazuh agent
forwards to the manager in real time.

---

## Results

| Metric | Value |
|---|---|
| Total rule 100002 alerts | 1,551 |
| Rule 100002 severity | Level 12 (High) |
| Rule 100002 firedtimes | 574 |
| Attacker IP attributed | 172.16.10.10 (Kali) — 100% accurate |
| MITRE technique | T1110.001 — Password Guessing |
| MITRE tactic | Credential Access |
| Authentication successes | 0 |
| Dashboard views | Threat Hunting + MITRE ATT&CK blades |

### Sample Alert (from alerts.json)

```json
"rule": {
  "id": "100002",
  "level": 12,
  "description": "Windows: Brute force detected - 5+ failed logons in 60s from 172.16.10.10",
  "frequency": 5,
  "mitre": {
    "technique": ["Password Guessing"],
    "id": ["T1110.001"],
    "tactic": ["Credential Access"]
  }
},
"data": {
  "win": {
    "eventdata": {
      "ipAddress": "172.16.10.10",
      "targetUserName": "winserveruser",
      "logonType": "3",
      "authenticationPackageName": "NTLM"
    }
  }
}
```

---

## Lessons Learned

| Finding | Detail |
|---|---|
| Wazuh rule attribute syntax | `frequency` and `timeframe` are `<rule>` attributes in 4.x, not child elements |
| Windows IP field location | Event 4625 stores source IP in `win.eventdata.ipAddress`, not the standard `srcip` field — use `<same_field>` not `<same_source_ip />` |
| Hydra SMB limitation | Hydra incompatible with Windows Server 2022 mandatory SMBv3 signing — use `nxc` instead |
| Hyper-V agent routing | Wazuh agent must connect to manager via Private switch IP (172.16.10.20), not Internal switch IP (192.168.100.20) — Windows VM has no Internal adapter |
| Dashboard location | In Wazuh 4.14.x, MITRE-tagged alerts appear in Threat Hunting and MITRE ATT&CK blades, not the legacy Security Alerts view |
| CDB list filenames | Wazuh 4.14 built-in rules reference `malicious-ip` (no 's') — filename must match exactly |

---

## What I Would Tune Next

- Add `<same_field>win.eventdata.targetUserName</same_field>` to track per-user
  lockout risk across multiple source IPs
- Add a level 15 escalation rule at 20+ attempts to surface critical-severity
  alerts for accounts at risk of lockout
- Implement Wazuh Active Response to automatically block the attacker IP via
  Windows Firewall after rule 100002 fires — closes the loop from detection
  to automated containment
- Add a Splunk SPL equivalent of this detection for cross-platform comparison
  (planned Session 2)

---

## Related Files

- [`rules/wazuh/100001-brute-force-detection.xml`](../../rules/wazuh/100001-brute-force-detection.xml)