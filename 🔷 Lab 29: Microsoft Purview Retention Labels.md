# 🔷 Lab 29: Microsoft Purview Retention Labels

> ## 🗂️ Managing Information Lifecycle with 1-Year, 3-Year, and 7-Year Retention Labels Across Microsoft 365

---

# 🎯 Executive Summary

Information governance is not only about protecting data but also about retaining organizational information for the appropriate duration and disposing of it responsibly when no longer required.

Organizations must often comply with regulatory, legal, tax, financial, operational, and audit requirements that mandate content retention for defined periods.

Microsoft Purview Records Management enables organizations to create and apply Retention Labels that:

✅ Retain Content

✅ Delete Content Automatically

✅ Trigger Lifecycle Actions

✅ Support Regulatory Compliance

✅ Enable Records Management

✅ Reduce Data Sprawl

✅ Improve Microsoft Copilot Data Quality

✅ Strengthen Information Governance

In this lab, you will create and publish the following Retention Labels:

- 📅 1 Year Retention
- 📅 3 Year Retention
- 📅 7 Year Retention

You will apply labels to Microsoft 365 content, validate retention behavior, review retention settings, and understand real-world governance use cases.

This lab introduces core retention concepts commonly used by Compliance Officers, Records Managers, Information Governance Teams, Security Architects, and Microsoft Purview Administrators.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Retention Labels

✅ Understand Information Lifecycle Management

✅ Understand Records Management

✅ Create Retention Labels

✅ Configure Retention Periods

✅ Publish Retention Labels

✅ Apply Retention Labels to Content

✅ Validate Label Assignment

✅ Understand Retention Label Policies

✅ Support Regulatory Compliance

✅ Improve Governance Readiness

✅ Prepare for Advanced Records Management

---

# 🏢 Business Scenario

Contoso Financial Services must comply with several regulatory and operational obligations.

Information categories include:

| Content Type | Retention Requirement |
|--------------|------------------------|
| Routine Business Documents | 1 Year |
| Operational Records | 3 Years |
| Financial Records | 7 Years |
| HR Records | Multi-Year |
| Audit Evidence | Long-Term |
| Contracts | Regulated Retention |

The Compliance Team requires standard retention periods that can be applied consistently across SharePoint, OneDrive, Exchange Online, and Microsoft Teams.

As the Information Governance Administrator, you are responsible for implementing Microsoft Purview Retention Labels.

---

# 🏗️ Retention Label Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview]

--> B[Retention Labels]

B --> C[1 Year]

B --> D[3 Year]

B --> E[7 Year]

C --> F[Retention Policy]

D --> F

E --> F

F --> G[Exchange Online]

F --> H[SharePoint Online]

F --> I[OneDrive]

F --> J[Teams]

G --> K[Governed Content]
H --> K
I --> K
J --> K
```

---

# 🔍 Understanding Retention Labels

## What are Retention Labels?

Retention Labels allow organizations to assign lifecycle rules to content.

A retention label determines:

- How long content is retained
- Whether deletion occurs automatically
- Whether content becomes a formal record
- Whether deletion can be blocked

---

## Retention Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Content Created]

--> B[Retention Label Applied]

--> C[Retention Period Begins]

--> D[Retain Content]

--> E[Retention Period Ends]

--> F[Delete or Review]
```

---

# 📊 Retention Label Strategy

| Label | Duration | Typical Use |
|----------|-----------|------------|
| Retain 1 Year | 365 Days | General Documents |
| Retain 3 Years | 1095 Days | Operational Records |
| Retain 7 Years | 2555 Days | Financial Records |
| Permanent Record | Indefinite | Legal or Regulatory Records |

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Records Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Solutions

---

## Required Roles

| Role | Requirement |
|----------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Records Management Administrator | Recommended |
| Information Protection Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Records Management

✅ SharePoint Online

✅ OneDrive for Business

✅ Exchange Online

✅ Teams

---

## Required Labs Completed

✅ Labs 01 – 28

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Records Management |
| Task 2 | Create 1-Year Label |
| Task 3 | Create 3-Year Label |
| Task 4 | Create 7-Year Label |
| Task 5 | Create Retention Label Policy |
| Task 6 | Publish Labels |
| Task 7 | Apply Retention Labels |
| Task 8 | Validate Label Assignment |
| Task 9 | Review Retention Configuration |
| Task 10 | Create Governance Findings Report |

---

# 🛠️ Task 1 – Review Records Management

Navigate:

```text
Microsoft Purview
 └── Records Management
      └── File Plan
```

---

Review:

✅ Existing Labels

✅ File Plan

✅ Label Policies

---

## Expected Outcome

Records Management environment understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-RecordsManagement.png
```

---

# 🛠️ Task 2 – Create 1-Year Retention Label

Navigate:

```text
Records Management
 └── File Plan
 └── Retention Labels
```

---

Create Label:

```text
Retain 1 Year
```

---

Settings:

```text
Retain Content

1 Year
```

---

Disposition:

```text
Delete Automatically
```

---

## Expected Outcome

1-Year retention label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-Retain1Year.png
```

---

# 🛠️ Task 3 – Create 3-Year Retention Label

Create Label:

```text
Retain 3 Years
```

---

Settings:

```text
Retain Content

3 Years
```

---

Disposition:

```text
Delete Automatically
```

---

## Expected Outcome

3-Year retention label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-Retain3Years.png
```

---

# 🛠️ Task 4 – Create 7-Year Retention Label

Create Label:

```text
Retain 7 Years
```

---

Settings:

```text
Retain Content

7 Years
```

---

Disposition:

```text
Delete Automatically
```

---

## Expected Outcome

7-Year retention label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-Retain7Years.png
```

---

