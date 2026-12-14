# Phase 02 — Endpoint Visibility with Sysmon

**Home SOC Lab | Sysmon + SwiftOnSecurity Configuration | Splunk Enterprise 10.4.2 | VirtualBox | August 2026**  
**Author:** Kartthika Kannan  
**Phase status:** Completed historically · This README documents the **Phase 02 Splunk-based environment at the time of implementation**, not the current Wazuh deployment.

## 01. Project Overview

Extended the self-hosted SOC lab's Windows telemetry beyond the Security and System event logs configured in Phase 01. Installed Microsoft Sysinternals Sysmon on a Windows 11 endpoint, applied the SwiftOnSecurity community configuration, and forwarded the dedicated Sysmon Operational event channel to Splunk Enterprise.

The principal outcome was a **validated end-to-end process-creation detection for a harmless, Base64-encoded PowerShell command**. Reaching that result required troubleshooting both the Windows Event Log input definition and the XML field structure used by Sysmon.

## 02. Objectives

- Deploy Sysmon on the existing Windows 11 virtual machine without replacing native Windows Event Logging.
- Apply a tuned Sysmon configuration to collect security-relevant process and other endpoint activity.
- Preserve the existing Phase 01 Security and System inputs while adding the Sysmon Operational channel to Splunk Universal Forwarder.
- Verify local Sysmon events and their ingestion into Splunk.
- Generate a controlled, harmless encoded-PowerShell test event and find its process-creation context using SPL.
- Record configuration and field-extraction failures, their diagnosis, and validated resolutions.

**Scope boundary:** The documented test generated a benign encoded command, **not** a malicious payload or a real compromise. Active Directory, Kali-based exercises, and dashboard development were outside the completed Phase 02 work.

## 03. Lab Environment & Technologies

| Component | Phase 02 role | Configuration documented in the playbook |
| --- | --- | --- |
| Oracle VirtualBox | Isolated virtualization environment | Windows host; NAT for internet access and host-only networking for lab communication |
| Windows 11 Enterprise | Instrumented endpoint | Sysmon (`Sysmon64`) and Splunk Universal Forwarder; host-only address recorded as `192.168.56.101` in the Phase 01 architecture |
| Sysmon | Detailed endpoint telemetry | `Sysmon64.exe` with SwiftOnSecurity `sysmonconfig-export.xml`; `Microsoft-Windows-Sysmon/Operational` log |
| Ubuntu Server 25.10 | Existing SIEM server | Splunk Enterprise 10.4.2; host-only IP `192.168.56.102` |
| Splunk Universal Forwarder | Collect and ship Windows telemetry | Event inputs in `inputs.conf`; destination Splunk receiver on TCP `9997` |
| Windows Server 2022 / Kali Linux | Lab systems reserved for other work | Not part of the implemented Phase 02 telemetry workflow |

**Core technologies:** Sysmon, Windows Event Logs, XML, SwiftOnSecurity Sysmon configuration, Splunk Universal Forwarder, Splunk Enterprise, SPL, PowerShell, and Windows service administration.

## 04. Architecture & Network Configuration

Sysmon records detailed endpoint events in a **named Windows Event Log channel** rather than in an ordinary file path. The Splunk Universal Forwarder reads that channel alongside the previously configured Windows Security and System sources and sends the data to the Splunk server.

```mermaid
flowchart LR
    subgraph WIN["Windows 11 Endpoint — 192.168.56.101"]
        A["Sysmon64 + SwiftOnSecurity config"]
        B["Microsoft-Windows-Sysmon/Operational"]
        C["Security and System event sources"]
        UF["Splunk Universal Forwarder 10.4.2"]
        A --> B
        B --> UF
        C --> UF
    end
    UF -->|"Host-only network · TCP 9997"| SPL["Ubuntu 25.10 · 192.168.56.102<br/>Splunk Enterprise 10.4.2"]
    SPL --> SEARCH["SPL search and encoded-PowerShell validation"]
```

- **Sysmon channel:** `Microsoft-Windows-Sysmon/Operational`
- **Sysmon input type:** `[WinEventLog://Microsoft-Windows-Sysmon/Operational]`
- **Rendered event format:** `renderXml = true`, allowing XML-aware investigation in Splunk.
- **Indexer destination:** The Phase 01 receiver at `192.168.56.102:9997`.

