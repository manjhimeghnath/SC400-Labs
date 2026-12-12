# 🔷 Lab 37: Insider Risk Management – Privileged User Monitoring

> ## 👑 Monitoring Administrative Actions, Elevated Access Activities, and High-Risk Privileged Accounts with Microsoft Purview Insider Risk Management

---

# 🎯 Executive Summary

Privileged accounts represent some of the most powerful identities within an organization. Administrators often possess broad access across Microsoft 365, Azure, security systems, identity platforms, compliance solutions, and business-critical data repositories.

While privileged users are essential for daily operations, their elevated permissions also present significant insider risk and security concerns.

Examples include:

- Unauthorized Access to Sensitive Information
- Privilege Misuse
- Excessive Administrative Changes
- Security Policy Alterations
- Compliance Configuration Changes
- Data Exfiltration by Privileged Users
- Unauthorized Access Reviews

Microsoft Purview Insider Risk Management enables organizations to establish risk monitoring for privileged users and administrators, helping identify unusual administrative activities through behavioral analytics, audit telemetry, compliance events, and risk indicators.

In this lab, you will create and configure a Privileged User Monitoring program, onboard administrative users into risk monitoring policies, analyze admin activities, investigate risk signals, and validate privileged access monitoring workflows.

This lab introduces real-world Privileged Access Monitoring practices used by Security Operations Centers (SOC), Insider Risk Programs, Audit Teams, Compliance Offices, and Cybersecurity Governance organizations.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Privileged User Risk Scenarios

✅ Understand Administrative Risk Monitoring

✅ Configure Insider Risk Policies

✅ Monitor Administrative Activities

✅ Analyze Privileged Access Events

✅ Investigate Risk Alerts

✅ Review User Risk Scores

✅ Correlate Administrative Changes

✅ Build Investigation Cases

✅ Support Regulatory Audits

✅ Improve Privileged Governance

✅ Strengthen Zero Trust Security Models

---

# 🏢 Business Scenario

Contoso Financial Services operates a hybrid Microsoft security environment consisting of:

- Microsoft Entra ID
- Microsoft Defender XDR
- Microsoft Sentinel
- Microsoft Purview
- Exchange Online
- SharePoint Online
- Teams

Several administrative roles have elevated permissions:

| Role | Privilege Level |
|--------|---------------|
| Global Administrator | Critical |
| Security Administrator | High |
| Compliance Administrator | High |
| Exchange Administrator | High |
| SharePoint Administrator | High |
| Privileged Role Administrator | Critical |

Recent audits identified the need to:

✅ Monitor High-Risk Administrative Actions

✅ Detect Unusual Privileged Behavior

✅ Track Sensitive Configuration Changes

✅ Improve Audit Visibility

✅ Support Regulatory Compliance

As the Insider Risk Administrator, your responsibility is to establish continuous monitoring of privileged users.

---

# 🏗️ Privileged User Monitoring Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Privileged Users]

--> B[Global Administrators]

A --> C[Security Administrators]

A --> D[Compliance Administrators]

A --> E[Exchange Administrators]

B --> F[Microsoft Purview IRM]

C --> F

D --> F

E --> F

F --> G[Administrative Activity]

G --> H[Risk Indicators]

H --> I[Risk Scoring]

I --> J[Alerts]

J --> K[Investigation]

