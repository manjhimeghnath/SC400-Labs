# 🔷 Lab 24: GDPR Data Loss Prevention (DLP) – Personal Identifiable Information (PII) Protection

> ## 🇪🇺 Protecting Personal Data and Enforcing GDPR Compliance Across Microsoft 365 with Microsoft Purview DLP

---

# 🎯 Executive Summary

Personal data is one of the most valuable and regulated categories of information in modern organizations. The European Union's General Data Protection Regulation (GDPR) establishes strict requirements for the collection, processing, storage, sharing, and protection of Personal Identifiable Information (PII).

Organizations that fail to protect personal data may face:

- Regulatory Fines
- Legal Liability
- Data Breach Notifications
- Reputational Damage
- Customer Trust Issues
- Compliance Violations

Microsoft Purview Data Loss Prevention (DLP) enables organizations to identify, classify, monitor, and protect personal information across Microsoft 365 workloads using built-in GDPR templates, Sensitive Information Types (SITs), policy enforcement, and incident reporting.

In this lab, you will deploy GDPR-focused DLP policies that protect personally identifiable information across:

✅ Exchange Online

✅ Microsoft Teams

✅ SharePoint Online

✅ OneDrive for Business

✅ Microsoft Edge

✅ Endpoint Devices

You will validate GDPR controls, test PII detection, monitor policy enforcement, review alerts, and assess compliance posture.

This lab closely aligns with real-world privacy programs implemented by multinational organizations, financial institutions, healthcare providers, consulting firms, and government organizations.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand GDPR Requirements

✅ Understand Personally Identifiable Information (PII)

✅ Configure GDPR DLP Policies

✅ Detect Personal Data

✅ Protect Customer Information

✅ Protect Employee Information

✅ Configure Policy Tips

✅ Configure Incident Reporting

✅ Monitor GDPR Violations

✅ Review Compliance Reports

✅ Strengthen Privacy Controls

✅ Support Zero Trust Data Protection

---

# 🏢 Business Scenario

Contoso Global Services operates across Europe and processes large volumes of customer and employee information.

Examples include:

| Business Unit | Data Processed |
|---------------|----------------|
| Human Resources | Employee Records |
| Customer Support | Customer Contacts |
| Finance | Client Information |
| Sales | Prospect Data |
| Marketing | Subscriber Information |

An internal assessment revealed that sensitive personal data is being shared through:

- Email Messages
- Microsoft Teams Chats
- SharePoint Libraries
- OneDrive Links

The Data Protection Officer (DPO) has requested deployment of GDPR-aligned controls capable of identifying and protecting PII regardless of where it is stored or shared.

As the Information Protection Administrator, your responsibility is to deploy and validate GDPR-focused DLP policies.

---

# 🏗️ GDPR Data Protection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Personal Data]

--> B[Microsoft Purview DLP]

B --> C[PII Detection]

B --> D[Sensitive Information Types]

B --> E[Content Inspection]

C --> F[DLP Policy Engine]

D --> F

E --> F

F --> G[Policy Enforcement]

G --> H[Policy Tips]

G --> I[Alerts]

G --> J[Incident Reports]

G --> K[Audit Logs]

K --> L[GDPR Compliance Monitoring]
```

---

# 🔍 Understanding GDPR and Personal Data

## What is GDPR?

The General Data Protection Regulation (GDPR) is a privacy regulation governing the processing and protection of personal data belonging to individuals in the European Economic Area (EEA).

GDPR emphasizes:

✅ Data Protection

✅ Privacy Rights

✅ Data Minimization

✅ Consent Management

✅ Data Breach Notification

✅ Personal Information Security

---

# 👤 Common PII Examples

## Customer Information

```text
First Name

Last Name

Email Address

Phone Number

Home Address

Customer ID
```

---

## Employee Information

```text
Employee ID

National ID

Passport Number

Date of Birth

Payroll Information
```

---

## Personal Identifiers

```text
EU Passport Number

