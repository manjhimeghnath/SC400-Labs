# 🔷 Lab 04: Custom Sensitive Information Types (SIT)

> ## 🏷️ Building Organization-Specific Data Classification Controls with Microsoft Purview Custom Sensitive Information Types

---

# 🎯 Executive Summary

While Microsoft Purview provides hundreds of built-in Sensitive Information Types (SITs), every organization possesses unique business identifiers that Microsoft cannot detect out of the box. These identifiers may include Employee IDs, Customer Account Numbers, Contract IDs, Project Codes, Asset Tags, Internal Ticket Numbers, or Proprietary Business Identifiers.

Custom Sensitive Information Types allow security administrators to build organization-specific detection capabilities using:

- Keywords
- Regular Expressions (Regex)
- Pattern Matching
- Character Validation Rules
- Confidence Levels
- Supporting Evidence

In this lab, you will design, create, test, and validate custom Sensitive Information Types for Employee IDs, Customer Numbers, and Internal Project IDs. You will learn how Microsoft Purview applies custom pattern matching to discover sensitive organizational data and prepare these detections for future use in Data Loss Prevention (DLP), Auto-Labeling, Insider Risk Management, Information Protection, and AI Data Security programs.

After completing this lab, you will possess a key enterprise data protection skill used extensively by Security Architects, Compliance Engineers, and Microsoft Purview consultants.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand Custom Sensitive Information Types

✅ Create Keyword-Based Detection Rules

✅ Create Regex-Based Detection Rules

✅ Configure Supporting Evidence

✅ Configure Confidence Levels

✅ Create Employee ID Detection

✅ Create Customer Number Detection

✅ Create Internal Project ID Detection

✅ Validate Custom Pattern Matching

✅ Test Data Discovery Results

✅ Prepare Custom SITs for DLP and Auto-Labeling

---

# 🏢 Business Scenario

Contoso Financial Services uses several proprietary identifiers that do not exist in Microsoft's built-in Sensitive Information Type catalog.

Examples include:

| Business Identifier | Example |
|------------|------------|
| Employee ID | EMP-102548 |
| Customer Number | CUST-458965 |
| Project ID | PROJ-SEC-2026-001 |

The compliance team wants Microsoft Purview to automatically detect these identifiers whenever they appear in:

- SharePoint Online
- OneDrive for Business
- Exchange Online
- Teams Conversations
- Copilot-accessible data

As an Information Security Administrator, your responsibility is to design and validate custom detection capabilities that support future governance and security initiatives.

---

# 🏗️ Custom SIT Architecture

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A[Business Data]
--> B[Microsoft Purview]

B --> C[Custom Sensitive Information Type]

C --> D[Keyword Detection]

C --> E[Regex Pattern Matching]

C --> F[Supporting Evidence]

D --> G[Confidence Scoring]
E --> G
F --> G

G --> H[Content Explorer]

H --> I[DLP]

H --> J[Auto Labeling]

H --> K[Insider Risk]
```

---

# 🔍 Understanding Custom Sensitive Information Types

Microsoft Purview allows organizations to detect patterns unique to their business.

## Detection Methods

### ✅ Keywords

Examples:

```text
Employee ID
Customer Number
Project ID
```

---

### ✅ Regular Expressions (Regex)

Examples:

```text
EMP-102548
CUST-458965
PROJ-SEC-2026-001
```

---

### ✅ Supporting Evidence

Purview can require nearby text such as:

```text
Employee ID
Customer Number
Project Code
Project ID
```

to increase confidence and reduce false positives.

---

# 🏷️ Custom Data Patterns Used in this Lab

---

## Employee ID Pattern

### Format

```text
EMP-123456
```

### Regex

```regex
EMP-\d{6}
```

---

## Customer Number Pattern

### Format

```text
CUST-458965
```

### Regex

```regex
CUST-\d{6}
```

---

## Internal Project ID Pattern

### Format

```text
PROJ-SEC-2026-001
```

### Regex

```regex
PROJ-[A-Z]{3}-\d{4}-\d{3}
```

---

# 🛠️ Lab Tasks

| Task | Description |
|------------|------------|
| Task 1 | Review Existing SIT Structure |
| Task 2 | Create Employee ID SIT |
| Task 3 | Create Customer Number SIT |
| Task 4 | Create Project ID SIT |
| Task 5 | Create Test Documents |
| Task 6 | Upload Test Documents |
| Task 7 | Validate Detection |
| Task 8 | Review Content Explorer |
| Task 9 | Analyze Confidence Levels |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Existing SIT Framework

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
Data Classification
 └── Sensitive Information Types
```

