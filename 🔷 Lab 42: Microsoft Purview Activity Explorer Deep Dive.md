# 🔷 Lab 42: Microsoft Purview Activity Explorer Deep Dive

> ## 📊 Investigating DLP Events, Sensitivity Labels, and User Activities Using Microsoft Purview Activity Explorer

---

# 🎯 Executive Summary

Organizations deploy Microsoft Purview solutions such as:

✅ Information Protection

✅ Sensitivity Labels

✅ Data Loss Prevention (DLP)

✅ Insider Risk Management

✅ Endpoint DLP

✅ Records Management

However, security and compliance teams need a centralized view to understand:

- Who accessed sensitive data?
- Which DLP policies were triggered?
- Which labels were applied?
- What user actions occurred?
- Which files contain sensitive information?
- Where potential compliance violations occurred?

Microsoft Purview Activity Explorer provides a single-pane-of-glass investigation experience that enables Compliance Administrators, Security Analysts, Data Protection Officers, and SOC teams to visualize and investigate information protection and data security events across Microsoft 365.

In this lab, you will perform an in-depth investigation using Activity Explorer by analyzing DLP events, Sensitivity Label activities, user actions, endpoint activities, and information protection telemetry.

This lab closely mirrors real-world activities performed by:

- SOC Analysts
- Security Architects
- Compliance Investigators
- Insider Risk Teams
- Microsoft Purview Administrators
- Data Protection Officers

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Activity Explorer Architecture

✅ Investigate DLP Activities

✅ Analyze Sensitivity Label Events

✅ Investigate User Activities

✅ Correlate Data Protection Events

✅ Analyze Risk Signals

✅ Review Information Protection Activities

✅ Identify Suspicious User Behavior

✅ Support Insider Risk Investigations

✅ Build Investigation Timelines

✅ Improve Data Governance Visibility

✅ Support Regulatory Reporting

---

# 🏢 Business Scenario

Contoso Financial Services has implemented:

| Solution | Status |
|-----------|--------|
| Sensitivity Labels | Active |
| DLP Policies | Active |
| Endpoint DLP | Active |
| Insider Risk | Active |
| Communication Compliance | Active |
| Records Management | Active |

The Compliance Team needs visibility into:

✅ Sensitive Data Access

✅ DLP Violations

✅ Label Changes

✅ Endpoint Activities

✅ Data Exfiltration Attempts

✅ User Behavior Patterns

Management requires a centralized investigation capability to support audits, compliance reviews, and security investigations.

As the Microsoft Purview Administrator, your responsibility is to investigate activity data and validate Data Security Operations workflows.

---

# 🏗️ Activity Explorer Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview]

--> B[Sensitivity Labels]

A --> C[DLP Policies]

A --> D[Endpoint DLP]

A --> E[Insider Risk]

A --> F[Content Explorer]

B --> G[Activity Explorer]

C --> G

D --> G

E --> G

F --> G

G --> H[Investigation]

