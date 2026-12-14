# Phase 03 — Active Directory & Domain Log Integration

**Home SOC Lab | Windows Server 2022 AD DS | Windows 11 Enterprise | Splunk Enterprise 10.4.2 | VirtualBox | August 2026**  
**Author:** Kartthika Kannan  
**Phase status:** Completed historically · This README documents the **Phase 03 Splunk-based environment at the time of implementation**, not the subsequent Wazuh migration.

## 01. Project Overview

Expanded the existing single-endpoint SOC lab into a small Active Directory environment. Promoted Windows Server 2022 to a domain controller for the `lab.local` forest, created controlled test identities, joined the Windows 11 endpoint to the domain, and configured a second Splunk Universal Forwarder to send domain-controller log data to the existing Splunk Enterprise server.

The primary outcome was **validated end-to-end collection of Windows Server authentication events**, including successful logon **Event ID 4624** and privileged-logon **Event ID 4672**, in Splunk. The work also involved troubleshooting DNS resolution, an inactive forwarder connection, and missing Windows Event Log inputs.

## 02. Objectives

- Deploy Active Directory Domain Services (AD DS) on the Windows Server 2022 VM.
- Establish the `lab.local` domain with DNS and Global Catalog services.
- Create test accounts `jsmith`, `bjones`, and `mwilson`, with `jsmith` intentionally assigned to the Domain Admins group for authorized privileged-account monitoring.
- Join the existing Windows 11 endpoint to the domain and verify domain authentication.
- Install and configure Splunk Universal Forwarder on the domain controller.
- Collect Windows Server Security, System, Directory Service, and DNS Server event log sources.
- Diagnose forwarding and name-resolution problems and validate authentication telemetry in Splunk.

**Scope boundary:** This phase implemented domain services and event collection. The original playbook did **not** document Kali-based attacks, production alert rules, or completed SOC dashboards. The privileged account was a deliberately created **lab-only** identity, not a production account.

## 03. Lab Environment & Technologies

| Component | Phase 03 role | Recorded configuration |
| --- | --- | --- |
| Oracle VirtualBox | Isolated VM environment | NAT connectivity for internet access and host-only networking for lab communication |
| Windows Server 2022 | Domain controller and log source | Domain `lab.local`; host-only IP `192.168.56.103`; DNS Server and Global Catalog installed |
| Windows 11 Enterprise | Domain-joined endpoint | Hostname `DESKTOP-WIN11`; DNS pointed at `192.168.56.103`; interactive login verified as `lab\jsmith` |
| Ubuntu Server 25.10 | Existing Splunk server | Splunk Enterprise 10.4.2 at `192.168.56.102`, receiving on TCP `9997` |
| Splunk Universal Forwarder | Windows Server telemetry transport | Configured to send the four Windows Server event log sources to `192.168.56.102:9997` |
| Active Directory test users | Identity and privileged-event testing | `jsmith` (Domain Admins), `bjones`, `mwilson` |
| Sysmon | Existing Windows 11 endpoint telemetry | Deployed in Phase 02; its Splunk log collection was part of the existing lab |

**Core technologies:** AD DS, Windows Server, DNS, domain join, Windows authentication, PowerShell ActiveDirectory module, Windows Event Logs, Splunk Universal Forwarder, Splunk Enterprise, SPL, TCP networking, and troubleshooting.

## 04. Architecture & Network Configuration

The domain controller hosts `lab.local` and provides authentication and DNS for the Windows 11 endpoint. A Splunk forwarder installed on Windows Server sends domain-controller event logs to the Splunk receiver on the private host-only network.

```mermaid
flowchart LR
    subgraph LAB["VirtualBox host-only network · 192.168.56.0/24"]
        WIN["Windows 11 · DESKTOP-WIN11<br/>Domain-joined endpoint"]
        DC["Windows Server 2022<br/>Domain Controller + DNS<br/>192.168.56.103"]
        UF["Splunk Universal Forwarder<br/>Security / System / Directory Service / DNS Server"]
        SIEM["Ubuntu 25.10<br/>Splunk Enterprise 10.4.2<br/>192.168.56.102"]
        WIN <-->|"DNS and domain authentication"| DC
        DC --> UF
        UF -->|"TCP 9997"| SIEM
    end
    SIEM --> SEARCH["Splunk Search & Reporting<br/>Events 4624 and 4672"]
```

