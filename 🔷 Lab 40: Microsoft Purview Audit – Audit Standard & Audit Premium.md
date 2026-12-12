# 🔷 Lab 40: Microsoft Purview Audit – Audit Standard & Audit Premium

> ## 🔍 Mastering Audit Logging, Investigation, and Compliance Forensics Across Microsoft 365 Using Microsoft Purview Audit

---

# 🎯 Executive Summary

Every action performed in Microsoft 365 leaves a digital footprint. Whether a user accesses a sensitive file, an administrator changes a policy, a mailbox rule is created, or a file is downloaded from SharePoint Online, these activities are captured as audit events.

Microsoft Purview Audit provides organizations with centralized visibility into activities occurring across:

✅ Microsoft 365

✅ Microsoft Entra ID

✅ Exchange Online

✅ SharePoint Online

✅ OneDrive for Business

✅ Microsoft Teams

✅ Microsoft Purview

✅ Microsoft Defender

✅ Copilot Activities

Audit logging serves as the foundation for:

- Security Investigations
- Compliance Monitoring
- Insider Risk Investigations
- Incident Response
- Regulatory Audits
- Forensic Analysis
- Zero Trust Validation

In this lab, you will configure, validate, and investigate activities using Microsoft Purview Audit Standard and Audit Premium capabilities while learning how organizations conduct enterprise-scale investigations and compliance reporting.

This lab serves as the foundational audit and forensics module for Microsoft Purview Compliance, Insider Risk, eDiscovery, DLP, and Security Operations workflows.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Audit

✅ Understand Audit Standard vs Audit Premium

✅ Enable and Validate Audit Logging

✅ Search Audit Records

✅ Investigate User Activities

✅ Analyze Administrative Actions

✅ Track File Activities

✅ Investigate Access Events

✅ Export Audit Evidence

✅ Support Compliance Audits

✅ Support Security Incident Investigations

✅ Build Forensic Investigation Skills

---

# 🏢 Business Scenario

Contoso Financial Services recently deployed:

- Microsoft Purview Information Protection
- Data Loss Prevention
- Insider Risk Management
- Records Management
- Communication Compliance

The Compliance Office requires centralized visibility into user, administrator, and workload activities.

Examples of audit requirements include:

| Activity Type | Investigation Need |
|---------------|-------------------|
| File Download | Data Exposure |
| Email Access | Compliance Review |
| Teams Activity | Communication Audit |
| Admin Configuration Change | Security Review |
| DLP Policy Changes | Governance Validation |
| Insider Risk Events | Investigation Evidence |

The Compliance Team needs a repeatable audit process capable of supporting both routine reviews and major security investigations.

As the Compliance Administrator, your responsibility is to deploy and validate Microsoft Purview Audit capabilities.

---

# 🏗️ Microsoft Purview Audit Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft 365 Activities]

--> B[Exchange Online]

A --> C[SharePoint Online]

A --> D[OneDrive]

A --> E[Teams]

A --> F[Microsoft Entra ID]

A --> G[Microsoft Purview]

B --> H[Microsoft Purview Audit]

C --> H

D --> H

E --> H

F --> H

G --> H

H --> I[Audit Search]

I --> J[Investigation]

J --> K[Compliance Reporting]
```

---

# 🔍 Understanding Microsoft Purview Audit

## What is Microsoft Purview Audit?

Microsoft Purview Audit provides searchable records of activities performed across Microsoft 365 services.

Audit records answer:

✅ Who performed the action?

✅ What action occurred?

✅ When did it occur?

✅ Which object was affected?

✅ From which device or location?

✅ Was it successful?

---

# 📊 Audit Standard vs Audit Premium

| Feature | Audit Standard | Audit Premium |
|----------|---------------|---------------|
| Audit Search | ✅ | ✅ |
| Core Audit Events | ✅ | ✅ |
| Long-Term Retention | ❌ | ✅ |
| Intelligent Insights | ❌ | ✅ |
| High Value Events | Limited | Enhanced |
| Investigative Features | Basic | Advanced |
| Detailed Forensics | Limited | Enhanced |
| Insider Risk Integration | Basic | Advanced |

---

# 🛡️ Audit Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Activity]

--> B[Audit Event]

--> C[Audit Search]

--> D[Evidence Collection]

--> E[Analysis]

--> F[Investigation]

--> G[Case Management]
```