This diagram represents the **historical Phase 02** telemetry pipeline; it does not imply that Splunk remains the active lab SIEM today.

## 05. Implementation Steps

### Stage 1 — Download and stage Sysmon

Downloaded Sysmon from Microsoft's Sysinternals site and the SwiftOnSecurity community configuration. The files were staged under `C:\Tools\Sysmon\`.

```text
C:\Tools\Sysmon> dir

Eula.txt
Sysmon.exe
Sysmon64.exe
Sysmon64a.exe
sysmonconfig-export.xml
```

### Stage 2 — Install Sysmon with the community configuration

Installed the 64-bit service and driver, accepting the EULA and loading the configuration file.

```powershell
cd C:\Tools\Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

The documented installer output confirmed:

```text
Loading configuration file with schema version 4.50
Sysmon schema version: 4.91
Configuration file validated.
Sysmon64 installed.
SysmonDrv installed.
Starting SysmonDrv. / SysmonDrv started.
Starting Sysmon64.. / Sysmon64 started.
```

Verified that process-creation events were present locally **before** configuring Splunk forwarding:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
# Recorded result: Sysmon Event ID 1 (Process Create) events returned.
```

### Stage 3 — Add the Sysmon Operational channel to Universal Forwarder

The existing Phase 01 forwarder had Security and System inputs. Added a proper **Windows Event Log channel input** in the agent's local configuration, explicitly preserving all three inputs.

**Configuration file:** `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`

```ini
[monitor://C:\Windows\System32\winevt\Logs\Security.evtx]
disabled = false
index = main

[monitor://C:\Windows\System32\winevt\Logs\System.evtx]
disabled = false
index = main

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = false
index = main
renderXml = true
```

Restarted the forwarder after saving the complete configuration:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk restart
```

The final three-input configuration followed troubleshooting of an incompatible CLI monitor command and an initially incomplete `inputs.conf`, described below.

### Stage 4 — Validate XML extraction and construct the detection search

Verified Sysmon data reached Splunk by searching broadly, inspecting the raw XML, and testing field extraction. The documented investigation found **3,031 Sysmon events** when searching without restrictive field filters.

Sysmon event XML stores process attributes as repeated `Data` elements with `Name` attributes, so the query used `spath` and the observed positions of relevant elements:

```spl
index=main sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
"<EventID>1</EventID>" "EncodedCommand"
| spath output=Image path="Event.EventData.Data{7}"
| spath output=CommandLine path="Event.EventData.Data{11}"
| spath output=User path="Event.EventData.Data{13}"
| spath output=Computer path="Event.System.Computer"
| table _time, Computer, User, Image, CommandLine
```

**Implementation limitation:** These array positions reflected the XML structure observed in the lab. They may change with event type, schema, or configuration and should **not** be treated as a stable production parser. A more robust extraction would match on the XML `Data` element's `Name` attribute.

### Stage 5 — Generate a safe test event

Executed a harmless `Write-Output` command using PowerShell's `-EncodedCommand` flag. The script encodes the string using UTF-16LE (`Unicode`) before launching PowerShell.

```powershell
$cmd = 'Write-Output "Hello World"'
$bytes = [System.Text.Encoding]::Unicode.GetBytes($cmd)
$encoded = [Convert]::ToBase64String($bytes)
powershell.exe -EncodedCommand $encoded

# Output: Hello World
```

Searched Splunk for the generated event, then extracted and displayed the timestamp, computer, user, executable image, and command line. The test remained inside the authorized lab environment.

## 06. Challenges & Troubleshooting

### Incident 01 — Sysmon channel rejected as a file/directory monitor

**Symptom:** Attempting to use `splunk add monitor "Microsoft-Windows-Sysmon/Operational"` returned `Parameter name: Path must be a file or directory`.

**Root cause:** The `add monitor` operation expects a filesystem path, whereas Sysmon's Operational log is a **named Windows Event Log channel**. A follow-up `splunk add wineventlog` command was not supported by that Universal Forwarder CLI version.

**Resolution:** Edited `inputs.conf` directly and added the dedicated stanza:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = false
index = main
renderXml = true
```

