# 🔷 Lab 21: Data Loss Prevention (DLP) Fundamentals

> ## 🛡️ Protecting Sensitive Information Across Exchange, Teams, SharePoint, and OneDrive with Microsoft Purview DLP

---

# 🎯 Executive Summary

Data Loss Prevention (DLP) is one of the most critical capabilities within Microsoft Purview for preventing accidental or intentional exposure of sensitive information.

Organizations today face increasing risks from:

- Email Data Leakage
- Oversharing in Microsoft Teams
- Uncontrolled File Sharing
- Insider Threats
- Regulatory Compliance Violations
- AI Data Exposure Risks

Microsoft Purview DLP enables organizations to identify, monitor, and protect sensitive information across Microsoft 365 workloads including:

✅ Exchange Online

✅ Microsoft Teams

✅ SharePoint Online

✅ OneDrive for Business

✅ Microsoft Edge

✅ Endpoint Devices

By leveraging Sensitive Information Types (SITs), Trainable Classifiers, Sensitivity Labels, and Activity Monitoring, Microsoft Purview DLP helps organizations enforce security controls where data resides and where users interact with it.

In this lab, you will deploy your first enterprise-wide DLP policy protecting regulated information such as Credit Card Numbers, Aadhaar Numbers, PAN Numbers, and financial data across Exchange, Teams, SharePoint, and OneDrive.

Upon completion, you will have established a foundational DLP framework ready for advanced DLP, Endpoint DLP, Adaptive Protection, Insider Risk Management, and Microsoft Copilot governance initiatives.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview DLP

✅ Understand Data Leakage Risks

✅ Configure DLP Policies

✅ Protect Exchange Online

✅ Protect Microsoft Teams

✅ Protect SharePoint Online

✅ Protect OneDrive for Business

✅ Understand Policy Tips

✅ Configure User Notifications

✅ Understand DLP Incident Reporting

✅ Validate Policy Matches

✅ Support Zero Trust Data Protection

---

# 🏢 Business Scenario

Contoso Financial Services recently completed an Information Protection deployment using:

- Sensitivity Labels
- Auto Labeling
- Encryption
- Rights Management

However, the security team discovered that users can still accidentally share sensitive information through various collaboration channels.

Recent incidents involved:

| Data Type | Exposure Method |
|------------|----------------|
| Credit Card Data | Email |
| PAN Number | Teams Chat |
| Aadhaar Information | OneDrive Sharing |
| Financial Reports | SharePoint Collaboration |

The Chief Information Security Officer (CISO) requires a centralized mechanism that detects and prevents sensitive information from leaving organizational boundaries.

As the Information Security Administrator, you are responsible for implementing Microsoft Purview DLP to secure all primary Microsoft 365 workloads.

---

# 🏗️ Microsoft Purview DLP Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview DLP]

--> B[Exchange Online]

--> C[Microsoft Teams]

--> D[SharePoint Online]

--> E[OneDrive]

B --> F[Email Inspection]

C --> G[Chat Inspection]

D --> H[Document Inspection]

E --> I[File Inspection]

F --> J[SIT Detection]
G --> J
H --> J
I --> J

J --> K[Policy Enforcement]

K --> L[User Notification]

K --> M[Incident Reporting]

K --> N[Activity Logging]
```

---

# 🔍 Understanding Microsoft Purview DLP

## What is Data Loss Prevention?

Data Loss Prevention (DLP) is a policy-based security capability that identifies and protects sensitive information from unauthorized sharing, transmission, or exposure.

DLP works by:

```text
1. Inspect Content

2. Identify Sensitive Data

3. Apply Rules

4. Trigger Actions

