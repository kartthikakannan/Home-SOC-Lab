# Phase 01 — Log Ingestion & Detection Foundations

**Home SOC Lab | Splunk Enterprise 10.4.2 | VirtualBox | August 2026**  
**Author:** Kartthika Kannan  
**Phase status:** Completed historically · This README describes the environment **as it existed during Phase 01**, not the lab's current SIEM deployment.

## 01. Project Overview

Built the first working stage of a self-hosted Security Operations Center (SOC) lab to practice SIEM administration, Windows event collection, end-to-end telemetry validation, and initial detection searches. Deployed Splunk Enterprise on Ubuntu Server and configured a Windows 11 endpoint to forward Security and System event logs to it over a private VirtualBox host-only network.

The key outcome was not simply a running Splunk instance: it was a **validated event-ingestion pipeline** after troubleshooting an Event Log permissions failure on the Windows forwarder.

## 02. Objectives

- Deploy a central Splunk instance on an Ubuntu virtual machine.
- Configure Windows 11 as an event source with Splunk Universal Forwarder.
- Verify networking, Splunk's receiving port, and forwarder-to-indexer connectivity.
- Troubleshoot missing event data using application and service logs.
- Query Windows failed-logon events (Event ID `4625`) and build an aggregation for repeated failures.

**Scope boundary:** Active Directory, Sysmon, Kali-driven testing, and dashboards were not implemented within this phase. They are not represented as Phase 01 achievements.

## 03. Lab Environment & Technologies

| Component | Phase 01 role | Configuration recorded in the playbook |
| --- | --- | --- |
| Hypervisor | Oracle VirtualBox on Windows host | Host with 32 GB RAM; NAT plus host-only networking |
| Ubuntu Server 25.10 | Splunk Enterprise 10.4.2 server / log receiver | `192.168.56.102`, 8 GB RAM, 48 GB disk; hostname `userver` |
| Windows 11 Enterprise Evaluation | Endpoint and Splunk Universal Forwarder 10.4.2 | `192.168.56.101`, 4 GB RAM, 80 GB disk |
| Windows Server 2022 | Reserved for domain controller | Not yet configured in Phase 01 |
| Kali Linux | Reserved for controlled lab traffic generation | Not yet used in Phase 01 |

**Core technologies:** Linux systemd, Splunk Enterprise, Splunk Universal Forwarder, Windows Event Logs, PowerShell, Windows services, TCP networking, and Splunk Search Processing Language (SPL).

## 04. Architecture & Network Configuration

Two VirtualBox adapters separated package/internet connectivity from the private lab network:

- **NAT:** Internet access for virtual machines. The recorded `10.0.2.15` guest address is expected to recur in separate VirtualBox NAT contexts.
- **Host-only:** Private traffic between VMs on the `192.168.56.0/24` network.
- **Splunk receiving port:** TCP `9997`.
- **Splunk Web:** `http://192.168.56.102:8000` on the host-only network.

```mermaid
flowchart LR
    W["Windows 11 Endpoint<br/>192.168.56.101<br/>Security & System Event Logs"]
    UF["Splunk Universal Forwarder<br/>10.4.2"]
    S["Ubuntu Server 25.10<br/>192.168.56.102<br/>Splunk Enterprise 10.4.2"]
    UI["Splunk Web<br/>Port 8000"]
    W --> UF
    UF -->|"TCP 9997 · Host-only network"| S
    S --> UI
```

The architecture diagram describes the **historical Phase 01 log pipeline**. It does not imply that later planned machines were collecting data at this point.

## 05. Implementation Steps

### Stage 1 — Prepare Ubuntu Server

Installed Ubuntu Server 25.10 and initially added GNOME for graphical access. Because the GUI placed additional pressure on resources while Splunk was running, the server was switched to a CLI-only boot target.

```bash
# Boot without the graphical desktop to reduce resource overhead
sudo systemctl set-default multi-user.target
```

### Stage 2 — Deploy Splunk Enterprise

Installed the official `.deb` package, accepted the license, started Splunk, and configured boot-start persistence.

```bash
sudo dpkg -i splunk-10.4.2-33c3bf42cd73-linux-amd64.deb
sudo /opt/splunk/bin/splunk start --accept-license --run-as-root
sudo /opt/splunk/bin/splunk enable boot-start --run-as-root
```

In Splunk Web, navigated to **Settings → Forwarding and Receiving → Configure Receiving → New Receiving Port** and enabled TCP `9997`.

```bash
sudo ss -tlnp | grep 9997
# Recorded result: 0.0.0.0:9997 listening under splunkd
```

Splunk Web was accessible at `http://192.168.56.102:8000` from the Windows host browser; the Ubuntu VM did not require a local browser after GNOME was disabled.

