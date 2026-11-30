# IR-020 | Windows multi-stage incident response

**November 29, 2026 · CLIENT01 · Authorized home-lab exercise**

## Executive summary

Investigated controlled execution, discovery and a disabled scheduled-task persistence simulation using PowerShell, Sysmon and Windows Task Scheduler telemetry. Preserved the task definition before removal, verified the task inventory afterward, investigated unrelated configuration drift and validated seven evidence hashes. No actual compromise or successful persistence execution established.

## Findings and visual evidence

### 1. Execution and correlation

![Execution and correlation](../screenshots/IR020-1-Process-Execution.png)

*Figure 1.* Process execution evidence; inspect image for event details.

### 2. Process-to-file correlation

![Process-to-file correlation](../screenshots/IR020-2-ProcessGuid-File-Correlation.png)

*Figure 2.* ProcessGuid is the correlation key, rather than PID alone.

### 3. Investigator activity

![Investigator activity](../screenshots/IR020-3-Investigator-Artifact-Identification.png)

*Figure 3.* Separate investigator-generated artifacts from simulated activity.

### 4. Account discovery

![Account discovery](../screenshots/IR020-4-Account-Discovery-Detection.png)

*Figure 4.* Discovery telemetry is not proof of unauthorized access.

### 5. Baseline comparison

![Baseline comparison](../screenshots/IR020-5-Persistence-Baseline-Detection.png)

*Figure 5.* 226 baseline tasks; one simulated task appeared in the name/path comparison.

### 6. Registration

![Registration](../screenshots/IR020-6-Schedule-Task-Registration.png)

*Figure 6.* Task Scheduler event 106, record 55534, LAB\Administrator.

### 7. Configuration

![Configuration](../screenshots/IR020-7-Persistence-Task-%20Configuration.png)

*Figure 7.* Disabled task, benign cmd.exe echo action; result 267011 (0x41303, task has not yet run). No matching execution events were returned in the tested query.

### 8. Preservation

![Preservation](../screenshots/IR020-8-Persistence-Evidence-Perservation.png)

*Figure 8.* Exported task XML and SHA-256 reference; subsequent comparison returned True.

### 9. Eradication

![Eradication](../screenshots/IR020-9-Persistence-Eradication-Verification.png)

*Figure 9.* Removed only the authorized simulation task; zero matching tasks remained. Event 141 record 56247 confirms deletion.

### 10. Configuration drift

![Configuration drift](../screenshots/IR020-10-Configuration-Drift-Analysis.png)

*Figure 10.* Five existing task definitions differed; compared Actions, Principals, Triggers and Settings. Only Triggers differed among these four sections.

### 11. Update correlation

![Update correlation](../screenshots/IR020-11-Configuration-Drift-Event-Correlation.png)

*Figure 11.* Event 140 records include machine-account and Network Service updates. Consistent with routine scheduling changes, not definitive proof of authorization.

### 12. Offline evidence validation

![Offline evidence validation](../screenshots/IR020-12-Exported-Event-Evidence-Validation.png)

*Figure 12.* Reopened exported EVTX and recovered registration and deletion records.

## UTC timeline

| UTC (2026-11-29) | Event | Record | Interpretation |
|---|---:|---:|---|
| 06:44:10.0433183 | 106 | 55534 | Simulation task registered |
| 20:43:34.9522711 | 141 | 56247 | Simulation task deleted |

Both records recovered from the exported Task Scheduler Operational EVTX (10,555,392 bytes). The elapsed interval includes lab pauses and is not an operational response-time metric.

## Evidence integrity and disposition

Seven evidence files returned True on SHA-256 comparison: Configuration-Drift.csv, Persistence-Task-Hash.csv, Persistence-Task.xml, Persistence-Timeline.csv, ScheduledTasks-Baseline-Hash.csv, TaskScheduler-Operational.evtx and Trigger-Changes.csv. Baseline full-definition CSV was separately hash-checked. Raw evidence remains local; screenshots are the public evidence. ZIP creation failed because the EVTX was in use; packaging was intentionally omitted. Hash matching establishes consistency with recorded references, not provenance or a complete chain of custody.

## ATT&CK mapping and detection recommendations

- T1053.005 Scheduled Task/Job: Scheduled Task — registration simulation, not successful execution.
- T1087 Account Discovery — discovery investigation; no credential compromise established.
- T1059 Command and Scripting Interpreter — execution investigation; interpreter use alone is not malicious.

For production triage, correlate task registration (106; Security 4698 when audited), updates (140), deletion (141), execution (100/102 and 200/201), process creation and change authorization. Compare task actions, principals, triggers and settings; do not automatically remove Windows tasks based on XML differences. Escalate unexplained changes and retain raw records in access-controlled storage.

## Limitations and closure

Name/path inventory returned zero differences after removal; this does not establish identical configurations or whole-host cleanliness. Five existing definitions showed trigger drift, and update telemetry supported a likely routine explanation, but independent authorization was not verified. The disabled simulation task had no observed execution in the tested records. No real malware, exfiltration or production incident is claimed. Early execution/discovery figures are retained without unverified event identifiers or a claim that all stages form a proven causal chain.