5. Generate Audit Records
```

---

# 📊 Supported Microsoft 365 Locations

| Location | Protection Supported |
|-----------|-------------|
| Exchange Online | ✅ |
| Microsoft Teams | ✅ |
| SharePoint Online | ✅ |
| OneDrive for Business | ✅ |
| Endpoint Devices | ✅ |
| Microsoft Edge | ✅ |

---

# 🛡️ DLP Processing Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Action]

--> B[DLP Inspection]

--> C[Sensitive Data Found]

--> D[Policy Match]

--> E[Policy Action]

E --> F[Allow]

E --> G[Block]

E --> H[Warn]

E --> I[Notify]

I --> J[Audit Event]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview DLP
- Microsoft 365 E5 Compliance
- Microsoft Purview Information Protection

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Information Protection Administrator | Recommended |
| Security Administrator | Recommended |

---

## Required Services

✅ Exchange Online

✅ Microsoft Teams

✅ SharePoint Online

✅ OneDrive for Business

✅ Microsoft Purview

---

## Required Labs Completed

✅ Labs 01 – 20

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|------------|
| Task 1 | Review DLP Templates |
| Task 2 | Create DLP Policy |
| Task 3 | Configure Exchange Protection |
| Task 4 | Configure Teams Protection |
| Task 5 | Configure SharePoint Protection |
| Task 6 | Configure OneDrive Protection |
| Task 7 | Configure User Notifications |
| Task 8 | Test Data Leakage Scenarios |
| Task 9 | Review DLP Alerts |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review DLP Policy Templates

---

Navigate:

```text
Microsoft Purview
 └── Data Loss Prevention
      └── Policies
```

---

Review Templates:

```text
Financial Data

Privacy Data

GDPR

PCI-DSS

HIPAA
```

---

## Expected Outcome

Understanding of built-in policy templates.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-DLPTemplates.png
```

---

# 🛠️ Task 2 – Create DLP Policy

---

Select:

```text
Create Policy
```

---

Template:

```text
Financial Data
```

---

Policy Name:

```text
Enterprise DLP Protection
```

---

## Expected Outcome

DLP policy created successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-DLPPolicyCreation.png
```

---

# 🛠️ Task 3 – Configure Exchange Protection

---

Select Location:

```text
Exchange Online
```

---

Configure Rule:

```text
Credit Card Number

India PAN Number

Aadhaar Number
```

---

Action:

```text
Notify User
```

---

## Expected Outcome

Email protection enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ExchangeProtection.png
```

---

# 🛠️ Task 4 – Configure Microsoft Teams Protection

---

Enable:

```text
Teams Chat Protection
```

---

Configure:

```text
Financial Information

Personal Information
```

---

Action:

```text
Block Sharing
```

---

## Expected Outcome

Teams DLP active.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-TeamsProtection.png
```

---

# 🛠️ Task 5 – Configure SharePoint Protection

---

Select:

```text
SharePoint Online
```

---

Protect:

```text
Financial Documents

Contracts

Customer Information
```

---

Action:

```text
Restrict Sharing
```

---

## Expected Outcome

SharePoint DLP configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-SharePointProtection.png
```

---

# 🛠️ Task 6 – Configure OneDrive Protection

---

Enable:

```text
OneDrive for Business
```

---

Protect:

```text
Sensitive Documents

Personal Information
```

---

Action:

```text
Block External Sharing
```

---

## Expected Outcome

OneDrive DLP enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-OneDriveProtection.png
```

---

# 🛠️ Task 7 – Configure User Notifications

---

Enable:

```text
Policy Tips
```

---

Configure:

```text
User Notification

Admin Alert

Incident Reports
```

---

## Expected Outcome

Real-time notifications enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-PolicyTips.png
```

---

# 🛠️ Task 8 – Test DLP Violations

---

### Test Credit Card Data

```text
4111-1111-1111-1111
```

---

### Test PAN

```text
ABCDE1234F
```

---

### Test Aadhaar

```text
1234 5678 9012
```

---

Attempt to:

✅ Send Email

✅ Post Teams Message

✅ Share SharePoint File

✅ Share OneDrive File

---

## Expected Outcome

DLP actions triggered.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-DLPTesting.png
```

---

# 🛠️ Task 9 – Review DLP Alerts

---

Navigate:

```text
Microsoft Purview

Alerts

