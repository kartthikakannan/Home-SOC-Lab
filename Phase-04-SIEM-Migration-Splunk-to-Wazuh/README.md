# Phase 04 — SIEM Migration: Splunk to Wazuh

**Home SOC Lab | Wazuh 4.14.11 | Ubuntu Server 24.04.5 LTS | Windows 11 Enterprise Evaluation | Sysmon | VirtualBox | December 2026**  
**Author:** Kartthika Kannan  
**Phase status:** **In progress** — Wazuh deployment, Windows 11 onboarding, Sysmon alert ingestion, and legacy Splunk cleanup verified; Windows Server and Linux Wazuh onboarding remain pending.

## 01. Project Overview

Migrated the existing, isolated Home SOC Lab from its historically completed Splunk deployment to a **Wazuh-based security monitoring stack**, retaining the original Windows 11 endpoint, Sysmon instrumentation, Active Directory domain, and historical lab evidence. Deployed Wazuh's Manager, Indexer, Dashboard, and Filebeat on a dedicated Ubuntu Server 24.04.5 LTS VM; connected Windows 11 using a Wazuh agent; and validated **222 matching Sysmon-derived alerts** in a selected 24-hour Threat Hunting search.

This phase also captures operational problems encountered during implementation: startup timeouts, MSI logging failure, Windows evaluation licensing shutdowns, credential handling, and retiring the old Splunk components. These are documented as troubleshooting evidence, not as claims of security incidents or compromise.

**Scope boundary:** The validated source is a Windows 11 endpoint. Domain-controller telemetry through a Wazuh agent, Linux endpoint telemetry, long-run stability, and alert investigation have **not** been completed in this phase. The preceding Splunk-based phases remain historical accomplishments; the migration did not reproduce all their previous data sources in Wazuh yet.

## 02. Objectives

- Deploy a self-hosted **Wazuh 4.14.11 all-in-one** central platform on Ubuntu Server 24.04.5 LTS.
- Maintain internet access through NAT and private telemetry transport through an isolated VirtualBox host-only network.
- Retain the Wazuh VM at **2 vCPUs / 8 GB RAM**, and confirm usable filesystem capacity and service health.
- Install and enroll a Windows 11 Wazuh agent while preserving Sysmon and `lab.local` domain membership.
- Configure the Sysmon Operational event channel in the Wazuh agent and validate searchable alerts.
- Retire the Splunk Universal Forwarder from Windows 11 and verify the old Ubuntu Splunk installation was already absent.
- Record observable outcomes, remaining integration gaps, and real recovery steps without exposing passwords or keys.

## 03. Lab Environment & Technologies

| Component | Role in Phase 04 | Verified / documented details |
| --- | --- | --- |
| Oracle VirtualBox | Isolated virtualization environment | Separate NAT and Host-only adapters |
| Wazuh VM (Ubuntu 24.04.5 LTS) | Central SIEM stack | `192.168.56.10`; **2 vCPUs**, **8 GB RAM**, root filesystem **77 GiB** |
| Wazuh 4.14.11 | Manager, Indexer, Dashboard, Filebeat | Installed together and verified active |
| Windows 11 Enterprise Evaluation | Monitored endpoint | `DESKTOP-WIN11`; `192.168.56.101`; `lab\jsmith` |
| Wazuh Windows agent 4.14.11 | Endpoint log collection | Agent **001**, group `default`, status **Active** |
| Sysmon64 | Endpoint activity logging | Operational channel enabled; **13,159** events recorded at pre-integration check |
| Windows Server / AD DS | Existing `lab.local` domain controller | `192.168.56.103`; **Wazuh onboarding not yet performed** |
| Old Ubuntu Server 25.10 (`userver`) | Historical Splunk host; potential Linux endpoint | `192.168.56.102`; no Splunk package/directory/service matches in checks; Wazuh agent **not yet deployed** |
| Windows physical host | Host-only network interface | `192.168.56.1` |

**Core technologies:** Wazuh SIEM, OpenSearch/Wazuh Indexer, Filebeat, Sysmon, Windows Event Channels, Ubuntu Linux, Netplan, systemd, VirtualBox NAT and host-only networking, PowerShell, MSI logging, Windows service management, and SIEM alert validation.

## 04. Architecture & Network Configuration

The **host-only subnet `192.168.56.0/24`** carries internal lab communication. NAT remains available for package downloads. Different VMs can legitimately display `10.0.2.15` on their separate VirtualBox NAT adapters; this is not an address conflict on the host-only subnet.

