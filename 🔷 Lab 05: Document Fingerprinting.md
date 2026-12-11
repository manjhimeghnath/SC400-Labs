# 🔷 Lab 05: Document Fingerprinting

> ## 📄 Detecting Business-Critical Documents Using Exact Template Matching in Microsoft Purview

---

# 🎯 Executive Summary

Organizations often possess highly sensitive documents that may not contain standard patterns such as Credit Card Numbers, Passport Numbers, or National IDs. Examples include Contracts, HR Forms, Employment Agreements, Vendor Forms, Procurement Documents, and Legal Templates.

Traditional Sensitive Information Types (SITs) may fail to identify these documents because their sensitivity is based on structure, layout, business context, and document content rather than a specific data pattern.

Microsoft Purview Document Fingerprinting solves this challenge by allowing organizations to upload standard document templates and generate fingerprints that can detect similar documents, even when they contain different data values.

In this lab, you will create document fingerprints for HR Forms, Contracts, and Invoice Templates, then validate Microsoft Purview's ability to identify similar documents uploaded across Microsoft 365 workloads. You will also learn how document fingerprinting integrates with Data Loss Prevention (DLP), Sensitivity Labels, Insider Risk Management, Auto-Labeling, and AI Data Protection strategies.

Upon completion, you will possess one of the most valuable enterprise information protection skills used in financial institutions, healthcare organizations, legal firms, and government agencies.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand Document Fingerprinting Concepts

✅ Understand Exact Document Matching

✅ Create Fingerprints for Sensitive Documents

✅ Upload Document Templates

✅ Configure Document Fingerprints

✅ Detect Similar Invoices

✅ Detect Similar HR Forms

✅ Detect Similar Contracts

✅ Validate Fingerprint Detection

✅ Review Classification Results

✅ Prepare Fingerprints for DLP Policies

✅ Reduce False Positives in Data Protection Programs

---

# 🏢 Business Scenario

Contoso Financial Services handles thousands of internal business documents every month.

Examples include:

| Document Type | Sensitivity |
|--------------|-------------|
| Employment Agreement | High |
| Salary Revision Form | High |
| Vendor Invoice | Medium |
| Customer Contract | Very High |
| Procurement Agreement | High |

The organization must ensure that these documents are automatically recognized and protected regardless of the actual content contained inside them.

As the Information Security Administrator, you are responsible for creating document fingerprints and validating Microsoft's ability to detect protected document templates throughout Microsoft 365 environments.

---

# 🏗️ Document Fingerprinting Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Original Business Template]
--> B[Microsoft Purview Fingerprint Engine]

B --> C[Document Fingerprint]

C --> D[Invoice Template]

C --> E[HR Form Template]

C --> F[Contract Template]

D --> G[Purview Scan Engine]
E --> G
F --> G

G --> H[Document Matching]

H --> I[Content Explorer]

