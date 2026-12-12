# 🔷 Lab 28: Endpoint DLP Incident Investigation & Forensics

> ## 🔎 Investigating Data Exfiltration Attempts Using Activity Explorer, Alerts, and Endpoint DLP Telemetry

---

# 🎯 Executive Summary

Deploying Endpoint Data Loss Prevention (DLP) controls is only the first step in protecting sensitive information. A mature Data Security Operations program requires the ability to investigate incidents, analyze user behavior, understand policy violations, identify data exfiltration attempts, and support forensic investigations.

Microsoft Purview provides multiple investigative capabilities including:

✅ Activity Explorer

✅ DLP Alerts

✅ Alert Policies

✅ Endpoint Activity Tracking

✅ User Activity Investigation

✅ Audit Logs

✅ Microsoft Defender Correlation

✅ Insider Risk Integration

These tools allow security analysts to understand:

- Who performed an action
- What data was involved
- Which policy triggered
- What action was attempted
- Whether the action was blocked or allowed
- Which device was involved
- When the incident occurred

In this lab, you will investigate Endpoint DLP incidents using Microsoft Purview Activity Explorer and Alerts, perform root-cause analysis, validate enforcement actions, document findings, and build a security investigation workflow aligned with enterprise SOC operations.

This lab closely resembles real-world Data Security Operations Center (DSOC) investigations, Insider Risk investigations, and compliance incident response processes.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Endpoint DLP Investigations

✅ Use Activity Explorer Effectively

✅ Analyze DLP Alerts

✅ Investigate User Activities

✅ Correlate Endpoint Events

✅ Review Data Exfiltration Attempts

✅ Understand Incident Context

✅ Identify High-Risk Users

✅ Validate Policy Enforcement

✅ Create Investigation Reports

✅ Support Insider Risk Programs

✅ Build Data Security Operations Skills

---

# 🏢 Business Scenario

Contoso Financial Services recently enforced Endpoint DLP policies to block:

- USB Copying
- Printing
- Screen Capture
- Browser Uploads

The security team receives multiple Endpoint DLP alerts indicating attempted transfers of sensitive information.

Examples include:

| User Action | Status |
|------------|---------|
| Credit Card Data copied to USB | Blocked |
| Executive Report Printed | Blocked |
| Source Code Uploaded via Browser | Blocked |
| Sensitive Content Captured | Blocked |
| Financial Data Copied | Warning Issued |

The Chief Information Security Officer (CISO) requires a formal investigation process to ensure all Data Loss Prevention events are reviewed and properly documented.

As a Security Operations Analyst, your responsibility is to investigate Endpoint DLP incidents and produce a forensic findings report.

---

# 🏗️ Endpoint DLP Investigation Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Action]

--> B[Endpoint DLP]

B --> C[Policy Match]

C --> D[Activity Explorer]

C --> E[DLP Alert]

D --> F[Investigation]

E --> F

F --> G[Incident Analysis]

G --> H[Evidence Collection]

H --> I[Investigation Report]

I --> J[Remediation Actions]
```

---

# 🔍 Understanding Activity Explorer

## What is Activity Explorer?

Activity Explorer provides detailed visibility into:

- DLP Policy Matches
- Sensitive Information Detection
- Endpoint Activities
- User Actions
- Device Information
- Policy Enforcement Results

It acts as the primary investigation tool for Microsoft Purview Data Security Operations.

---

# 📊 Common Endpoint DLP Investigations

| Incident Type | Investigation Source |
|---------------|---------------------|
| USB Copy Attempt | Activity Explorer |
| Screen Capture | Activity Explorer |
| Browser Upload | Activity Explorer |
| Printing Attempt | Activity Explorer |
| Sensitive File Sharing | DLP Alert |
| Policy Override | DLP Alert |

---

# 🛡️ Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[DLP Alert Generated]

--> B[Review Alert]

--> C[Review Activity Explorer]

--> D[Identify User]

--> E[Identify File]

--> F[Determine Risk]

--> G[Collect Evidence]

--> H[Document Findings]

--> I[Escalate if Required]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Compliance
- Microsoft Purview DLP
- Microsoft Defender for Endpoint P2

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Compliance Administrator | Required |
| Security Administrator | Recommended |
| Global Administrator | Optional |
| Insider Risk Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Activity Explorer

✅ Endpoint DLP

✅ Audit Logging

✅ Microsoft Defender for Endpoint

✅ Microsoft Entra ID

---

## Required Labs Completed

✅ Lab 25 – Endpoint DLP Fundamentals

✅ Lab 26 – Endpoint DLP Advanced Controls

✅ Lab 27 – Endpoint DLP for Windows

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Generate Endpoint DLP Events |
| Task 2 | Review Activity Explorer |
| Task 3 | Investigate USB Copy Attempt |
| Task 4 | Investigate Browser Upload Attempt |
| Task 5 | Investigate Print Violation |
| Task 6 | Review DLP Alerts |
| Task 7 | Correlate User Activity |
| Task 8 | Collect Investigation Evidence |
| Task 9 | Perform Risk Assessment |
| Task 10 | Create Investigation Report |

---

# 🛠️ Task 1 – Generate Endpoint DLP Events

Perform test activities:

✅ USB Copy Attempt

✅ Browser Upload

✅ Print Attempt

✅ Clipboard Copy

---

Use files from previous labs:

```text
FinancialData.xlsx