K --> L[Case Management]
```

---

# 🔍 Understanding Privileged User Risks

## Why Monitor Privileged Users?

Highly privileged accounts can:

✅ Access Sensitive Data

✅ Modify Security Policies

✅ Change Compliance Configurations

✅ Manage User Access

✅ Delete Audit Records

✅ Create New Administrators

✅ Modify Retention Policies

✅ Change DLP Controls

Because privileged actions have organization-wide impact, they require additional governance and monitoring.

---

# 📊 Common Administrative Activities

| Activity | Risk Category |
|-----------|-------------|
| Role Assignment | Identity Risk |
| Policy Modification | Compliance Risk |
| DLP Changes | Data Protection Risk |
| Conditional Access Changes | Identity Risk |
| User Management | Administrative Risk |
| Audit Configuration Changes | Governance Risk |

---

# 🛡️ Privileged Risk Monitoring Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Admin Activity]

--> B[Audit Event]

--> C[Risk Indicator]

--> D[Insider Risk Policy]

--> E[Alert]

--> F[Investigation]

--> G[Case]

--> H[Mitigation]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Insider Risk Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Suite

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Insider Risk Administrator | Required |
| Insider Risk Analyst | Recommended |
| Compliance Administrator | Recommended |
| Security Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview Insider Risk Management

✅ Microsoft Entra ID

✅ Unified Audit Logging

✅ Microsoft Defender XDR

✅ Activity Explorer

✅ Microsoft Purview Audit

✅ Compliance Portal

---

## Recommended Previous Labs

✅ Lab 34 – Insider Risk Foundation

✅ Lab 35 – Data Theft Detection

✅ Lab 36 – Departing Employee Risk

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Administrative Roles |
| Task 2 | Create Privileged User Monitoring Policy |
| Task 3 | Define Monitored Administrators |
| Task 4 | Configure Risk Indicators |
| Task 5 | Generate Administrative Activities |
| Task 6 | Review Insider Risk Alerts |
| Task 7 | Investigate Administrative Timeline |
| Task 8 | Correlate Audit Logs |
| Task 9 | Create Insider Risk Case |
| Task 10 | Create Governance Findings Report |

---

# 🛠️ Task 1 – Review Administrative Roles

Navigate:

```text
Microsoft Entra Admin Center

Roles & Administrators
```

---

Review:

✅ Global Administrators

✅ Security Administrators

✅ Compliance Administrators

✅ Exchange Administrators

✅ SharePoint Administrators

---

## Expected Outcome

Privileged accounts identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-AdministrativeRoles.png
```

---

# 🛠️ Task 2 – Create Privileged User Monitoring Policy

Navigate:

```text
Microsoft Purview

Insider Risk Management

Policies
```

---

Create Policy:

```text
Privileged User Monitoring Policy
```

---

Policy Group:

```text
Priority Users
```

---

## Expected Outcome

Monitoring policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-PolicyCreation.png
```

---

# 🛠️ Task 3 – Define Monitored Administrators

Add:

```text
Global Administrator

Security Administrator

Compliance Administrator
```

---

Users:

```text
Admin1
Admin2
Admin3
```

---

## Expected Outcome

Priority monitoring enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-PrivilegedUsers.png
```

---

# 🛠️ Task 4 – Configure Risk Indicators

Enable:

✅ Administrative Role Changes

✅ Policy Modifications

✅ DLP Changes

✅ Security Configuration Changes

✅ Sensitive Data Access

✅ Permission Escalation

✅ Excessive Administrative Actions

---

Risk Threshold:

```text
Medium
```

---

## Expected Outcome

Administrative indicators configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-RiskIndicators.png
```

---

# 🛠️ Task 5 – Generate Administrative Activities

Perform:

✅ Add User to Role

✅ Modify DLP Policy

✅ Review Audit Settings

✅ Access Sensitive Data

✅ Change Administrative Configuration

---

## Expected Outcome

Administrative telemetry generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-AdministrativeActivities.png
```

---

# 🛠️ Task 6 – Review Insider Risk Alerts

Navigate:

```text
Microsoft Purview

Insider Risk Management

Alerts
```

---

Review:

✅ User

✅ Risk Activity

✅ Severity

✅ Policy

✅ Timestamp

---

## Expected Outcome

Administrative alerts generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-RiskAlerts.png
```

---

# 🛠️ Task 7 – Investigate Administrative Timeline

Review:

```text
Risk Timeline

User Activity

Role Modifications

Policy Changes
```

---

Determine:

✅ Who Performed Action

✅ What Changed

✅ When Activity Occurred

---

## Expected Outcome

Investigation complete.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-InvestigationTimeline.png
```

---

# 🛠️ Task 8 – Correlate Audit Logs

Navigate:

```text
Microsoft Purview Audit

Microsoft Entra Audit Logs
```

---

Review:

✅ Administrative Changes

✅ Policy Events

✅ Role Assignments

✅ Sign-In Activity

---

## Expected Outcome

Events correlated successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-AuditCorrelation.png
```

---

# 🛠️ Task 9 – Create Insider Risk Case

Document:

```text
User

Action

Indicator

Risk Level

Evidence

Recommendation
```

---

Create Case.

---

## Expected Outcome

Investigation case created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-CaseManagement.png
```