**Recorded domain-controller host-only settings:**

```text
IPv4 address:   192.168.56.103
Subnet mask:    255.255.255.0
Default gateway:192.168.56.1
Preferred DNS:  127.0.0.1
Domain:         lab.local
```

The default-gateway value is transcribed from the **Phase 03 playbook** and represents the documented historical configuration; it is not a recommendation to use the host-only interface as a routed gateway in a new deployment. The Windows 11 endpoint used the domain controller (`192.168.56.103`) as its host-only DNS server, while its NAT adapter also had DNS connectivity, causing the resolution behavior described below.

**Historical context:** This diagram and network flow describe Phase 03 using Splunk. It does not imply that Splunk remains installed or in use in the current lab.

## 05. Implementation Steps

### Stage 1 — Configure Windows Server networking and install AD DS

Configured the Windows Server host-only adapter with a static address and configured the server's preferred DNS as loopback. Installed the **Active Directory Domain Services** server role through Server Manager:

```text
Server Manager
  → Add Roles and Features
  → Active Directory Domain Services
  → Install
```

The settings used in the source playbook are listed in Section 04. Static domain-controller addressing and predictable DNS configuration were essential to stable domain join and authentication tests.

### Stage 2 — Promote the server to a domain controller

In the AD DS configuration wizard, selected **Add a new forest** and set the root domain to `lab.local`. Installed DNS Server and Global Catalog alongside the domain controller and restarted after promotion.

Verified that the post-promotion Windows sign-in screen showed the domain administrator context:

```text
LAB\Administrator
```

The playbook includes an actual post-promotion sign-in screenshot as **Figure 1 (page 4)**.

### Stage 3 — Create domain test identities

Created three test users and assigned `jsmith` to the Domain Admins group, solely to provide an intentionally privileged lab identity for monitoring.

The playbook records these PowerShell commands:

```powershell
New-ADUser -Name "jsmith" -SamAccountName jsmith -Enabled $true
New-ADUser -Name "bjones" -SamAccountName bjones -Enabled $true
New-ADUser -Name "mwilson" -SamAccountName mwilson -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members jsmith

Get-ADGroupMember "Domain Admins" | Select Name
# jsmith appeared in the recorded output.
```

**Reproduction note:** These are historical commands as documented; a new deployment also needs to handle account password and policy requirements appropriately. The repository does not publish account passwords or credentials.

Membership evidence for `jsmith` appears in **Figure 2 (page 5)** of the source playbook. Using a domain administrator as a routine user is **not** recommended for production; it was an isolated, deliberately privileged test account.

### Stage 4 — Join Windows 11 to the domain

Renamed the endpoint to `DESKTOP-WIN11`, configured its host-only DNS to reference `192.168.56.103`, and joined it to `lab.local`. Verified the authenticated security principal on the domain-joined endpoint:

```powershell
whoami
# lab\jsmith
```

This established that the workstation was using a domain identity, not merely a local Windows profile.

### Stage 5 — Install and configure forwarding on the domain controller

Installed Splunk Universal Forwarder on Windows Server and configured the existing Splunk receiver. Added four Windows Server log sources in the documented implementation:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk add forward-server 192.168.56.102:9997
.\splunk add monitor "C:\Windows\System32\winevt\Logs\Security.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\System.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\Directory Service.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\DNS Server.evtx"
.\splunk restart
```

After resolving the two forwarding issues below, verified that `splunk list monitor` showed the four intended paths and that data was visible in Splunk Web. These commands reproduce the **historical Phase 03 playbook**, not a current deployment recommendation.

## 06. Challenges & Troubleshooting

### Incident 01 — `lab.local` DNS resolution did not follow the intended adapter

**Symptom:** Running `nslookup lab.local` returned `Non-existent domain` because Windows used a DNS server associated with another interface (`192.168.2.1`) instead of the domain controller.

**Root cause recorded in the playbook:** The Windows 11 endpoint had both NAT and host-only adapters. Although the host-only adapter referenced the correct domain-controller DNS server, Windows preferred the NAT adapter's DNS resolver due to interface priority.

**Diagnostic check:** Queried the domain controller directly:

```powershell
nslookup lab.local 192.168.56.103
# Returned 192.168.56.103 as recorded in the playbook.
```

**Resolution / result:** Direct resolution established that the domain controller's DNS service was functioning. The playbook reported the default-resolution issue as **non-blocking** for the successful domain join; it did not document a permanent interface-metric change.

**Operational lesson:** Test both the DNS server itself and the client's actual resolver selection. A name-resolution failure at the client does not automatically mean the domain-controller DNS service is broken.

### Incident 02 — Universal Forwarder showed “configured but inactive”

**Symptom:** The Windows Server forwarder recognized the destination, but could not establish an active forwarding connection.

```text
Active forwards:
    None
