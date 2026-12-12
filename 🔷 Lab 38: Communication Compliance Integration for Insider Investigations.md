# 🔷 Lab 38: Communication Compliance Integration for Insider Investigations

> ## 💬 Integrating Microsoft Purview Communication Compliance with Insider Risk Management for Advanced Insider Threat Investigations

---

# 🎯 Executive Summary

Insider risk investigations often focus on file activities, endpoint behavior, USB transfers, and data exfiltration attempts. However, many insider threat indicators first appear through user communications before data theft, policy violations, or malicious activities occur.

Examples include:

- Sharing Sensitive Information
- Inappropriate Workplace Communications
- Regulatory Violations
- Collusion Attempts
- Harassment or Threatening Communications
- Insider Planning Activities
- Data Leakage Discussions
- Unauthorized Information Sharing

Microsoft Purview Communication Compliance helps organizations detect problematic communications across Microsoft 365 workloads and integrate those findings into Insider Risk Management investigations.

Communication Compliance can monitor:

✅ Microsoft Teams Messages

✅ Exchange Online Emails

✅ Copilot Interactions (supported workloads)

✅ Third-Party Communication Channels (where configured)

✅ File Attachments

✅ Regulatory Communication Risks

✅ Sensitive Information Sharing

✅ Insider Threat Behavioral Indicators

In this lab, you will configure Communication Compliance policies, review policy matches, integrate Communication Compliance alerts with Insider Risk investigations, and conduct a complete communication-based insider investigation workflow.

This lab mirrors real-world compliance monitoring programs commonly deployed in financial services, healthcare, government, legal firms, defense contractors, and highly regulated industries.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Communication Compliance

✅ Understand Insider Risk Investigation Workflows

✅ Create Communication Compliance Policies

✅ Monitor Teams and Email Communications

✅ Detect Sensitive Content Sharing

✅ Review Communication Alerts

✅ Integrate Communication Signals with Insider Risk

✅ Investigate Risk Cases

✅ Analyze Behavioral Indicators

✅ Support Regulatory Monitoring

✅ Improve Insider Threat Detection

✅ Strengthen Compliance Governance

---

# 🏢 Business Scenario

Contoso Financial Services recently deployed:

- Microsoft Purview DLP
- Endpoint DLP
- Insider Risk Management
- Records Management
- Information Protection

During an insider risk investigation, the compliance team discovered that suspicious employee communications occurred before large data transfers.

Examples included:

| Communication Type | Risk Indicator |
|-------------------|---------------|
| Sharing Client Data | High |
| Discussing Data Exports | Critical |
| Sharing Internal Documents | High |
| Coordinating Unauthorized Transfers | Critical |
| Policy Violation Discussions | High |
| Inappropriate Communication | Medium |

Management requires communication monitoring to supplement existing Insider Risk capabilities.

As an Insider Risk Investigator, your responsibility is to monitor communications, investigate alerts, and assess behavioral indicators that may indicate insider threats.

---

# 🏗️ Communication Compliance Investigation Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Teams]

--> D[Communication Compliance]

B[Exchange Online]

--> D

C[Copilot Interactions]

--> D

D --> E[Policy Match]

E --> F[Alert]

F --> G[Insider Risk Management]

G --> H[Case Investigation]

H --> I[Evidence Review]