---

## Step 3

Review several built-in SITs and observe:

- Pattern Definitions
- Confidence Levels
- Supporting Elements
- Recommended Usage

---

## Expected Outcome

Understanding of how Microsoft structures SIT detection logic.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-BuiltIn-SIT-Review.png
```

---

# 🛠️ Task 2 – Create Employee ID Sensitive Information Type

---

## Step 1

Navigate:

```text
Data Classification
 └── Sensitive Information Types
```

---

## Step 2

Select:

```text
+ Create Sensitive Information Type
```

---

## Step 3

Configure:

| Setting | Value |
|----------|-----------|
| Name | Employee ID |
| Description | Detects Internal Employee IDs |

---

## Step 4

Add Detection Pattern

Keyword:

```text
Employee ID
```

Regex:

```regex
EMP-\d{6}
```

Confidence:

```text
High
```

---

## Step 5

Save Configuration

---

## Expected Outcome

Custom Employee ID SIT created successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-EmployeeID-SIT.png
```

---

# 🛠️ Task 3 – Create Customer Number SIT

---

Configure:

| Setting | Value |
|-----------|-------------|
| Name | Customer Number |
| Description | Detect Customer Accounts |

---

Keyword:

```text
Customer Number
```

Regex:

```regex
CUST-\d{6}
```

---

## Expected Outcome

Customer Number detection created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-CustomerNumber-SIT.png
```

---

# 🛠️ Task 4 – Create Internal Project ID SIT

---

Configure:

| Setting | Value |
|----------|----------|
| Name | Internal Project ID |
| Description | Detect Project Codes |

---

Keyword:

```text
Project ID
```

Regex:

```regex
PROJ-[A-Z]{3}-\d{4}-\d{3}
```

---

## Expected Outcome

Project ID SIT created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ProjectID-SIT.png
```

---

# 🛠️ Task 5 – Create Test Documents

Create documents containing:

---

## Employee Data Sample

```text
Employee ID

EMP-102548

Employee Name:
John Smith
```

---

## Customer Data Sample

```text
Customer Number

CUST-458965

Premium Customer
```

---

## Project Data Sample

```text
Project ID

PROJ-SEC-2026-001

Security Modernization Program
```

---

## Expected Outcome

Test documents created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-TestDocuments.png
```

---

# 🛠️ Task 6 – Upload Documents

Upload files into:

```text
OneDrive for Business
```

or

```text
SharePoint Online
```

---

## Expected Outcome

Documents available for scanning.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-DocumentUpload.png
```

---

# 🛠️ Task 7 – Validate Detection Results

---

Navigate:

```text
Data Classification
 └── Content Explorer
```

---

Verify:

- Employee ID matches
- Customer Number matches
- Project ID matches

---

## Expected Outcome

Purview identifies all custom patterns.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-DetectionValidation.png
```

---

# 🛠️ Task 8 – Review Content Explorer

Review:

- SIT Name
- Match Count
- File Location
- Confidence Level

---

## Expected Outcome

Detection results visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ContentExplorer.png
```

---

# 🛠️ Task 9 – Analyze Detection Confidence

---

Verify:

| SIT | Confidence |
|-------|------------|
| Employee ID | High |
| Customer Number | High |
| Project ID | High |

---

Review false positives if present.

---

## Expected Outcome