---

# 🛠️ Task 10 – Create Governance Findings Report

Document:

| Indicator | Status |
|-----------|---------|
| Administrative Monitoring | Active |
| Alerts Generated | Success |
| Audit Correlation | Success |
| Risk Case | Created |
| Governance Validation | Complete |

---

## Security Outcome

✅ Administrative Monitoring Operational

✅ Privileged User Visibility Improved

✅ High-Risk Actions Auditable

✅ Insider Risk Governance Strengthened

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes RoleManagement.Read.Directory,AuditLog.Read.All
```

---

## Connect Compliance Session

```powershell
Connect-IPPSSession
```

---

## Review Directory Roles

```powershell
Get-MgDirectoryRole
```

---

## Review Role Members

```powershell
Get-MgDirectoryRole |
Select DisplayName,Id
```

---

## Review Entra Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 50
```

---

## Export Role Assignments

```powershell
Get-MgDirectoryRole |
Export-Csv .\PrivilegedRoles.csv `
-NoTypeInformation
```

---

## Export Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit `
-Top 100 |
Export-Csv .\AdminAuditLogs.csv `
-NoTypeInformation
```

---

## Review Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Privileged User Monitoring Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Privileged User]

--> B[Admin Activity]

--> C[Audit Logs]

--> D[Risk Indicators]

--> E[Risk Score]

--> F[Alert]

--> G[Investigation]

--> H[Case Management]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Administrative Accounts

Reuse lab administrator accounts.

---

## ✅ Monitor Pilot Administrator Group

Avoid monitoring every account initially.

---

## ✅ Leverage Existing Audit Logs

Avoid generating unnecessary telemetry.

---

## ✅ Single Developer Tenant

Perform all Insider Risk labs in one environment.

---

## ✅ Reuse Previous Data Protection Labs

Use existing policies and configurations.

---

# 🔐 Security Best Practices

## Apply Least Privilege

Limit administrative permissions.

---

## Monitor Privileged Accounts Continuously

Review high-risk users frequently.

---

## Enable Audit Logging

Maintain full traceability.

---

## Review Administrative Changes Daily

Especially for critical roles.

---

## Correlate Multiple Signals

Use audit logs, DLP, Defender, and Insider Risk telemetry.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Administrative Users Identified | ✅ |
| Insider Risk Policy Created | ✅ |
| Risk Indicators Enabled | ✅ |
| Admin Activities Generated | ✅ |
| Alerts Produced | ✅ |
| Investigation Completed | ✅ |
| Audit Correlation Validated | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. Why are privileged users considered high-risk identities?
2. Which administrative activities should be monitored closely?
3. How do Insider Risk policies help identify misuse of privileged accounts?
4. Why should audit logs be correlated with Insider Risk alerts?
5. What role does least privilege play in privileged access monitoring?
6. How can administrative changes impact organizational security posture?
7. How does privileged user monitoring support Zero Trust principles?

---

# 📚 Further Learning Resources

## Microsoft Purview Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Priority User Monitoring

```text
https://learn.microsoft.com/purview/insider-risk-management-settings-priority-users
```

---

## Microsoft Entra Administrative Roles

```text
https://learn.microsoft.com/entra/identity/role-based-access-control/
```

---

## Microsoft Purview Audit

```text
https://learn.microsoft.com/purview/audit-solutions-overview
```

---

## Microsoft Defender XDR

```text
https://learn.microsoft.com/defender-xdr/
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Privileged User Monitoring Implemented

✅ Administrative Activities Monitored

✅ Risk Indicators Configured

✅ Insider Risk Alerts Generated

✅ Audit Log Correlation Validated

✅ Investigation Workflow Completed

✅ Governance Controls Verified

✅ Ready for Lab 38 – Security Policy Violations & Risk Escalation Investigation

---

# 🎓 Key Takeaway

Privileged accounts possess the highest level of influence within enterprise environments and therefore require enhanced visibility, governance, and monitoring. Microsoft Purview Insider Risk Management enables organizations to detect risky administrative behaviors, investigate unusual privileged activities, correlate audit events, and strengthen Zero Trust governance through continuous oversight of high-impact identities. By integrating administrative telemetry, audit logs, compliance events, and behavioral analytics, organizations can significantly reduce insider threats originating from privileged access misuse.
