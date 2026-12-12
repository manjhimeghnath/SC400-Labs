# 🔷 Lab 34: Microsoft Purview Insider Risk Management Foundation

> ## 🔍 Detecting and Investigating Risky User Behavior Through Insider Risk Policies and Risk Indicators

---

# 🎯 Executive Summary

Cybersecurity threats do not always originate from external attackers. A significant number of security incidents are caused by trusted insiders who intentionally or unintentionally expose organizational data.

Examples include:

- Employees Copying Sensitive Data Before Resignation
- Excessive Downloads of Confidential Files
- Repeated DLP Violations
- Security Policy Bypass Attempts
- Unusual Data Sharing Activities
- Unauthorized Access to Sensitive Information

Microsoft Purview Insider Risk Management (IRM) uses machine learning, behavioral analytics, Microsoft 365 telemetry, DLP signals, endpoint activity, and compliance signals to identify potentially risky activities while maintaining privacy and role-based investigation controls.

In this lab, you will deploy foundational Insider Risk Management capabilities by creating Insider Risk Policies, reviewing Risk Indicators, analyzing alerts, investigating risk activities, and understanding how Microsoft Purview helps organizations manage insider threats responsibly.

This lab establishes the baseline knowledge required for advanced Insider Risk scenarios including Data Theft, Data Leakage, Security Policy Violations, Priority User Monitoring, and Regulatory Compliance investigations.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Insider Risk Management

✅ Understand Risk Indicators

✅ Configure Insider Risk Policies

✅ Understand Insider Risk Lifecycle

✅ Review Risk Alerts

✅ Investigate Risk Activities

✅ Understand User Risk Scoring

✅ Correlate DLP and Endpoint Signals

✅ Review Insider Risk Cases

✅ Apply Privacy Principles

✅ Support Security Operations

✅ Build Insider Threat Detection Capabilities

---

# 🏢 Business Scenario

Contoso Financial Services recently completed implementation of:

- Microsoft Purview DLP
- Endpoint DLP
- Information Protection
- Records Management
- Data Lifecycle Management

The Security Operations Center (SOC) has noticed concerning user behaviors including:

| Risk Activity | Risk Level |
|--------------|------------|
| Mass File Download | High |
| USB Copy Attempts | High |
| DLP Violations | Medium |
| Browser Upload Activity | High |
| Excessive Data Access | Critical |
| File Sharing Before Resignation | Critical |

The CISO wants a dedicated Insider Risk program capable of:

✅ Detecting Unusual Activity

✅ Prioritizing Risk Events

✅ Investigating User Behavior

✅ Supporting Compliance Requirements

✅ Reducing Insider Threat Exposure

As the Insider Risk Administrator, you are responsible for deploying Microsoft Purview Insider Risk Management.

---

# 🏗️ Insider Risk Management Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Activities]

--> B[Microsoft 365 Signals]

A --> C[Endpoint DLP]

A --> D[Data Loss Prevention]

A --> E[Defender Signals]

B --> F[Insider Risk Engine]

C --> F

D --> F

E --> F

F --> G[Risk Indicators]

G --> H[Risk Score]

H --> I[Alerts]

I --> J[Investigation]

