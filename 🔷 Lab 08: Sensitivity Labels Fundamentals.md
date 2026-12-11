# 🔷 Lab 08: Sensitivity Labels Fundamentals

> ## 🏷️ Building a Data Classification and Protection Framework Using Microsoft Purview Sensitivity Labels

---

# 🎯 Executive Summary

Data classification by itself does not protect information. Organizations must apply security controls that travel with the data wherever it goes. Microsoft Purview Sensitivity Labels provide this capability by enabling organizations to classify, protect, and govern data across Microsoft 365 services.

Sensitivity Labels represent the cornerstone of Microsoft's Information Protection strategy and are heavily utilized by enterprises implementing:

- Zero Trust Security
- Data Loss Prevention (DLP)
- Insider Risk Management
- Microsoft Defender
- Microsoft Copilot Security
- Data Security Posture Management (DSPM)
- Regulatory Compliance Programs

In this lab, you will design and implement a foundational Sensitivity Label taxonomy consisting of:

- Public
- Internal
- Confidential
- Highly Confidential

You will publish the labels to users, apply them manually to documents and emails, validate label visibility, and understand how labels become the foundation of enterprise-wide data protection strategies.

Upon completion, you will be prepared to implement advanced capabilities including Auto-Labeling, Encryption, DLP Integration, Container Labels, Microsoft Teams Protection, and AI Data Governance.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand Microsoft Purview Sensitivity Labels

✅ Understand Data Classification Hierarchies

✅ Design Label Taxonomies

✅ Create Sensitivity Labels

✅ Publish Label Policies

✅ Apply Labels to Documents

✅ Apply Labels to Emails

✅ Verify Label Visibility

✅ Understand Label Inheritance

✅ Prepare Labels for DLP Integration

✅ Build Foundations for AI Data Protection

✅ Support Microsoft Copilot Data Governance

---

# 🏢 Business Scenario

Contoso Financial Services currently stores sensitive information throughout Microsoft 365 but lacks a formal classification framework.

Security leadership has mandated the implementation of a corporate-wide classification standard to ensure that users consistently identify and protect data.

The proposed classification strategy includes:

| Classification | Business Purpose |
|------------|------------|
| Public | Publicly Shareable Information |
| Internal | Corporate Internal Use |
| Confidential | Sensitive Business Information |
| Highly Confidential | Regulated and Restricted Data |

As the Information Security Administrator, your responsibility is to design, deploy, publish, and validate this enterprise classification framework.

---

# 🏗️ Sensitivity Label Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Data Creation]

A --> B[User Applies Label]

B --> C[Public]
B --> D[Internal]
B --> E[Confidential]
B --> F[Highly Confidential]

C --> G[Minimal Controls]

D --> H[Internal Governance]

E --> I[Business Protection]

F --> J[Advanced Security Controls]

J --> K[DLP]

J --> L[Encryption]

J --> M[Insider Risk]

J --> N[Microsoft Copilot Governance]
```

---

# 🔍 Understanding Sensitivity Labels

## What is a Sensitivity Label?

A Sensitivity Label is a classification marker applied to content that communicates:

- Business Value
- Sensitivity Level
- Data Handling Requirements
- Security Policies

Labels can also enforce:

- Encryption
- Access Restrictions
- Visual Marking
- Watermarks
- Headers & Footers
- DLP Controls

---

# 📊 Classification Hierarchy Used in This Lab

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Public]
--> B[Internal]

B --> C[Confidential]

C --> D[Highly Confidential]
```

---

# 📘 Label Definitions

---

## 🟢 Public

### Description

Information approved for public release.

### Examples

- Marketing Material
- Company Website Content
- Press Releases

### Protection

```text
No Restrictions
```

---

## 🔵 Internal

### Description

Information intended for employees only.

### Examples

- Internal Policies
- Department Procedures
- Team Documentation

### Protection

```text
Internal Distribution Only
```

---

## 🟠 Confidential