I --> J[Risk Assessment]
```

---

# 🔍 Understanding Communication Compliance

## What is Communication Compliance?

Microsoft Purview Communication Compliance helps organizations identify communication risks through policy-based detection and machine learning.

The platform can detect:

✅ Sensitive Information Sharing

✅ Regulatory Violations

✅ Harassment

✅ Threats

✅ Offensive Content

✅ Data Leakage Indicators

✅ Insider Threat Indicators

✅ Suspicious Conversations

---

# 📊 Communication Risk Categories

| Category | Description |
|-----------|------------|
| Sensitive Information | Protected Data Shared |
| Regulatory Communications | Compliance Violations |
| Insider Risk Indicators | Potential Data Theft Discussion |
| Harassment | Workplace Conduct Issues |
| Threats | Abusive or Harmful Content |
| Policy Violations | Non-Compliant Messages |

---

# 🛡️ Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Communication Sent]

--> B[Communication Compliance Review]

--> C[Policy Match]

--> D[Alert Generated]

--> E[Investigation]

--> F[Communication Evidence]

--> G[Insider Risk Correlation]

--> H[Case Resolution]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Communication Compliance
- Microsoft Purview Compliance Suite
- Microsoft 365 E5 Compliance

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Communication Compliance Administrator | Required |
| Insider Risk Administrator | Recommended |
| Communication Reviewer | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Communication Compliance

✅ Insider Risk Management

✅ Exchange Online

✅ Microsoft Teams

✅ Audit Logging

✅ Microsoft Entra ID

✅ Activity Explorer

---

## Recommended Previous Labs

✅ Lab 34 – Insider Risk Foundation

✅ Lab 35 – Data Theft Detection

✅ Lab 36 – Departing Employee Risk

✅ Lab 37 – Privileged User Monitoring

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Enable Communication Compliance |
| Task 2 | Review Built-In Templates |
| Task 3 | Create Sensitive Information Policy |
| Task 4 | Configure Communication Reviewers |
| Task 5 | Configure Insider Risk Integration |
| Task 6 | Generate Communication Events |
| Task 7 | Review Communication Alerts |
| Task 8 | Investigate Communication Matches |
| Task 9 | Correlate Insider Risk Signals |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Enable Communication Compliance

Navigate:

```text
Microsoft Purview
 └── Communication Compliance
```

---

Review:

✅ Roles

✅ Reviewers

✅ Policies

✅ Alerts

---

## Expected Outcome

Communication Compliance environment ready.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-CommunicationComplianceOverview.png
```

---

# 🛠️ Task 2 – Review Built-In Templates

Navigate:

```text
Policies
 └── Create Policy
```

---

Review Templates:

✅ Sensitive Information

✅ Regulatory Compliance

✅ Insider Risk

✅ Harassment

✅ Offensive Language

---

## Expected Outcome

Available policy templates understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-Templates.png
```

---

# 🛠️ Task 3 – Create Sensitive Information Policy

Create Policy:

```text
Insider Communication Monitoring
```

---

Monitor:

✅ Teams Messages

✅ Exchange Online

✅ Attachments

---

Content Match:

```text
Sensitive Information Types

Confidential Terms

Internal Project Names
```

---

## Expected Outcome

Monitoring policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-PolicyCreation.png
```

---

# 🛠️ Task 4 – Configure Communication Reviewers

Assign:

```text
Compliance Analyst

Communication Reviewer

Insider Risk Investigator
```

---

Enable:

```text
Escalation Workflow
```

---

## Expected Outcome

Review process established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-Reviewers.png
```

---

# 🛠️ Task 5 – Configure Insider Risk Integration

Enable:

```text
Communication Compliance Signals
```

---

Integrate:

✅ Insider Risk Policies

✅ Risk Alerts

✅ Behavioral Indicators

---

## Expected Outcome

Cross-solution integration configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-IRMIntegration.png
```

---

# 🛠️ Task 6 – Generate Communication Events

Create Test Messages:

```text
Discussion of Data Export

Sensitive Financial Information

Internal Confidential Data

Contract Repository Transfer
```

---

Channels:

✅ Teams Chat

✅ Email

---

## Expected Outcome

Communication matches triggered.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-TestMessages.png
```

---

# 🛠️ Task 7 – Review Communication Alerts

Navigate:

```text
Communication Compliance
 └── Alerts
```

---

Review:

✅ Severity

✅ Sender

✅ Recipient

✅ Match Type

✅ Policy

---

## Expected Outcome

Communication alerts generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-Alerts.png
```

---

# 🛠️ Task 8 – Investigate Communication Matches

Review:

```text
Message Context

Attachments

Conversation Timeline

Matched Content
```

---

Determine:

✅ Risk Level

✅ User Intent

✅ Context

✅ Escalation Need

---

## Expected Outcome

