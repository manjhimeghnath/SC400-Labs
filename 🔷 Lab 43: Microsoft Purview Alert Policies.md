# 🔷 Lab 43: Microsoft Purview Alert Policies

> ## 🚨 Building Proactive Compliance Monitoring for Data Access, Administrative Changes, and Data Exfiltration Events

---

# 🎯 Executive Summary

Modern security and compliance programs cannot rely solely on manual investigations. Organizations require automated monitoring mechanisms that immediately alert security teams when critical events occur.

Microsoft Purview Alert Policies provide proactive detection and notification capabilities for activities involving:

✅ Sensitive Data Access

✅ Administrative Changes

✅ Compliance Configuration Modifications

✅ DLP Violations

✅ Data Exfiltration Activities

✅ Insider Risk Events

✅ Unusual User Behavior

✅ Regulatory Compliance Events

Alert Policies transform Microsoft 365 from a reactive environment into a proactive monitoring platform capable of identifying risks before they become incidents.

In this lab, you will configure Microsoft Purview Alert Policies focused on:

- Data Access Monitoring
- Administrative Change Monitoring
- Data Exfiltration Detection

You will generate test activities, trigger alerts, investigate detections, and validate end-to-end alerting workflows.

This lab closely mirrors operational workflows used by:

- Security Operations Centers (SOC)
- Compliance Teams
- Microsoft Purview Administrators
- Governance Teams
- Insider Risk Investigators
- Security Architects

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Alert Policies

✅ Configure Alert Rules

✅ Monitor Sensitive Data Access

✅ Monitor Administrative Changes

✅ Monitor Data Exfiltration Activities

✅ Generate Test Alerts

✅ Investigate Alert Events

✅ Correlate Audit Logs

✅ Build Alert Workflows

✅ Support Compliance Monitoring

✅ Improve Security Visibility

✅ Implement Proactive Governance

---

# 🏢 Business Scenario

Contoso Financial Services has deployed:

| Solution | Status |
|-----------|---------|
| Microsoft Information Protection | ✅ |
| DLP | ✅ |
| Endpoint DLP | ✅ |
| Insider Risk Management | ✅ |
| Communication Compliance | ✅ |
| Audit Premium | ✅ |

The Compliance Office requires automatic notifications when:

- Sensitive files are accessed
- Administrative roles are modified
- Security policies are altered
- Data exfiltration activities occur
- High-value records are accessed

Management wants immediate visibility into high-risk activities instead of waiting for periodic reviews.

As the Microsoft Purview Administrator, your responsibility is to design and implement enterprise alerting capabilities.

---

# 🏗️ Alert Policy Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft 365 Activities]

--> B[Data Access]

A --> C[Admin Changes]

A --> D[Data Exfiltration]

B --> E[Purview Alert Policies]

C --> E

D --> E

E --> F[Alert Engine]

F --> G[Alert Notifications]

G --> H[Investigation]

H --> I[Remediation]
```

---

# 🔍 Understanding Microsoft Purview Alert Policies

## What are Alert Policies?

Alert Policies automatically generate notifications when predefined activities occur.

Alert policies monitor:

✅ User Activities

✅ Administrative Activities

✅ Data Protection Events

✅ Compliance Violations

✅ Security Incidents

✅ Insider Risk Signals

---

# 📊 Common Alert Categories

| Alert Category | Examples |
|--------------|-----------|
| Data Access | Sensitive File Viewed |
| Administrative | Role Changes |
| Security | Policy Modification |
| DLP | Data Transfer Attempt |
| Insider Risk | High-Risk User Activity |
| Compliance | Regulatory Policy Events |

---

# 🛡️ Alert Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Action]

--> B[Alert Policy Trigger]

--> C[Alert Generated]

--> D[Notification Sent]

--> E[Investigation]

--> F[Evidence Review]

--> G[Response Action]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Compliance Suite
- Microsoft Purview Audit Premium
- Microsoft 365 E5 Compliance

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Security Administrator | Recommended |
| Insider Risk Administrator | Recommended |
| Audit Reader | Recommended |

---

## Required Services

✅ Microsoft Purview Audit

✅ Microsoft Purview Alert Policies

✅ DLP

✅ Endpoint DLP

✅ Microsoft Entra ID

✅ Exchange Online

✅ SharePoint Online

✅ OneDrive

✅ Microsoft Teams

---

## Recommended Previous Labs

✅ Lab 40 – Microsoft Purview Audit

✅ Lab 41 – Content Search

✅ Lab 42 – Activity Explorer Deep Dive

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Alert Policy Framework |
| Task 2 | Create Data Access Alert |
| Task 3 | Create Administrative Change Alert |
| Task 4 | Create Data Exfiltration Alert |
| Task 5 | Configure Alert Notifications |
| Task 6 | Generate Data Access Activity |
| Task 7 | Generate Admin Change Activity |
| Task 8 | Generate Exfiltration Activity |
| Task 9 | Investigate Triggered Alerts |
| Task 10 | Create Alert Monitoring Report |

---

# 🛠️ Task 1 – Review Alert Policy Framework

Navigate:

```text
Microsoft Purview