```mermaid
flowchart LR
    subgraph LAB["VirtualBox host-only lab · 192.168.56.0/24"]
        WIN["Windows 11 · DESKTOP-WIN11<br/>192.168.56.101<br/>Sysmon64 + Wazuh Agent 001"]
        MGR["Wazuh Manager<br/>192.168.56.10 · TCP 1514 / 1515"]
        IDX["Wazuh Indexer"]
        DASH["Wazuh Dashboard<br/>HTTPS 443"]
        DC["Windows Server / lab.local<br/>192.168.56.103<br/>Wazuh agent pending"]
        LINUX["Old Ubuntu server<br/>192.168.56.102<br/>Wazuh agent pending"]
        WIN -->|"Sysmon eventchannel / agent telemetry"| MGR
        MGR --> IDX --> DASH
        DC -.->|"Not yet onboarded"| MGR
        LINUX -.->|"Not yet onboarded"| MGR
    end
```

**Configured Wazuh Ubuntu interfaces:**

```yaml
# /etc/netplan/50-cloud-init.yaml (documented configuration excerpt)
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses: [192.168.56.10/24]
```

The VirtualBox host-only DHCP server used **`192.168.56.101–192.168.56.254`**. Wazuh's fixed `192.168.56.10` was selected outside that pool after checking the lab's network configuration.

**Observed network validation:** Windows 11 reached `192.168.56.10` using ICMP, and `Test-NetConnection` succeeded on **TCP 1514** (agent communication) and **TCP 1515** (enrollment). The Wazuh dashboard was accessed from the physical host at `https://192.168.56.10`.

## 05. Implementation Steps

### Stage 1 — Provision Ubuntu and validate storage

Created a dedicated **Ubuntu Server 24.04.5 LTS** VM for Wazuh, retaining **2 vCPUs and 8 GB RAM**. Expanded the root logical volume to approximately **77 GiB** before installing Wazuh; the existing VMs and snapshots were retained.

```bash
cat /etc/os-release
free -h
df -h /
uname -r
```

The post-update system booted a **6.8.0-155-generic** kernel. Disk expansion was performed once as part of provisioning and did not need to be repeated.

### Stage 2 — Configure host-only networking

Attached VirtualBox Adapter 2 to the established **VirtualBox Host-Only Ethernet Adapter** while retaining Adapter 1 as NAT. Configured `enp0s8` with `192.168.56.10/24` and validated Netplan before accepting the changes:

```bash
sudo netplan generate
sudo netplan try
ip -br a
ip route
```

Confirmed private addressing after reboot: `enp0s3` on NAT and `enp0s8` on `192.168.56.10/24`.

### Stage 3 — Validate connectivity and prepare Ubuntu

```bash
ping -c 4 192.168.56.103
curl -I https://packages.wazuh.com/
sudo apt update
sudo apt upgrade
uname -r
```

The Wazuh VM reached the Windows Server at `192.168.56.103` with **4/4 replies**. DNS/package access worked; the package endpoint returned an HTTP response, indicating reachability rather than a requirement for a `200` response at its root URL.

### Stage 4 — Install the Wazuh central stack

Used the official Wazuh 4.14 installation assistant for a single-node all-in-one deployment:

```bash
curl -fLO https://packages.wazuh.com/4.14/wazuh-install.sh
file wazuh-install.sh
bash wazuh-install.sh --help
sudo bash ./wazuh-install.sh -a
```

Installation completed successfully. The initial `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, and `filebeat` checks reported **active**, and dashboard login worked. **Passwords, generated credential archives, and private keys are intentionally not included here.**

### Stage 5 — Check service health and resource baseline

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
free -h
uptime
df -h /
```

A recorded initial post-install snapshot showed approximately **2.4 GiB RAM used**, **5.3 GiB available**, and **23 GiB of 77 GiB root storage used**. Load averages were **0.53 / 0.44 / 0.50**. These are single observations, **not** sustained capacity or performance benchmarks.

### Stage 6 — Deploy and enroll Windows 11 Wazuh agent

Verified `DESKTOP-WIN11` on **`192.168.56.101`**, its `lab\jsmith` login, DNS pointing to **`192.168.56.103`**, and Wazuh TCP connectivity:

```powershell
Test-NetConnection -ComputerName 192.168.56.10 -Port 1514
Test-NetConnection -ComputerName 192.168.56.10 -Port 1515
```