Communication investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-Investigation.png
```

---

# 🛠️ Task 9 – Correlate Insider Risk Signals

Compare:

```text
Communication Alert

Endpoint DLP Events

Insider Risk Alerts

User Timeline
```

---

Identify:

✅ Related Activities

✅ Risk Trends

✅ Behavioral Patterns

---

## Expected Outcome

Cross-signal analysis completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-Correlation.png
```

---

# 🛠️ Task 10 – Create Findings Report

Document:

| Control | Status |
|-----------|---------|
| Policy Created | Success |
| Alerts Generated | Success |
| Communication Reviewed | Success |
| Insider Risk Integrated | Success |
| Investigation Completed | Success |

---

## Security Outcome

✅ Communication Monitoring Operational

✅ Insider Risk Visibility Improved

✅ Review Process Validated

✅ Investigation Procedures Established

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Communication Compliance administration is primarily performed through Microsoft Purview. PowerShell is commonly used to support auditing, user inventory reviews, and investigation preparation.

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

## Review Users

```powershell
Get-MgUser -All
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Export-Csv .\CommunicationComplianceUsers.csv `
-NoTypeInformation
```

---

## Export Role Groups

```powershell
Get-RoleGroup |
Export-Csv .\ComplianceRoleGroups.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Communication Compliance Investigation Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Communication Activity]

--> B[Communication Compliance]

--> C[Policy Match]

--> D[Alert]

--> E[Reviewer Investigation]

--> F[Insider Risk Correlation]

--> G[Risk Assessment]

--> H[Case Management]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Test Users

Use Insider Risk pilot users.

---

## ✅ Use Existing Test Messages

Avoid creating large datasets.

---

## ✅ Leverage Existing DLP Policies

Reuse classification and detection rules.

---

## ✅ Start With Small Reviewer Groups

Minimize operational complexity.

---

## ✅ Conduct Testing in Developer Tenant

Avoid production reviews.

---

# 🔐 Security Best Practices

## Apply Least Privilege

Limit reviewer access.

---

## Protect Privacy

Follow privacy-by-design principles.

---

## Correlate Multiple Signals

Avoid decisions based solely on communication content.

---

## Review Escalations Carefully

Validate business context before action.

---

## Maintain Audit Trails

Ensure investigations remain defensible.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Communication Compliance Enabled | ✅ |
| Policy Created | ✅ |
| Reviewers Assigned | ✅ |
| Insider Risk Integration Enabled | ✅ |
| Test Communications Generated | ✅ |
| Alerts Triggered | ✅ |
| Investigation Performed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Microsoft Purview Communication Compliance?
2. How does Communication Compliance support Insider Risk investigations?
3. What types of communications can be monitored?
4. Why is reviewer assignment important?
5. How should communication alerts be investigated?
6. Why should communication signals be correlated with DLP and Insider Risk events?
7. How does Communication Compliance support compliance programs?

---

# 📚 Further Learning Resources

## Microsoft Purview Communication Compliance

```text
https://learn.microsoft.com/purview/communication-compliance
```

---

## Communication Compliance Policies

```text
https://learn.microsoft.com/purview/communication-compliance-policies
```

---

## Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Microsoft Purview Compliance Portal

```text
https://learn.microsoft.com/purview/
```

---

## Audit Solutions

```text
https://learn.microsoft.com/purview/audit-solutions-overview
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Communication Compliance Configured

✅ Insider Risk Integration Enabled

✅ Compliance Policies Created

✅ Alerts Generated and Reviewed

✅ Communication Investigations Completed

✅ Cross-Signal Correlation Performed

✅ Governance Controls Verified

✅ Ready for Lab 39 – Information Barriers & Restricted Communications

---

# 🎓 Key Takeaway

Microsoft Purview Communication Compliance adds a critical behavioral layer to Insider Risk Management by providing visibility into potentially risky communications before, during, and after security events occur. When integrated with Insider Risk, DLP, Endpoint DLP, and Audit solutions, organizations gain deeper investigative context and stronger capabilities for detecting insider threats, regulatory violations, and compliance risks while maintaining privacy-aware governance and oversight.
