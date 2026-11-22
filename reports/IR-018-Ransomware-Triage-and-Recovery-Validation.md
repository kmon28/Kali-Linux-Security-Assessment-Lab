# IR-018 | Ransomware triage and recovery validation

> Controlled Windows endpoint incident-response exercise | November 21–22, 2026 (UTC)

## Executive summary

Investigated a benign ransom-note simulation on a Windows endpoint using Sysmon, PowerShell event logs, SHA-256 integrity checks and a controlled backup restoration. All ten original test documents retained their baseline hashes; all ten restored documents matched their originals. Nine collected artifacts passed manifest re-verification. The exercise exposed a file-creation visibility gap that prevented process attribution of the note. No ransomware executable, encryption or destructive payload was used.

**Disposition:** authorized simulation; no observed integrity impact to the ten scoped documents. Confidentiality impact and note-creation process attribution cannot be determined from the available telemetry. Recovery was a drill, not restoration from actual damage.

## Environment and scope

CLIENT01 Windows VM; Sysmon64 and Microsoft Defender services running; Sysmon and Defender operational channels enabled. Workspace: `C:\IR018`, with TestFiles, Backup, Evidence and a separate recovery destination. Original CSV exports and configuration snapshot remain on CLIENT01; this report summarizes observed results and links screenshot evidence rather than claiming to distribute original forensic exports.

## Investigation timeline (UTC)

| Time | Observation |
|---|---|
| Nov 22 00:14:59 | Simulation start recorded |
| 00:15:31 | Simulated note creation and last-write timestamps |
| 00:35:34 | Windows Error Reporting process observed during investigation |
| 00:38:45 | Investigator-generated PowerShell 4104 record 1314 |
| 00:56:12 | Evidence collection record IR018-E001 |

Local endpoint times were converted from EST (UTC−05:00). File timestamps are observations, not independent proof of execution or authorship.

## Analysis and decisions

| Finding | Evidence | Decision |
|---|---|---|
| Baseline visibility | Latest 2,000 Sysmon records: 943 process creation (1), 790 registry value set (13), 143 DNS (22), 47 network (3), 43 process termination (5), 19 file creation (11), 10 registry object (12), two errors (255), two service state changes (4), one remote thread (8) | File creation was represented in the sample; coverage of the target directory was not established |
| Incident-window visibility | Eight process creation, five DNS, two network and two termination records; no event 11 returned | Do not attribute note creation to a process without corroboration |
| Note | SIMULATED_RANSOM_NOTE.txt; 67 bytes; metadata and SHA-256 collected | Preserve artifact; note presence alone does not establish encryption |
| Document impact | 10/10 original hashes match | No observed content change within the tested set |
| PowerShell | Operational channel enabled; record 1314 matched investigator registry inspection | Exclude this record as evidence of attacker execution |
| Process context | wermgr.exe -upload, parent svchost.exe, SYSTEM, Sysmon record 116474 | Command line alone is insufficient to establish exfiltration |
| Configuration | Saved Sysmon configuration output; search did not resolve FileCreate coverage | Visibility unresolved; do not claim logging was disabled |

The baseline is a count-limited sample, not an event-rate measurement. An empty query may reflect filtering, timing, retention or collection configuration. No conclusion about all endpoint activity or network confidentiality follows from the scoped hash comparisons.

## Reproducible investigation queries

Run in elevated PowerShell on the authorized lab endpoint. These read-only examples reproduce the inspection methodology; live counts will change.

```powershell
Get-Service -Name Sysmon64,Sysmon,WinDefend -ErrorAction SilentlyContinue
Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational','Microsoft-Windows-Windows Defender/Operational' |
  Select-Object LogName,IsEnabled,RecordCount
Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 2000 |
  Group-Object Id | Sort-Object Count -Descending
Get-Item 'C:\IR018\Evidence\SIMULATED_RANSOM_NOTE.txt' |
  Select-Object Name,Length,CreationTimeUtc,LastWriteTimeUtc
Get-FileHash 'C:\IR018\Evidence\SIMULATED_RANSOM_NOTE.txt' -Algorithm SHA256
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational';Id=4104} -MaxEvents 5
```