Alerts
 └── Alert Policies
```

---

Review:

✅ Existing Policies

✅ Alert Severity Levels

✅ Notifications

✅ Activity Sources

---

## Expected Outcome

Understanding of alert infrastructure established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-AlertPoliciesOverview.png
```

---

# 🛠️ Task 2 – Create Data Access Alert

Select:

```text
New Alert Policy
```

---

Policy Name:

```text
Sensitive Data Access Alert
```

---

Activity Type:

```text
File Access

Sensitive Content Access
```

---

Severity:

```text
Medium
```

---

## Expected Outcome

Data access monitoring configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-DataAccessAlert.png
```

---

# 🛠️ Task 3 – Create Administrative Change Alert

Policy Name:

```text
Administrative Change Monitoring
```

---

Activities:

```text
Role Assignment

Policy Modification

Configuration Changes
```

---

Severity:

```text
High
```

---

## Expected Outcome

Administrative monitoring active.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-AdminChangeAlert.png
```

---

# 🛠️ Task 4 – Create Data Exfiltration Alert

Policy Name:

```text
Potential Data Exfiltration Alert
```

---

Activities:

✅ File Downloads

✅ USB Transfers

✅ Browser Uploads

✅ External Sharing

✅ DLP Violations

---

Severity:

```text
High
```

---

## Expected Outcome

Exfiltration monitoring configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ExfiltrationAlert.png
```

---

# 🛠️ Task 5 – Configure Alert Notifications

Configure:

✅ Email Alerts

✅ Compliance Notifications

✅ Security Operations Notifications

---

Recipients:

```text
Compliance Team

Security Team

SOC Team
```

---

## Expected Outcome

Alert routing configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-AlertNotifications.png
```

---

# 🛠️ Task 6 – Generate Data Access Activity

Perform:

✅ Access Sensitive Document

✅ Open Classified File

✅ View Financial Record

---

File:

```text
ExecutiveStrategy.docx
```

---

## Expected Outcome

Data access alert triggered.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-DataAccessActivity.png
```

---

# 🛠️ Task 7 – Generate Administrative Change Activity

Perform:

✅ Role Assignment

✅ Update DLP Policy

✅ Modify Compliance Policy

---

## Expected Outcome

Administrative alert generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-AdminActivity.png
```

---

# 🛠️ Task 8 – Generate Data Exfiltration Activity

Perform:

✅ Download Sensitive Files

✅ Copy To USB

✅ Upload Through Browser

---

Files:

```text
CustomerPII.csv

FinancialReport.xlsx
```

---

## Expected Outcome

Exfiltration alert generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ExfiltrationActivity.png
```

---

# 🛠️ Task 9 – Investigate Triggered Alerts

Navigate:

```text
Microsoft Purview

Alerts
```

---

Review:

✅ Severity

✅ User

✅ Activity

✅ Timestamp

✅ Evidence

---

Correlate:

✅ Audit Logs

✅ Activity Explorer

✅ DLP Events

---

## Expected Outcome

Alert investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-AlertInvestigation.png
```

