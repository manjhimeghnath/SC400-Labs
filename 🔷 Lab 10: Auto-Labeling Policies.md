# 🔷 Lab 10: Auto-Labeling Policies

> ## 🤖 Automating Data Classification and Protection with Microsoft Purview Auto-Labeling

---

# 🎯 Executive Summary

Manual data classification depends heavily on user awareness, consistency, and compliance. In large organizations managing millions of files and emails, manual labeling alone is insufficient to ensure comprehensive protection of sensitive information.

Microsoft Purview Auto-Labeling solves this challenge by automatically applying Sensitivity Labels to content based on:

- Sensitive Information Types (SITs)
- Custom Sensitive Information Types
- Trainable Classifiers
- Exact Data Match (EDM)
- Document Fingerprints
- Content Inspection Rules

Auto-labeling enables organizations to classify and protect data at scale without requiring user intervention. Once content is identified, Microsoft Purview can automatically apply Sensitivity Labels, encryption, and downstream protections.

In this lab, you will create and validate Auto-Labeling policies using Sensitive Information Types and Trainable Classifiers. You will test automatic classification of financial data, personal data, resumes, and source code content across Microsoft 365 workloads.

Upon completion, you will possess a critical enterprise data protection skill required for Information Security Administrators, Data Security Engineers, Security Architects, Compliance Consultants, and Microsoft Security Evangelists.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Auto-Labeling

✅ Understand Label Automation Concepts

✅ Create Auto-Labeling Policies

✅ Configure SIT-Based Labeling

✅ Configure Trainable Classifier Labeling

✅ Automatically Classify Sensitive Data

✅ Validate Auto-Applied Labels

✅ Monitor Label Activity

✅ Reduce Manual Classification Effort

✅ Improve Data Governance

✅ Support Microsoft Copilot Security Readiness

✅ Prepare for Enterprise DLP Integration

---

# 🏢 Business Scenario

Contoso Financial Services has successfully implemented Sensitivity Labels, but leadership has identified a significant challenge:

Employees frequently forget to classify sensitive content.

Security reviews reveal:

- Unlabeled Financial Reports
- Unclassified Customer Information
- Unprotected Resumes
- Source Code Stored Without Security Controls

The Chief Information Security Officer (CISO) requires an automatic classification strategy that identifies and protects sensitive content without relying on end-user behavior.

As the Information Security Administrator, you have been tasked with implementing Auto-Labeling Policies using Microsoft Purview.

---

# 🏗️ Auto-Labeling Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Documents & Emails]

--> B[Microsoft Purview Scan Engine]

B --> C[Sensitive Information Types]

B --> D[Trainable Classifiers]

B --> E[Custom SITs]

B --> F[Document Fingerprints]

C --> G[Auto Labeling Engine]
D --> G
E --> G
F --> G

G --> H[Sensitivity Labels]

H --> I[Encryption]

H --> J[DLP]

H --> K[Insider Risk]

H --> L[Microsoft Copilot Protection]
```

---

# 🔍 Understanding Auto-Labeling

## What is Auto-Labeling?

Auto-labeling automatically applies sensitivity labels when predefined conditions are met.

Instead of requiring users to classify data manually:

```text
User Creates Document
      ↓
Purview Scans Content
      ↓
Match Found
      ↓
Sensitivity Label Applied Automatically
      ↓