Downloaded **Wazuh agent 4.14.11** and, after correcting installer/log path errors described below, installed it via a logged Windows MSI command. The Windows service was started and checked:

```powershell
Start-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

**Verified result:** Wazuh Endpoints listed `DESKTOP-WIN11` as **Agent 001**, `192.168.56.101`, **Active**, group `default`, version `4.14.11`.

### Stage 7 — Integrate the existing Sysmon channel

Preserved the existing `Sysmon64` installation from Phase 02. Before integration, `Microsoft-Windows-Sysmon/Operational` was enabled with **13,159 records**. Backed up the Windows Wazuh agent's `ossec.conf` and added a dedicated event channel block while retaining Application, Security, and System inputs:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

The edited XML was checked and the Windows agent service restarted:

```powershell
[xml]$config = Get-Content "C:\Program Files (x86)\ossec-agent\ossec.conf" -Raw
Restart-Service -Name WazuhSvc
Get-Service -Name Sysmon64,WazuhSvc
```

The XML syntax check passed, and both `Sysmon64` and `WazuhSvc` were **Running**. XML well-formedness alone does not establish successful ingest; that was tested separately.

### Stage 8 — Validate Sysmon-derived Wazuh alerts

Searched Wazuh **Threat Hunting → Events** using the agent and Sysmon channel fields:

```text
agent.name: "DESKTOP-WIN11" AND
 data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"