### Stage 3 — Configure Windows 11 and Universal Forwarder

Installed Windows 11 Enterprise Evaluation. During VirtualBox setup, booting the installer required the ISO on the PIIX4 controller, the system disk on AHCI/SATA, EFI enabled, and Secure Boot disabled.

Installed Splunk Universal Forwarder 10.4.2 and configured the Ubuntu receiver and Windows Event Log inputs:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk add forward-server 192.168.56.102:9997
.\splunk add monitor "C:\Windows\System32\winevt\Logs\Security.evtx"
.\splunk add monitor "C:\Windows\System32\winevt\Logs\System.evtx"
.\splunk restart
```

Checked both connectivity and forwarding state:

```powershell
Test-NetConnection -ComputerName 192.168.56.102 -Port 9997
# TcpTestSucceeded : True

.\splunk list forward-server
# Active forwards: 192.168.56.102:9997
```

**Important validation distinction:** A successful port check and an active forwarder proved transport connectivity, **not** that the service could read Windows Event Logs. The missing-data issue below required separate investigation.

### Stage 4 — Develop initial SPL detections

Searched for Windows failed-logon events (Event ID `4625`):

```spl
index=* EventCode=4625
| table _time, Account_Name, Source_Network_Address, Logon_Type, Failure_Reason
```

Then wrote a five-minute aggregation to identify accounts with five or more failed logons:

```spl
index=* EventCode=4625
| bucket _time span=5m
| stats count by _time, Account_Name, Source_Network_Address
| where count >= 5
```

These are documented **searches and a threshold-based detection concept**. The playbook does not establish that a separate attack simulation was executed or that this aggregation was deployed as a persistent alert in Phase 01.

## 06. Challenges & Troubleshooting

### Incident 01 — Forwarder connected, but no logs appeared in Splunk

**Symptom:** `index=*` returned zero results even though the Windows forwarder appeared connected to the Ubuntu receiver.

**Diagnostic evidence:**

1. Confirmed the Ubuntu server was listening on TCP `9997` using `ss -tlnp`.
2. Checked Splunk health: File Monitor Input, HEC Health, Index Processor, and Search Scheduler were green; Resource Usage was red, indicating load rather than an identified transport failure.
3. Verified the Universal Forwarder on Windows reported an active forward to `192.168.56.102:9997`.
4. Distinguished an outbound-forwarding diagnostic on the Ubuntu receiver (`splunk list forward-server`, where **Active forwards: None** was expected) from the receiver-side listening-port check.
5. Read the forwarder's application log to find the concrete failure:

```powershell
Get-Content "C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log" -Tail 50
```

```text
ERROR WinEventLogChannel - queryEvtChannel: Failed to query Windows Event Log
channel=C:\Windows\System32\winevt\Logs\System.evtx: 'Access is denied.'
ERROR WinEventLogInputProcessor - main-thread: Failed to initialize
Windows Event Log 'C:\Windows\System32\winevt\Logs\System.evtx'
```

**Root cause:** The `SplunkForwarder` service ran under `NT SERVICE\SplunkForwarder`, which lacked the required permission to open the selected Windows Security and System log inputs. Transport connectivity was healthy; **source log access** was the blocker.

**Resolution recorded in the playbook:** Reconfigured the service to run as `LocalSystem` and restarted it.

```powershell
sc.exe config SplunkForwarder obj= "LocalSystem"
Restart-Service SplunkForwarder
sc.exe qc SplunkForwarder
# SERVICE_START_NAME : LocalSystem (verified)
```

Following this change, the access-denied messages stopped and `index=* earliest=-15m` returned live events within minutes.

> **Operational lesson:** A connected agent is not equivalent to validated log ingestion. Verify permissions, source reads, destination listening, and indexed events independently. The recorded `LocalSystem` change solved this isolated lab issue; in production, service-account privileges should be minimized and reviewed against vendor-supported access requirements.

### Incident 02 — Splunk service could not be found in the Windows Services interface

**Symptom:** The service was difficult to locate while scrolling through `services.msc`.

**Finding:** It was a GUI navigation/sorting issue rather than a stopped or missing service; PowerShell showed it was present.

**Resolution:** Used command-line service discovery and configuration instead of relying on the GUI:

```powershell
Get-Service *splunk*
sc.exe qc SplunkForwarder
sc.exe config SplunkForwarder obj= "LocalSystem"
```

**Operational lesson:** Command-line inspection provides consistent, repeatable evidence when graphical service-management tools are misleading.

## 07. Validation & Results

| Validation | Recorded result | Interpretation |
| --- | --- | --- |
| Splunk receiver | TCP `9997` listening | Splunk was accepting TCP connections |
| Windows to Ubuntu network test | `TcpTestSucceeded : True` | Endpoint could reach the receiving port |
| Universal Forwarder state | `Active forwards: 192.168.56.102:9997` | Forwarder transport was established |
| Event Log access | Initial `Access is denied` error resolved | Forwarder could read configured source logs after service-account change |
| Indexed data | `index=* earliest=-15m` showed live events | End-to-end Windows-to-Splunk ingestion was validated |
| Detection work | Event ID `4625` query and 5-minute aggregation documented | Initial SPL analysis logic was created |

**Phase 01 outcome:** A functioning Splunk-based Windows Security/System log pipeline and documented first detection searches, achieved through evidence-based troubleshooting.

## 08. Skills Demonstrated

- **SIEM deployment:** Installed and configured Splunk Enterprise on a Linux server.
- **Endpoint telemetry:** Configured Windows Event Log inputs and Universal Forwarder delivery.
- **Networking:** Validated VirtualBox host-only connectivity and TCP listener status.
- **Service administration:** Inspected Windows service identities and Linux systemd settings.
- **Troubleshooting:** Used Splunk daemon logs to isolate a permissions problem beyond basic connectivity.
- **Detection fundamentals:** Queried Windows Event ID `4625` and built time-window-based aggregation in SPL.
- **Technical documentation:** Recorded implementation commands, failure symptoms, diagnosis, resolution, and evidence.

## 09. Lessons Learned

1. **Test the complete telemetry pipeline.** Services can be healthy while log acquisition is failing.
2. **Diagnose at the correct layer.** Receiver listening checks and forwarder outbound-state checks answer different questions.
3. **Read the agent's own logs.** The decisive `Access is denied` evidence came from `splunkd.log`.
4. **Treat elevated service identities as a trade-off.** A lab fix may work without representing least-privilege production design.
5. **Document unsuccessful checks.** The diagnostic path is as important as the successful commands when explaining SOC engineering experience.

## 10. Screenshots & Supporting Evidence

### Splunk Enterprise Startup on Ubuntu

The Splunk startup output shows prerequisite checks and the Splunk server daemon starting.

![Splunk Enterprise startup checks and daemon launch on Ubuntu](screenshots/01-splunk-server-startup.png)

### Splunk Forwarder Receiving Port

Splunk Enterprise was configured to receive forwarded data on TCP port 9997.

![Splunk receiving configuration with TCP port 9997 enabled](screenshots/02-splunk-receiving-port-9997.png)

### Windows 11 Universal Forwarder Setup

The installer was configured to use an on-premises Splunk Enterprise instance. This image shows setup options rather than completed installation.

![Splunk Universal Forwarder setup options on Windows 11](screenshots/03-windows-universal-forwarder-setup.png)

### Forwarder Service Configuration Verification

The Windows Service Control `sc.exe qc SplunkForwarder` output shows the service executable path and automatic startup configuration.

![SplunkForwarder Windows service configuration query](screenshots/04-splunk-forwarder-service-configuration.png)

### Windows System Events Indexed in Splunk

A Splunk search for `index=main` returned five events, including Windows System event records from a Windows endpoint. This screenshot supports successful log ingestion.

![Windows System events indexed and visible in Splunk search results](screenshots/05-windows-system-events-in-splunk.png)

Suggested evidence files for this phase (add only **real, verified screenshots**, with credentials and sensitive details removed):

| Proposed repository path | Evidence to include |
| --- | --- |
| `screenshots/01-splunk-receiver-port.png` | Ubuntu `ss -tlnp` showing TCP `9997` listening |
| `screenshots/02-forwarder-connectivity.png` | Windows `Test-NetConnection` and active-forwarder state |
| `screenshots/03-forwarder-access-denied.png` | Sanitized forwarder log showing the Event Log access error |
| `screenshots/04-service-account-validation.png` | `sc.exe qc SplunkForwarder` showing the resolved service identity |
| `screenshots/05-live-windows-events.png` | Splunk Search showing live indexed events |
| `screenshots/06-failed-logon-query.png` | SPL search results for Windows Event ID `4625`, if available |
| `playbook/Phase-01-Playbook.pdf` | Detailed historical Phase 01 build and incident playbook |

Screenshots are **not embedded** in this README because the provided source is a playbook PDF rather than a verified set of original console screenshots. Do not upload passwords, keys, or unredacted private event data.

---

**Documentation basis:** *Home SOC Lab Build & Detection Playbook — Phase 01: Log Ingestion & Detection Foundations*, version 1.0, August 2026. This README is a portfolio-oriented representation of the documented historical work. No future-phase roadmap is included.