Protection Enforced
```

---

# 📊 Supported Detection Sources

| Detection Method | Supported |
|------------------|-----------|
| Sensitive Information Types | ✅ |
| Custom SITs | ✅ |
| Trainable Classifiers | ✅ |
| Exact Data Match | ✅ |
| Document Fingerprinting | ✅ |
| Keyword Matching | ✅ |

---

# 🏷️ Auto-Labeling Scenarios

| Data Type | Detection Method | Label |
|------------|------------------|---------|
| Credit Card | Built-in SIT | Confidential |
| PAN Number | Built-in SIT | Confidential |
| Aadhaar Number | Built-in SIT | Confidential |
| Resume | Trainable Classifier | Internal |
| Source Code | Trainable Classifier | Highly Confidential |
| Financial Report | Custom Classifier | Highly Confidential |

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|------------|
| Task 1 | Review Existing Sensitivity Labels |
| Task 2 | Create SIT Auto-Label Policy |
| Task 3 | Configure Credit Card Detection |
| Task 4 | Configure Aadhaar and PAN Detection |
| Task 5 | Create Classifier-Based Label Policy |
| Task 6 | Configure Resume Classification |
| Task 7 | Configure Source Code Classification |
| Task 8 | Run Policy Simulation |
| Task 9 | Validate Label Application |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Existing Labels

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

Verify labels created in previous labs:

```text
Public
Internal
Confidential
Highly Confidential
```

---

## Expected Outcome

Sensitivity Labels available for policy assignment.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ExistingLabels.png
```

---

# 🛠️ Task 2 – Create SIT-Based Auto-Labeling Policy

---

Navigate:

```text
Information Protection
 └── Auto Labeling
```

---

Select:

```text
Create Auto Labeling Policy
```

---

Policy Name:

```text
Financial Data Auto-Labeling
```

---

## Expected Outcome

Policy wizard launched successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-PolicyCreation.png
```

---

# 🛠️ Task 3 – Configure Credit Card Detection

---

Select:

```text
Sensitive Information Types
```

---

Choose:

```text
Credit Card Number
```

---

Apply Label:

```text
Confidential
```

---

Threshold:

```text
1 Match
```

---

## Expected Outcome

Credit card detection configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-CreditCardPolicy.png
```

---

# 🛠️ Task 4 – Configure Aadhaar and PAN Detection

---

Configure:

```text
Aadhaar Number
India PAN Number
```

---

Apply:

```text
Confidential
```

---

Policy Settings:

```text
Automatic Labeling
```

---

## Expected Outcome

PII detection configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-PIIAutoLabeling.png
```

---

# 🛠️ Task 5 – Create Classifier-Based Policy

---

Create policy.

Name:

```text
AI Content Labeling
```

---

Detection:

```text
Trainable Classifiers
```

---

## Expected Outcome

Classifier-based framework created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ClassifierPolicy.png
```

---

# 🛠️ Task 6 – Configure Resume Labeling

---

Choose:

```text
Resume
```

Classifier.

Apply:

```text
Internal
```

---

## Expected Outcome

Resume files automatically labeled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-ResumeLabeling.png
```

---

# 🛠️ Task 7 – Configure Source Code Labeling

---

Choose:

```text
Source Code
```

Classifier.

Apply:

```text
Highly Confidential
```

---

## Expected Outcome

Source code automatically protected.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-SourceCodeLabeling.png
```

---

# 🛠️ Task 8 – Run Simulation Mode

---

Enable:

```text
Simulation Mode
```

---

Review:

```text
Matched Files
Potential Labels
Recommendations
```

---

## Expected Outcome

Policy impact analyzed without modifying content.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-SimulationResults.png
```

---

# 🛠️ Task 9 – Validate Auto-Labeling Results

---

Upload:

```text
CreditCard-Test.docx
Resume-Test.docx
SourceCode-Test.txt
FinancialReport.docx
```

---

Navigate:

```text
Content Explorer
```

Verify labels applied.

---

## Expected Outcome

Labels assigned automatically.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-LabelValidation.png
```

---

# 🛠️ Task 10 – Findings Report

---

Document findings.

| Detection Method | Assigned Label |
|------------------|---------------|
| Credit Card | Confidential |
| Aadhaar | Confidential |
| PAN | Confidential |
| Resume | Internal |
| Source Code | Highly Confidential |

---

## Expected Outcome

Successful Auto-Labeling deployment documented.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Auto-Labeling Policy creation is primarily performed through Microsoft Purview Compliance Portal. PowerShell is typically used for policy validation, content preparation, reporting, and verification activities.

---