### Description

Sensitive business information.

### Examples

- Customer Records
- Financial Reports
- HR Documentation

### Protection

```text
Limited Access
```

---

## 🔴 Highly Confidential

### Description

Highly sensitive or regulated data.

### Examples

- M&A Documents
- Source Code
- Executive Communications
- Strategic Plans

### Protection

```text
Strong Protection Controls
```

---

# 🛠️ Lab Tasks

| Task | Description |
|------------|------------|
| Task 1 | Review Information Protection Settings |
| Task 2 | Create Public Label |
| Task 3 | Create Internal Label |
| Task 4 | Create Confidential Label |
| Task 5 | Create Highly Confidential Label |
| Task 6 | Publish Labels |
| Task 7 | Apply Labels to Documents |
| Task 8 | Apply Labels to Emails |
| Task 9 | Validate Label Visibility |
| Task 10 | Create Classification Report |

---

# 🛠️ Task 1 – Review Information Protection Settings

---

## Step 1

Open Microsoft Purview Portal

```text
https://compliance.microsoft.com
```

---

## Step 2

Navigate:

```text
Information Protection
 └── Labels
```

---

## Step 3

Review existing labels.

---

## Expected Outcome

Understanding of current labeling environment.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-InformationProtectionHome.png
```

---

# 🛠️ Task 2 – Create Public Label

---

## Step 1

Select:

```text
+ Create a Label
```

---

## Step 2

Configure:

| Setting | Value |
|----------|----------|
| Name | Public |
| Description | Public Information |
| Color | Green |

---

## Step 3

Leave protection settings disabled.

---

## Expected Outcome

Public label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-PublicLabel.png
```

---

# 🛠️ Task 3 – Create Internal Label

---

Configure:

| Setting | Value |
|--------|----------|
| Name | Internal |
| Description | Internal Business Use |
| Color | Blue |

---

## Expected Outcome

Internal label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-InternalLabel.png
```

---

# 🛠️ Task 4 – Create Confidential Label

---

Configure:

| Setting | Value |
|----------|----------|
| Name | Confidential |
| Description | Sensitive Business Data |
| Color | Orange |

---

## Expected Outcome

Confidential label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ConfidentialLabel.png
```

---

# 🛠️ Task 5 – Create Highly Confidential Label

---

Configure:

| Setting | Value |
|----------|----------|
| Name | Highly Confidential |
| Description | Restricted Information |
| Color | Red |

---

## Expected Outcome

Highly Confidential label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-HighlyConfidentialLabel.png
```

---

# 🛠️ Task 6 – Publish Labels

---

Navigate:

```text
Information Protection
 └── Label Policies
```

---

Create policy:

```text
Corporate Label Policy
```

---

Add Labels:

✅ Public

✅ Internal

✅ Confidential

✅ Highly Confidential

---

Assign users:

```text
All Users
```

---

Publish.

---

## Expected Outcome

Labels available to Office users.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-LabelPolicy.png
```

---

# 🛠️ Task 7 – Apply Labels to Documents

---

Open Microsoft Word.

Create:

```text
FinancialReport.docx
```

---

Apply:

```text
Confidential
```

---

Create:

```text
StrategyDocument.docx
```

---

Apply:

```text
Highly Confidential
```

---

Save files.

---

## Expected Outcome

Document labels applied successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-DocumentLabels.png
```

---

# 🛠️ Task 8 – Apply Labels to Email

---

Open Outlook.

Create email.

Apply:

```text
Internal
```

---

Send to test user.

---

## Expected Outcome

Email classified correctly.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-EmailLabeling.png
```

---

# 🛠️ Task 9 – Validate Label Visibility

---

Navigate to:

```text
Microsoft Purview
 └── Content Explorer
```

---

Verify:

- Public Content
- Internal Content
- Confidential Content
- Highly Confidential Content

---

## Expected Outcome

