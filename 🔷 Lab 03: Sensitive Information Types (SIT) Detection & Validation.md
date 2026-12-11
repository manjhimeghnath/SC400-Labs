# 🔷 Lab 03: Sensitive Information Types (SIT) Detection & Validation

> ## 🔍 Discovering and Identifying Sensitive Data using Microsoft Purview Built-in Sensitive Information Types

---

# 🎯 Executive Summary

Sensitive Information Types (SITs) are one of the most fundamental building blocks of Microsoft Purview Information Protection. They enable organizations to automatically identify regulated, confidential, and business-critical information across Microsoft 365 workloads without requiring manual classification.

Microsoft Purview includes hundreds of built-in Sensitive Information Types capable of detecting financial, personal, healthcare, government, and regional identifiers such as Credit Card Numbers, Passport Numbers, Aadhaar Numbers, PAN Numbers, IBANs, SWIFT Codes, and many more.

In this lab, you will explore Microsoft's built-in SIT library, understand how detection logic works, validate sensitive data identification, and perform real-world testing using sample documents across Exchange Online, SharePoint Online, OneDrive for Business, and Microsoft Teams.

Upon completion, you will be able to confidently identify sensitive information, validate detection logic, analyze confidence levels, and prepare for advanced labs involving Sensitivity Labels, Auto-Labeling, DLP, Insider Risk Management, and AI Data Protection.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand Sensitive Information Types (SITs)

✅ Explore Built-in SIT Library

✅ Understand Detection Confidence Levels

✅ Understand Supporting Evidence Requirements

✅ Validate Credit Card Detection

✅ Validate Passport Number Detection

✅ Validate Aadhaar Number Detection

✅ Validate PAN Number Detection

✅ Use Content Explorer to Verify Detection

✅ Analyze Detection Accuracy

✅ Prepare Classification Baselines

---

# 🏢 Business Scenario

Contoso Financial Services is preparing to implement enterprise-wide Data Loss Prevention (DLP) and Sensitivity Labels.

Before implementing protection controls, the Security Team must validate Microsoft's detection capabilities to ensure sensitive customer information can be accurately identified across collaboration platforms.

You have been tasked with:

- Reviewing Microsoft Purview Sensitive Information Types
- Validating built-in detection engines
- Testing detection against business documents
- Recording detection results
- Establishing classification baselines

As the Information Security Administrator, you must verify that Microsoft Purview correctly identifies regulated data before deploying automated security controls.

---

# 🔐 SIT Detection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A[Document Upload]
--> B[Microsoft Purview Scan Engine]

B --> C[Sensitive Information Types]

C --> D[Credit Card]

C --> E[Passport]

C --> F[Aadhaar]

C --> G[PAN]

C --> H[Other SITs]

D --> I[Confidence Evaluation]
E --> I
F --> I
G --> I

I --> J[Content Explorer]

J --> K[Classification Results]
```

---

# 📚 Understanding Sensitive Information Types

## What is a Sensitive Information Type?

A Sensitive Information Type (SIT) is a predefined or custom pattern that Microsoft Purview uses to identify sensitive information within content.

Detection methods include:

- Pattern Matching
- Regular Expressions
- Keywords
- Checksums
- AI-Based Pattern Recognition
- Supporting Evidence Validation

---

# 🌎 Common Built-in SIT Categories

| Category | Example Types |
|-----------|-------------|
| Financial | Credit Card, IBAN |
| Personal | Passport, Driver License |
| Healthcare | Medical Record Number |
| Government | National IDs |
| Regional | Aadhaar, PAN |
| Banking | SWIFT, Routing Numbers |

---

# 🔎 How Microsoft Purview Detects Sensitive Information

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart TD

A[Document]
--> B[Pattern Analysis]

B --> C[Supporting Keywords]

B --> D[Regular Expressions]

B --> E[Checksums]

C --> F[Confidence Score]

D --> F

E --> F

F --> G[Low Confidence]

F --> H[Medium Confidence]

F --> I[High Confidence]
```

---

# 🧪 Lab Testing Documents

Create test documents containing:

---

## Credit Card Sample

```text
Visa Card

4111 1111 1111 1111

Cardholder Name:
John Doe
```

---

## Passport Sample

```text
Passport Number

123456789

Country:
India
```

---

## Aadhaar Sample

```text
Aadhaar Number

2345 6789 1234
```

---

## PAN Sample

```text
ABCDE1234F
```

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Built-in SIT Library |
| Task 2 | Understand SIT Detection Logic |
| Task 3 | Create Sample Test Files |
| Task 4 | Upload Test Files |
| Task 5 | Validate Credit Card Detection |
| Task 6 | Validate Passport Detection |
| Task 7 | Validate Aadhaar Detection |
| Task 8 | Validate PAN Detection |
| Task 9 | Review Detection Results |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Built-in Sensitive Information Types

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
Data Classification
 └── Sensitive Information Types
```

---

## Step 3

Review available built-in SITs.

Observe:

- Name
- Confidence Level
- Supported Locations
- Detection Logic

---

## Expected Outcome

Familiarity with Purview SIT catalog.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-BuiltIn-SIT-Library.png
```

---

# 🛠️ Task 2 – Review Detection Logic

---

## Step 1

Open:

```text
Credit Card Number
```

---

## Step 2

Review:

- Pattern
- Keywords
- Confidence Rules
- Validation Logic

---

## Expected Outcome