J --> K[Case Management]
```

---

# 🔍 Understanding Insider Risk Management

## What is Insider Risk Management?

Microsoft Purview Insider Risk Management is a compliance-focused solution that detects potentially risky user behaviors by analyzing signals across Microsoft 365 and connected security services.

It helps identify:

✅ Data Theft

✅ Data Leakage

✅ Security Policy Violations

✅ Departing Employee Risks

✅ Suspicious User Behavior

✅ Unauthorized Data Transfers

---

# 📊 Common Insider Risk Indicators

| Indicator | Description |
|------------|-------------|
| Mass Download | Large File Downloads |
| DLP Violations | Repeated Policy Triggers |
| USB Activity | Removable Media Transfers |
| Browser Uploads | External Uploads |
| Sensitive Site Access | High-Value Content Access |
| Resignation Activity | Departing Employee Risk |

---

# 🛡️ Insider Risk Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Activity]

--> B[Risk Indicator Detected]

--> C[Risk Scoring]

--> D[Alert Generated]

--> E[Investigation]

--> F[Case Created]

--> G[Remediation]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Insider Risk Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Solutions

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Insider Risk Administrator | Required |
| Insider Risk Analyst | Recommended |
| Security Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Insider Risk Management

✅ Microsoft Defender for Endpoint

✅ Microsoft Entra ID

✅ Activity Explorer

✅ Audit Logging

✅ Endpoint DLP

✅ Microsoft 365 Telemetry

---

## Recommended Previous Labs

✅ Lab 21 – DLP Fundamentals

✅ Lab 25 – Endpoint DLP Fundamentals

✅ Lab 28 – Endpoint DLP Investigation

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Enable Insider Risk Management |
| Task 2 | Review Insider Risk Settings |
| Task 3 | Configure Insider Risk Permissions |
| Task 4 | Create Data Theft Policy |
| Task 5 | Configure Risk Indicators |
| Task 6 | Generate Insider Risk Activities |
| Task 7 | Review Risk Alerts |
| Task 8 | Investigate User Activities |
| Task 9 | Review Risk Scores and Cases |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Enable Insider Risk Management

Navigate:

```text
Microsoft Purview
 └── Insider Risk Management
```

---

Review:

✅ Privacy Settings

✅ Role Groups

✅ Indicators

✅ Analytics

---

## Expected Outcome

Insider Risk environment initialized.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-IRMOverview.png
```

---

# 🛠️ Task 2 – Review Insider Risk Settings

Navigate:

```text
Settings
 └── Insider Risk
```

---

Review:

✅ Analytics Configuration

✅ Privacy Controls

✅ Signal Sources

✅ Data Connectors

---

## Expected Outcome

Platform settings validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-IRMSettings.png
```

---

# 🛠️ Task 3 – Configure Insider Risk Permissions

Assign Users To:

```text
Insider Risk Management Admins

Insider Risk Investigators

Insider Risk Analysts
```

---

Validate permissions.

---

## Expected Outcome

Role assignments completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-IRMRoles.png
```

---

# 🛠️ Task 4 – Create Data Theft Policy

Navigate:

```text
Policies
 └── Create Policy
```

---

Template:

```text
Data Theft
```

---

Policy Name:

```text
Data Theft Detection Policy
```

---

Users:

```text
Pilot User Group
```

---

## Expected Outcome

Insider Risk policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-DataTheftPolicy.png
```

---

# 🛠️ Task 5 – Configure Risk Indicators

Enable Indicators:

✅ USB File Transfers

✅ Browser Uploads

✅ Mass Downloads

✅ DLP Violations

✅ Large File Deletions

✅ Sensitive Information Access

---

Risk Threshold:

```text
Medium
```

---

## Expected Outcome

Indicators configured successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-RiskIndicators.png
```

---

# 🛠️ Task 6 – Generate Insider Risk Activities

Perform:

✅ USB Copy Activity

✅ Browser Upload Test

✅ Sensitive File Access

✅ DLP Policy Trigger

---

Files:

```text
FinancialReport.xlsx

ExecutiveStrategy.docx

CustomerPII.csv
```

---

## Expected Outcome

Risk signals generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-RiskActivities.png
```

---

# 🛠️ Task 7 – Review Risk Alerts

Navigate:

```text
Insider Risk Management
 └── Alerts
```

---

Review:

✅ Severity

✅ User

✅ Indicator

✅ Alert Source

✅ Risk Activity

---

## Expected Outcome

Risk alerts generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-RiskAlerts.png
```

---

# 🛠️ Task 8 – Investigate User Activities

Review:

```text
Alert Timeline

Activity Sequence

File Details

Device Information
```

---

Determine:

✅ What Happened

✅ When

✅ Which User

✅ Which Data

---

## Expected Outcome

Investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-InvestigationTimeline.png
```

---

# 🛠️ Task 9 – Review Risk Scores and Cases

Navigate:

```text
Cases
```

---

Review:

✅ Risk Level

✅ Activity Count

✅ Policy Matches

✅ Evidence

---

## Expected Outcome

Case management evaluated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RiskCase.png
```

---

# 🛠️ Task 10 – Create Findings Report

Document:

| Control | Status |
|-----------|---------|
| Insider Risk Policy | Enabled |
| Indicators Configured | Success |
| Alerts Generated | Success |
| Investigations Completed | Success |
| Cases Managed | Success |

---

## Security Outcome

✅ Insider Risk Foundation Established

✅ Alerting Operational

✅ Risk Investigation Enabled

✅ Compliance Visibility Improved

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Insider Risk Management is primarily administered through Microsoft Purview. PowerShell is commonly used for supporting evidence collection, auditing, endpoint verification, and user activity reviews.

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,Directory.Read.All
```

---

## Connect Compliance Session

```powershell
Connect-IPPSSession
```

---

## Review Compliance Role Groups

```powershell
Get-RoleGroup
```

---

## Review Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Review Microsoft Entra Users

```powershell
Get-MgUser -All
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Export-Csv .\IRMUsers.csv `
-NoTypeInformation
```

---

## Export Role Groups

```powershell
Get-RoleGroup |
Export-Csv .\IRMRoleGroups.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Insider Risk Detection Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Activity]

--> B[Risk Indicators]

--> C[Insider Risk Policy]

--> D[Alert]

--> E[Investigation]

--> F[Risk Case]

--> G[Remediation]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Endpoint Devices

Reuse previous Endpoint DLP lab environment.

---

## ✅ Use Pilot User Groups

Start with a limited user population.

---

## ✅ Reuse Existing Test Files

Use files created in:

- DLP Labs
- Endpoint Labs
- Records Management Labs

---

## ✅ Simulate Activities Safely

Avoid production datasets.

---

## ✅ Single Developer Tenant

Perform all Insider Risk labs in one environment.

---

# 🔐 Security Best Practices

## Protect User Privacy

Enforce least-privilege access.

---

## Use Risk-Based Investigation

Focus on highest-risk alerts first.

---

## Correlate Multiple Signals

Combine DLP, Endpoint, and M365 data.

---

## Start with Monitoring Policies

Avoid aggressive remediation initially.

---

## Audit Insider Risk Access

Review investigator permissions regularly.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Insider Risk Enabled | ✅ |
| Policy Created | ✅ |
| Indicators Configured | ✅ |
| Test Activities Generated | ✅ |
| Alerts Created | ✅ |
| Investigation Completed | ✅ |
| Cases Reviewed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Insider Risk Management?
2. How do Risk Indicators differ from DLP rules?
3. What activities generate Insider Risk signals?
4. Why is privacy important in Insider Risk investigations?
5. How are alerts generated?
6. What is the purpose of Risk Cases?
7. How does Insider Risk complement DLP and Endpoint DLP?

---

# 📚 Further Learning Resources

## Microsoft Purview Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Insider Risk Management Policies

```text
https://learn.microsoft.com/purview/insider-risk-management-policies
```

---

## Insider Risk Indicators

```text
https://learn.microsoft.com/purview/insider-risk-management-settings
```

---

## Microsoft Purview Compliance Portal

```text
https://learn.microsoft.com/purview/
```

---

## Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Insider Risk Management Enabled

✅ Data Theft Policy Created

✅ Risk Indicators Configured

✅ Risk Activities Generated

✅ Alerts Reviewed

✅ Investigation Workflow Practiced

✅ Risk Cases Managed

✅ Ready for Lab 35 – Data Theft Insider Risk Investigation & Departing Employee Monitoring

---

# 🎓 Key Takeaway

Microsoft Purview Insider Risk Management provides organizations with a privacy-aware framework for detecting, investigating, and managing risky insider activities. By combining behavioral analytics, DLP signals, endpoint telemetry, audit logs, and risk indicators, organizations can build a mature Insider Risk program that improves compliance, reduces data exposure, strengthens threat detection, and supports a Zero Trust approach to data security.
