# 🔷 Lab 30: Microsoft Purview Retention Policies

> ## 📜 Automating Information Lifecycle Management Across Exchange Online, Microsoft Teams, and OneDrive for Business

---

# 🎯 Executive Summary

Organizations generate massive volumes of business data every day through emails, chats, files, collaboration platforms, and cloud storage services. Without a structured retention strategy, organizations face risks related to:

- Regulatory Non-Compliance
- Excessive Data Accumulation
- Increased eDiscovery Costs
- Legal Liability
- Data Governance Gaps
- Poor Microsoft Copilot Data Quality

Microsoft Purview Retention Policies enable organizations to automatically retain or delete information across Microsoft 365 services, ensuring that business records remain available for the required duration and are disposed of in accordance with regulatory and organizational requirements.

Unlike Retention Labels, which are applied to individual content items, Retention Policies automatically apply lifecycle controls to entire locations such as:

✅ Exchange Online Mailboxes

✅ Microsoft Teams Chats

✅ Teams Channel Messages

✅ OneDrive for Business

✅ SharePoint Online

In this lab, you will create, configure, and deploy Retention Policies for Exchange Online, Teams, and OneDrive to enforce information governance and lifecycle management automatically.

This lab introduces operational governance practices used by Compliance Officers, Records Managers, Information Governance Teams, Security Architects, Legal Teams, and Microsoft Purview Administrators.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Retention Policies

✅ Understand Information Lifecycle Management

✅ Understand Data Governance Principles

✅ Configure Retention Policies

✅ Apply Retention Policies to Mailboxes

✅ Apply Retention Policies to Teams

✅ Apply Retention Policies to OneDrive

✅ Validate Retention Coverage

✅ Review Policy Scope

✅ Understand Compliance Benefits

✅ Support Records Management Initiatives

✅ Improve Microsoft Copilot Data Governance

---

# 🏢 Business Scenario

Contoso Financial Services must retain business communications and documents according to corporate governance and legal requirements.

Examples include:

| Workload | Retention Requirement |
|-----------|----------------------|
| Exchange Mailboxes | 3 Years |
| Teams Messages | 3 Years |
| OneDrive Files | 7 Years |
| Financial Communications | Long-Term |
| Audit Communications | Long-Term |

The Compliance Office requires automatic retention controls without relying on users to manually apply retention labels.

As the Information Governance Administrator, you are responsible for implementing organization-wide retention policies.

---

# 🏗️ Retention Policy Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview]

--> B[Retention Policies]

B --> C[Exchange Online]

B --> D[Microsoft Teams]

B --> E[OneDrive for Business]

C --> F[Mailbox Retention]

D --> G[Chat Retention]

E --> H[Document Retention]

F --> I[Governed Data]

G --> I

H --> I

I --> J[Compliance & Records Management]
```

---

# 🔍 Understanding Retention Policies

## What are Retention Policies?

Retention Policies automatically retain or delete content across Microsoft 365 locations without requiring users to apply labels.

A Retention Policy can:

✅ Retain Content

✅ Delete Content

✅ Retain Then Delete

✅ Apply Automatically

✅ Cover Large User Populations

---

## Retention Policy Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Content Created]

--> B[Retention Policy Applied]

--> C[Retain Content]

--> D[Retention Duration]

--> E[Delete Content]

--> F[Policy Completed]
```

---

# 📊 Retention Labels vs Retention Policies

| Feature | Retention Label | Retention Policy |
|-----------|---------------|-----------------|
| Applied to Content | ✅ | ❌ |
| Applied to Locations | ❌ | ✅ |
| User Selectable | ✅ | ❌ |
| Automatic Coverage | Limited | Enterprise Wide |
| Governance Scope | Item Level | Location Level |

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Records Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Manager

---

## Required Roles

| Role | Requirement |
|-----------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Records Management Administrator | Recommended |
| Information Protection Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Exchange Online

✅ Microsoft Teams

✅ OneDrive for Business

