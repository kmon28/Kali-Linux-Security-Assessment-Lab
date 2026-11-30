# Kali Linux Security Assessment & Blue-Team Investigation

**Reviewer quick reference:** [Incident review](docs/incident-review-quick-reference.md) — a concise evidence-first guide to interpreting findings, alternative explanations, and limitations.



## Featured Investigations — 60-Second Review

| Case study | What it demonstrates | Open evidence |
| --- | --- | --- |
| [IR-004 SMB/NTLM network forensics](reports/IR-004-SMB-NTLM-Network-Forensics.md) | Interpreted packet-level authentication success and failure | [Evidence and findings](reports/IR-004-SMB-NTLM-Network-Forensics.md) |
| [IR-013 Linux persistence](reports/IR-013-Linux-Systemd-Persistence-Investigation.md) | Compared service baselines and investigated systemd startup behavior | [Illustrated report](reports/IR-013-Linux-Systemd-Persistence-Investigation.md) |
| [IR-015 user-service persistence](reports/IR-015-Linux-User-Systemd-Persistence-Investigation.md) | Analyzed user-level systemd persistence, JSON alerts and cleanup | [Report](reports/IR-015-Linux-User-Systemd-Persistence-Investigation.md) · [New reference code](scripts/IR-015/) |

| [IR-019 Sysmon detection engineering](reports/IR-019-Sysmon-Detection-Engineering.md) | Remediated a telemetry gap with controlled policy change and positive/negative testing | [Detection proof](screenshots/IR019-5-Post-Deployment-Detection-Success.png) |

**For technical reviewers:** Open the linked report to examine the observations, limitations, and supporting evidence. These projects document controlled lab activity, not actual production incidents.


> **Hands-on security engineering portfolio:** authorized Kali reconnaissance, Active Directory enumeration, SMB security validation, Windows event correlation, and defensive retesting in an isolated VirtualBox lab.

