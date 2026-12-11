# Home SOC Lab — Security Monitoring & Detection Engineering

**Kartthika Kannan** · Hands-on, isolated VirtualBox SOC environment

This repository documents an integrated home SOC lab through independent, phase-specific technical READMEs and supporting playbooks. Phases 1–3 describe the historical Splunk environment; Phase 4 documents the transition to Wazuh. Each phase records actual implementation, troubleshooting, and verification evidence.

| Phase | Focus | Recorded status | Documentation |
| --- | --- | --- | --- |
| 01 | Log Ingestion & Detection Foundations (Splunk) | Historically completed | [Phase 01](./Phase-01-Log-Ingestion-and-Detection-Foundations/README.md) |
| 02 | Endpoint Visibility with Sysmon | Historically completed | [Phase 02](./Phase-02-Endpoint-Visibility-with-Sysmon/README.md) |
| 03 | Active Directory & Domain Log Integration | Historically completed | [Phase 03](./Phase-03-Active-Directory-and-Domain-Log-Integration/README.md) |
| 04 | SIEM Migration: Splunk to Wazuh | In progress: Windows 11/Sysmon verified; AD/Linux agent onboarding pending | [Phase 04](./Phase-04-SIEM-Migration-Splunk-to-Wazuh/README.md) |

## Repository organization

Each phase folder contains a `README.md`, its supporting PDF playbook, and `screenshots/` and `configurations/` folders for **redacted, original evidence**. Empty evidence folders are placeholders; no screenshots have been fabricated.