✅ Audit Logging

✅ Records Management

---

## Recommended Previous Labs

✅ Lab 29 – Retention Labels

✅ Labs 01 – 28

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Retention Concepts |
| Task 2 | Create Mailbox Retention Policy |
| Task 3 | Create Teams Retention Policy |
| Task 4 | Create OneDrive Retention Policy |
| Task 5 | Configure 3-Year Mailbox Retention |
| Task 6 | Configure Teams Message Retention |
| Task 7 | Configure 7-Year OneDrive Retention |
| Task 8 | Publish Retention Policies |
| Task 9 | Validate Retention Coverage |
| Task 10 | Create Governance Findings Report |

---

# 🛠️ Task 1 – Review Retention Policies

Navigate:

```text
Microsoft Purview
 └── Data Lifecycle Management
      └── Microsoft 365
```

---

Review:

✅ Existing Policies

✅ Published Policies

✅ Locations

✅ Policy Scope

---

## Expected Outcome

Retention environment understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-RetentionOverview.png
```

---

# 🛠️ Task 2 – Create Exchange Online Retention Policy

Navigate:

```text
Data Lifecycle Management
 └── Policies
```

---

Create Policy:

```text
Mailbox Retention Policy
```

---

Location:

```text
Exchange Online
```

---

## Expected Outcome

Mailbox retention policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-MailboxPolicy.png
```

---

# 🛠️ Task 3 – Create Teams Retention Policy

Create Policy:

```text
Teams Message Retention
```

---

Locations:

✅ Teams Chats

✅ Teams Channel Messages

---

## Expected Outcome

Teams retention policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-TeamsPolicy.png
```

---

# 🛠️ Task 4 – Create OneDrive Retention Policy

Create Policy:

```text
OneDrive Document Retention
```

---

Location:

```text
OneDrive Accounts
```

---

## Expected Outcome

OneDrive retention policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-OneDrivePolicy.png
```

---

# 🛠️ Task 5 – Configure Mailbox Retention

Settings:

```text
Retain Content
```

Retention Period:

```text
3 Years
```

---

Action After Retention:

```text
Delete Automatically
```

---

## Expected Outcome

Mailbox lifecycle retention configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-MailboxRetention.png
```

---

# 🛠️ Task 6 – Configure Teams Retention

Configure:

```text
Retain Teams Chat Messages
```

Duration:

```text
3 Years
```

---

Action:

```text
Delete Automatically
```

---

## Expected Outcome

Teams message retention configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-TeamsRetention.png
```

---

# 🛠️ Task 7 – Configure OneDrive Retention

Configure:

```text
Retain Content
```

Duration:

```text
7 Years
```

---

Disposition:

```text
Automatically Delete
```

---

## Expected Outcome

OneDrive retention configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-OneDriveRetention.png
```

---

# 🛠️ Task 8 – Publish Retention Policies

Select:

```text
All Users
```

or

```text
Pilot User Group
```

---

Publish Policies.

---

Review:

✅ Exchange Included

✅ Teams Included

✅ OneDrive Included

---

## Expected Outcome

Policies deployed successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-PolicyPublished.png
```

---

# 🛠️ Task 9 – Validate Retention Coverage

Review:

```text
Exchange Mailbox

Teams Messages

OneDrive Files
```

---

Verify:

✅ Policy Applied

✅ Duration Configured

✅ Retention Status Active

---

## Expected Outcome