Labeled content visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-LabelValidation.png
```

---

# 🛠️ Task 10 – Create Classification Report

---

Document findings.

| Label | Document Count |
|---------|----------|
| Public | X |
| Internal | X |
| Confidential | X |
| Highly Confidential | X |

---

## Expected Outcome

Label deployment baseline established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-ClassificationReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Sensitivity Labels are primarily created and managed through Microsoft Purview Information Protection. PowerShell is commonly used for validation, reporting, policy review, and automation of supporting workloads.

---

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
-Scopes Directory.Read.All
```

---

## View Existing Sensitivity Labels

```powershell
Get-Label
```

---

## View Published Label Policies

```powershell
Get-LabelPolicy
```

---

## View Label Details

```powershell
Get-Label |
Format-List Name,DisplayName,Guid
```

---

## Export Label Configuration

```powershell
Get-Label |
Export-Csv .\SensitivityLabels.csv -NoTypeInformation
```

---

## Export Label Policies

```powershell
Get-LabelPolicy |
Export-Csv .\LabelPolicies.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Information Protection Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Data Created]

A --> B[Sensitivity Label Applied]

B --> C[Content Classified]

C --> D[DLP Enforcement]

C --> E[Encryption]

C --> F[Retention]

C --> G[Insider Risk Monitoring]

C --> H[Copilot Protection]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Microsoft 365 Developer Tenant

Ideal for sensitivity label testing.

---

## ✅ Reuse Existing Lab Documents

Documents from:

- SIT Labs
- Fingerprinting Labs
- Classifier Labs

can be reused.

---

## ✅ Limit Test User Count

Five users are sufficient for validation.

---

## ✅ Create One Shared Label Taxonomy

Reuse labels across all future labs.

---

## ✅ Avoid Complex Encryption Until Later Labs

Use simple classifications first.

---

# 🔐 Security Best Practices

## Establish Enterprise Classification Standards

Maintain consistent label definitions.

---

## Align Labels to Business Risk

Labels should reflect business impact.

---

## Educate End Users

Classification success requires user adoption.

---

## Validate Label Usage Regularly

Review deployment effectiveness.

---

## Integrate Labels with DLP

Protection should follow classification.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Public Label Created | ✅ |
| Internal Label Created | ✅ |
| Confidential Label Created | ✅ |
| Highly Confidential Label Created | ✅ |
| Labels Published | ✅ |
| Labels Applied to Documents | ✅ |
| Labels Applied to Email | ✅ |
| Validation Completed | ✅ |

---

# 🎯 Knowledge Check

1. What is a Sensitivity Label?
2. How do labels differ from Sensitive Information Types?
3. Why should organizations use a label hierarchy?
4. What business value does classification provide?
5. Which Microsoft security services can consume labels?
6. How do labels support Microsoft Copilot protection?

---

# 📚 Further Learning Resources

## Microsoft Purview Sensitivity Labels

```text
https://learn.microsoft.com/purview/sensitivity-labels
```

---

## Create and Configure Labels

```text
https://learn.microsoft.com/purview/create-sensitivity-labels
```

---

## Information Protection Documentation

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Microsoft Purview Content Explorer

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

✅ Sensitivity Label Concepts Understood

✅ Public Classification Created

✅ Internal Classification Created

✅ Confidential Classification Created

✅ Highly Confidential Classification Created

✅ Label Policy Published

✅ Labels Applied to Content

✅ Classification Framework Established

✅ Ready for Lab 09 – Label Encryption & Rights Management

---

# 🎓 Key Takeaway

Sensitivity Labels transform data classification into actionable security controls. They provide a common language for identifying information value across an organization while enabling downstream protections such as encryption, DLP enforcement, Insider Risk visibility, retention controls, eDiscovery, and AI governance. A well-designed label taxonomy becomes the foundation of every mature Microsoft Purview Information Protection program and is a critical capability for Information Security Administrators, Security Architects, and Microsoft Security Evangelists.