**Operational lesson:** Identify the data source type before configuring an input. A Windows Event Log channel is not interchangeable with a directory or `.evtx` path.

### Incident 02 — Existing Security and System inputs disappeared from the new file

**Symptom:** After saving the Sysmon stanza in Notepad, the inspected `inputs.conf` contained only the newly added Sysmon input, not the Phase 01 Security and System monitor entries.

**Root cause documented in the playbook:** The file was not present at that exact path before opening Notepad, so it was created as a new file. The earlier `splunk add monitor` commands may have stored their configuration elsewhere; the files were not automatically merged.

**Resolution:** Wrote all three stanzas explicitly into the intended `inputs.conf`, restarted Universal Forwarder, and inspected the file with `type inputs.conf` to confirm that all three entries remained.

**Operational lesson:** Treat configuration location and precedence as part of change control. Inspect the effective or combined configuration rather than assuming a newly created file preserves previous settings.

### Incident 03 — Encoded PowerShell search returned no results despite Sysmon ingestion

**Symptom:** The initial detection using `EventID=1` and `xmlkv` returned zero events after the safe test, even though Sysmon data had arrived.

**Diagnostic path:**

1. Removed restrictive filters and searched **All Time**; identified **3,031 Sysmon events** in Splunk, confirming the pipeline was collecting data.
2. Matched the literal raw XML text `<EventID>1</EventID>` to establish that relevant events existed even when the assumed `EventID` field was not extracted as expected.
3. Replaced `xmlkv` with `spath`, inspected discovered fields using `table *`, and examined how Sysmon represents event data.

**Root cause:** Sysmon encodes event details as repeated structures such as `<Data Name="CommandLine">...</Data>` rather than simple `<CommandLine>...</CommandLine>` fields. The expected field names were not materializing through the initial extraction strategy.

**Resolution:** Used the **observed** `Event.EventData.Data{...}` element positions with `spath` (query in Section 05) to extract Image, CommandLine, and User, plus `Event.System.Computer` for the machine name. The test event then appeared with the expected process context.

**Operational lesson:** Separate **data-ingestion problems** from **field-extraction problems**. Validate raw event presence before treating a zero-result analytic query as evidence of a broken forwarding pipeline. Record limitations of schema-dependent extraction.

## 07. Validation & Results

| Validation | Recorded evidence | Interpretation |
| --- | --- | --- |
| Sysmon installation | `Sysmon64` and `SysmonDrv` installed and started | Endpoint instrumentation deployed |
| Local event collection | `Get-WinEvent` returned Sysmon Event ID `1` | Process-creation events recorded locally |
| Universal Forwarder input | Three entries in `inputs.conf`, including `WinEventLog://Microsoft-Windows-Sysmon/Operational` | Sysmon added without dropping the intended Security/System inputs |
| Splunk ingestion | Broad search returned **3,031 Sysmon events** | Sysmon data arrived at Splunk |
| Controlled test | Benign `powershell.exe -EncodedCommand` returned `Hello World` | Test event generated without a harmful payload |
| Final detection search | Test process creation surfaced with computer, user, image and command line | End-to-end visibility and the documented search validated |

**Recorded test-event context:**

| Field | Value recorded in Phase 02 playbook |
| --- | --- |
| Time | `2026-08-09 23:59:32` |
| Computer | `DESKTOP-5H5MJDE` |
| User | `DESKTOP-5H5MJDE\Karthhika` |
| Image | Windows PowerShell |
| Command line | `...\powershell.exe -EncodedCommand VwByAGkAdABlAC0A...` (truncated in source) |

The endpoint hostname and user above are **historical Phase 02 evidence**; they should not be silently replaced with the Windows 11 hostname or domain user from later phases.

**Phase 02 outcome:** Sysmon process telemetry was ingested into Splunk, and a controlled encoded-PowerShell execution was successfully retrieved with analyst-useful process context. The search demonstrated detection logic; the playbook does not establish a production alert, investigation ticket, or malicious incident.

## 08. Skills Demonstrated