Retention scope validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-Validation.png
```

---

# 🛠️ Task 10 – Create Governance Findings Report

Document:

| Location | Retention Applied |
|------------|------------------|
| Exchange | 3 Years |
| Teams | 3 Years |
| OneDrive | 7 Years |

---

## Governance Outcome

✅ Lifecycle Controls Established

✅ Compliance Coverage Enabled

✅ Retention Policies Active

✅ Information Governance Strengthened

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Retention Policies are administered through Microsoft Purview Compliance PowerShell.

## Install Exchange Online Management Module

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## View Retention Policies

```powershell
Get-RetentionCompliancePolicy
```

---

## View Retention Rules

```powershell
Get-RetentionComplianceRule
```

---

## Review Policy Locations

```powershell
Get-RetentionCompliancePolicy |
Format-List Name,ExchangeLocation,SharePointLocation
```

---

## Export Retention Policies

```powershell
Get-RetentionCompliancePolicy |
Export-Csv .\RetentionPolicies.csv `
-NoTypeInformation
```

---

## Export Retention Rules

```powershell
Get-RetentionComplianceRule |
Export-Csv .\RetentionRules.csv `
-NoTypeInformation
```

---

## Review Mailbox Policies

```powershell
Get-RetentionCompliancePolicy |
Where-Object {
$_.ExchangeLocation
}
```

---

## Disconnect Session

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Information Lifecycle Governance Model

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Exchange Mailbox]

--> D[Retention Policy]

B[Teams Messages]

--> D

C[OneDrive Files]

--> D

D --> E[Retain]

E --> F[Governance]

F --> G[Delete After Expiry]

G --> H[Reduced Compliance Risk]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Test Content

Reuse emails, Teams chats, and documents from previous labs.

---

## ✅ Start with Pilot Users

Validate before enterprise rollout.

---

## ✅ Use Existing Microsoft 365 Services

Avoid creating additional workloads.

---

## ✅ Reuse Existing Developer Tenant

Perform all governance labs in a single environment.

---

## ✅ Keep Retention Structure Simple

Avoid excessive policy sprawl.

---

# 🔐 Security Best Practices

## Align Retention with Legal Requirements

Work with Compliance and Legal teams.

---

## Avoid Over-Retention

Excessive retention increases risk and storage costs.

---

## Review Policies Quarterly

Keep retention schedules updated.

---

## Publish Incrementally

Validate pilot groups before widespread deployment.

---

## Use Retention Labels with Policies

Implement layered governance.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Mailbox Policy Created | ✅ |
| Teams Policy Created | ✅ |
| OneDrive Policy Created | ✅ |
| Exchange Retention Configured | ✅ |
| Teams Retention Configured | ✅ |
| OneDrive Retention Configured | ✅ |
| Policies Published | ✅ |
| Governance Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is a Retention Policy?
2. How does a Retention Policy differ from a Retention Label?
3. Why should Organizations retain Teams messages?
4. Why is OneDrive retention important?
5. What risks exist if retention periods are too long?
6. Why should pilot groups be used before full deployment?
7. How do Retention Policies support compliance programs?

---

# 📚 Further Learning Resources

## Microsoft Purview Retention Policies

```text
https://learn.microsoft.com/purview/create-retention-policies
```

---

## Data Lifecycle Management

```text
https://learn.microsoft.com/purview/data-lifecycle-management
```

---

## Microsoft Purview Records Management

```text
https://learn.microsoft.com/purview/records-management
```

---

## Retention Settings for Teams

```text
https://learn.microsoft.com/purview/retention-policies-teams
```

---

## Retention and OneDrive

```text
https://learn.microsoft.com/sharepoint/retention-and-deletion
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Exchange Online Retention Configured

✅ Teams Retention Configured

✅ OneDrive Retention Configured

✅ Policies Published Successfully

✅ Governance Controls Verified

✅ Lifecycle Management Enabled

✅ Compliance Coverage Expanded

✅ Ready for Lab 31 – Adaptive Policy Scopes & Dynamic Retention Assignment

---

# 🎓 Key Takeaway

Retention Policies provide automated lifecycle governance across Microsoft 365 services without requiring user intervention. By applying retention requirements directly to Exchange Online, Microsoft Teams, and OneDrive for Business, organizations establish scalable governance controls that support legal obligations, reduce compliance risks, improve information quality, and create a foundation for advanced Microsoft Purview Records Management and Microsoft Copilot governance strategies.
