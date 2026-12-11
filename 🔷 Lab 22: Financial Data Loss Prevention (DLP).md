# 🔷 Lab 22: Financial Data Loss Prevention (DLP)

> ## 💳 Protecting Payment Card Data and Banking Information Across Microsoft 365 Using Microsoft Purview DLP

---

# 🎯 Executive Summary

Financial information is among the most highly regulated and targeted categories of data within modern organizations. Accidental disclosure of credit card numbers, bank account details, SWIFT codes, IBANs, and financial statements can lead to regulatory penalties, financial losses, reputational damage, and compliance violations.

Microsoft Purview Data Loss Prevention (DLP) helps organizations detect, monitor, and protect sensitive financial information across:

✅ Exchange Online

✅ Microsoft Teams

✅ SharePoint Online

✅ OneDrive for Business

✅ Endpoint Devices

✅ Microsoft Edge

In this lab, you will design and deploy a Financial Data DLP Policy that protects cardholder data and banking information using built-in Sensitive Information Types (SITs), policy tips, incident reporting, and automated protection actions.

This lab closely aligns with real-world PCI-DSS, financial compliance, banking security, and enterprise information protection requirements.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Financial Data DLP

✅ Understand PCI-DSS Related Controls

✅ Configure Cardholder Data Protection

✅ Protect Banking Information

✅ Configure Financial Data Detection Rules

✅ Implement DLP Policy Tips

✅ Generate Financial Data Incidents

✅ Monitor DLP Activities

✅ Review DLP Reports

✅ Implement Regulatory Controls

✅ Reduce Data Leakage Risks

✅ Support Zero Trust Data Protection

---

# 🏢 Business Scenario

Contoso Financial Services processes:

- Credit Card Transactions
- Customer Banking Records
- Vendor Payment Information
- Financial Statements
- Treasury Reports

Recent compliance audits revealed that employees occasionally share sensitive financial information through email, Teams chats, SharePoint, and OneDrive without appropriate controls.

The CISO has mandated implementation of a dedicated Financial Data Protection Program to detect and prevent unauthorized sharing of:

| Data Type | Risk Level |
|------------|-----------|
| Credit Card Numbers | Critical |
| Debit Card Numbers | Critical |
| Bank Account Details | High |
| SWIFT Codes | High |
| IBAN Numbers | High |
| Financial Reports | Medium |

As the Information Security Administrator, your responsibility is to deploy and validate financial data protection controls across Microsoft 365.

---

# 🏗️ Financial Data DLP Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Financial Information]

--> B[Microsoft Purview DLP]

B --> C[Credit Card Detection]

B --> D[Bank Account Detection]

B --> E[SWIFT Detection]

B --> F[IBAN Detection]

C --> G[DLP Policy Engine]

D --> G

E --> G

F --> G

G --> H[Policy Enforcement]

H --> I[Notify User]

H --> J[Block Sharing]

H --> K[Generate Incident]

H --> L[Audit Logs]
```

---

# 🔍 Understanding Financial Data Protection

## Why Financial Data Requires Special Protection

Financial data is frequently targeted because it can be used for:

- Fraud
- Identity Theft
- Financial Crime
- Regulatory Violations
- Security Breaches

Common compliance standards include:

| Standard | Purpose |
|-----------|-------------|
| PCI-DSS | Payment Card Security |
| GDPR | Personal Data Protection |
| SOX | Financial Controls |
| ISO 27001 | Information Security |
| RBI Guidelines | Banking Security Controls |

---

# 💳 Financial Information Types Used in This Lab

## Card Data

Examples:

```text
Credit Card Number

Debit Card Number

MasterCard Number

Visa Card Number

American Express
```

---

## Banking Data

Examples:

```text
Bank Account Number

SWIFT Code

IBAN Number

Routing Number

Payment Reference
```

---

# 📊 DLP Policy Decision Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Shares Content]

--> B[DLP Content Inspection]

--> C[Financial Data Detected]

--> D[Policy Evaluation]

D --> E[Allow]

D --> F[Warn User]

D --> G[Block Action]

D --> H[Generate Alert]

H --> I[Compliance Review]
```

---

# ✅ Prerequisites

## Licensing

One of the following:

- Microsoft 365 E5
- Microsoft Purview DLP
- Microsoft 365 E5 Compliance
- Microsoft 365 Developer Tenant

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

---

## Required Labs Completed

✅ Lab 03 – Sensitive Information Types

✅ Lab 21 – DLP Fundamentals

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Financial SITs |
| Task 2 | Create Financial Data DLP Policy |
| Task 3 | Configure Credit Card Protection |
| Task 4 | Configure Banking Information Protection |
| Task 5 | Configure User Notifications |
| Task 6 | Configure Incident Reporting |
| Task 7 | Test Credit Card Detection |
| Task 8 | Test Banking Information Detection |
| Task 9 | Review DLP Activity |
| Task 10 | Create Compliance Findings Report |

---

# 🛠️ Task 1 – Review Financial Sensitive Information Types

Navigate:

```text
Microsoft Purview

Data Classification
 └── Sensitive Information Types
```

Review:

```text
Credit Card Number

SWIFT Code

IBAN

Bank Account Number
```

---

## Expected Outcome

Understanding of built-in financial detection capabilities.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-FinancialSITs.png
```

---

# 🛠️ Task 2 – Create Financial Data DLP Policy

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
Financial Data
```

---

Name:

```text
Financial Data Protection Policy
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

# 🛠️ Task 3 – Configure Credit Card Protection

Add Rule:

```text
Credit Card Number
```

---

Condition:

```text
1 Match or More
```

---

Action:

```text
Block External Sharing

Notify User

Generate Incident
```

---

## Expected Outcome

Credit card protection activated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-CreditCardRule.png
```

---