---

# ✅ Prerequisites

## Licensing Requirements

### Audit Standard

Included with:

- Microsoft 365 E3
- Microsoft 365 E5
- Microsoft 365 Business Premium

---

### Audit Premium

Requires:

- Microsoft 365 E5
- Microsoft Purview Audit Premium
- Microsoft Purview Compliance Suite

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Audit Reader | Recommended |
| Insider Risk Administrator | Recommended |
| Security Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Audit Logging

✅ Exchange Online

✅ SharePoint Online

✅ OneDrive

✅ Microsoft Teams

✅ Microsoft Entra ID

✅ Activity Explorer

---

## Recommended Previous Labs

✅ Labs 01 – 39

✅ Insider Risk Labs

✅ Endpoint DLP Labs

✅ Records Management Labs

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Verify Audit Logging |
| Task 2 | Review Audit Standard |
| Task 3 | Review Audit Premium |
| Task 4 | Generate User Activities |
| Task 5 | Search Audit Logs |
| Task 6 | Investigate File Activities |
| Task 7 | Investigate Administrative Activities |
| Task 8 | Export Audit Results |
| Task 9 | Build Investigation Timeline |
| Task 10 | Create Audit Findings Report |

---

# 🛠️ Task 1 – Verify Audit Logging

Navigate:

```text
Microsoft Purview

Audit
```

---

Verify:

✅ Audit Enabled

✅ Search Available

✅ Historical Events Present

---

## Expected Outcome

Audit environment operational.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-AuditOverview.png
```

---

# 🛠️ Task 2 – Review Audit Standard Capabilities

Review:

```text
Audit Search

Core Activity Events

Compliance Auditing
```

---

Investigate:

✅ User Activity

✅ File Access

✅ Sign-In Activity

---

## Expected Outcome

Audit Standard features understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-AuditStandard.png
```

---

# 🛠️ Task 3 – Review Audit Premium Features

Review:

✅ Extended Retention

✅ Intelligent Investigations

✅ High Value Events

✅ Insider Risk Integration

✅ Advanced Forensics

---

## Expected Outcome

Audit Premium capabilities understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-AuditPremium.png
```

---

# 🛠️ Task 4 – Generate Audit Events

Perform:

✅ File Upload

✅ File Download

✅ Teams Message

✅ SharePoint Access

✅ OneDrive Activity

✅ Administrative Change

---

## Expected Outcome

New audit events generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-AuditEventsGenerated.png
```

---

# 🛠️ Task 5 – Search Audit Logs

Navigate:

```text
Microsoft Purview

Audit Search
```

---

Search:

```text
File Downloaded

File Uploaded

User Signed In
```

---

Review:

✅ User

✅ Action

✅ Timestamp

✅ Workload

---

## Expected Outcome

Audit events discovered.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-AuditSearch.png
```

---

# 🛠️ Task 6 – Investigate File Activities

Search:

```text
FileDownloaded

FileAccessed

FileModified
```

---

Analyze:

✅ User

✅ File Name

✅ Location

✅ Activity

---

## Expected Outcome

File investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-FileInvestigation.png
```

---

# 🛠️ Task 7 – Investigate Administrative Activities

Search:

```text
Role Changes

Policy Modifications

Settings Changes
```

---

Review:

✅ Administrator

✅ Action

✅ Timestamp

✅ Outcome

---

## Expected Outcome

Administrative audit review completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-AdminInvestigation.png
```

---

# 🛠️ Task 8 – Export Audit Results

Export:

```text
CSV Report
```

---

Fields:

✅ User

✅ Activity

✅ Date

✅ Workload

---

## Expected Outcome

Evidence exported.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-AuditExport.png
```

---

# 🛠️ Task 9 – Build Investigation Timeline

Document:

```text
User Activity Timeline
```

---

Include:

✅ Sign-In

✅ File Access

✅ Download

✅ Administrative Changes

---

## Expected Outcome