Understanding of SIT internals.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-SIT-Detection-Logic.png
```

---

# 🛠️ Task 3 – Create Test Files

---

Create 4 documents:

```text
CreditCard-Test.docx
Passport-Test.docx
Aadhaar-Test.docx
PAN-Test.docx
```

---

Populate each document with sample data provided earlier.

---

## Expected Outcome

Sample files prepared for testing.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-Test-Documents.png
```

---

# 🛠️ Task 4 – Upload Test Files

---

Upload documents into:

```text
OneDrive for Business
```

or

```text
SharePoint Online
```

---

## Expected Outcome

Files stored in Microsoft 365.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-Test-Upload.png
```

---

# 🛠️ Task 5 – Validate Credit Card Detection

---

Navigate:

```text
Data Classification
 └── Content Explorer
```

---

Search for:

```text
Credit Card Number
```

---

Verify:

- File detected
- Match count
- Detection confidence

---

## Expected Outcome

Purview detects Credit Card content.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-CreditCard-Detection.png
```

---

# 🛠️ Task 6 – Validate Passport Detection

---

Search:

```text
Passport Number
```

---

Verify:

- Match detected
- Detection confidence

---

## Expected Outcome

Passport data identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-Passport-Detection.png
```

---

# 🛠️ Task 7 – Validate Aadhaar Detection

---

Search:

```text
Aadhaar Number
```

---

Verify:

- Match count
- Data location

---

## Expected Outcome

Aadhaar data identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-Aadhaar-Detection.png
```

---

# 🛠️ Task 8 – Validate PAN Detection

---

Search:

```text
India PAN Number
```

---

Verify:

- Detection Results
- Confidence Level

---

## Expected Outcome

PAN information detected successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-PAN-Detection.png
```

---

# 🛠️ Task 9 – Review Detection Results

---

Navigate:

```text
Content Explorer
```

Review:

- Location
- SIT Type
- Match Count
- Workload

---

## Expected Outcome

Visibility into sensitive data exposure.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-Detection-Results.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document findings.

| SIT | Location | Confidence | Status |
|------|----------|------------|---------|
| Credit Card | OneDrive | High | Success |
| Passport | OneDrive | Medium | Success |
| Aadhaar | OneDrive | Medium | Success |
| PAN | OneDrive | High | Success |

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-Findings-Report.png
```

---

# ⚙️ Automation Section (PowerShell)

---

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module PnP.PowerShell -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Files.Read.All, Sites.Read.All
```

---

## View Available Users

```powershell
Get-MgUser -All |
Select DisplayName,UserPrincipalName
```

---

## Connect to SharePoint Online

```powershell
Connect-PnPOnline `
-Url https://tenant.sharepoint.com/sites/LabSite `
-Interactive
```

---

## Upload Test Files

```powershell
Add-PnPFile `
-Path ".\CreditCard-Test.docx" `
-Folder "Shared Documents"
```

---

```powershell
Add-PnPFile `
-Path ".\Passport-Test.docx" `
-Folder "Shared Documents"
```

---

```powershell
Add-PnPFile `
-Path ".\Aadhaar-Test.docx" `
-Folder "Shared Documents"
```

---

```powershell
Add-PnPFile `
-Path ".\PAN-Test.docx" `
-Folder "Shared Documents"
```

---

## List Uploaded Files

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents"
```

---

## Disconnect Session

```powershell
Disconnect-MgGraph
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Microsoft Developer Tenant

Avoid production licensing costs.

---

## ✅ Reuse Sample Documents

Use same files across multiple labs.

---

## ✅ Keep User Count Minimal

5 test users sufficient.

---

## ✅ Use OneDrive Instead of Multiple Workloads

Reduces administration overhead.

---

## ✅ Clean Up Test Files

Delete lab data after validation.

---

# 🔐 Security Best Practices

## Validate Before Enforcing

Always test SIT detection before DLP deployment.

---

## Use Multiple Test Variations

Verify confidence levels and accuracy.

---

## Review False Positives

Fine-tune classification strategy.

---

## Protect Sensitive Samples

Never use production customer information.

---

## Maintain Testing Standards

Document all validation results.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Built-in SITs Reviewed | ✅ |
| Test Files Created | ✅ |
| Documents Uploaded | ✅ |
| Credit Card Detection Validated | ✅ |
| Passport Detection Validated | ✅ |
| Aadhaar Detection Validated | ✅ |
| PAN Detection Validated | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What is a Sensitive Information Type?
2. How does Microsoft Purview identify Credit Card Numbers?
3. What is supporting evidence?
4. Why are confidence levels important?
5. What is the purpose of Content Explorer?
6. Why should SIT validation occur before implementing DLP?

---

# 📚 Further Learning Resources

## Sensitive Information Types

```text
https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about
```

---

## Data Classification

```text
https://learn.microsoft.com/purview/data-classification
```

---

## Content Explorer

```text
https://learn.microsoft.com/purview/data-classification-content-explorer
```

---

## Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## SC-401 Certification

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Built-in Sensitive Information Types Reviewed

✅ Credit Card Detection Tested

✅ Passport Detection Validated

✅ Aadhaar Detection Validated

✅ PAN Detection Validated

✅ Detection Confidence Analyzed

✅ Findings Report Created

✅ Environment Ready for Lab 04 – Custom Sensitive Information Types

---

# 🎓 Key Takeaway

Sensitive Information Types are the detection engine that powers many Microsoft Purview security capabilities including Sensitivity Labels, Auto-Labeling, Data Loss Prevention, Insider Risk Management, Data Lifecycle Management, and AI Data Protection. Accurate identification of sensitive information is the first step toward building a mature data security program and forms the foundation of every modern Microsoft Purview deployment.