ExecutiveReport.docx

HealthcareRecords.docx

CustomerPII.xlsx
```

---

## Expected Outcome

Endpoint events generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-TestEventsGenerated.png
```

---

# 🛠️ Task 2 – Review Activity Explorer

Navigate:

```text
Microsoft Purview

Data Loss Prevention
 └── Activity Explorer
```

---

Apply Filters:

```text
Endpoint DLP Activities

Last 24 Hours
```

---

Review:

✅ User

✅ Device

✅ Policy

✅ Sensitive Information Type

✅ Enforcement Result

---

## Expected Outcome

Endpoint activities visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-ActivityExplorerOverview.png
```

---

# 🛠️ Task 3 – Investigate USB Copy Attempt

Filter:

```text
Activity Type:
Copy To Removable Media
```

---

Review:

```text
User

Device

Timestamp

File Name

Policy Action
```

---

Determine:

```text
Blocked?

Allowed?

Override Used?
```

---

## Expected Outcome

USB event investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-USBInvestigation.png
```

---

# 🛠️ Task 4 – Investigate Browser Upload Attempt

Filter:

```text
Upload To Cloud Service
```

---

Review:

✅ Browser Used

✅ URL Category

✅ User

✅ Sensitive Data Detected

---

## Expected Outcome

Upload investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-BrowserInvestigation.png
```

---

# 🛠️ Task 5 – Investigate Print Violation

Filter:

```text
Print Activity
```

---

Review:

✅ File

✅ User

✅ Printer

✅ Policy Match

✅ Enforcement Result

---

## Expected Outcome

Print activity analyzed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-PrintInvestigation.png
```

---

# 🛠️ Task 6 – Review DLP Alerts

Navigate:

```text
Microsoft Purview

Data Loss Prevention
 └── Alerts
```

---

Review:

```text
Severity

Affected User

Incident Type

Policy Triggered
```

---

## Expected Outcome

Active DLP alerts identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-DLPAlerts.png
```

---

# 🛠️ Task 7 – Correlate User Activities

Review:

```text
Activity Explorer

Audit Logs

Defender Events
```

---

Determine:

✅ Repeated Violations

✅ Device Risk

✅ User Risk Indicators

---

## Expected Outcome

Activity timeline developed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-ActivityCorrelation.png
```

---

# 🛠️ Task 8 – Collect Investigation Evidence

Document:

| Evidence Type | Source |
|--------------|---------|
| DLP Match | Activity Explorer |
| Alert | DLP |
| Device Information | Defender |
| User Activity | Audit Logs |

---

## Expected Outcome

Investigation evidence collected.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-EvidenceCollection.png
```

---

# 🛠️ Task 9 – Perform Risk Assessment

Categorize:

| Activity | Risk |
|-----------|-------|
| USB Copy | High |
| Browser Upload | Critical |
| Print Attempt | Medium |
| Clipboard Copy | Medium |

---

## Expected Outcome

Risk scoring completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RiskAssessment.png
```

---