Validated detection quality.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ConfidenceValidation.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document findings.

| SIT | Matches | Status |
|---------|----------|----------|
| Employee ID | Detected | Success |
| Customer Number | Detected | Success |
| Project ID | Detected | Success |

---

## Expected Outcome

Detection baseline documented.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Microsoft currently manages Custom Sensitive Information Types primarily through the Microsoft Purview Portal. PowerShell is typically used for supporting workload validation, content preparation, and testing activities rather than direct SIT creation.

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
-Scopes Files.Read.All,Sites.Read.All
```

---

## Connect SharePoint Online

```powershell
Connect-PnPOnline `
-Url https://tenant.sharepoint.com/sites/PurviewLab `
-Interactive
```

---

## Upload Employee Test File

```powershell
Add-PnPFile `
-Path ".\EmployeeID-Test.docx" `
-Folder "Shared Documents"
```

---

## Upload Customer Test File

```powershell
Add-PnPFile `
-Path ".\CustomerNumber-Test.docx" `
-Folder "Shared Documents"
```

---

## Upload Project Test File

```powershell
Add-PnPFile `
-Path ".\ProjectID-Test.docx" `
-Folder "Shared Documents"
```

---

## Verify Uploaded Files

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents"
```

---

## Export File Inventory

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents" |
Export-Csv .\Purview-TestFiles.csv -NoTypeInformation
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

Perform SIT testing without consuming production resources.

---

## ✅ Reuse Test Data

The same documents can be reused for:

- Auto-Labeling
- DLP
- Insider Risk
- Activity Explorer

Labs.

---

## ✅ Limit Test Users

5–10 users sufficient.

---

## ✅ Reuse SharePoint Site

Maintain a single Purview lab site.

---

## ✅ Remove Unused Content

Clean up obsolete test data periodically.

---

# 🔐 Security Best Practices

## Use Supporting Evidence

Reduces false positives significantly.

---

## Test Multiple Variations

Validate detection under various conditions.

---

## Follow Naming Standards

Maintain consistent SIT naming conventions.

---

## Document Detection Logic

Support future compliance audits.

---

## Validate Before Production Deployment

Always test SITs thoroughly before connecting to DLP or Auto-Labeling.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Employee ID SIT Created | ✅ |
| Customer Number SIT Created | ✅ |
| Project ID SIT Created | ✅ |
| Test Files Uploaded | ✅ |
| Detection Validated | ✅ |
| Confidence Levels Reviewed | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What is a Custom Sensitive Information Type?
2. What role does Regex play in data identification?
3. Why are supporting keywords important?
4. How does confidence scoring improve detection?
5. Why create custom SITs when built-in SITs already exist?
6. Which Microsoft Purview capabilities depend on SITs?

---

# 📚 Further Learning Resources

## Microsoft Purview Sensitive Information Types

```text
https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about
```

---

## Custom Sensitive Information Types

```text
https://learn.microsoft.com/purview/create-a-custom-sensitive-information-type
```

---

## Regular Expression Reference

```text
https://learn.microsoft.com/dotnet/standard/base-types/regular-expression-language-quick-reference
```

---

## Content Explorer Documentation

```text
https://learn.microsoft.com/purview/data-classification-content-explorer
```

---

## SC-401 Certification Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Custom SIT Framework Understood

✅ Employee ID Detection Created

✅ Customer Number Detection Created

✅ Internal Project ID Detection Created

✅ Regex-Based Matching Implemented

✅ Content Validation Completed

✅ Detection Results Documented

✅ Ready for Lab 05 – Document Fingerprinting

---

# 🎓 Key Takeaway

Custom Sensitive Information Types bridge the gap between Microsoft's built-in detection capabilities and an organization's unique business data. They enable security teams to discover proprietary identifiers, enforce classification policies, power DLP protections, trigger Insider Risk investigations, and secure sensitive data accessed by AI services. Mastering custom SIT creation is a critical skill for Microsoft Purview Administrators, Security Architects, and Data Governance Consultants.