---

# 🛠️ Task 10 – Create Alert Monitoring Report

Document:

| Alert Type | Result |
|------------|---------|
| Data Access | Triggered |
| Admin Changes | Triggered |
| Exfiltration | Triggered |
| Notifications | Delivered |
| Investigation | Completed |

---

## Security Outcome

✅ Alert Framework Operational

✅ Critical Activities Monitored

✅ Investigations Validated

✅ Security Visibility Improved

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Required Modules

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser

Install-Module Microsoft.Graph -Scope CurrentUser
```

---

## Connect Compliance Session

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

## Verify Audit Logging

```powershell
Get-AdminAuditLogConfig
```

---

## Search Data Access Events

```powershell
Search-UnifiedAuditLog `
-Operations FileAccessed `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date)
```

---

## Search Administrative Changes

```powershell
Search-UnifiedAuditLog `
-Operations Add-RoleGroupMember,Set-Mailbox `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date)
```

---

## Search File Activities

```powershell
Search-UnifiedAuditLog `
-Operations FileDownloaded,FileAccessed `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date)
```

---

## Export Audit Events

```powershell
Search-UnifiedAuditLog `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date) `
-ResultSize 5000 |
Export-Csv .\AlertInvestigationEvents.csv `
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

# 📊 Alert Detection Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Activity]

--> B[Alert Policy]

--> C[Alert Trigger]

--> D[Notification]

--> E[Investigation]

--> F[Evidence Review]

--> G[Response]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Lab Events

Reuse activities from DLP and Insider Risk labs.

---

## ✅ Monitor Only High-Value Activities Initially

Reduce alert fatigue.

---

## ✅ Pilot Alert Policies

Validate before organization-wide deployment.

---

## ✅ Consolidate Similar Policies

Reduce management overhead.

---

## ✅ Use Existing Developer Tenant

Perform testing outside production.

---

# 🔐 Security Best Practices

## Prioritize High Severity Alerts

Focus on business-critical events.

---

## Review Alert Rules Quarterly

Maintain policy relevance.

---

## Correlate Alerts With Audit Logs

Improve investigation accuracy.

---

## Integrate With Insider Risk

Improve risk assessment.

---

## Avoid Excessive Alert Volume

Reduce false positives.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Data Access Alert Created | ✅ |
| Admin Change Alert Created | ✅ |
| Exfiltration Alert Created | ✅ |
| Notifications Configured | ✅ |
| Data Access Event Triggered | ✅ |
| Administrative Event Triggered | ✅ |
| Exfiltration Event Triggered | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What are Microsoft Purview Alert Policies?
2. Why are alert policies critical for security monitoring?
3. Which activities should generate high-priority alerts?
4. How can alerts support Insider Risk investigations?
5. Why should alerts be correlated with Audit data?
6. What causes alert fatigue?
7. How do alert policies support Zero Trust governance?

---

# 📚 Further Learning Resources

## Microsoft Purview Alerts

```text
https://learn.microsoft.com/purview/alert-policies
```

---

## Microsoft Purview Audit

```text
https://learn.microsoft.com/purview/audit-solutions-overview
```

---

## Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Data Loss Prevention

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Data Access Monitoring Implemented

✅ Administrative Change Monitoring Implemented

✅ Data Exfiltration Monitoring Implemented

✅ Alert Notifications Validated

✅ Investigation Workflow Tested

✅ Audit Correlation Completed

✅ Compliance Visibility Improved

✅ Ready for Lab 44 – eDiscovery (Standard) Case Creation & Legal Holds

---

# 🎓 Key Takeaway

Microsoft Purview Alert Policies provide the proactive monitoring layer that transforms Microsoft 365 from a passive compliance platform into an active security and governance solution. By continuously monitoring high-value activities such as sensitive data access, administrative modifications, and potential data exfiltration attempts, organizations can detect threats early, accelerate investigations, strengthen compliance programs, and support a mature Zero Trust Data Security strategy.