# 🛠️ Task 10 – Create Investigation Report

Document:

### Incident Summary

```text
User:
Device:
Action:
Policy:
Result:
```

---

### Findings

✅ Policy Triggered

✅ User Identified

✅ Device Identified

✅ Enforcement Successful

---

### Recommendation

✅ Increase Monitoring

✅ Review User Behavior

✅ Escalate if Required

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-InvestigationReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Review Windows Security Events

```powershell
Get-WinEvent `
-LogName Security `
-MaxEvents 200
```

---

## Review Defender Health

```powershell
Get-MpComputerStatus
```

---

## Device Information

```powershell
Get-ComputerInfo
```

---

## Review Removable Media Activity

```powershell
Get-Volume |
Where-Object {
$_.DriveType -eq 'Removable'
}
```

---

## Review Connected Devices

```powershell
Get-PnpDevice
```

---

## Export Endpoint Information

```powershell
Get-ComputerInfo |
Export-Csv .\EndpointEvidence.csv `
-NoTypeInformation
```

---

## Export Defender Health

```powershell
Get-MpComputerStatus |
Export-Csv .\DefenderEvidence.csv `
-NoTypeInformation
```

---

## Review Security Alerts

```powershell
Get-WinEvent `
-LogName System `
-MaxEvents 100
```

---

## Export Event Logs

```powershell
Get-WinEvent `
-LogName Security `
-MaxEvents 500 |
Export-Csv .\SecurityEvents.csv `
-NoTypeInformation
```

---

# 📊 Endpoint DLP Investigation Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[DLP Alert]

--> B[Activity Explorer]

--> C[Investigation]

--> D[Evidence Collection]

--> E[Risk Assessment]

--> F[Incident Report]

--> G[Remediation]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Endpoint Lab

Continue using previous endpoint workloads.

---

## ✅ Generate Simulated Incidents

Avoid production datasets.

---

## ✅ Use Existing Test Files

Reuse:

- Financial Files
- PII Files
- PHI Files
- Executive Reports

---

## ✅ One Device is Sufficient

Single endpoint supports learning objectives.

---

## ✅ Use Developer Tenant

Avoid production licenses.

---

# 🔐 Security Best Practices

## Investigate Repeated Violations

Baseline unusual behavior.

---

## Correlate Multiple Data Sources

Never rely on a single event.

---

## Retain Evidence Securely

Store reports securely.

---

## Use Risk-Based Escalation

Prioritize critical actions.

---

## Integrate with Insider Risk Management

Improve user-centric investigations.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Endpoint Events Generated | ✅ |
| Activity Explorer Reviewed | ✅ |
| USB Investigation Completed | ✅ |
| Browser Upload Investigated | ✅ |
| Print Activity Analyzed | ✅ |
| Alerts Reviewed | ✅ |
| Evidence Collected | ✅ |
| Investigation Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Activity Explorer?
2. What information is available in Endpoint DLP investigations?
3. Why are DLP alerts important?
4. How does Activity Explorer support forensic analysis?
5. What evidence should be collected during an investigation?
6. Why should user activities be correlated?
7. How does Endpoint DLP complement Insider Risk Management?

---

# 📚 Further Learning Resources

## Microsoft Purview Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Data Loss Prevention Alerts

```text
https://learn.microsoft.com/purview/dlp-alerts-get-started
```

---

## Microsoft Defender for Endpoint

```text
https://learn.microsoft.com/defender-endpoint/
```

---

## Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Endpoint DLP Investigation Process Established

✅ Activity Explorer Mastered

✅ DLP Alerts Reviewed

✅ Evidence Collection Validated

✅ Risk Assessment Conducted

✅ Investigation Report Created

✅ Security Operations Workflow Practiced

✅ Ready for Lab 29 – Insider Risk Management Fundamentals

---

# 🎓 Key Takeaway

Endpoint DLP is most effective when paired with strong investigative capabilities. Microsoft Purview Activity Explorer and DLP Alerts provide security teams with the visibility needed to understand data movement, identify policy violations, investigate risky behaviors, and strengthen organizational data protection programs. These capabilities form the foundation of modern Data Security Operations (DSecOps), Insider Risk Management, and Zero Trust data governance initiatives.
