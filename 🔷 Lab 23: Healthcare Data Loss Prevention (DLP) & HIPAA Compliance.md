# 🔷 Lab 23: Healthcare Data Loss Prevention (DLP) & HIPAA Compliance

> ## 🏥 Protecting Protected Health Information (PHI) Across Microsoft 365 with Microsoft Purview DLP

---

# 🎯 Executive Summary

Healthcare organizations process enormous volumes of sensitive patient information every day. This data includes medical records, patient identifiers, treatment histories, insurance information, prescriptions, laboratory results, and healthcare billing records.

Unauthorized disclosure of Protected Health Information (PHI) can lead to:

- HIPAA Violations
- Regulatory Penalties
- Legal Liability
- Reputational Damage
- Patient Privacy Breaches

Microsoft Purview Data Loss Prevention (DLP) enables healthcare organizations to identify, monitor, and protect healthcare data across Microsoft 365 workloads through automated detection, policy enforcement, user notifications, and incident management.

In this lab, you will deploy a Healthcare Data DLP Policy designed to protect Protected Health Information (PHI) and support HIPAA compliance requirements across:

✅ Exchange Online

✅ Microsoft Teams

✅ SharePoint Online

✅ OneDrive for Business

✅ Microsoft Purview

By performing this lab, you will gain hands-on experience implementing healthcare-focused DLP controls used by hospitals, healthcare providers, pharmaceutical companies, insurance providers, research organizations, and healthcare IT service providers.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Protected Health Information (PHI)

✅ Understand HIPAA Compliance Requirements

✅ Configure Healthcare DLP Policies

✅ Detect Healthcare Information

✅ Protect Patient Records

✅ Configure Incident Reporting

✅ Configure Policy Tips

✅ Prevent PHI Data Leakage

✅ Monitor Healthcare DLP Events

✅ Investigate DLP Incidents

✅ Strengthen Regulatory Compliance

✅ Improve Healthcare Data Governance

---

# 🏢 Business Scenario

Contoso Healthcare Services manages patient information across multiple locations and departments.

Patient data is exchanged regularly through:

| Business Unit | Data Type |
|---------------|-----------|
| Patient Care | Medical Records |
| Human Resources | Employee Healthcare Data |
| Claims Processing | Insurance Information |
| Billing Department | Payment and Treatment Records |
| Research Division | Clinical Information |

Recent audits identified instances where healthcare information was inadvertently shared through:

- Email Messages
- Microsoft Teams Chats
- SharePoint Documents
- OneDrive Links

The organization's Compliance Officer has mandated implementation of Microsoft Purview DLP policies to safeguard PHI and maintain HIPAA compliance.

As the Information Protection Administrator, you are responsible for deploying healthcare-focused DLP controls.

---

# 🏗️ Healthcare DLP Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Healthcare Data]

--> B[Microsoft Purview DLP]

B --> C[PHI Detection]

B --> D[Patient Identifier Detection]

B --> E[Medical Record Detection]

B --> F[Insurance Information Detection]

C --> G[DLP Policy Engine]

D --> G

E --> G

F --> G

G --> H[Policy Enforcement]

H --> I[Notify User]

H --> J[Block Sharing]

H --> K[Generate Incident]

H --> L[Audit Activity]
```

---

# 🔍 Understanding Protected Health Information (PHI)

## What is PHI?

Protected Health Information (PHI) refers to health-related information tied to an identifiable individual.

Examples:

```text
Patient Name

Medical Record Number

Health Insurance Information

Prescription Data

Diagnosis Details

Treatment Records

Laboratory Results
```

---

# 📊 Common PHI Elements

| Information Type | Example |
|------------------|---------|
| Patient Name | John Smith |
| Medical Record Number | MRN-458923 |
| Insurance ID | INS-7754932 |
| Healthcare Claim Number | HCN-209843 |
| Prescription Information | Medication Details |
| Treatment Record | Clinical Information |

---

# 🛡️ HIPAA Protection Framework

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Healthcare Data]

--> B[Identify PHI]

--> C[DLP Inspection]

--> D[Policy Match]

--> E[Notify User]

--> F[Block Sharing]

--> G[Create Incident]

--> H[Compliance Monitoring]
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
| Security Administrator | Recommended |
| Information Protection Administrator | Recommended |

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

## Required Labs Completed

✅ Lab 21 – DLP Fundamentals

✅ Lab 22 – Financial Data DLP

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Healthcare SITs |
| Task 2 | Create HIPAA DLP Policy |
| Task 3 | Configure PHI Detection |
| Task 4 | Configure Healthcare Protection Rules |
| Task 5 | Configure Policy Tips |
| Task 6 | Configure Incident Reporting |
| Task 7 | Test PHI Detection |
| Task 8 | Test Cross-Workload Protection |
| Task 9 | Review Healthcare DLP Incidents |
| Task 10 | Create Compliance Findings Report |

---

# 🛠️ Task 1 – Review Healthcare Sensitive Information Types

Navigate:

```text
Microsoft Purview

Data Classification
 └── Sensitive Information Types
```

Review:

```text
U.S. Health Insurance Claim Number

Medical Record Number

Health Plan Beneficiary Number

Healthcare Identifier

Insurance Information
```

---

## Expected Outcome

Healthcare information types identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-HealthcareSITs.png
```

---

# 🛠️ Task 2 – Create HIPAA DLP Policy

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

Template:

```text
HIPAA
```

---

Policy Name:

```text
PHI Protection Policy
```

---

## Expected Outcome

Healthcare DLP policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-HIPAAPolicy.png
```

---

# 🛠️ Task 3 – Configure PHI Detection Rules

Add Conditions:

```text
Medical Record Number