Configured but inactive forwards:
    192.168.56.102:9997
```

**Root cause:** The Ubuntu VM hosting Splunk Enterprise was powered off. No receiver was available on the configured host and port.

**Resolution:** Started Splunk Enterprise on the Ubuntu VM:

```bash
sudo /opt/splunk/bin/splunk start --run-as-root
```

**Validation:** The forwarder connected once the receiving server was running.

**Operational lesson:** Before modifying a forwarder configuration, verify that the destination server and listening service are actually available.

### Incident 03 — Forwarder connected, but no Windows Server event logs appeared

**Symptom:** `splunk list monitor` on Windows Server displayed only the forwarder's own internal Splunk logs. The requested Security, System, Directory Service, and DNS Server inputs were missing.

**Root cause recorded in the playbook:** The GUI installer's event-log selections had not persisted into the effective Universal Forwarder configuration. The intended Windows event-log inputs were absent despite a healthy forwarder connection.

**Resolution:** Explicitly registered all four sources from the Universal Forwarder CLI, then restarted the forwarder:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\Security.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\System.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\Directory Service.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\DNS Server.evtx"
.\splunk restart
```

**Validation:** Confirmed the four monitors with `splunk list monitor`, then observed Windows Server event data in Splunk Web.

**Operational lesson:** Transport-level connection health and source-level log collection are independent checks. Verify the effective monitored inputs, not just the installation wizard selections.

## 07. Validation & Results

The decisive outcome was a **Splunk search showing real authentication events from the domain controller**. The playbook used a broad search with the **All Time** range to avoid ruling out valid data using an overly narrow filter:

```spl
index=* host=*
```

The returned data included `sourcetype=WinEventLog:Security` events from the Windows Server hostname recorded at the time: `WIN-6VSQ3P6HHJQ`.

| Validation | Evidence recorded | What it establishes |
| --- | --- | --- |
| Domain controller deployment | Post-promotion sign-in showed `LAB\Administrator` | AD DS promotion and domain context available |
| Test identities | `jsmith`, `bjones`, and `mwilson` created; `jsmith` in Domain Admins | Controlled domain-account and privileged-test setup |
| Domain join | `whoami` returned `lab\jsmith` on Windows 11 | Domain authentication working on the endpoint |
| Splunk receiver | Server powered on and Splunk started | Previously inactive forwarder could connect |
| Log input configuration | `splunk list monitor` included four Windows Server event paths | Configured input paths present |
| Splunk log ingestion | Broad search returned `WinEventLog:Security` from `WIN-6VSQ3P6HHJQ` | Domain-controller security logs indexed |
| Event ID `4624` | Successful account logon observed | Authentication activity recorded |
| Event ID `4672` | Special privileges assigned to a new logon observed | Privileged-logon-related audit event recorded |

**Important interpretation:** Event ID `4672` indicates special privileges assigned during a logon, but the event alone should not be treated as proof that a *specific* user was a Domain Admin. That determination requires examining the event's account and privilege fields together with identity/group context.

The original playbook displays the Splunk event results in **Figure 3 (page 9)**. Together, these checks establish the historical pipeline:

```text
Windows Server AD / Security event
    → Windows Server Splunk Universal Forwarder
    → Ubuntu Splunk receiver (TCP 9997)
    → Splunk index and search
    → authentication event visible to analyst
```