EU Driver License

National Identification Number

Tax Identification Number
```

---

# 📊 GDPR DLP Protection Framework

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Shares Content]

--> B[PII Inspection]

--> C[Personal Data Identified]

--> D[Policy Match]

--> E[Warn User]

--> F[Block Activity]

--> G[Notify Compliance Team]

--> H[Create Audit Event]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview DLP
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Solutions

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

✅ Activity Explorer

✅ Audit Logging

---

## Recommended Previous Labs

✅ Lab 21 – DLP Fundamentals

✅ Lab 22 – Financial Data DLP

✅ Lab 23 – Healthcare Data DLP

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review GDPR Sensitive Information Types |
| Task 2 | Create GDPR DLP Policy |
| Task 3 | Configure PII Detection Rules |
| Task 4 | Configure Protection Actions |
| Task 5 | Configure Policy Tips |
| Task 6 | Configure Incident Reporting |
| Task 7 | Test GDPR Policy Matches |
| Task 8 | Validate Cross-Workload Protection |
| Task 9 | Review Compliance Reports |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review GDPR Sensitive Information Types

Navigate:

```text
Microsoft Purview

Data Classification
 └── Sensitive Information Types
```

---

Review:

```text
EU Passport Number

EU Driver License Number

National Identity Card Number

Tax Identification Number

Personally Identifiable Information
```

---

## Expected Outcome

GDPR-related SITs identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-GDPRSITs.png
```

---

# 🛠️ Task 2 – Create GDPR DLP Policy

Navigate:

```text
Data Loss Prevention
 └── Policies
```

---

Select:

```text
Create Policy
```

---

Choose Template:

```text
Privacy
```

or

```text
GDPR
```

---

Policy Name:

```text
GDPR PII Protection Policy
```

---

## Expected Outcome

Policy created successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-GDPRPolicy.png
```

---

# 🛠️ Task 3 – Configure PII Detection Rules

Add Conditions:

```text
Passport Number

National ID

Personal Data

Email Address

Phone Number
```

---

Threshold:

```text
1 Match or More
```

---

## Expected Outcome

PII identification configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-PIIDetection.png
```

---

# 🛠️ Task 4 – Configure Protection Actions

Configure:

✅ User Notification

✅ Restrict Sharing

✅ Block External Access

✅ Generate Incident Report

✅ Audit Logging

---

## Expected Outcome

Protection controls configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ProtectionActions.png
```

---

# 🛠️ Task 5 – Configure Policy Tips

Enable:

```text
Policy Tips
```

---

Message:

```text
This content appears to contain personal information protected by organizational privacy policies.
```

---

## Expected Outcome

Real-time user notifications enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-PolicyTips.png
```

---

# 🛠️ Task 6 – Configure Incident Reporting

Enable:

```text
Incident Reports
```

---

Recipients:

```text
Data Protection Officer

Compliance Team

Security Team
```

---

## Expected Outcome

GDPR violations reported.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-IncidentReports.png
```

---

# 🛠️ Task 7 – Test PII Detection

Create file:

```text
Name: John Smith

Passport Number:
EU123456789

Email:
john.smith@contoso.com

Phone:
+44 7777 123456
```

---

Attempt:

✅ Email

✅ Teams Message

✅ SharePoint Upload

✅ OneDrive Sharing

---

## Expected Outcome

Policy trigger generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-PIITest.png
```

---

# 🛠️ Task 8 – Validate Cross-Workload Protection

Review:

| Workload | Protection Status |
|-----------|-------------|
| Exchange | Protected |
| Teams | Protected |
| SharePoint | Protected |
| OneDrive | Protected |

---

## Expected Outcome

Consistent GDPR protection.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-WorkloadProtection.png
```

---

# 🛠️ Task 9 – Review Compliance Reports

Navigate:

```text
Microsoft Purview

Activity Explorer

Alerts