- **Endpoint instrumentation:** Installed Sysmon and validated its Windows service, driver, and Operational channel.
- **Telemetry configuration:** Integrated a named Windows Event Log channel with Splunk Universal Forwarder.
- **SIEM operations:** Verified indexed event data and distinguished source logging, forwarding, parsing, and search stages.
- **SPL and XML analysis:** Used `spath` to inspect and extract process fields from nested XML data.
- **Detection validation:** Generated a reproducible benign `-EncodedCommand` test and located its process telemetry.
- **Configuration troubleshooting:** Diagnosed unsupported CLI commands and preserved the Security/System log inputs.
- **Technical documentation:** Recorded symptoms, root causes, resolutions, measured results, and limitations.

## 09. Lessons Learned

1. **Endpoint telemetry adds necessary process context.** Native logon and service events do not, by themselves, explain which command line executed.
2. **Windows event channels require the correct input mechanism.** A log channel is not a filesystem path.
3. **Configuration files require deliberate merging.** New input files should be checked against existing settings before restarting services.
4. **Raw-data verification comes before analytic debugging.** More than 3,000 indexed Sysmon events helped isolate extraction rather than transport.
5. **XML schemas influence detection reliability.** Hard-coded array indexes can validate a lab hypothesis but are fragile across schema changes.
6. **A safe, controlled trigger makes the detection reproducible.** The observed match is stronger evidence than an untested SPL query alone.

## 10. Screenshots & Supporting Evidence

### Sysmon Installation Files

The endpoint contained the Sysmon executable and XML configuration file used for deployment. This screenshot documents the local installation files, not a running service.

![Sysmon installation files and configuration on Windows 11](screenshots/01-sysmon-installation-files.png)

### Sysmon Deployment and Local Event Verification

Sysmon64 v15.21 was installed using the specified XML configuration, and a `Get-WinEvent` query returned process-creation events (Event ID 1) from the Sysmon Operational log.

![Sysmon64 installation and Event ID 1 records in PowerShell](screenshots/02-sysmon-installed-and-local-events.png)

### Sysmon Telemetry in Splunk

Splunk returned **528 matching Sysmon events** in the search shown, including process-creation events from the monitored Windows endpoint. This validates log ingestion for the Sysmon Operational channel at the time of capture.

![Sysmon Operational events ingested and searchable in Splunk](screenshots/03-sysmon-events-ingested-in-splunk.png)

### Encoded PowerShell Test — Raw Event Evidence

A controlled, benign PowerShell command using the `-EncodedCommand` argument produced a Sysmon Event ID 1 record visible in Splunk. The screenshot shows the original event and extracted XML fields. This was a detection-visibility test, not evidence of a real attack.

![Sysmon Event ID 1 for encoded PowerShell in Splunk](screenshots/04-encoded-powershell-raw-event.png)

### Encoded PowerShell Test — Parsed Fields

The Splunk search extracted and displayed the timestamp, computer, user, process image, and command line in a readable table. One matching event appears in this specific search result.

![Parsed encoded PowerShell event fields in Splunk](screenshots/05-encoded-powershell-parsed-fields.png)



| Proposed repository path | Evidence to include |
| --- | --- |
| `screenshots/01-sysmon-installation.png` | Sanitized Sysmon installation and configuration-validation output |
| `screenshots/02-local-sysmon-events.png` | `Get-WinEvent` output showing Event ID `1` |
| `screenshots/03-forwarder-inputs.png` | Sanitized `inputs.conf` with Security, System, and Sysmon inputs |
| `screenshots/04-splunk-sysmon-ingestion.png` | Splunk search showing Sysmon events and the recorded event count |
| `screenshots/05-xml-field-extraction.png` | `spath` search demonstrating the XML field structure |
| `screenshots/06-encoded-powershell-detection.png` | Search result showing the harmless test event and extracted context |
| `playbook/Phase-02-Playbook.pdf` | Original ten-page Phase 02 technical playbook |


---

**Documentation basis:** *Home SOC Lab Build & Detection Playbook — Phase 02: Endpoint Visibility with Sysmon*, version 1.0, August 2026. This is a standalone, historical Phase 02 portfolio record. **No next-phase section is included.**