## Install Required Modules

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser

Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module PnP.PowerShell -Scope CurrentUser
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
-Scopes Files.Read.All,Directory.Read.All
```

---

## Connect SharePoint

```powershell
Connect-PnPOnline `
-Url https://tenant.sharepoint.com/sites/PurviewLab `
-Interactive
```

---

## Review Existing Labels

```powershell
Get-Label
```

---

## Review Label Policies

```powershell
Get-LabelPolicy
```

---

## Export Labels

```powershell
Get-Label |
Export-Csv .\AutoLabelingLabels.csv -NoTypeInformation
```

---

## Review Site Files

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents"
```

---

## Export Content Inventory

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents" |
Export-Csv .\ContentInventory.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph

Disconnect-PnPOnline
```

---

# 📊 Auto-Labeling Decision Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Content Created]

--> B[Purview Scan]

B --> C[SIT Match?]

B --> D[Classifier Match?]

C --> E[Apply Label]

D --> E

E --> F[Encrypt]

E --> G[DLP]

E --> H[Insider Risk]

E --> I[Content Explorer]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Simulation Mode First

Avoid unnecessary labeling changes.

---

## ✅ Reuse Existing Test Files

Leverage documents created from:

- Lab 03 SIT
- Lab 04 Custom SIT
- Lab 05 Fingerprinting
- Lab 06 Classifiers

---

## ✅ Use Small Datasets

A few files per category are sufficient.

---

## ✅ Reuse Existing Label Taxonomy

Avoid creating multiple classifications.

---

## ✅ Use One Unified Test Site

Simplifies administration and storage.

---

# 🔐 Security Best Practices

## Start with Simulation Mode

Validate policy impact before enforcement.

---

## Label Before Encrypting

Ensure classification is understood first.

---

## Review False Positives

Fine-tune detection thresholds.

---

## Apply Least Privilege

Limit policy administration roles.

---

## Align Auto-Labeling with Business Governance

Use consistent classification standards.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| SIT Policy Created | ✅ |
| Credit Card Detection Configured | ✅ |
| Aadhaar Detection Configured | ✅ |
| PAN Detection Configured | ✅ |
| Classifier Policy Created | ✅ |
| Resume Labeling Verified | ✅ |
| Source Code Labeling Verified | ✅ |
| Simulation Completed | ✅ |
| Auto Labels Applied | ✅ |

---

# 🎯 Knowledge Check

1. What is Auto-Labeling?
2. How does Auto-Labeling differ from manual labeling?
3. Which Purview components can trigger Auto-Labeling?
4. Why should simulation mode be used first?
5. How do Trainable Classifiers improve Auto-Labeling?
6. Why is Auto-Labeling important for Microsoft Copilot governance?
7. What risks exist if Auto-Labeling policies are poorly configured?

---

# 📚 Further Learning Resources

## Microsoft Purview Auto Labeling

```text
https://learn.microsoft.com/purview/apply-sensitivity-label-automatically
```

---

## Sensitivity Labels

```text
https://learn.microsoft.com/purview/sensitivity-labels
```

---

## Trainable Classifiers

```text
https://learn.microsoft.com/purview/trainable-classifiers-learn-about
```

---

## Data Classification

```text
https://learn.microsoft.com/purview/data-classification
```

---

## Microsoft Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Auto-Labeling Concepts Understood

✅ SIT-Based Policies Configured

✅ Classifier-Based Policies Configured

✅ Credit Card Auto-Labeling Tested

✅ Aadhaar and PAN Labeling Validated

✅ Resume Auto-Labeling Validated

✅ Source Code Auto-Labeling Validated

✅ Simulation and Enforcement Completed

✅ Ready for Lab 11 – Mandatory Labeling & Default Label Policies

---

# 🎓 Key Takeaway

Auto-Labeling transforms information protection from a user-dependent process into an intelligent, policy-driven security capability. By leveraging Sensitive Information Types, Trainable Classifiers, Custom SITs, and Document Fingerprints, Microsoft Purview can automatically classify and protect content at scale. This capability is foundational for modern Zero Trust Data Security, Microsoft Copilot governance, Data Loss Prevention, and enterprise-wide information protection architectures.