For correlation, bound queries to the recorded simulation window, normalize timestamps, inspect event XML and use ProcessGuid where available. Do not equate a shared timestamp with causality.

## Evidence handling and recovery

IR018-E001 documents source and destination paths, collector, hostname, UTC collection time, SHA-256 and a successful integrity comparison. The note was copied into Evidence. Backup integrity was verified before restoration; ten documents were restored to a separate directory without overwriting originals. All ten restored hashes matched the originals. The recovery verification CSV was exported and read back.

| Retained artifact | Purpose |
|---|---|
| Original-File-Hashes.csv | Baseline |
| Backup-Integrity-Verification.csv | Backup validation |
| Document-Impact-Assessment.csv | Scoped impact |
| Recovery-Integrity-Verification.csv | Restore validation |
| Evidence-Collection-Record.csv | Collection provenance |
| Investigator-ScriptBlock-1314.csv | Investigator activity |
| SIMULATED_RANSOM_NOTE.txt | Preserved simulation artifact |
| Simulation-Start-Time.txt | Time anchor |
| Sysmon-Configuration-Baseline.txt | Configuration inspection |
| Evidence-Hash-Manifest.csv | Nine artifact digests |

Nine manifest entries were rehashed successfully. The manifest itself was not independently authenticated or included in its own digest list. No off-host archive or immutable evidence repository was validated. Hash matching verifies content consistency, not authenticity or completeness.

## Proposed detection and response improvements

These are design recommendations, not deployed or tested detections.

| Detection hypothesis | Validation and acceptance criteria |
|---|---|
| Unexpected note creation | Generate a benign marker in an approved test directory; require event 11 with target path, UTC time and ProcessGuid; correlate to event 1 |
| Possible bulk file impact | Use harmless synthetic telemetry representing a burst of writes; correlate by host and process; compare against normal backup activity; tune thresholds before deployment |
| Suspicious PowerShell activity | Require relevant 4104 text and process context; distinguish analyst-generated commands and routine administration |
| Possible exfiltration | Correlate endpoint network and DNS with firewall/proxy, destination reputation and transfer-volume evidence; avoid treating a single connection as confirmed theft |

In an actual suspected ransomware incident, escalate promptly, coordinate authorized endpoint isolation and protection of backups, preserve volatile and persistent evidence where feasible, scope related hosts and identities, and validate clean recovery before reconnecting. No actual isolation, eradication or production action was performed here. Recovery time and recovery point objectives were not measured.

ATT&CK context: T1486 (Data Encrypted for Impact) is the investigated threat hypothesis, not an observed technique; T1059.001 (PowerShell) describes the interpreter used for legitimate investigator activity, not a confirmed adversary action. No exfiltration technique is asserted.

## Evidence index

1. [Endpoint Telemetry Baseline](../screenshots/IR018-1-Endpoint-Telemetry-Baseline.png)
2. [Original File Integrity Baseline](../screenshots/IR018-2-Original-File-Integrity-Baseline.png)
3. [Backup Integrity Verification](../screenshots/IR018-3-Backup-Integrity-Verification.png)
4. [File Creation Telemetry Gap](../screenshots/IR018-4-File-Creation-Telemetry-Gap.png)
5. [Simulated Artifact Forensic Analysis](../screenshots/IR018-5-Simulated-Artifact-Forensic-Analysis.png)
6. [Document Impact Assessment](../screenshots/IR018-6-Document-Impact-Assessment.png)
7. [Investigator Generated ScriptBlock](../screenshots/IR018-7-Investigator-Generated-ScriptBlock.png)
8. [Evidence Collection Record](../screenshots/IR018-8-Evidence-Collection-Record.png)
9. [Recovery Integrity Verification](../screenshots/IR018-9-Recovery-Integrity-Verification.png)
10. [Evidence Integrity Verification](../screenshots/IR018-10-Evidence-Integrity-Verification.png)

## Closure

The controlled exercise verified scoped document integrity and successful backup restoration while identifying unresolved file-creation coverage. Priority follow-up: validate Sysmon path coverage and event correlation, then test proposed detection logic against benign positive and negative controls. Original evidence remains within the lab endpoint.