**Phase 03 outcome:** A domain-joined Windows endpoint authenticated with a lab domain user, and the domain controller's Security events were ingested into Splunk with evidence of both standard and special-privilege logon activity. The playbook does not document a production alert, adversarial compromise, or completed Kali attack simulation.

## 08. Skills Demonstrated

- **Active Directory administration:** Installed AD DS, promoted a domain controller, and created a new forest/domain.
- **Identity and access management:** Created test users, verified group membership, and used a controlled privileged identity.
- **Windows networking and DNS:** Configured host-only addressing and isolated a multi-adapter resolver-selection problem.
- **Domain operations:** Joined Windows 11 to `lab.local` and confirmed the domain security principal.
- **Security telemetry engineering:** Configured the domain controller's Windows event sources and forwarded them to Splunk.
- **SIEM operations:** Verified live indexed authentication events rather than relying solely on forwarder connection status.
- **Troubleshooting:** Diagnosed dependency availability and configuration persistence across multiple Windows and Linux systems.
- **Security documentation:** Captured symptoms, root causes, resolution commands, and validation evidence.

## 09. Lessons Learned

1. **Active Directory changes SOC visibility from one machine to an identity-aware network.** Domain-controller events provide a central view of authentication and privileged activity.
2. **A healthy DNS service and the default client resolver are not the same thing.** Checking an explicit server isolated the `lab.local` lookup issue.
3. **Dependencies should be validated before reconfiguring clients.** The supposedly inactive forwarder was correctly configured; the Splunk server was powered off.
4. **A connected forwarder does not guarantee log ingestion.** Source inputs were missing even after a transport connection was established.
5. **Broad queries are effective for early validation.** Confirming `WinEventLog:Security` events with an All Time search preceded narrower analysis of 4624 and 4672.
6. **Privilege-related event IDs need context.** Security analysts should verify the account and associated rights rather than treating an event ID alone as a definitive compromise indicator.
7. **A successful lab requires reproducible troubleshooting records.** Preserving the real sequence of faults and fixes makes this phase more useful than a deployment-only checklist.

## 10. Screenshots & Supporting Evidence

### Domain Controller Sign-in

![Windows Server 2022 domain controller sign-in](screenshots/01-domain-controller-signin.png)

### Domain Administrator Group Membership

![Active Directory domain administrator membership](screenshots/02-domain-admin-membership.png)

### Active Directory Authentication Events in Splunk

![Domain authentication events collected in Splunk](screenshots/06-splunk-ad-security-events.png)

The Phase 03 PDF already contains embedded screenshots. Suggested repository paths below are for **separately exported, appropriately redacted copies**, not claims that these standalone image files are present.

| Proposed repository path | Evidence to include |
| --- | --- |
| `screenshots/01-domain-controller-signin.png` | Phase 03 PDF Figure 1 (page 4): domain administrator sign-in after promotion |
| `screenshots/02-domain-admin-membership.png` | Phase 03 PDF Figure 2 (page 5): `jsmith` group membership |
| `screenshots/03-domain-authentication.png` | Sanitized `whoami` result showing `lab\jsmith` |
| `screenshots/04-forwarder-receiver-status.png` | Configured-but-inactive destination / subsequent recovery evidence, if retained |
| `screenshots/05-forwarder-event-monitors.png` | Confirmed Security, System, Directory Service, and DNS Server inputs, if retained |
| `screenshots/06-splunk-ad-security-events.png` | Phase 03 PDF Figure 3 (page 9): indexed Security event results, including 4672 |
| `playbook/Phase-03-Playbook.pdf` | Original ten-page Phase 03 technical playbook |

Before publishing, review screenshots and logs for passwords, activation/license IDs, keys, tokens, user-identifying data, and anything not intended for public sharing. The example lab addresses and accounts in this README are **historical test environment values**.

---

**Documentation basis:** *Home SOC Lab Build & Detection Playbook — Phase 03: Active Directory & Domain Log Integration*, version 1.0, August 2026. This is a standalone historical Phase 03 portfolio record. **No next-phase section is included.**