Timeline created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-InvestigationTimeline.png
```

---

# 🛠️ Task 10 – Create Audit Findings Report

Document:

| Investigation Area | Result |
|-------------------|---------|
| User Activity | Verified |
| File Access | Verified |
| Admin Activity | Verified |
| Audit Search | Successful |
| Evidence Export | Successful |

---

## Compliance Outcome

✅ Audit Operational

✅ Forensic Visibility Established

✅ Investigation Workflow Validated

✅ Audit Readiness Improved

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Required Module

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## Verify Audit Logging

```powershell
Get-AdminAuditLogConfig
```

---

## Search Unified Audit Logs

```powershell
Search-UnifiedAuditLog `
-StartDate (Get-Date).AddDays(-7) `
-EndDate (Get-Date) `
-ResultSize 100
```

---

## Search SharePoint Activities

```powershell
Search-UnifiedAuditLog `
-Operations FileAccessed,FileDownloaded `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date)
```

---

## Search Administrative Activities

```powershell
Search-UnifiedAuditLog `
-Operations Add-RoleGroupMember,Set-Mailbox `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date)
```

---

## Export Audit Results

```powershell
Search-UnifiedAuditLog `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date) `
-ResultSize 5000 |
Export-Csv .\AuditResults.csv `
-NoTypeInformation
```

---

## Review Compliance Role Groups

```powershell
Get-RoleGroup
```

---

## Disconnect Session

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Audit Investigation Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Action]

--> B[Audit Record]

--> C[Audit Search]

--> D[Investigation]

--> E[Evidence Collection]

--> F[Timeline Analysis]

--> G[Investigation Report]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Test Activities

Reuse events from Insider Risk and DLP labs.

---

## ✅ Avoid Large Data Exports

Use focused searches.

---

## ✅ Pilot Audit Premium

Evaluate advanced features before expanding.

---

## ✅ Use Existing Developer Tenant

Perform investigations in lab environment.

---

## ✅ Reuse Existing Security Scenarios

Leverage prior investigations.

---

# 🔐 Security Best Practices

## Retain Audit Logs Appropriately

Meet regulatory requirements.

---

## Monitor Administrative Activities

Focus on privileged accounts.

---

## Use Audit Premium for High-Risk Roles

Improve investigation depth.

---

## Correlate Multiple Sources

Combine Audit, DLP, Defender, and Insider Risk.

---

## Export Evidence Securely

Protect investigation data.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Audit Verified | ✅ |
| Audit Standard Reviewed | ✅ |
| Audit Premium Reviewed | ✅ |
| Events Generated | ✅ |
| Audit Search Performed | ✅ |
| File Investigation Completed | ✅ |
| Administrative Investigation Completed | ✅ |
| Evidence Exported | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Microsoft Purview Audit?
2. What is the difference between Audit Standard and Audit Premium?
3. Why are audit logs critical for investigations?
4. How can audit logs support Insider Risk Management?
5. What activities should security teams monitor?
6. Why should audit evidence be exported securely?
7. How does Audit support Zero Trust security principles?

---

# 📚 Further Learning Resources

## Microsoft Purview Audit

```text
https://learn.microsoft.com/purview/audit-solutions-overview
```

---

## Audit Search

```text
https://learn.microsoft.com/purview/audit-search
```

---

## Audit Premium

```text
https://learn.microsoft.com/purview/audit-premium
```

---

## Microsoft Purview Compliance Portal

```text
https://learn.microsoft.com/purview/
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

✅ Audit Standard Features Validated

✅ Audit Premium Features Reviewed

✅ Audit Search Mastered

✅ Administrative Auditing Verified

✅ File Activity Investigation Completed

✅ Evidence Export Validated

✅ Compliance Monitoring Operational

✅ Ready for Lab 41 – Advanced Audit Investigations & Forensic Search Operations

---

# 🎓 Key Takeaway

Microsoft Purview Audit serves as the foundational forensic data source for compliance investigations, insider risk management, security operations, records governance, and incident response. By mastering Audit Standard and Audit Premium capabilities, organizations gain comprehensive visibility into user activities, administrative actions, data access patterns, and compliance events, enabling stronger governance, faster investigations, and a mature Zero Trust monitoring strategy across Microsoft 365.