Audit
```

---

Review:

✅ DLP Matches

✅ Policy Triggers

✅ User Overrides

✅ GDPR Incidents

---

## Expected Outcome

Compliance events visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ComplianceReview.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document Findings:

| Control | Status |
|-----------|---------|
| PII Detection | Success |
| Policy Tips | Success |
| Incident Reporting | Success |
| Cross-Workload Protection | Success |
| Compliance Monitoring | Success |

---

## GDPR Outcome

✅ Personal Data Protected

✅ Privacy Controls Enforced

✅ Data Governance Improved

✅ Compliance Readiness Enhanced

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Modules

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

## Review DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Review DLP Rules

```powershell
Get-DlpComplianceRule
```

---

## Export GDPR Policies

```powershell
Get-DlpCompliancePolicy |
Export-Csv .\GDPRPolicies.csv `
-NoTypeInformation
```

---

## Export GDPR Rules

```powershell
Get-DlpComplianceRule |
Export-Csv .\GDPRRules.csv `
-NoTypeInformation
```

---

## Review DLP Status

```powershell
Get-DlpCompliancePolicy |
Format-Table Name,Mode,State
```

---

## Review Exchange Transport Rules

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

# 📊 GDPR Protection Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Personal Data]

--> B[DLP Inspection]

--> C[PII Detection]

--> D[Policy Match]

--> E[User Notification]

--> F[Block Sharing]

--> G[Generate Incident]

--> H[Audit Logging]

--> I[Compliance Reporting]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Test PII Data Only

Never utilize real customer information.

---

## ✅ Reuse Existing Microsoft 365 Tenant

Continue using the same developer environment.

---

## ✅ Start in Simulation Mode

Validate before blocking.

---

## ✅ Reuse Existing Test Files

Extend previous DLP labs.

---

## ✅ Minimize User Accounts

3–5 users are sufficient.

---

# 🔐 Security Best Practices

## Enable Incident Reporting

Privacy violations require rapid response.

---

## Keep Audit Logging Enabled

Supports investigations and compliance reviews.

---

## Review DLP Reports Regularly

Improve policy tuning.

---

## Restrict Oversharing

Especially through SharePoint and OneDrive.

---

## Combine DLP with Sensitivity Labels

Create layered protection.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| GDPR Policy Created | ✅ |
| PII Detection Configured | ✅ |
| Policy Tips Enabled | ✅ |
| Incident Reporting Enabled | ✅ |
| PII Protection Tested | ✅ |
| Cross-Workload Protection Verified | ✅ |
| Compliance Reports Reviewed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is GDPR?
2. What constitutes Personal Identifiable Information (PII)?
3. How can Microsoft Purview detect personal information?
4. Why should policy tips be enabled?
5. What actions can GDPR DLP enforce?
6. Why is audit logging critical for privacy programs?
7. How does DLP support GDPR compliance requirements?

---

# 📚 Further Learning Resources

## Microsoft Purview DLP

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## GDPR Compliance Documentation

```text
https://learn.microsoft.com/compliance/regulatory/gdpr
```

---

## Sensitive Information Types

```text
https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about
```

---

## Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Microsoft Purview Compliance Portal

```text
https://learn.microsoft.com/purview/
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ GDPR DLP Policy Implemented

✅ PII Detection Configured

✅ Policy Tips Enabled

✅ Incident Reporting Implemented

✅ Cross-Workload Protection Validated

✅ Compliance Monitoring Enabled

✅ Privacy Protection Enhanced

✅ Ready for Lab 25 – Advanced DLP Rule Tuning & Exception Management

---

# 🎓 Key Takeaway

GDPR Data Loss Prevention enables organizations to identify, monitor, and protect personal information wherever it resides across Microsoft 365. By combining Sensitive Information Types, policy automation, user guidance, incident reporting, and audit visibility, Microsoft Purview helps organizations strengthen privacy programs, reduce data exposure risks, and align with GDPR requirements while supporting broader Zero Trust Data Security and Microsoft Copilot governance initiatives.
