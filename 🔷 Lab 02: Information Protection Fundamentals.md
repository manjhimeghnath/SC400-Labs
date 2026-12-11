# 🔷 Lab 02: Information Protection Fundamentals

> ## 🛡️ Understanding Data Security, Information Lifecycle, and Data Classification in Microsoft Purview

---

# 🎯 Executive Summary

Information Protection is the foundational pillar of Microsoft's data security strategy. Before organizations can apply Sensitivity Labels, Data Loss Prevention (DLP), Insider Risk Management, or AI Data Security controls, they must first understand what data exists, where it resides, who accesses it, and how critical that data is to the business.

In this lab, you will learn how Microsoft Purview helps organizations discover, identify, classify, and understand sensitive information throughout its lifecycle. You will explore core information protection concepts, understand how data moves through its lifecycle, perform data discovery using Content Explorer, and learn how Microsoft Purview identifies sensitive information using Sensitive Information Types (SITs), Classifiers, and Content Inspection technologies.

Upon completion, you will possess the foundational knowledge required for all subsequent SC-401 labs involving Classification, Labeling, Data Loss Prevention, Retention, Insider Risk Management, and AI Security.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand Microsoft Data Security Principles

✅ Understand Data-at-Rest, Data-in-Transit, and Data-in-Use

✅ Understand Information Lifecycle Management

✅ Understand Data Classification Methodologies

✅ Discover Sensitive Data Across Microsoft 365

✅ Use Microsoft Purview Content Explorer

✅ Understand Sensitive Information Types (SITs)

✅ Understand Exact Data Match (EDM)

✅ Understand Trainable Classifiers

✅ Prepare Environment for Advanced Classification Labs

---

# 🏢 Business Scenario

Contoso Bank has recently begun its Data Security Modernization Program.

The organization wants to answer several critical questions:

- What sensitive information exists?
- Where is it stored?
- Who has access to it?
- Which data requires protection?
- Which information should be classified first?

The security team has been asked to perform a data discovery exercise and establish a baseline understanding of the organization's data landscape before implementing sensitivity labels and data protection controls.

As the Information Security Administrator, your responsibility is to identify sensitive information, understand the data lifecycle, and prepare the environment for enterprise-scale data security initiatives.

---

# 🔐 Information Protection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A[Data Creation]
--> B[Data Storage]

B --> C[Data Discovery]

C --> D[Data Classification]

D --> E[Information Protection]

E --> F[Sensitivity Labels]

F --> G[Data Loss Prevention]

G --> H[Retention]

H --> I[Monitoring & Governance]

I --> J[Secure Data Lifecycle]
```

---

# 🌍 Data Security Fundamentals

## 🟦 Data at Rest

Information stored in locations such as:

- SharePoint Online
- OneDrive
- Exchange Online
- Microsoft Teams Files
- Azure Storage

Examples:

- Documents
- Databases
- Email Archives

---

## 🟨 Data in Transit

Data moving between systems.

Examples:

- Email Messages
- Teams Chats
- File Transfers
- API Communications

---

## 🟩 Data in Use

Information actively accessed by users.

Examples:

- Editing Documents
- Viewing Reports
- AI Prompt Interactions
- Copy/Paste Operations

---

# 🔄 Understanding Information Lifecycle

Every piece of information moves through multiple lifecycle stages.

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A[Create]
--> B[Store]
--> C[Use]
--> D[Share]
--> E[Retain]
--> F[Archive]
--> G[Delete]
```

---

## Lifecycle Stage Details

| Stage | Description |
|---------|-------------|
| Create | User or application generates content |
| Store | Content is stored in supported location |
| Use | Data is accessed and modified |
| Share | Data is shared internally or externally |
| Retain | Compliance retention requirements applied |
| Archive | Long-term preservation |
| Delete | Secure disposal of information |

---

# 🏷️ Understanding Data Classification

Data Classification helps organizations categorize information based on business value and sensitivity.

---

## Common Classification Levels

| Classification | Examples |
|---------------|-----------|
| Public | Marketing brochures |
| Internal | Corporate policies |
| Confidential | Customer information |
| Highly Confidential | Financial records, source code |
| Restricted | Regulated or classified data |

---

# 🔎 How Microsoft Purview Classifies Data

Microsoft Purview uses multiple methods:

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart TD

A[Microsoft Purview]

A --> B[Sensitive Information Types]

A --> C[Trainable Classifiers]

A --> D[Exact Data Match]

A --> E[Keywords]

A --> F[Regular Expressions]

A --> G[Document Fingerprinting]
```

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Data Security Concepts |
| Task 2 | Understand Information Lifecycle |
| Task 3 | Explore Data Classification |
| Task 4 | Access Content Explorer |
| Task 5 | Review Sensitive Information Types |
| Task 6 | Discover Sensitive Data |
| Task 7 | Baseline Findings Documentation |

---

# 🛠️ Task 1 – Review Data Security Concepts

---

## Step 1

Open Microsoft Purview Portal

```text
https://compliance.microsoft.com
```

---

## Step 2

Navigate to:

```text
Solutions
 └── Information Protection
```

---

## Step 3

Review available information protection capabilities.

Observe:

- Data Classification
- Sensitivity Labels
- Activity Explorer
- Content Explorer

---

## Expected Outcome

Understanding of Microsoft Purview Information Protection capabilities.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-Information-Protection-Overview.png
```

---

# 🛠️ Task 2 – Understand Information Lifecycle

---

## Step 1

Navigate to:

```text
Solutions
 └── Data Lifecycle Management
```

---

## Step 2

Review:

- Retention Concepts
- Retention Labels
- Retention Policies

---

## Step 3

Understand how data progresses through its lifecycle stages.

---

## Expected Outcome

Understanding of Information Governance principles.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-Data-Lifecycle-Overview.png
```

---

# 🛠️ Task 3 – Explore Classification Concepts

---

## Step 1

Navigate to:

```text
Data Classification
```

---

## Step 2

Review available options:

- Sensitive Information Types
- Classifiers
- Exact Data Match
- Activity Explorer

---

## Expected Outcome

Understanding of Purview Classification Framework.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-Classification-Framework.png
```

---

# 🛠️ Task 4 – Access Content Explorer

---

## Step 1

Navigate to:

```text
Data Classification
 └── Content Explorer
```

---

## Step 2

Grant Content Explorer permissions if prompted.

---

## Step 3

Review available locations:

- Exchange
- OneDrive
- Teams
- SharePoint

---

## Expected Outcome

Content Explorer loads successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-Content-Explorer.png
```

---

# 🛠️ Task 5 – Review Sensitive Information Types

---

## Step 1

Navigate to:

```text
Data Classification
 └── Sensitive Information Types
```

---

## Step 2

Review built-in SITs:

- Credit Card Number
- Passport Number
- SWIFT Code
- IBAN
- Aadhaar Number
- PAN Number

---

## Step 3

Open several SIT definitions.

Observe:

- Confidence Levels
- Detection Logic
- Supporting Evidence

---

## Expected Outcome

Understanding of how Purview detects sensitive information.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-Sensitive-Information-Types.png
```

---

# 🛠️ Task 6 – Discover Sensitive Data

---

## Step 1

Navigate:

```text
Data Classification
 └── Content Explorer
```

---

## Step 2

Inspect discovered content.

Review:

- Sensitive Data Locations
- Number of Matches
- Data Types Identified

---

## Step 3

Document findings.

---

## Expected Outcome

Successful identification of sensitive information within Microsoft 365 workloads.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-Data-Discovery-Results.png
```

---

# 🛠️ Task 7 – Baseline Findings Documentation

Record observations.

| Data Type | Location | Classification Recommendation |
|------------|-----------|------------------------------|
| Credit Card | SharePoint | Highly Confidential |
| Customer PII | OneDrive | Confidential |
| Employee Records | Teams Files | Confidential |

---

## Expected Outcome

Initial Data Discovery Inventory created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-Discovery-Report.png
```

---

# ⚙️ Automation Section (PowerShell)

---

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Directory.Read.All,Reports.Read.All
```

---

## Verify Tenant Information

```powershell
Get-MgOrganization
```

---

## List Available Users

```powershell
Get-MgUser -All |
Select DisplayName,UserPrincipalName
```

---

## List Security Groups

```powershell
Get-MgGroup |
Select DisplayName
```

---

## Connect Exchange Online

```powershell
Connect-ExchangeOnline
```

---

## Review Mailbox Statistics

```powershell
Get-Mailbox |
Get-MailboxStatistics |
Select DisplayName,TotalItemSize
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Select DisplayName,Department,UserPrincipalName |
Export-Csv .\UserInventory.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false
Disconnect-MgGraph
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Microsoft 365 Developer Tenant

Perform discovery exercises without licensing production users.

---

## ✅ Use Demo Data

Use:

- Microsoft Demo Content
- Sample Documents
- Test Users

---

## ✅ Reuse Existing Tenant

Avoid provisioning multiple lab environments.

---

## ✅ Disable Unused Workloads

Reduce operational complexity.

---

## ✅ Keep User Count Minimal

5–10 test users are sufficient for all SC-401 labs.

---

# 🔐 Security Best Practices

## Principle of Least Privilege

Only grant Content Explorer permissions to authorized administrators.

---

## Perform Regular Discovery

Sensitive information should be reviewed routinely.

---

## Establish Data Classification Standards

Define classifications before implementing labels.

---

## Monitor Sensitive Information Growth

Track increases in regulated data.

---

## Document Classification Rules

Support audit and compliance requirements.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Purview Portal Accessible | ✅ |
| Information Protection Reviewed | ✅ |
| Content Explorer Functional | ✅ |
| SITs Reviewed | ✅ |
| Data Discovery Performed | ✅ |
| Data Inventory Created | ✅ |

---

# 🎯 Knowledge Check

1. What is the purpose of Data Classification?
2. What is the difference between Data-at-Rest and Data-in-Use?
3. What is a Sensitive Information Type?
4. What is Content Explorer used for?
5. Why is Data Discovery important before deploying DLP?
6. How does the Information Lifecycle support governance?

---

# 📚 Further Learning Resources

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Data Classification Documentation

```text
https://learn.microsoft.com/purview/data-classification
```

---

## Sensitive Information Types

```text
https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about
```

---

## Content Explorer Documentation

```text
https://learn.microsoft.com/purview/data-classification-content-explorer
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Data Security Concepts Understood

✅ Information Lifecycle Reviewed

✅ Classification Framework Examined

✅ Content Explorer Explored

✅ Sensitive Information Types Reviewed

✅ Initial Data Discovery Completed

✅ Discovery Inventory Documented

✅ Environment Ready for Lab 03 – Sensitive Information Types (SITs)

---

## 🎓 Key Takeaway

Effective information protection begins with visibility. Before organizations can secure, govern, retain, or monitor sensitive information, they must first discover and understand their data. Microsoft Purview enables security teams to identify sensitive content, classify information according to business value, and establish the foundational controls required for modern data security, compliance, and AI governance initiatives.