```

**Verified result:** **222 matching hits** over the selected 24-hour window, with these visible examples:

| Rule ID | Level | Dashboard description |
| --- | ---: | --- |
| `92052` | 4 | Windows command prompt started by an abnormal process |
| `92058` | 12 | Application Compatibility Database launched |
| `92219` | 6 | Possible DLL search order hijack |

These are **alerts matching the Sysmon channel**, not proof that all raw Sysmon events were indexed or that the endpoint was compromised. Rule descriptions are detection hypotheses requiring analyst review. **Detailed alert triage is deliberately excluded from this phase.**

### Stage 9 — Retire legacy Splunk components

Uninstalled **UniversalForwarder** from Windows 11 through **Programs and Features**. Verified its service was absent and installation folder was gone, while Wazuh and Sysmon remained running:

```powershell
Get-Service -Name SplunkForwarder,WazuhSvc,Sysmon64 -ErrorAction SilentlyContinue
Test-Path "C:\Program Files\SplunkUniversalForwarder"
# False
```

On the former Ubuntu Splunk VM, read-only checks returned no Splunk package listings, installation directories, or matching service units:

```bash
dpkg -l | grep -i splunk
ls -ld /opt/splunk /opt/splunkforwarder 2>/dev/null
systemctl list-unit-files | grep -i splunk
```

This establishes **no Splunk remnants in the locations checked**; it is not a forensic claim that every possible historic Splunk artifact was erased.

## 06. Challenges & Troubleshooting

### Issue 01 — Wazuh Manager startup timed out

**Symptom:** After reboot, `wazuh-manager` was `failed` with `Result: timeout`. `wazuh-db`, `wazuh-authd`, and `wazuh-apid` remained running, while `wazuh-remoted` and `wazuh-analysisd` were not running.

**Diagnosis:** `systemctl show` and the service file revealed a **45-second startup timeout**. Slow initialization on a 2-vCPU guest was possible but not conclusively established.

```bash
sudo systemctl status wazuh-manager --no-pager -l
sudo /var/ossec/bin/wazuh-control status
systemctl show wazuh-manager -p TimeoutStartUSec
systemctl cat wazuh-manager
```

**Resolution:** Created a reversible systemd override in `/etc/systemd/system/wazuh-manager.service.d/override.conf`:

```ini
[Service]
TimeoutStartSec=180s
TimeoutStopSec=180s
```

Reloaded systemd, restarted the service in a controlled manner, and confirmed `active` plus healthy essential Wazuh daemons. The immediate failure mechanism was the deadline; the underlying reason for slow startup remains uncertain.

### Issue 02 — Wazuh Indexer startup timeout on a later boot

**Symptom:** `wazuh-indexer` failed after its existing **3-minute** startup allowance. Application logs showed OpenSearch initialization and TLS configuration activity, without a visible fatal error in the captured excerpt.

```bash
systemctl show wazuh-indexer -p TimeoutStartUSec -p Type
sudo tail -n 60 /var/log/wazuh-indexer/wazuh-cluster.log
sudo systemctl restart wazuh-indexer
```

**Resolution / validation:** A controlled restart after other services settled returned the Indexer to **active**; all four core Wazuh services subsequently reported active. Boot-time contention is a hypothesis, **not a verified root cause**.

### Issue 03 — Windows MSI installation returned exit code 1622

**Symptom:** An initial attempt did not register `WazuhSvc`; a logged install returned **1622**, indicating the MSI installer could not open the specified log.

**Root cause:** PowerShell variables mistakenly contained literal `env:USERPROFILE` text instead of expanding `$env:USERPROFILE` into actual file paths.

```powershell
$msi = "$env:USERPROFILE\Downloads\wazuh-agent.msi"
$log = "$env:USERPROFILE\Downloads\wazuh-install.log"
Test-Path $msi
# True after correction; retried MSI with /L*v logging
# MSI exit code: 0
```

**Validation:** MSI exit code `0`, `WazuhSvc` registered and running, and agent **001 / Active** on the dashboard.

### Issue 04 — Windows 11 Enterprise Evaluation automatically shut down

**Symptom:** Windows displayed a controlled **“Shutting down”** screen repeatedly. `slmgr /xpr` showed **Notification** mode, and `slmgr /dlv` reported **`0xC004FC07`**.

**Diagnosis and recovery:** Evaluation licensing was no longer in a valid time-limited state. The built-in Windows licensing command was executed from an **elevated** Command Prompt, followed by a restart:

```cmd
slmgr /xpr
slmgr /dlv
slmgr /rearm
```

**Validation:** `slmgr /xpr` then showed an evaluation expiration of **March 10, 2027**. This is **temporary evaluation recovery**, not permanent activation or a long-term license solution.

### Issue 05 — Wazuh administrator credential exposure and reset

**Symptom:** The installer-generated dashboard credential appeared in a screenshot and was subsequently reset. Earlier proposed replacement passwords failed the tool's complexity validation.

**Resolution:** Used the Wazuh password management tool to rotate the `admin` credential, confirmed the tool completed and verified a new dashboard login. No secret values or password-bearing commands are reproduced in this README.

**Security lesson:** Exclude passwords, internal credential archives, private keys, and command history containing secrets from public documentation.

### Issue 06 — Windows 11 sluggishness / unexpected host shutdown

**Symptom:** Windows 11 was slow to open windows and process commands. A separate unexpected physical-host shutdown was also reported.

**Status:** **Unresolved.** The available record does not include sufficient Windows Task Manager, disk, CPU, memory, or host thermal evidence to establish a root cause. No performance fix is claimed.

### Issue 07 — Splunk Forwarder uninstall path was not obvious

**Symptom:** Registry searches returned no matching Splunk uninstall entry even though the executable and Windows service existed. `Stop-Service` returned an error, while a later `sc.exe queryex` confirmed the service had stopped.

**Diagnosis / resolution:** `appwiz.cpl` exposed an installed **UniversalForwarder** entry. Uninstalled it there and confirmed Splunk service removal and `Test-Path` returning `False` for the installation folder. Wazuh and Sysmon remained operational.

### Issue 08 — Former Splunk Ubuntu host needs supported OS preparation

**Finding:** The old `ubuntu_server` VM used **Ubuntu 25.10** and showed no Splunk packages, standard installation directories, or systemd units in the checks performed. Approximately **34 GiB** of root storage was free at inspection. The VM was cleanly powered off.

**Status:** Full backup/export **not confirmed**, supported-OS transition **not performed**, Linux Wazuh agent **not installed**. Historical snapshots were to be preserved.

## 07. Validation & Results

| Check | Method | Observed result |
| --- | --- | --- |
| Host-only Wazuh addressing | `ip -br a`, `ip route` | `enp0s8` at `192.168.56.10/24` |
| DC connectivity | `ping -c 4 192.168.56.103` | 4/4 replies |
| Windows-to-manager connectivity | `Test-NetConnection`, ports 1514 and 1515 | Both `TcpTestSucceeded : True` |
| Wazuh central installation | Installation assistant and systemd | Manager, Indexer, Dashboard, Filebeat active after recovery |
| Windows Wazuh agent | Services and Endpoints dashboard | `DESKTOP-WIN11`, Agent `001`, **Active** |
| Sysmon state | `Get-Service`, `Get-WinEvent -ListLog` | `Sysmon64` running; channel enabled; 13,159 records observed |
| Agent config | PowerShell XML parser | Well-formed `ossec.conf` after Sysmon block added |
| Sysmon-derived alerts | Threat Hunting filter, 24-hour window | **222 matches**; rule IDs 92052, 92058, 92219 visible |
| Legacy Windows Splunk removal | Services and `Test-Path` | Forwarder service absent; directory absent; Wazuh and Sysmon running |
| Old Ubuntu Splunk checks | `dpkg`, `/opt` paths, systemd | No matches in checked locations |
| Domain controller Wazuh logs | — | **Not yet integrated or validated** |
| Linux Wazuh agent | — | **Not yet installed or validated** |
| Long-running VM stability | — | **Not established** |

**Result interpretation:** The 222 matching hits are evidence of successful **Sysmon-to-Wazuh alert ingestion and search** for one Windows endpoint. They do not indicate 222 malicious incidents or comprehensive endpoint coverage.

## 08. Skills Demonstrated

- **SIEM deployment and operations:** Wazuh Manager, Indexer, Dashboard, and Filebeat setup, status validation, and incident-oriented service recovery.
- **Endpoint integration:** Wazuh Windows agent enrollment, health checks, and Sysmon Operational channel collection.
- **Networking:** VirtualBox NAT/host-only design, IP planning, Netplan configuration, DNS and TCP connectivity verification.
- **Windows administration:** PowerShell, services, Windows Installer logging, Event Logs, and evaluation-license troubleshooting.
- **Linux administration:** Ubuntu package management, LVM capacity verification, systemd units and overrides, journal/application log inspection.
- **Security operations:** Alert search/validation, explicit evidence boundaries, safe credential handling, and change documentation.
- **Migration discipline:** Retiring legacy forwarding only after verifying the new Windows monitoring path.

## 09. Lessons Learned

1. **Service reachability is not the same as full pipeline health.** An active agent and open ports must be followed by a telemetry-specific query.
2. **A Wazuh alert is an analytic result, not proof of compromise.** Investigate process lineage and event context before classifying findings.
3. **Capture installer exit codes and verbose logs.** MSI error `1622` was traced to a logging-path mistake, not a Wazuh failure.
4. **Separate startup failures from root-cause hypotheses.** A timeout is verifiable; resource contention requires independent measurements.
5. **Preserve established telemetry during migration.** Sysmon and the AD lab were kept in place while the SIEM backend changed.
6. **Back up configurations and record change scope.** The existing `ossec.conf` was copied before editing, and the XML was checked before activation.
7. **Handle credentials as sensitive artifacts.** Rotated exposed admin credentials and excluded all secrets from public records.
8. **Track remaining coverage honestly.** Windows 11 was verified; AD and Linux Wazuh ingestion were still pending.

## 10. Screenshots & Supporting Evidence

### Windows 11 Wazuh Agent Registration

![Windows 11 agent registered in Wazuh](screenshots/02-wazuh-endpoints-agent-001.png)

### Endpoint Monitoring Services

![Sysmon64 and WazuhSvc running on Windows 11](screenshots/03-sysmon-services.png)

### Sysmon Event Collection Configuration

![Wazuh agent configured to collect Sysmon events](screenshots/04-sysmon-ossec-config.png)

The original playbook contains the detailed implementation narrative and incident record. For GitHub, add **redacted, genuine screenshots** under `screenshots/` using consistent filenames such as:

| Suggested path | Evidence to capture | Status |
| --- | --- | --- |
| `screenshots/01-wazuh-service-health.png` | All four Wazuh services active | Verified in project; screenshot optional |
| `screenshots/02-wazuh-endpoints-agent-001.png` | `DESKTOP-WIN11`, `192.168.56.101`, Active | Verified in project |
| `screenshots/03-sysmon-services.png` | `Sysmon64` and `WazuhSvc` running | Verified in project |
| `screenshots/04-sysmon-ossec-config.png` | Sysmon `<localfile>` entry | Verified in project |
| `screenshots/05-threat-hunting-sysmon-222-hits.png` | 222 matching Sysmon alerts with rule identifiers | Verified in project |
| `screenshots/06-splunk-uninstall-verification.png` | Forwarder removed while Wazuh and Sysmon remain running | Verified in project |

**Privacy and reproducibility:** Do not upload password reset output, generated credentials, certificates, private keys, Windows activation identifiers, or personal details. These screenshot paths are **suggested placeholders**, not claims that the files are already present in this repository. A public sample `ossec.conf` should contain only the sanitized Sysmon block, not a full credential-bearing configuration.

**Supporting playbook:** `Kartthika_Kannan_SOC_Lab_Playbook_Phase04.pdf` (11-page technical source; Phase 04 marked **In Progress**).