Health Insurance Claim Number

Patient Information
```

---

Policy Mode:

```text
Test with Notifications
```

---

## Expected Outcome

PHI detection configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-PHIDetection.png
```

---

# 🛠️ Task 4 – Configure Healthcare Protection Controls

Configure Actions:

✅ Notify User

✅ Block External Sharing

✅ Restrict Access

✅ Generate Incident

✅ Log Activity

---

## Expected Outcome

Healthcare protections activated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ProtectionRules.png
```

---

# 🛠️ Task 5 – Configure Policy Tips

Enable:

```text
Policy Tips
```

---

User Warning:

```text
This content appears to contain healthcare information protected by organizational policy.
```

---

## Expected Outcome

End-user notifications configured.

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
Compliance Team

Security Team

Healthcare Privacy Officer
```

---

## Expected Outcome

PHI incidents reported.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-IncidentReporting.png
```

---

# 🛠️ Task 7 – Test PHI Detection

Create test document:

```text
Patient Name: John Smith

Medical Record Number:
MRN-458923

Insurance ID:
INS-993421
```

---

Attempt to:

✅ Email

✅ Teams Chat

✅ SharePoint Upload

✅ OneDrive Sharing

---

## Expected Outcome

Healthcare DLP rule triggered.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-PHITest.png
```

---

# 🛠️ Task 8 – Validate Cross-Workload Protection

Test:

| Workload | Protection |
|-----------|------------|
| Exchange | DLP Match |
| Teams | DLP Match |
| SharePoint | DLP Match |
| OneDrive | DLP Match |

---

## Expected Outcome

Protection consistent across workloads.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-CrossWorkloadProtection.png
```

---

# 🛠️ Task 9 – Review DLP Incidents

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

✅ User Override Attempts

✅ Incident Notifications

---

## Expected Outcome

Healthcare incidents visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-IncidentReview.png
```

---

# 🛠️ Task 10 – Create Compliance Findings Report

---

Document Findings:

| Control | Status |
|-----------|---------|
| HIPAA Detection | Success |
| PHI Protection | Success |
| Policy Tips | Success |
| Incident Reporting | Success |
| DLP Monitoring | Success |

---

## Compliance Outcome

✅ HIPAA Controls Validated

✅ PHI Protection Enabled

✅ Regulatory Readiness Improved

✅ Data Exposure Risks Reduced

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

## Export Healthcare DLP Policies

```powershell
Get-DlpCompliancePolicy |
Export-Csv .\HealthcareDLPPolicies.csv `
-NoTypeInformation
```

---

## Export Healthcare DLP Rules

```powershell
Get-DlpComplianceRule |
Export-Csv .\HealthcareDLPRules.csv `
-NoTypeInformation
```

---

## Review Policy States

```powershell
Get-DlpCompliancePolicy |
Format-Table Name,Mode,State
```

---

## Review Incident Reports

```powershell
Get-DlpComplianceRule
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Healthcare DLP Enforcement Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Patient Information]

--> B[DLP Inspection]

--> C[PHI Detection]

--> D[Policy Match]

--> E[Notify User]

--> F[Block Action]

--> G[Create Incident]

--> H[Audit Trail]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Test Healthcare Data

Use fictional PHI only.

---

## ✅ Avoid Real Patient Information

Never use production healthcare data.

---

## ✅ Use Existing Developer Tenant

Perform all testing in a lab environment.

---

## ✅ Reuse Existing Workloads

Leverage configured Exchange, Teams, OneDrive, and SharePoint environments.

---

## ✅ Start Policies in Simulation Mode

Validate before enforcement.

---

# 🔐 Security Best Practices

## Protect Healthcare Information by Default

Apply DLP proactively.

---

## Enable Incident Reporting

Healthcare breaches require rapid investigation.

---

## Review DLP Matches Frequently

Reduce false positives.

---

## Integrate DLP with Sensitivity Labels

Improve protection depth.

---

## Maintain Audit Logs

Support compliance investigations.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| HIPAA Policy Created | ✅ |
| PHI Detection Configured | ✅ |
| Policy Tips Enabled | ✅ |
| Incident Reporting Enabled | ✅ |
| DLP Protection Tested | ✅ |
| Healthcare Incidents Logged | ✅ |
| Cross-Workload Protection Verified | ✅ |
| Findings Report Completed | ✅ |

---

# 🎯 Knowledge Check

1. What is Protected Health Information (PHI)?
2. Why is HIPAA important for healthcare organizations?
3. How can Microsoft Purview detect PHI?
4. What actions can healthcare DLP enforce?
5. Why should policy tips be enabled?
6. How do incident reports support compliance?
7. Why should healthcare DLP begin in simulation mode?

---

# 📚 Further Learning Resources

## Microsoft Purview DLP Overview

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## HIPAA Policy Templates

```text
https://learn.microsoft.com/purview/dlp-policy-reference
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

## Microsoft Purview Compliance Documentation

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

✅ Healthcare DLP Implemented

✅ PHI Detection Validated

✅ HIPAA Controls Configured

✅ Policy Tips Enabled

✅ Incident Reporting Configured

✅ Cross-Workload Protection Tested

✅ Regulatory Readiness Improved

✅ Ready for Lab 24 – GDPR & Personal Data Protection DLP

---

# 🎓 Key Takeaway

Healthcare Data Loss Prevention is a critical component of modern healthcare cybersecurity and compliance programs. By leveraging Microsoft Purview DLP, healthcare organizations can automatically identify, protect, and monitor Protected Health Information (PHI) across Microsoft 365 services, reducing the risk of data exposure while supporting HIPAA compliance, patient privacy, and Zero Trust data protection principles.