# 🛠️ Task 5 – Create Retention Label Policy

Navigate:

```text
Records Management
 └── Label Policies
```

---

Create Policy:

```text
Corporate Records Policy
```

---

Include:

✅ Retain 1 Year

✅ Retain 3 Years

✅ Retain 7 Years

---

## Expected Outcome

Label policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-LabelPolicy.png
```

---

# 🛠️ Task 6 – Publish Labels

Publish to:

✅ Exchange Online

✅ SharePoint Online

✅ OneDrive

✅ Teams

---

Scope:

```text
All Users
```

---

## Expected Outcome

Retention labels available to users.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-PolicyPublished.png
```

---

# 🛠️ Task 7 – Apply Retention Labels

Upload:

```text
Contract.docx

FinanceReport.xlsx

EmployeeRecord.docx
```

---

Apply:

| Document | Label |
|-----------|--------|
| Contract | Retain 3 Years |
| Financial Report | Retain 7 Years |
| General File | Retain 1 Year |

---

## Expected Outcome

Retention applied.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-LabelApplied.png
```

---

# 🛠️ Task 8 – Validate Label Assignment

Review:

```text
Document Details

Compliance Details

Label Metadata
```

---

Verify:

✅ Label Present

✅ Retention Duration

✅ Disposition Action

---

## Expected Outcome

Labels functioning correctly.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-LabelValidation.png
```

---

# 🛠️ Task 9 – Review Retention Configuration

Review:

```text
File Plan

Policy Settings

Published Locations
```

---

Document:

✅ Retention Duration

✅ Label Scope

✅ Disposition Behavior

---

## Expected Outcome

Governance controls validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RetentionReview.png
```

---

# 🛠️ Task 10 – Create Governance Findings Report

Document:

| Label | Status |
|---------|--------|
| Retain 1 Year | Active |
| Retain 3 Years | Active |
| Retain 7 Years | Active |

---

## Governance Outcome

✅ Retention Strategy Implemented

✅ Lifecycle Controls Established

✅ Compliance Controls Configured

✅ Records Management Operational

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Retention labels are commonly managed through Microsoft Purview and Security & Compliance PowerShell.

## Install Exchange Online Module

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect to Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## View Retention Labels

```powershell
Get-ComplianceTag
```

---

## View Label Policies

```powershell
Get-RetentionCompliancePolicy
```

---

## View Label Publishing Rules

```powershell
Get-RetentionComplianceRule
```

---

## Export Retention Labels

```powershell
Get-ComplianceTag |
Export-Csv .\RetentionLabels.csv `
-NoTypeInformation
```

---

## Export Retention Policies

```powershell
Get-RetentionCompliancePolicy |
Export-Csv .\RetentionPolicies.csv `
-NoTypeInformation
```

---

## Review Label Details

```powershell
Get-ComplianceTag |
Format-Table Name,RetentionDuration
```

---

## Disconnect Session

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Information Lifecycle Management Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Content Created]

--> B[Retention Label]

--> C[1 Year]

--> D[3 Year]

--> E[7 Year]

C --> F[Retention Policy]

D --> F

E --> F

F --> G[Content Retained]

G --> H[Disposition Action]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Microsoft 365 Data

Reuse documents from previous labs.

---

## ✅ Avoid Large Data Sets

Small sample libraries are sufficient.

---

## ✅ Reuse Existing SharePoint Sites

Do not create additional sites.

---

## ✅ Publish Labels to Test Users First

Validate functionality before expanding.

---

## ✅ Use Microsoft Developer Tenant

Avoid production implementation during learning.

---

# 🔐 Security Best Practices

## Classify Before Retaining

Use Sensitivity Labels alongside Retention Labels.

---

## Align Retention with Regulations

Examples:

- Financial Regulations
- HR Requirements
- Legal Obligations
- Compliance Frameworks

---

## Minimize Over-Retention

Avoid retaining content longer than necessary.

---

## Review File Plans Regularly

Maintain governance accuracy.

---

## Audit Retention Policies Quarterly

Ensure ongoing compliance.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| 1-Year Label Created | ✅ |
| 3-Year Label Created | ✅ |
| 7-Year Label Created | ✅ |
| Label Policy Created | ✅ |
| Labels Published | ✅ |
| Labels Applied | ✅ |
| Retention Validated | ✅ |
| Governance Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is the purpose of a Retention Label?
2. How do Retention Labels differ from Sensitivity Labels?
3. Why should organizations implement retention schedules?
4. What happens when a retention period expires?
5. Why is Records Management important?
6. How do Retention Labels support compliance programs?
7. Why should over-retention be avoided?

---

# 📚 Further Learning Resources

## Microsoft Purview Records Management

```text
https://learn.microsoft.com/purview/records-management
```

---

## Retention Labels

```text
https://learn.microsoft.com/purview/create-retention-labels
```

---

## Retention Policies

```text
https://learn.microsoft.com/purview/create-retention-policies
```

---

## File Plan Manager

```text
https://learn.microsoft.com/purview/file-plan-manager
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

✅ Retention Labels Created

✅ 1-Year Retention Configured

✅ 3-Year Retention Configured

✅ 7-Year Retention Configured

✅ Retention Policies Published

✅ Labels Applied Successfully

✅ Governance Controls Verified

✅ Ready for Lab 30 – Auto-Apply Retention Labels

---

# 🎓 Key Takeaway

Retention Labels are a foundational component of Microsoft Purview Records Management and Information Governance. By implementing 1-Year, 3-Year, and 7-Year retention schedules, organizations establish consistent lifecycle management controls that ensure business content is preserved, governed, and disposed of according to compliance requirements. These capabilities improve data quality, reduce risk, support Microsoft Copilot governance, and strengthen enterprise information management programs.