![Kali Linux](https://img.shields.io/badge/Platform-Kali_Linux-2874A6?style=flat-square)
![Nmap](https://img.shields.io/badge/Tool-Nmap-1679A7?style=flat-square)
![Active Directory](https://img.shields.io/badge/Target-Active_Directory-4B5563?style=flat-square)
![Windows Event Logs](https://img.shields.io/badge/Detection-Event_4625-2874A6?style=flat-square)
![Evidence](https://img.shields.io/badge/Evidence-Packet_Analysis-218838?style=flat-square)
![Status](https://img.shields.io/badge/Project-Documented-218838?style=flat-square)

**[Featured case study: IR-004 — Wireshark SMB2 / NTLMSSP Network Forensics](reports/IR-004-SMB-NTLM-Network-Forensics.md)** · [IR-004 evidence and analysis](reports/IR-004-SMB-NTLM-Network-Forensics.md#visual-evidence-and-analyst-interpretation)

**[IR-005 — Active Directory Privileged Group Membership Investigation](reports/IR-005-AD-Privilege-Escalation-Investigation.md)** — Event 4728 addition, Event 4729 removal, and final membership verification, with embedded screenshots 36–38.

**[IR-006 — Failed-Logon Detection and PowerShell Validation](reports/IR-006-Failed-Logon-Detection.md)** — Event 4625 investigation, source correlation, five-minute threshold testing, and reusable PowerShell detection. [View screenshot 48](screenshots/48-IR006-Reusable-Detection-Script.png).

**[IR-010 — Scheduled Task Persistence Simulation and Event Correlation](reports/IR-010-Scheduled-Task-Persistence-Detection.md)** — SYSTEM-context scheduled-task execution, Task Scheduler Events 100/200/201/102, troubleshooting Event 332, and verified cleanup. Evidence inventory: screenshots 57–60 (task execution, Security 4698, removal verification, and Operational 106); see the case report for details.

**[IR-008 — Failed-to-Successful Authentication Correlation](reports/IR-008-Failed-to-Successful-Authentication-Correlation.md)** — PowerShell correlation of three Event 4625 failures and a subsequent Event 4624 Type 3 success from the same account/IP, with parser debugging and validated detection. [View screenshot 53](screenshots/53-IR008-Failed-Login-Detection-Alert.png).

**[IR-007 — SMB Network Logon and Kerberos Audit Recovery](reports/IR-007-SMB-Kerberos-Audit-Recovery.md)** — Event 4624 Type 3, source-IP attribution, Event 4769 audit-policy troubleshooting, GPO remediation and retest. [View screenshot 49](screenshots/49-IR007-SMB-Network-Logon.png) · [View screenshot 50](screenshots/50-IR007-Kerberos-4769-Audit-Validation.png).

**[DC02 Firewall Hardening and Kali Connectivity Validation](reports/IR-005-DC02-Firewall-Hardening-Validation.md)** — firewall baseline, hardening, Kali connectivity validation, and verification, with embedded screenshots 32–35.

**Quick navigation:** [Results](#investigation-results) · [Environment](#lab-environment) · [Evidence](#evidence-index) · [IR-006](reports/IR-006-Failed-Logon-Detection.md) · [IR-007](reports/IR-007-SMB-Kerberos-Audit-Recovery.md) · [IR-008](reports/IR-008-Failed-to-Successful-Authentication-Correlation.md) · [Detailed report](reports/assessment-findings.md) · [Command refresher](commands/command-reference.md) · [Kerberos report](reports/IR-002-kerberos-rc4-aes256-hardening.md) · [Kerberos detection guide](docs/kerberos-detection-engineering.md) · [IR-003 SMB authentication report](reports/IR-003-SMB-Authentication-Failure.md) · [IR-003 study notes](docs/IR-003-Study-Notes.md) · [IR-003 interview review](docs/IR-003-Interview-Review.md)

## 🧭 About this repository — recruiter and technical reviewer guide

**Purpose:** A collection of authorized offensive-security validation and blue-team investigations in a controlled VirtualBox lab. The project demonstrates how to move from a security observation to corroborated evidence, detection logic, defensive remediation, and a defensible incident report.

**Environment and tools:** Kali Linux; Windows Server 2022 Active Directory domain controller; Windows 10 domain client; Nmap, Wireshark, Windows Security logs, PowerShell, Linux systemd/journalctl and Python. The laptop has limited VM capacity, so not every machine is running simultaneously.

**What is documented:** Reconnaissance and service enumeration; SMB/NTLM and Kerberos analysis; Active Directory membership monitoring; failed/successful authentication correlation; firewall validation; scheduled-task and Linux systemd persistence simulations; Linux SSH and PowerShell discovery investigations. The linked case reports contain the specific evidence and limitations for each exercise.

**How to review:** Start with the [IR-013 illustrated case study](reports/IR-013-Linux-Systemd-Persistence-Investigation.md) to see the investigation → evidence → detection → containment → interview-refresher format. Then use the individual reports linked above for other techniques.

**Outcome and relevance:** Shows practical SOC triage, log correlation, detection engineering, security validation, and incident documentation. All adversarial behavior described as simulation is controlled lab activity, not a claim of a real-world compromise. Some older reports still need the same modernized inline evidence and refresher treatment.



### Documentation and technical review

- **[Technical study guide](docs/TECHNICAL-STUDY-GUIDE.md):** separate active-recall questions, command explanations and preparation notes.


**Code provenance:** Original detection and response behavior was exercised in the hands-on lab and documented in the incident reports. Where a GitHub script was reconstructed later, it is identified as a *reference implementation*, not represented as a byte-for-byte recovery of the original VM file. Historical lab validation is credited without claiming that every reconstructed file was executed on the original VM.

## Hiring-manager review — evidence mapped to security roles

This portfolio is most relevant to **SOC Analyst, Cybersecurity Analyst, Security Operations, IAM/Windows Security, and junior detection engineering** roles. It demonstrates practical laboratory capability, not production SOC tenure.

| Competency hiring teams assess | Case study | Evidence-backed capability |
| --- | --- | --- |
| Security monitoring and alert triage | [IR-008](reports/IR-008-Failed-to-Successful-Authentication-Correlation.md), [IR-012](reports/IR-012-SSH-Authentication-Detection.md) | Windows authentication correlation and Linux SSH failure detection |
| Incident investigation and response | [IR-013](reports/IR-013-Linux-Systemd-Persistence-Investigation.md), [IR-015](reports/IR-015-Linux-User-Systemd-Persistence-Investigation.md) | Service baselines, process/log correlation, targeted containment and verification |
| Detection engineering and tuning | [IR-011](reports/IR-011-PowerShell-Account-Discovery-Detection.md), [IR-014](reports/IR-014-python-network-detection.md), [IR-015](reports/IR-015-Linux-User-Systemd-Persistence-Investigation.md) | Script-based indicators, test cases, benign controls, and documented false-positive limits |
| Identity and Windows security | [IR-002](reports/IR-002-kerberos-rc4-aes256-hardening.md), [IR-005](reports/IR-005-AD-Privilege-Escalation-Investigation.md) | Kerberos event interpretation and privileged-group change verification |
| Network and protocol forensics | [IR-004](reports/IR-004-SMB-NTLM-Network-Forensics.md) | SMB2/NTLMSSP authentication outcomes and packet-level reasoning |
| Risk-based assessment | [Assessment 001](reports/ASSESSMENT-001-ad-exposure-and-identity-review.md) | Service exposure, SMB signing, and access-control review without inventing vulnerabilities |
| Communication and interview readiness | [Technical interview guide](docs/TECHNICAL-STUDY-GUIDE.md) | Explain observations, competing explanations, evidence, and limitations |

**Evidence standard:** Original screenshots and reports document historical exercises. Reference/reconstructed scripts are labeled as such and must not be represented as the exact source used in the original test. These exercises do not establish real-world attacker activity, enterprise-scale operations, or a fully cleared host.

**Five-minute reviewer route:** [IR-015 response lifecycle](reports/IR-015-Linux-User-Systemd-Persistence-Investigation.md) → [IR-008 authentication correlation](reports/IR-008-Failed-to-Successful-Authentication-Correlation.md) → [IR-004 network forensics](reports/IR-004-SMB-NTLM-Network-Forensics.md) → [interview guide](docs/TECHNICAL-STUDY-GUIDE.md).

## Analyst review: evidence to response

**Network forensics:** [IR-004 SMB/NTLM](reports/IR-004-SMB-NTLM-Network-Forensics.md) — distinguish authentication outcomes visible in packet data.

**Identity correlation:** [IR-008 failed-to-successful logons](reports/IR-008-Failed-to-Successful-Authentication-Correlation.md) — follow account, source and timestamp correlation, including parser troubleshooting.

**Linux persistence:** [IR-015 investigation](reports/IR-015-Linux-User-Systemd-Persistence-Investigation.md) — compare benign and suspicious user-service behavior, then review detection, cleanup and recovery evidence.

**Code review:** [IR-015 reference implementation](scripts/IR-015/) is reconstructed from documented behavior. Original lab results are credited, but the published reference code is not described as a byte-for-byte original.


## Executive Summary

Conducted a controlled Kali Linux security assessment against Windows lab systems on `192.168.56.0/24`. The workflow progressed from **workstation validation → host discovery → service enumeration → SMB and LDAP review → privileged group inspection → controlled failed authentication → Windows log correlation → SMB access retest**.

**Key verified outcomes:** Nmap discovered four active hosts; DC02 exposed typical Active Directory services and **required SMB signing**; LDAP queries returned directory and group membership data; a deliberately unsuccessful SMB authentication attempt against CLIENT01 corresponded with **Security Event 4625 (network logon, source 192.168.56.105)**; a later scan found CLIENT01 TCP/445 **filtered**.

These are **lab observations, not proof of exploitation or a production security incident**.

## Investigation Results

| Investigation | Evidence-backed result | Security significance |
|---|---|---|
| Kali baseline | Kali Linux on `eth1`, `192.168.56.105/24` | Confirms assessment source and network context |
| Host discovery | `nmap -sn 192.168.56.0/24`: **4 hosts up** | Establishes reachable lab assets |
| DC02 service inventory | DNS, Kerberos, RPC, LDAP, SMB, LDAPS, Global Catalog and WinRM-related ports visible | Inventory for access-control and hardening review; **not** automatically vulnerabilities |
| SMB signing | `smb2-security-mode`: **signing enabled and required** | Positive integrity control observed |
| LDAP | RootDSE and directory account/group results returned | Shows directory metadata and account visibility |
| Privileged access | `Domain Admins` listed `Administrator` and `socuser` | Least-privilege review recommended; no claim of unauthorized membership |
| SMB authentication | `NT_STATUS_LOGON_FAILURE` for a controlled attempt | No successful access established |
| Defensive telemetry | CLIENT01 **4625**, Type 3, source Kali `192.168.56.105` | Correlates endpoint evidence with the test |
| SMB retest | CLIENT01 `445/tcp filtered` from Kali | Consistent with restricted reachability; exact firewall rule not independently shown |

## Lab Environment

```text
               VirtualBox host-only network 192.168.56.0/24
             ┌─────────────────────────────────────────────┐
             │ Kali Linux         DC02            CLIENT01 │
             │ 192.168.56.105     192.168.56.101  192.168.56.102
             │ Recon / testing    AD DS / DNS     Windows 10
             └─────────────────────────────────────────────┘
```

**Domain:** `lab.local`. The network and target identities are drawn from the captured evidence. See [scope, architecture and limitations](docs/lab-scope-and-topology.md).

## Investigation Walkthrough

### 1. Establish the Kali baseline and discover hosts

The Kali screenshot shows `hostnamectl && echo && ip -br addr`, identifying the Kali guest and `eth1` at `192.168.56.105/24`. A ping to DC02 returned four replies. `nmap -sn 192.168.56.0/24` reported **four hosts up** from 256 scanned addresses.

[Baseline](screenshots/01-Kali-Attacker-Workstation-Baseline.png) · [Host discovery](screenshots/02-Nmap-Host-Discovery.png)

### 2. Enumerate domain-controller services

The DC02 scan reported open TCP ports **53, 88, 135, 139, 389, 445, 464, 593, 636, 3268, 3269, and 5985**, among others; the output also noted **988 filtered TCP ports**. The exposed services align with Windows Active Directory functionality. Exposure should be assessed against the intended network trust boundary; a listening port is not itself a confirmed weakness.

[Service enumeration screenshot](screenshots/03-DC02-Service-Enumeration.png)

### 3. Validate SMB security posture

The observed command was:

```bash
nmap -p 445 --script smb2-security-mode,smb2-time 192.168.56.101
```

Nmap reported **SMB 3.1.1 signing enabled and required**. This is a **positive defensive finding**, not a missing-signing vulnerability.

[SMB security-mode screenshot](screenshots/04-DC02-SMB-Security-Mode.png)

### 4. Examine LDAP directory information and privileges

LDAP rootDSE returned `DC=lab,DC=local` and naming contexts. A later directory search displayed `socuser` and a workstation account. The Domain Admins group output included `Administrator` and `socuser`.

**Analyst interpretation:** Privileged membership warrants periodic authorization review. The screenshots do not prove a misconfiguration or compromise. The exact LDAP bind/command used for each query is not visible; do not assume an anonymous bind or credential exposure.

[LDAP rootDSE](screenshots/05-Active-Directory-LDAP-Enumeration.png) · [Account enumeration](screenshots/06-Authenticated-AD-User-Enumeration.png) · [Group membership](screenshots/07-Privileged-Group-Enumeration.png)

### 5. Correlate a controlled failed login with Windows telemetry

A single captured `smbclient` attempt against CLIENT01 returned **`NT_STATUS_LOGON_FAILURE`**. On CLIENT01, Windows Event **4625**, Logon Type **3**, recorded account `labattacktest`, source workstation `KALI`, source IP `192.168.56.105`, and status `0xC000006D` / substatus `0xC000006A`.

**Detection lesson:** A failed network login is observable on the defender and should be interpreted with account, source, timing, and baseline context. One controlled failure does **not** establish password spraying, brute force, or successful intrusion.

[Failed SMB login](screenshots/08-Controlled-SMB-Authentication-Failure.png) · [Windows 4625 event](screenshots/09-Windows-Event-4625-Investigation.png)

### 6. Verify restricted SMB reachability

The observed retest:

```bash
nmap -Pn -p 445 192.168.56.102
```

returned **`445/tcp filtered`**. This is consistent with blocked or otherwise filtered access from Kali at that point in time. To attribute it to a specific firewall change, a reviewer would need rule configuration and a before/after policy record.

[SMB retest screenshot](screenshots/10-SMB-Firewall-Hardening-Retest.png)

## Evidence Index

**[Browse all uploaded screenshot files](screenshots/)** — this directory is the primary evidence archive, including files not listed in the numbered index below. The index highlights documented examples; it is not a complete file inventory.


| # | Artifact | Link |
|---|---|---|
| 01 | Kali baseline: eth1 192.168.56.105/24 | [View screenshot](screenshots/01-Kali-Attacker-Workstation-Baseline.png) |
| 02 | Nmap host discovery: 4 hosts up | [View screenshot](screenshots/02-Nmap-Host-Discovery.png) |
| 03 | DC02 AD-associated services | [View screenshot](screenshots/03-DC02-Service-Enumeration.png) |
| 04 | SMB signing enabled and required | [View screenshot](screenshots/04-DC02-SMB-Security-Mode.png) |
| 05 | LDAP rootDSE and naming contexts | [View screenshot](screenshots/05-Active-Directory-LDAP-Enumeration.png) |
| 06 | LDAP directory account results | [View screenshot](screenshots/06-Authenticated-AD-User-Enumeration.png) |
| 07 | Domain Admins membership | [View screenshot](screenshots/07-Privileged-Group-Enumeration.png) |
| 08 | Controlled SMB login failure | [View screenshot](screenshots/08-Controlled-SMB-Authentication-Failure.png) |
| 09 | CLIENT01 Security Event 4625 | [View screenshot](screenshots/09-Windows-Event-4625-Investigation.png) |
| 10 | CLIENT01 TCP/445 filtered on retest | [View screenshot](screenshots/10-SMB-Firewall-Hardening-Retest.png) |
| 11 | Kerberos SPN configuration | [View screenshot](screenshots/11-Kerberos-SPN-Configuration.png) |
| 12 | Kerberos auditing enabled | [View screenshot](screenshots/12_Kerberos_Auditing_Enabled.png) |
| 13 | Kerberos test account configured | [View screenshot](screenshots/13_Kerberos_Test_Account_Configured.png) |
| 14 | Kerberos service ticket detection (4769) | [View screenshot](screenshots/14-Kerberos-Event4769-Ticket-Detection.png) |
| 15 | Kerberos service account assessment | [View screenshot](screenshots/15-Kerberos-Service-Account-Security-Assessment.png) |
| 16 | AES-256 ticket verified | [View screenshot](screenshots/16-Kerberos-AES256-Ticket-Verified.png) |
| 17 | AES-256 Event 4769 | [View screenshot](screenshots/17-Kerberos-AES256-Event4769.png) |
| 18 | RC4 Event 4769 | [View screenshot](screenshots/18-Kerberos-RC4-Event4769.png) |
| 19 | AES-256 comparison | [View screenshot](screenshots/19-Kerberos-AES256-Comparison.png) |
| 20 | RC4 detection | [View screenshot](screenshots/20-Kerberos-RC4-Detection.png) |
| 21 | RC4 investigation | [View screenshot](screenshots/21-Kerberos-RC4-Investigation.png) |
| 22 | RC4 investigation continuation | [View screenshot](screenshots/22-Kerberos-RC4-Investigation.png) |
| 23 | AES-256 final verification | [View screenshot](screenshots/23-Kerberos-AES256-Final-Verification.png) |
| 24 | Kali-to-DC02 failed SMB logon | [View screenshot](screenshots/24-SMB-Failed-Logon-4625-Kali-to-DC02.png) |
| 25 | Failed logon timeline | [View screenshot](screenshots/25-Failed-Logon-Event-Timeline.png) |
| 26 | SMB authentication protocol details | [View screenshot](screenshots/26-SMB-Authentication-Protocol-4625.png) |
| 28 | TCP three-way handshake | [View screenshot](screenshots/28-TCP-Three-Way-Handshake.png) |
| 29 | SMB2 failed authentication | [View screenshot](screenshots/29-SMB2-Authentication-Failure.png) |
| 30 | SMB2 successful authentication | [View screenshot](screenshots/30-SMB2-Authentication-Success.png) |
| 31 | NTLMSSP authentication exchange (review for sensitive values) | [View screenshot](screenshots/31-NTLMSSP-Authentication-Exchange.png) |
| 32 | DC02 firewall baseline | [View screenshot](screenshots/32-DC02-Firewall-Baseline.png) |
| 33 | DC02 firewall hardening | [View screenshot](screenshots/33-DC02-Firewall-Hardening.png) |
| 34 | Kali connectivity validation | [View screenshot](screenshots/34-Kali-DC02-Connectivity-Validation.png) |
| 35 | DC02 firewall verification | [View screenshot](screenshots/35-DC02-Firewall-Verfication.png) |
| 36 | Domain Admins member added (4728) | [View screenshot](screenshots/36-AD-DomainAdmins-Member-Added-4728.png) |
| 37 | Domain Admins member removed (4729) | [View screenshot](screenshots/37-AD-DomainAdmins-Member-Removed-4729.png) |
| 38 | Membership remediation verified | [View screenshot](screenshots/38-AD-DomainAdmins-Remediation-Verified.png) |
| 39 | IR-006 successful SMB logon (4624) | [View screenshot](screenshots/39-IR006-Successful-SMB-Authentication-4624.png) |
| 40 | IR-006 failed SMB logon (4625) | [View screenshot](screenshots/40-IR006-Failed-SMB-Authentication-4625.png) |
| 41 | IR-006 authentication timeline | [View screenshot](screenshots/41-IR006-authentication-Detection-Timeline.png) |
| 42 | IR-006 failed-login threshold | [View screenshot](screenshots/42-IR006-Failed-Login-Threshold-Detection.png) |
| 43 | IR-006 source IP extraction | [View screenshot](screenshots/43-IR006-Authetication-Source-IP-Extraction.png) |
| 44 | IR-006 five-minute threshold detection | [View screenshot](screenshots/44-IR006-Five-MInute-Threshold-Detection.png) |
| 45 | IR-006 threshold alert | [View screenshot](screenshots/45-Five-MInute-Threshold-Alert-Triggered.png) |
| 46 | IR-006 detection script | [View screenshot](screenshots/46-IR006-Five-Minute-Detection-Script.png) |
| 47 | IR-006 historical validation | [View screenshot](screenshots/47-IR006-Historical-Detection-Validation.png) |
| 48 | IR-006 reusable PowerShell detection | [View screenshot](screenshots/48-IR006-Reusable-Detection-Script.png) |
| 49 | IR-007 SMB network logon (4624) | [View screenshot](screenshots/49-IR007-SMB-Network-Logon.png) |
| 50 | IR-007 Kerberos audit validation (4769) | [View screenshot](screenshots/50-IR007-Kerberos-4769-Audit-Validation.png) |
| 53 | IR-008 PowerShell failed-login threshold alert | [View screenshot](screenshots/53-IR008-Failed-Login-Detection-Alert.png) |
| 57 | IR-010 scheduled-task execution events | [View screenshot](screenshots/57-IR010-ScheduledTask-Execution-Events.png) |
| 58 | IR-010 Security Event 4698 task registration | [View screenshot](screenshots/58-IR010-ScheduleTask-Event4698.png) |
| 59 | IR-010 scheduled-task removal verification | [View screenshot](screenshots/59-IR010-Persistence-Removal-Verification.png) |
| 60 | IR-010 Task Scheduler Event 106 registration | [View screenshot](screenshots/60-IR010-ScheduleTask-Event106.png) |
| 61 | IR-011 Sysmon process ancestry | [View screenshot](screenshots/61-IR011-Sysmon-Process-Ancestry.png) |
| 62 | IR-011 account-discovery detection alert | [View screenshot](screenshots/62-IR011-AccountDiscovery-Detection-Alert.png) |
| 63 | IR-011 benign-control validation | [View screenshot](screenshots/63-IR011-Benign-Control-Validation.png) |
| 64 | IR-012 SSH failed-authentication evidence | [View screenshot](screenshots/64-IR012-SSH-Failed-Authentication-Evidence.png) |
| 65 | IR-012 SSH authentication timeline | [View screenshot](screenshots/65-IR012-SSH-Authentication-Timeline.png) |
| 66 | IR-012 Python detection positive test | [View screenshot](screenshots/66-IR012-SSH-Authentication-Detection.png) |
| 67 | IR-012 clean-log negative test | [View screenshot](screenshots/67-IR012-Clean-Log-Validation.png) |

**Evidence note:** The numbered index is selective rather than a full inventory. Screenshot 27 was intentionally omitted from the documented investigation. Numbers 51–52 and 54–56 are not indexed here; their presence and filenames require separate verification. See the [complete screenshot directory](screenshots/) and individual investigation reports for additional evidence.

## Technical Documentation and Refresher Notes

- **[Assessment findings report](reports/assessment-findings.md):** findings matrix, risk interpretation, correlation, and next validation steps.
- **[Command reference and interview refresher](commands/command-reference.md):** observed commands vs reproducible examples, protocol concepts, Windows event interpretation, and self-test questions.
- **[Lab scope and topology](docs/lab-scope-and-topology.md):** network architecture, chronological evidence, and what cannot be concluded from the screenshots.


## Kerberos Service Ticket Investigation — RC4 to AES-256

**Completed October 17, 2026.** Extended the authorized Windows/AD assessment with Kerberos service-account configuration, Event ID 4769 auditing, legacy-encryption identification, and an AES-256 hardening retest.

- **Before:** 9:20:12 PM, `svc-kerberos-lab` service ticket issued using **RC4 (`0x17`)**, success `0x0`.
- **After:** account configured with supported encryption types **24 decimal (`0x18`, AES-128 + AES-256)**; fresh ticket requested; 10:16:40 PM Event 4769 showed **AES-256 (`0x12`)**, success `0x0`.
- **Disposition:** scoped legacy-encryption hardening validation, **not** evidence of a Kerberoasting attack or compromise. Local client address `::1`.
- **Tooling:** Windows Security Event Logs, Active Directory PowerShell, and `klist`; **no active Splunk access** (earlier trial expired).

**[Read the complete Kerberos investigation report](reports/IR-002-kerberos-rc4-aes256-hardening.md)** · [Command reference](commands/kerberos-command-reference.md) · [Detection engineering and MITRE mapping](docs/kerberos-detection-engineering.md) · [Evidence index (11–23)](docs/kerberos-evidence-index.md) · [RC4 investigation screenshot 22](screenshots/22-Kerberos-RC4-Investigation.png) · [AES-256 verification screenshot 23](screenshots/23-Kerberos-AES256-Final-Verification.png)

The Kerberos evidence sequence spans screenshots 11–23; screenshots 24–26 cover DC02 failed authentication triage. Subsequent evidence covers SMB packet analysis (28–31), DC02 firewall validation (32–35), and privileged group changes (36–38). Screenshots 32–38 are verified as uploaded and linked from their reports. See the full [screenshots directory](screenshots/).

## IR-003 — DC02 SMB Authentication Failure Investigation

**Completed October 18, 2026.** Investigated four controlled failed network logons on **DC02** originating from Kali (`192.168.56.105`) against `LAB\\socuser`. Windows Event ID **4625** recorded Logon Type **3**, status `0xC000006D`, substatus `0xC000006A` (incorrect password), and MSV1_0 authentication-package information. The four events were logged between **02:42:55 and 02:47:08 AM**. This is a controlled lab simulation, **not** evidence of brute force or compromise.

**[Read the IR-003 incident report](reports/IR-003-SMB-Authentication-Failure.md)** · [Study notes & active recall](docs/IR-003-Study-Notes.md) · [Interview questions & scenarios](docs/IR-003-Interview-Review.md) · [Screenshot 24: failed login](screenshots/24-SMB-Failed-Logon-4625-Kali-to-DC02.png) · [Screenshot 25: timeline](screenshots/25-Failed-Logon-Event-Timeline.png) · [Screenshot 26: authentication details](screenshots/26-SMB-Authentication-Protocol-4625.png)

## IR-004 — SMB2 and NTLMSSP Packet-Level Investigation

**Completed October 2026.** Analyzed authorized authentication from Kali `192.168.56.105` to DC02 `192.168.56.101` using Wireshark. Documented TCP packets **10–12** (handshake), SMB2 packet **23** (`STATUS_LOGON_FAILURE`), SMB2 packet **41** (`STATUS_SUCCESS`), and NTLMSSP AUTH packet **39** (domain `LAB`, account `socuser`).

**Security interpretation:** A successful SMB2 session setup and share-name listing do **not** prove file access, lateral movement, or compromise. Detection guidance covers Windows Events 4625/4624 and evidence-based correlation. The raw PCAP is intentionally private because it may contain credential-derived NTLM responses and session-key material. Screenshot 27 was an empty preliminary capture and is omitted; screenshot 31 requires redaction before public publication.

**[Read the IR-004 investigation and visual evidence](reports/IR-004-SMB-NTLM-Network-Forensics.md)**

## Engineering Takeaways

1. **Reconnaissance is not exploitation:** host discovery and open ports establish an attack surface, not a compromise.
2. **Validate controls, including positive findings:** DC02 required SMB signing.
3. **Treat identity data carefully:** privileged group membership needs business context before calling it a finding.
4. **Correlate both sides:** Kali's authentication failure and CLIENT01's 4625 event support one investigation narrative.
5. **Verify remediation cautiously:** `filtered` is an observed network state, not a complete firewall policy audit.

## Scope and Limitations

All activity shown was performed against controlled lab hosts. Screenshots are the original evidence; raw Nmap/LDAP output files, a complete Kali packet capture, and firewall-rule exports are not included. No vulnerability exploitation, credential compromise, lateral movement, or production incident is asserted.

**Related projects:** [Windows SOC Detection & Threat Hunting](https://github.com/kmon28/Windows-SOC-Detection-Lab) · [Network Traffic Analysis & Active Directory Investigation](https://github.com/kmon28/Network-Traffic-Analysis-Lab)

- [IR-011 — PowerShell Account Discovery Detection and False-Positive Validation](reports/IR-011-PowerShell-Account-Discovery-Detection.md) — Sysmon Event 1, process ancestry, custom PowerShell detection, positive/negative control; [detection script](scripts/IR011-Detect-AccountDiscovery.ps1).


## IR-012 — SSH Authentication Failure Detection

**Completed November 5, 2026.** Developed a Python regex detector for controlled SSH authentication logs and validated both positive and benign test cases. The failed-authentication sample contained **5 lines and 4 matching lines**; the clean sample contained **2 lines and 0 matches**. Matches represent log lines, not unique login attempts; the localhost simulation is not evidence of a real intrusion.

**[IR-012 investigation report](reports/IR-012-SSH-Authentication-Detection.md)** · [Python detector](scripts/ssh_detector.py) · [Failed-authentication evidence](screenshots/64-IR012-SSH-Failed-Authentication-Evidence.png) · [Timeline](screenshots/65-IR012-SSH-Authentication-Timeline.png) · [Positive test](screenshots/66-IR012-SSH-Authentication-Detection.png) · [Clean-log validation](screenshots/67-IR012-Clean-Log-Validation.png)


## IR-013 — Linux Systemd Persistence Detection and Response

**Completed November 2026.** In an isolated Kali Linux lab, created a harmless systemd service (`ir013-agent.service`) to model the persistence mechanism described in MITRE ATT&CK **T1543.002**. Compared saved service inventories before and after installation, examined the unit configuration and execution timeline, recorded a SHA-256 hash, and ran a Python set-difference detector that flagged the new service. Disabled and removed the simulated service and verified containment. This is a controlled simulation, not a real intrusion; the detector compares snapshots rather than monitoring continuously.

**[Read the illustrated IR-013 incident report](reports/IR-013-Linux-Systemd-Persistence-Investigation.md)** — screenshots render directly beneath the analysis.

**Evidence (verified files):** [01 — Service baseline comparison](screenshots/IR013_01_Service_Baseline_Comparison.png) · [02 — Systemd persistence](screenshots/IR013_02_Systemd_Service_Persistence.png) · [03 — SHA-256](screenshots/IR013_03_Agent_SHA256_Evidence.png) · [04 — Execution timeline](screenshots/IR013_04_Agent_Execution_Timeline.png) · [06 — Containment verification](screenshots/IR013_06_Containment_Verification.png) · [Browse remaining IR-013 images](screenshots/).

**Portfolio note:** The IR-013 screenshots are uploaded in the shared `screenshots/` directory. An illustrated incident report is now published. The original locally prepared Python detector, raw inventory files, and longer report have not yet been verified as uploaded; links to those source artifacts are intentionally omitted.

## IR-016 — Windows Endpoint Execution and File Identity Investigation

**Completed November 17, 2026.** Investigated controlled encoded PowerShell execution and a renamed Notepad executable on CLIENT01. Correlated Sysmon Events 1 and 11, verified SHA-256 and Authenticode, reconstructed the incident timeline and exported evidence locally. No matching Event 4104, network or termination records were recovered for the respective searches; this was a benign authorized simulation.

**[Read the illustrated IR-016 incident report](reports/IR-016-Windows-Endpoint-Execution-Investigation.md)** · [Incident timeline](screenshots/IR016-10-Incident-Timeline.png) · [Evidence export](screenshots/IR016-11-Evidence-Export.png)

## IR-017 — Windows Malware Detection, Remediation and PowerShell Threat Hunting

Investigated two independent authorized exercises on CLIENT01: Defender EICAR detection and reported successful quarantine, and retrospective encoded PowerShell analysis. Correlated Sysmon process and file events by ProcessGuid, assessed missing telemetry, reconstructed two timelines and verified exported evidence hashes across sessions. No live malware or actual compromise established.

**[Read the illustrated IR-017 incident report](reports/IR-017-Windows-Malware-Detection-and-PowerShell-Threat-Hunting.md)** · [Remediation confirmation](screenshots/IR017-21-Defender-Remediation-Confirmation.png) · [Decoded command](screenshots/IR017-13-Decoded-PowerShell-Command.png) · [Final integrity verification](screenshots/IR017-23-Final-Evidence-Integrity-Verification.png)

## IR-019 — Windows Sysmon Detection Engineering

Identified a file-creation telemetry gap on CLIENT01, preserved the original policy, deployed a scoped enhancement, correlated Events 1, 11 and 16, and verified positive/negative controls and packaged evidence hashes. Controlled lab exercise; no actual compromise established.

**[Illustrated investigation report](reports/IR-019-Sysmon-Detection-Engineering.md)** · [PowerShell reference](commands/IR-019-Sysmon-validation.md) · [Detection proof](screenshots/IR019-5-Post-Deployment-Detection-Success.png) · [Archive integrity](screenshots/IR019-8-Package-Evidence-Integrity-Verified.png)


## IR-020 — Windows Multi-Stage Incident Response

Completed November 29, 2026. Investigated execution, account discovery, disabled scheduled-task persistence and configuration drift on CLIENT01. Compared 226 baseline tasks, preserved raw Task Scheduler EVTX, verified simulation removal and seven SHA-256 evidence matches. Authorized simulation; no actual compromise established.

**[Illustrated investigation report](reports/IR-020-Windows-Multi-Stage-Incident-Response.md)** — 12 embedded evidence figures, UTC timeline, ATT&CK mapping and limitations.