H --> I[Compliance Reporting]
```

---

# 🔍 Understanding Activity Explorer

## What is Activity Explorer?

Activity Explorer is an investigative dashboard within Microsoft Purview that provides visibility into:

✅ Data Classification Events

✅ DLP Matches

✅ Sensitivity Labels

✅ Endpoint Activities

✅ User Actions

✅ File Interactions

✅ Insider Risk Signals

✅ Information Protection Events

---

# 📊 Common Events Available

| Activity Type | Example |
|---------------|---------|
| Label Applied | Confidential Label Applied |
| Label Removed | User Removes Label |
| DLP Match | Credit Card Data Detected |
| Endpoint Activity | USB Copy Attempt |
| File Access | Sensitive Document Opened |
| Policy Override | DLP Override |
| File Sharing | External Sharing Event |

---

# 🛡️ Activity Explorer Investigation Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Activity]

--> B[Microsoft Purview Event]

--> C[Activity Explorer]

--> D[Investigation]

--> E[Evidence Collection]

--> F[Timeline Analysis]

--> G[Compliance Reporting]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Information Protection
- Microsoft Purview Compliance Suite
- Microsoft 365 E5 Compliance

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Information Protection Administrator | Required |
| Security Administrator | Recommended |
| Insider Risk Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Activity Explorer

✅ Information Protection

✅ DLP

✅ Endpoint DLP

✅ Audit Logging

✅ Microsoft Entra ID

✅ Insider Risk Management

---

## Recommended Previous Labs

✅ Lab 18 – Sensitivity Labels

✅ Lab 22 – Financial DLP

✅ Lab 25 – Endpoint DLP

✅ Lab 34 – Insider Risk Foundation

✅ Lab 40 – Microsoft Purview Audit

✅ Lab 41 – Content Search

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Generate Purview Activities |
| Task 2 | Open Activity Explorer |
| Task 3 | Review DLP Activities |
| Task 4 | Review Label Activities |
| Task 5 | Investigate User Activities |
| Task 6 | Analyze Endpoint Events |
| Task 7 | Correlate Information Protection Events |
| Task 8 | Build Investigation Timeline |
| Task 9 | Export Investigation Evidence |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Generate Activity Events

Perform:

✅ Apply Sensitivity Labels

✅ Remove Labels

✅ Trigger DLP Policies

✅ Copy Files to USB

✅ Download SharePoint Files

✅ Access Sensitive Content

---

Files:

```text
FinancialReport.xlsx

CustomerPII.csv

HIPAARecords.docx

ExecutiveStrategy.pptx
```

---

## Expected Outcome

Activity telemetry generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-GeneratedActivities.png
```

---

# 🛠️ Task 2 – Open Activity Explorer

Navigate:

```text
Microsoft Purview
 └── Data Classification
      └── Activity Explorer
```

---

Review:

✅ Dashboard

✅ Filters

✅ Activity Types

✅ Workloads

---

## Expected Outcome

Activity Explorer accessible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-ActivityExplorerDashboard.png
```

---

# 🛠️ Task 3 – Review DLP Activities

Apply Filter:

```text
DLP Activities
```

---

Review:

✅ Policy Matches

✅ DLP Violations

✅ Sensitive Information Types

✅ User Actions

---

## Expected Outcome

DLP activities identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-DLPActivities.png
```

---

# 🛠️ Task 4 – Review Label Activities

Review:

```text
Label Applied

Label Changed

Label Removed
```

---

Analyze:

✅ Label Name

✅ User

✅ File

✅ Timestamp

---

## Expected Outcome

Label activity visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-LabelActivities.png
```

---

# 🛠️ Task 5 – Investigate User Activities

Filter:

```text
Specific User
```

---

Review:

✅ Access Events

✅ File Actions

✅ Label Activity

✅ DLP Activity

---

## Expected Outcome

User timeline established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-UserActivities.png
```

---

# 🛠️ Task 6 – Analyze Endpoint Events

Filter:

```text
Endpoint DLP
```

---

Review:

✅ USB Activity

✅ Browser Uploads

✅ Clipboard Operations

✅ Printing Attempts

---

## Expected Outcome

Endpoint telemetry identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-EndpointEvents.png
```

---

# 🛠️ Task 7 – Correlate Information Protection Events

Review:

✅ Sensitivity Labels

✅ DLP Matches

✅ Endpoint Events

✅ Insider Risk Signals

---

Document:

```text
Correlated Evidence
```

---

## Expected Outcome

Cross-solution investigation performed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-Correlation.png
```

---

# 🛠️ Task 8 – Build Investigation Timeline

Document:

✅ File Access

✅ Label Changes

✅ DLP Matches

✅ Endpoint Events

✅ User Actions

---

## Expected Outcome

Activity chronology created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-InvestigationTimeline.png
```

---

# 🛠️ Task 9 – Export Investigation Evidence

Export:

```text
Activity Data
```

---

Include:

✅ Event Details

✅ Users

✅ Workloads

✅ Policies

---

## Expected Outcome

Evidence exported.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ExportResults.png
```

---

# 🛠️ Task 10 – Create Findings Report

Document:

| Investigation Area | Result |
|-------------------|---------|
| DLP Review | Complete |
| Label Analysis | Complete |
| User Activity | Complete |
| Endpoint Review | Complete |
| Evidence Export | Complete |

---

## Compliance Outcome

✅ Activity Explorer Operational

✅ Data Protection Visibility Validated

✅ Investigation Workflow Confirmed

✅ Compliance Monitoring Improved

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Activity Explorer is a Microsoft Purview portal-based capability. PowerShell is commonly used for supporting evidence collection, audit analysis, and information protection validation.

## Install Required Modules

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser

Install-Module Microsoft.Graph -Scope CurrentUser
```

---

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,Directory.Read.All
```

---

## Verify Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Search Audit Events

```powershell
Search-UnifiedAuditLog `
-StartDate (Get-Date).AddDays(-7) `
-EndDate (Get-Date)
```

---

## Review Sensitivity Labels

```powershell
Get-Label
```

---

## Review Retention Labels

```powershell
Get-ComplianceTag
```

---

## Export Audit Events

```powershell
Search-UnifiedAuditLog `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date) `
-ResultSize 5000 |
Export-Csv .\ActivityEvents.csv `
-NoTypeInformation
```

---

## Export Users

```powershell
Get-MgUser -All |
Export-Csv .\Users.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Activity Explorer Investigation Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Activity]

--> B[Purview Event]

--> C[Activity Explorer]

--> D[DLP Events]

--> E[Label Activity]

--> F[Endpoint Events]

D --> G[Correlation]

E --> G

F --> G

G --> H[Investigation Report]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Lab Activities

Generate events using prior DLP and Insider Risk labs.

---

## ✅ Avoid Large Exports

Use targeted filters.

---

## ✅ Use Pilot Users

Reduce investigation volume.

---

## ✅ Single Developer Tenant

Reuse lab environment.

---

## ✅ Reuse Existing Policies

Avoid duplicate DLP and Information Protection configurations.

---

# 🔐 Security Best Practices

## Review High-Risk Activities Daily

Prioritize DLP and Endpoint events.

---

## Correlate Multiple Signals

Combine Audit, Activity Explorer, DLP, and Insider Risk.

---

## Secure Exported Evidence

Treat as sensitive investigation data.

---

## Monitor Label Changes

Detect unauthorized classification modifications.

---

## Validate DLP Policy Effectiveness

Use Activity Explorer as a tuning tool.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Activity Explorer Accessed | ✅ |
| DLP Review Completed | ✅ |
| Label Activities Investigated | ✅ |
| User Activities Reviewed | ✅ |
| Endpoint Activities Reviewed | ✅ |
| Correlation Performed | ✅ |
| Evidence Exported | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Activity Explorer?
2. How does Activity Explorer differ from Audit Search?
3. Which activities can be investigated through Activity Explorer?
4. Why are Sensitivity Label events important?
5. How does Activity Explorer support Insider Risk investigations?
6. Why should DLP activities be monitored regularly?
7. How can organizations use Activity Explorer to improve Data Security posture?

---

# 📚 Further Learning Resources

## Microsoft Purview Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Microsoft Purview Data Classification

```text
https://learn.microsoft.com/purview/data-classification
```

---

## Microsoft Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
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

✅ Activity Explorer Deep Dive Completed

✅ DLP Activities Investigated

✅ Label Activities Analyzed

✅ User Activities Correlated

✅ Endpoint Events Reviewed

✅ Investigation Timeline Built

✅ Evidence Exported

✅ Data Protection Visibility Enhanced

✅ Ready for Lab 43 – Microsoft Purview Information Protection Analytics & Executive Reporting

---

# 🎓 Key Takeaway

Microsoft Purview Activity Explorer serves as one of the most valuable investigation and visibility tools within the Microsoft Data Security ecosystem. By consolidating DLP events, Sensitivity Label activities, Endpoint DLP telemetry, and user actions into a single investigative interface, Activity Explorer enables security, compliance, and governance teams to rapidly identify risks, validate policy effectiveness, investigate potential incidents, and strengthen enterprise-wide data protection strategies.