# 🛠️ Task 4 – Configure Banking Information Protection

Add Conditions:

```text
SWIFT Code

IBAN

Bank Account Number
```

---

Actions:

```text
Notify User

Block Sharing

Restrict Access
```

---

## Expected Outcome

Banking details protected.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-BankingProtection.png
```

---

# 🛠️ Task 5 – Configure User Notifications

Enable:

```text
Policy Tips
```

---

Configure:

✅ User Notifications

✅ Email Alerts

✅ Compliance Notifications

---

## Expected Outcome

User awareness mechanism enabled.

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
Security Team

Compliance Team
```

---

## Expected Outcome

Financial DLP incidents logged.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-IncidentReporting.png
```

---

# 🛠️ Task 7 – Test Credit Card Protection

Create test document.

Example:

```text
Customer Card Details

4111-1111-1111-1111
```

---

Attempt:

✅ Email

✅ Teams Message

✅ SharePoint Upload

✅ OneDrive Sharing

---

## Expected Outcome

DLP match generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-CardDataDetection.png
```

---

# 🛠️ Task 8 – Test Banking Information Protection

Create sample file:

```text
SWIFT:
ABCDINBBXXX

IBAN:
GB82WEST12345698765432
```

---

Attempt sharing externally.

---

Expected:

```text
Policy Triggered

Sharing Blocked
```

---

## Expected Outcome

Financial data protected.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-BankingDataDetection.png
```

---

# 🛠️ Task 9 – Review DLP Activity

Navigate:

```text
Microsoft Purview

Activity Explorer
```

Review:

✅ DLP Matches

✅ User Actions

✅ Policy Triggers

✅ Incident Reports

---

## Expected Outcome

DLP enforcement events visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ActivityReview.png
```

---

# 🛠️ Task 10 – Create Compliance Findings Report

Document:

| Control | Status |
|-----------|---------|
| Card Data Protection | Success |
| Banking Data Protection | Success |
| Incident Reporting | Success |
| User Notifications | Success |
| DLP Monitoring | Success |

---

## Compliance Outcome

✅ PCI-DSS Controls Improved

✅ Banking Information Protected

✅ Financial Data Visibility Increased

✅ Compliance Readiness Enhanced

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Exchange Online Module

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Exchange Online

```powershell
Connect-ExchangeOnline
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

## Review Financial Data Rules

```powershell
Get-DlpComplianceRule |
Format-Table Name
```

---

## Export DLP Policies

```powershell
Get-DlpCompliancePolicy |
Export-Csv .\FinancialDLPPolicies.csv `
-NoTypeInformation
```

---

## Export DLP Rules

```powershell
Get-DlpComplianceRule |
Export-Csv .\FinancialDLPRules.csv `
-NoTypeInformation
```

---

## Review Mail Flow Rules

```powershell
Get-TransportRule
```

---

## Export Transport Rules

```powershell
Get-TransportRule |
Export-Csv .\TransportRules.csv `
-NoTypeInformation
```

---

## Disconnect Exchange Session

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Financial Data Protection Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Financial Data]

--> B[DLP Inspection]

--> C[Card Data Detection]

--> D[Banking Data Detection]

C --> E[Policy Match]

D --> E

E --> F[Block]

E --> G[Notify]

E --> H[Create Incident]

E --> I[Audit Event]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Previous Lab Documents

Use financial data samples already created in previous labs.

---

## ✅ Use Test Data Only

Never utilize real banking information.

---

## ✅ Start in Simulation Mode

Validate behavior before enforcement.

---

## ✅ Use One Developer Tenant

Reduce licensing costs.

---

## ✅ Limit Test User Accounts

3–5 users are sufficient.

---

# 🔐 Security Best Practices

## Prioritize Financial Information Protection

Protect high-risk financial data first.

---

## Enable Incident Reporting

Ensure security teams receive alerts.

---

## Review Policy Matches Regularly

Improve tuning accuracy.

---

## Combine DLP with Encryption

Increase protection levels.

---

## Implement Least Privilege Access

Restrict access to financial content.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Financial SITs Reviewed | ✅ |
| DLP Policy Created | ✅ |
| Credit Card Protection Enabled | ✅ |
| Banking Data Protection Enabled | ✅ |
| Policy Tips Enabled | ✅ |
| Incident Reporting Configured | ✅ |
| Financial DLP Tested | ✅ |
| Findings Report Completed | ✅ |

---

# 🎯 Knowledge Check

1. Why is financial data considered high-risk information?
2. What is PCI-DSS and how does DLP help support it?
3. Which SITs are commonly used for financial protection?
4. How does Microsoft Purview detect cardholder data?
5. Why should policy tips be enabled?
6. What actions can DLP take when banking data is detected?
7. How does financial DLP support Zero Trust security?

---

# 📚 Further Learning Resources

## Microsoft Purview DLP

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## Sensitive Information Types

```text
https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about
```

---

## PCI-DSS Overview

```text
https://learn.microsoft.com/security/benchmark/azure/baselines/pci-dss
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

✅ Financial Data DLP Implemented

✅ Credit Card Protection Validated

✅ Banking Information Protection Configured

✅ Policy Tips Enabled

✅ Incident Reporting Configured

✅ Compliance Controls Tested

✅ DLP Monitoring Verified

✅ Ready for Lab 23 – Personal Data & Privacy DLP (GDPR, PII, Personal Information)

---

# 🎓 Key Takeaway

Financial Data DLP is one of the most important security controls in modern enterprises. By leveraging Microsoft Purview's built-in financial Sensitive Information Types, policy automation, user notifications, and incident reporting capabilities, organizations can significantly reduce the risk of financial data leakage while strengthening PCI-DSS compliance, regulatory readiness, and Zero Trust Data Protection initiatives.