I --> J[DLP]
I --> K[Auto Labeling]
I --> L[Insider Risk]
```

---

# 🔍 Understanding Document Fingerprinting

## What is Document Fingerprinting?

Document Fingerprinting allows Microsoft Purview to identify document templates based on:

- Structure
- Content Layout
- Repeating Text Patterns
- Document Characteristics
- Metadata Relationships

Rather than detecting a number pattern, Purview generates a unique fingerprint from a document and compares future files against that fingerprint.

---

# 📄 Real-World Use Cases

| Industry | Example |
|-----------|----------|
| HR | Employment Forms |
| Legal | Contracts |
| Banking | Loan Applications |
| Healthcare | Patient Intake Forms |
| Procurement | Vendor Agreements |
| Finance | Invoices |

---

# 🧩 Fingerprinting vs SIT Detection

| Feature | SIT | Fingerprint |
|-----------|-----------|------------|
| Detect Numbers | ✅ | ✅ |
| Detect Templates | ❌ | ✅ |
| Detect Similar Documents | ❌ | ✅ |
| Structured Matching | Limited | Excellent |
| Contract Detection | Weak | Strong |

---

# 🛠️ Lab Tasks

| Task | Description |
|------------|------------|
| Task 1 | Prepare Template Documents |
| Task 2 | Understand Fingerprint Design |
| Task 3 | Create Invoice Template Fingerprint |
| Task 4 | Create HR Form Fingerprint |
| Task 5 | Create Contract Fingerprint |
| Task 6 | Generate Modified Documents |
| Task 7 | Upload Test Documents |
| Task 8 | Validate Detection Results |
| Task 9 | Review Content Explorer |
| Task 10 | Create Findings Report |

---

# 📑 Sample Templates

---

## Invoice Template

Create:

```text
Invoice Number
Invoice Date
Customer Name
Billing Address
Invoice Total
Payment Terms
```

Save as:

```text
Invoice-Template.docx
```

---

## HR Form Template

Create:

```text
Employee Name
Employee ID
Department
Manager
Salary
Joining Date
```

Save as:

```text
HR-Employment-Form.docx
```

---

## Contract Template

Create:

```text
Contract Number
Agreement Date
Parties Involved
Responsibilities
Terms and Conditions
Signature Section
```

Save as:

```text
Customer-Contract.docx
```

---

# 🛠️ Task 1 – Prepare Template Documents

---

## Step 1

Create the three sample templates.

```text
Invoice-Template.docx
HR-Employment-Form.docx
Customer-Contract.docx
```

---

## Step 2

Save each document locally.

---

## Expected Outcome

Baseline templates available for fingerprinting.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-Template-Documents.png
```

---

# 🛠️ Task 2 – Review Exact Data Match and Fingerprinting Concepts

---

Navigate to:

```text
Microsoft Purview
 └── Data Classification
```

Review:

- Sensitive Information Types
- Exact Data Match
- Document Fingerprinting

---

## Expected Outcome

Understanding of fingerprinting use cases.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-Fingerprinting-Overview.png
```

---

# 🛠️ Task 3 – Create Invoice Fingerprint

---

## Step 1

Navigate:

```text
Data Classification
 └── Sensitive Information Types
```

---

## Step 2

Create a new SIT using Document Fingerprinting.

---

## Step 3

Upload:

```text
Invoice-Template.docx
```

---

## Step 4

Generate document fingerprint.

---

## Expected Outcome

Invoice fingerprint created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-Invoice-Fingerprint.png
```

---

# 🛠️ Task 4 – Create HR Form Fingerprint

---

Upload:

```text
HR-Employment-Form.docx
```

Generate fingerprint.

---

## Expected Outcome

HR fingerprint created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-HR-Fingerprint.png
```

---

# 🛠️ Task 5 – Create Contract Fingerprint

---

Upload:

```text
Customer-Contract.docx
```

Generate fingerprint.

---

## Expected Outcome

Contract fingerprint created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-Contract-Fingerprint.png
```

---

# 🛠️ Task 6 – Generate Similar Test Documents

---

Create modified copies.

Examples:

```text
Invoice Number Changed
Customer Name Changed
Dates Modified
```

---

Examples:

```text
Invoice-Test-01.docx
Invoice-Test-02.docx

HR-Test-01.docx
HR-Test-02.docx

Contract-Test-01.docx
Contract-Test-02.docx
```

---

## Expected Outcome

Derived documents prepared.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-Test-Documents.png
```

---

# 🛠️ Task 7 – Upload Test Documents

---

Upload files into:

```text
SharePoint Online
```

or

```text
OneDrive for Business
```

---

## Expected Outcome

Documents available for scanning.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-DocumentUpload.png
```

---

# 🛠️ Task 8 – Validate Detection Results

---

Navigate:

```text
Data Classification
 └── Content Explorer
```

---

Review:

- Invoice Detection
- HR Detection
- Contract Detection

---

## Expected Outcome

Fingerprint matches detected.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-Fingerprint-Results.png
```

---

# 🛠️ Task 9 – Analyze Detection Results

---

Review:

| Fingerprint | Detection Status |
|-----------|-----------|
| Invoice | Success |
| HR Form | Success |
| Contract | Success |

---

## Expected Outcome

Matching documents identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-DetectionAnalysis.png
```