Activity Explorer
```

---

Review:

✅ DLP Matches

✅ User Actions

✅ Policy Triggers

✅ Incidents

---

## Expected Outcome

DLP enforcement events visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-DLPAlerts.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document findings.

| Workload | Protection Status |
|-----------|----------------|
| Exchange Online | Protected |
| Teams | Protected |
| SharePoint Online | Protected |
| OneDrive | Protected |

---

## Security Outcome

✅ Enterprise DLP Operational

✅ Sensitive Information Protected

✅ Incidents Logged

✅ Policies Validated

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

## Connect Exchange Online

```powershell
Connect-ExchangeOnline
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Policy.Read.All,Directory.Read.All
```

---

## Review Existing DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Review DLP Rules

```powershell
Get-DlpComplianceRule
```

---

## Export DLP Policies

```powershell
Get-DlpCompliancePolicy |
Export-Csv .\DLPPolicies.csv `
-NoTypeInformation
```

---

## Export DLP Rules

```powershell
Get-DlpComplianceRule |
Export-Csv .\DLPRules.csv `
-NoTypeInformation
```

---

## Review Compliance Policies

```powershell
Get-DlpCompliancePolicy |
Format-Table Name,Mode,State
```

---

## Review Exchange Mail Flow Rules

```powershell
Get-TransportRule
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Enterprise DLP Protection Model

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Exchange]

--> E[DLP Engine]

B[Teams]

--> E

C[SharePoint]

--> E

D[OneDrive]

--> E

E --> F[Sensitive Data Detection]

F --> G[Policy Enforcement]

G --> H[User Notification]

G --> I[Incident Report]

G --> J[Audit Trail]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Developer Tenant

Perform all workload testing within one tenant.

---

## ✅ Reuse Test Documents

Use:

- PAN Files
- Aadhaar Samples
- Credit Card Examples
- Financial Reports

Created during previous labs.

---

## ✅ Start in Simulation Mode

Validate policies before enforcing.

---

## ✅ Limit Test Users

3–5 users sufficient.

---

## ✅ Reuse Existing Labels

Avoid redundant configurations.

---

# 🔐 Security Best Practices

## Start With Audit Mode

Observe behavior before blocking users.

---

## Use Policy Tips

Educate users during enforcement.

---

## Prioritize High-Risk Data

Examples:

- Financial Information
- Customer Data
- Employee Records
- Legal Documents

---

## Monitor Alerts Regularly

Review incident trends.

---

## Align DLP with Business Policies

Map rules to regulatory requirements.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| DLP Policy Created | ✅ |
| Exchange Protected | ✅ |
| Teams Protected | ✅ |
| SharePoint Protected | ✅ |
| OneDrive Protected | ✅ |
| Policy Tips Enabled | ✅ |
| DLP Alerts Generated | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Microsoft Purview DLP?
2. Which Microsoft 365 workloads support DLP?
3. Why should policies begin in Audit Mode?
4. How do Policy Tips reduce user risk?
5. What actions can DLP enforce?
6. How does DLP complement Sensitivity Labels?
7. Why is DLP critical for Microsoft Copilot governance?

---

# 📚 Further Learning Resources

## Microsoft Purview DLP Overview

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## Microsoft Purview DLP Policies

```text
https://learn.microsoft.com/purview/dlp-create-deploy-policy
```

---

## DLP for Teams

```text
https://learn.microsoft.com/purview/dlp-microsoft-teams
```

---

## Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Microsoft Purview Activity Explorer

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

✅ Microsoft Purview DLP Deployed

✅ Exchange Protection Configured

✅ Teams Protection Configured

✅ SharePoint Protection Configured

✅ OneDrive Protection Configured

✅ Policy Tips Enabled

✅ DLP Violations Tested

✅ Enterprise Data Protection Baseline Established

✅ Ready for Lab 22 – DLP Policy Rule Tuning & Advanced Conditions

---

# 🎓 Key Takeaway

Microsoft Purview Data Loss Prevention (DLP) provides a unified security framework for protecting sensitive information across Exchange Online, Microsoft Teams, SharePoint Online, and OneDrive for Business. By combining content inspection, sensitive information detection, policy enforcement, user education, and audit visibility, DLP serves as a foundational element of Zero Trust Data Security, regulatory compliance, Insider Risk Management, and Microsoft Copilot governance.
