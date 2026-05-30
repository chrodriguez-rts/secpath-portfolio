# SecPath Portfolio — Chris Rodriguez

> Senior Desktop Engineer transitioning into Cybersecurity
> CompTIA PenTest+ | CySA+ | Security+ | Network+ | Cloud+ | AZ-104 | AZ-500 (Planned)

---

## 🎯 Target Role

Entry-level / Cybersecurity Analyst — SOC, Cloud Security, or Security Engineering

---

## 👤 Background

10+ years in enterprise IT at the National Hockey League (NHL), operating endpoint security stacks across 1,500+ managed Windows devices. Daily work spans Microsoft Defender for Endpoint, Cortex XDR, Qualys Patch Management, Intune/SCCM, and PowerShell security automation. Transitioning that operational security experience into a dedicated cybersecurity role.

---

## 🏆 Certifications

| Certification | Status |
|---|---|
| CompTIA PenTest+ | ✅ Held |
| CompTIA CySA+ | ✅ Held |
| CompTIA Security+ | ✅ Held |
| CompTIA Network+ | ✅ Held |
| CompTIA Cloud+ | ✅ Held |
| Microsoft AZ-104 (Azure Administrator) | ✅ Held |
| Microsoft AZ-500 (Azure Security Technologies) | 🔄 Planned |
| Microsoft SC-200 (Security Operations Analyst) | 🔄 Planned |
| eJPT (Junior Penetration Tester) | 🔄 Planned |

---

## 🗂️ Repository Structure

| Folder | Contents |
|---|---|
| `/labs/blue-team` | SIEM detection labs, alert triage writeups, threat hunting exercises |
| `/labs/red-team` | Penetration testing labs, HackTheBox/TryHackMe writeups |
| `/labs/grc` | Risk assessments, NIST CSF mappings, policy documents |
| `/scripts/powershell` | Security automation, log parsing, endpoint audit scripts |
| `/scripts/bash` | Linux security scripts, tooling automation |
| `/rules/wazuh` | Custom Wazuh detection rules (XML) |
| `/rules/splunk-spl` | Splunk SPL queries and saved searches |
| `/reports` | Penetration test reports, incident response writeups |

---

## 🛠️ Lab Environment

| Component | Tool | Details |
|---|---|---|
| **Hypervisor** | Microsoft Hyper-V | Windows 11 Pro host |
| **SIEM (Primary)** | Wazuh 4.14.5 | All-in-one: Manager + Indexer + Dashboard |
| **SIEM (Secondary)** | Splunk Free | In progress — Session 2 |
| **Attacker** | Kali Linux | 172.16.10.10 |
| **Monitored Endpoint** | Windows Server 2022 Eval | 172.16.10.30, Wazuh agent enrolled |
| **Vulnerable Target** | Metasploitable 2 | 172.16.10.40 |
| **Endpoint Telemetry** | Sysmon | SwiftOnSecurity config |

### Network Design

```
WINDOWS 11 HOST
│
├── SecPath-External ──────────────────→ Internet (package installs)
│
├── SecPath-Internal  192.168.100.0/24
│     └── Wazuh Server  192.168.100.20  ← Host browser → dashboard access
│
└── SecPath-Private   172.16.10.0/24   ← Isolated lab traffic only
      ├── Kali Linux        172.16.10.10
      ├── Wazuh Server      172.16.10.20
      ├── Windows Server    172.16.10.30
      └── Metasploitable 2  172.16.10.40
```

---

## ✅ Completed Labs

### 🔵 Blue Team

| Lab | MITRE | Date | Writeup |
|---|---|---|---|
| Session 01 — Brute Force Detection with Wazuh | T1110.001 | 2026-05-29 | [View](labs/blue-team/session-01-brute-force-detection.md) |

---

## 🔄 Active Labs

- [ ] Session 02 — Splunk Free Setup + First SPL Detection
- [ ] Session 02 — Sysmon Process Creation Detection (Kali process visibility)
- [ ] TryHackMe — SOC Level 1 Path

---

## 🗺️ 90-Day Roadmap

| Phase | Days | Goal |
|---|---|---|
| Foundation | 1–30 | Lab operational · Wazuh live · First detections · Pen test basics |
| Depth | 31–60 | AZ-500 exam · GRC deliverables · eJPT enrolled · Splunk operational |
| Job Ready | 61–90 | SC-200 or CySA+ passed · eJPT passed · Portfolio complete · Actively applying |

---

## 🔗 Connect

- **LinkedIn:** [linkedin.com/in/christian-rodriguez-7a333079](https://linkedin.com/in/christian-rodriguez-7a333079)
- **GitHub:** [github.com/chrodriguez-rts](https://github.com/chrodriguez-rts)
- **GitLab:** [gitlab.com/rodriguez-tech-solutions-group](https://gitlab.com/rodriguez-tech-solutions-group)

---

*Last updated: May 2026*