---

# 🛠️ Task 10 – Findings Report

---

Document:

| Template | Similar Files Found |
|----------|--------------------|
| Invoice | 2 |
| HR Form | 2 |
| Contract | 2 |

---

## Expected Outcome

Document fingerprint effectiveness validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Document Fingerprint creation is performed through the Microsoft Purview Compliance Portal. PowerShell is primarily used to automate document preparation, upload, validation, and inventory management.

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
-Scopes Files.ReadWrite.All,Sites.ReadWrite.All
```

---

## Connect to SharePoint

```powershell
Connect-PnPOnline `
-Url https://tenant.sharepoint.com/sites/PurviewLab `
-Interactive
```

---

## Upload Invoice Template

```powershell
Add-PnPFile `
-Path ".\Invoice-Template.docx" `
-Folder "Shared Documents"
```

---

## Upload HR Form Template

```powershell
Add-PnPFile `
-Path ".\HR-Employment-Form.docx" `
-Folder "Shared Documents"
```

---

## Upload Contract Template

```powershell
Add-PnPFile `
-Path ".\Customer-Contract.docx" `
-Folder "Shared Documents"
```

---

## Verify Uploaded Documents

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents"
```

---

## Export Document Inventory

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents" |
Export-Csv .\Fingerprint-Documents.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-PnPOnline
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Developer Tenant

Avoid provisioning production environments.

---

## ✅ Reuse Templates

Templates can be reused for:

- DLP
- Sensitivity Labels
- Auto Labeling
- Insider Risk Labs

---

## ✅ Use SharePoint Test Site

Use one lab site for all Purview exercises.

---

## ✅ Use Free Trial Licenses

Microsoft 365 Developer Program recommended.

---

## ✅ Limit Storage Consumption

Use small sample documents.

---

# 🔐 Security Best Practices

## Maintain Trusted Templates

Only upload approved templates.

---

## Version Control Templates

Track modifications across departments.

---

## Test Detection Accuracy

Validate business documents before enforcement.

---

## Review False Positives

Regularly assess effectiveness.

---

## Integrate with DLP

Combine fingerprinting with DLP for stronger controls.

---

# ✅ Validation Checklist

| Validation Item | Status |
|------------------|---------|
| Invoice Template Created | ✅ |
| HR Form Template Created | ✅ |
| Contract Template Created | ✅ |
| Fingerprints Generated | ✅ |
| Sample Documents Uploaded | ✅ |
| Document Matches Identified | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What problem does Document Fingerprinting solve?
2. How is fingerprinting different from Sensitive Information Types?
3. Why are templates useful for compliance programs?
4. Which Microsoft Purview features can consume fingerprints?
5. Why is fingerprinting valuable for contracts and HR forms?
6. How can fingerprinting improve DLP accuracy?

---

# 📚 Further Learning Resources

## Microsoft Purview Document Fingerprinting

```text
https://learn.microsoft.com/purview/create-a-document-fingerprint
```

---

## Sensitive Information Types

```text
https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about
```

---

## Microsoft Purview Data Classification

```text
https://learn.microsoft.com/purview/data-classification
```

---

## Content Explorer Documentation

```text
https://learn.microsoft.com/purview/data-classification-content-explorer
```

---

## SC-401 Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Document Fingerprinting Concepts Understood

✅ Invoice Templates Fingerprinted

✅ HR Templates Fingerprinted

✅ Contract Templates Fingerprinted

✅ Similar Documents Successfully Detected

✅ Detection Results Validated

✅ Findings Report Generated

✅ Ready for Lab 06 – Trainable Classifiers

---

# 🎓 Key Takeaway

Document Fingerprinting extends Microsoft Purview beyond simple pattern matching by enabling the detection of business-critical templates regardless of changing content. This capability is essential for protecting legal agreements, HR forms, invoices, procurement documents, and other structured files that traditional sensitive information detection may overlook. For Security Architects and Information Protection Administrators, Document Fingerprinting provides a powerful mechanism to improve classification accuracy, enhance DLP effectiveness, and strengthen organizational data governance.
