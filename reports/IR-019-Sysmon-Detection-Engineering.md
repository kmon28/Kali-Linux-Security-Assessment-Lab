# IR-019 | Windows Sysmon Detection Engineering

**Disposition:** Controlled detection gap remediated and retested on CLIENT01. No actual compromise established.

## Executive summary
A benign file-creation exercise exposed a gap in Sysmon Event ID 11 visibility. The investigation preserved the existing XML policy, added a scoped filename inclusion condition for C:\IR019\, deployed the enhancement and validated the resulting telemetry. The positive test produced a matching file event; an outside-directory control did not produce a matching event in the tested queries. Process attribution and SHA-256 evidence verification completed the exercise.

## Environment and scope
Windows CLIENT01, administrator PowerShell, Microsoft-Windows-Sysmon/Operational. Authorized isolated lab; no malware, external targets or production policy changes. The objective was telemetry collection, not a SIEM alert or malware classification.

## Investigation and change control
1. Establish existing event coverage and reproduce the missing file telemetry.
2. Preserve the original configuration in Sysmon-Original-Backup.xml.
3. Add a directory-scoped TargetFilename inclusion to Sysmon-Enhanced.xml. Inclusion conditions increased from 52 to 53; exclusions remained four. An in-memory XML comparison after removing the added node reported equality with the original.
4. Apply the enhanced configuration and independently query Event ID 16.
5. Create a benign test file inside the directory and correlate Event ID 11 with Event ID 1 using ProcessGuid.
6. Create an outside-directory control and verify both test files exist.
7. Export results, hash the evidence, archive it and verify extracted copies.

## Results and timeline
| UTC / stage | Observation | Interpretation |
|---|---|---|
| Baseline | No matching Event 11 in tested query | Missing telemetry, not proof of absent activity |
| 2026-11-22 06:15:18.224 | Event 16, record 116768 | Configuration change recorded |
| 2026-11-22 06:17:06.531 | Event 11, record 116769 | Detection-Retest.txt creation recorded |
| Correlation | PID 9008, powershell.exe, LAB\\Administrator, high integrity; parent RuntimeBroker.exe | ProcessGuid links file activity to process creation |
| Negative control | C:\IR019-Control.txt exists; no matching Event 11 in tested queries | Supports scoped collection for this test |
| Packaging | Three extracted evidence files matched recorded SHA-256 hashes | Integrity relative to recorded baseline |

The broad ProcessGuid search also returned a Sysmon child process through its ParentProcessGuid. This is not a second originating process; distinguish the two XML fields when attributing activity.

## Validation matrix
| Test | Expected | Observed | Outcome |
|---|---|---|---|
| Existing policy regression | Existing XML preserved | Comparison true | Pass |
| Positive | Event 11 for C:\IR019\Detection-Retest.txt | Record 116769 | Pass |
| Negative | No matching event for C:\IR019-Control.txt unless independently covered | None in tested queries | Pass, bounded |
| Archive | Four expected entries; three payload hashes match | Verified | Pass |

## Illustrated investigation findings

### 1. Sysmon Event Coverage Baseline

Establish the existing event coverage before changing policy.

![Sysmon Event Coverage Baseline](../screenshots/IR019-1-Sysmon-Event-Coverage-Baseline.png)

*Figure 1 — Sysmon Event Coverage Baseline.*

### 2. File Creation Detection Gap

The missing matching file event motivates investigation of collection filters, not a conclusion that no file was created.

![File Creation Detection Gap](../screenshots/IR019-2-File-Creation-Detection-Gap.png)

*Figure 2 — File Creation Detection Gap.*

### 3. Sysmon Configuration Integrity Verification

Preserve and verify the original configuration before making changes.

![Sysmon Configuration Integrity Verification](../screenshots/IR019-3-Sysmon-Configuration-Integrity-Verification.png)

*Figure 3 — Sysmon Configuration Integrity Verification.*

### 4. Enhanced Sysmon Policy Deployment

Apply the scoped enhancement and confirm the configuration change.

![Enhanced Sysmon Policy Deployment](../screenshots/IR019-4-Enhanced-Sysmon-Policy-Deployment.png)

*Figure 4 — Enhanced Sysmon Policy Deployment.*

### 5. Post Deployment Detection Success

The positive test produced Event 11 for the controlled file.

![Post Deployment Detection Success](../screenshots/IR019-5-Post-Deployment-Detection-Success.png)

*Figure 5 — Post Deployment Detection Success.*

### 6. ProcessGuid Event Correlation

Correlate file and process records using ProcessGuid; distinguish ParentProcessGuid.

![ProcessGuid Event Correlation](../screenshots/IR019-6-ProcessGuid-Event-Correlation.png)

*Figure 6 — ProcessGuid Event Correlation.*

### 7. Evidence Integrity Verified

Verify the evidence against the recorded SHA-256 manifest.

![Evidence Integrity Verified](../screenshots/IR019-7-Evidence-Integrity-Verified.png)

*Figure 7 — Evidence Integrity Verified.*

### 8. Package Evidence Integrity Verified

Verify extracted payloads against the manifest; the original archive remains local.

![Package Evidence Integrity Verified](../screenshots/IR019-8-Package-Evidence-Integrity-Verified.png)

*Figure 8 — Package Evidence Integrity Verified.*

## Evidence index
| ID | Screenshot |
|---|---|
| 1 | [Sysmon Event Coverage Baseline](../screenshots/IR019-1-Sysmon-Event-Coverage-Baseline.png) |
| 2 | [File Creation Detection Gap](../screenshots/IR019-2-File-Creation-Detection-Gap.png) |
| 3 | [Sysmon Configuration Integrity Verification](../screenshots/IR019-3-Sysmon-Configuration-Integrity-Verification.png) |
| 4 | [Enhanced Sysmon Policy Deployment](../screenshots/IR019-4-Enhanced-Sysmon-Policy-Deployment.png) |
| 5 | [Post Deployment Detection Success](../screenshots/IR019-5-Post-Deployment-Detection-Success.png) |
| 6 | [ProcessGuid Event Correlation](../screenshots/IR019-6-ProcessGuid-Event-Correlation.png) |
| 7 | [Evidence Integrity Verified](../screenshots/IR019-7-Evidence-Integrity-Verified.png) |
| 8 | [Package Evidence Integrity Verified](../screenshots/IR019-8-Package-Evidence-Integrity-Verified.png) |

## Reproduction and rollback
See [PowerShell command reference](../commands/IR-019-Sysmon-validation.md). The original XML is the rollback candidate; applying it and checking Event 16 would be the rollback procedure. Rollback execution was not demonstrated. Production deployment would require approval, staged rollout and monitoring of event volume.

## Evidence handling
The local archive IR019-Evidence-Package.zip contains the original and enhanced XML, Detection-Validation.csv and Evidence-Hash-Manifest.csv. The archive fingerprint was separately exported to Final-Package-Hash.csv. Three payload hashes were verified after extraction. The ZIP and CSV files remain local; this repository publishes screenshot evidence and a command reference, not the original binary archive. Hashes detect changes relative to a trusted baseline, not authenticity or chain of custody by themselves.

## Limitations and next steps
One endpoint and one positive/negative pair do not establish fleet-wide coverage, false-positive rate or performance. Event 11 records file creation/overwrite, not malicious intent. A missing event may reflect filtering, retention, collection delays or query scope. Validate additional paths and processes, inspect exact XML field matches, measure event volume and test forwarding to a SIEM before production adoption. Preserve raw event exports and an independently stored manifest for stronger forensic review.

## References
- [Microsoft Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent)
- [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)
