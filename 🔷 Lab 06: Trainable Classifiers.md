# 🔷 Lab 06: Trainable Classifiers

> ## 🧠 Leveraging Artificial Intelligence and Machine Learning for Intelligent Data Classification in Microsoft Purview

---

# 🎯 Executive Summary

Traditional Sensitive Information Types (SITs) and Document Fingerprinting rely on pattern matching, keywords, regular expressions, and document structures. However, many business documents contain sensitive information that cannot be accurately identified through patterns alone.

Examples include:

- Employee Resumes
- Source Code Repositories
- Financial Statements
- Strategic Planning Documents
- Mergers & Acquisitions Documentation
- Research Papers

Microsoft Purview Trainable Classifiers utilize Artificial Intelligence (AI) and Machine Learning (ML) to recognize categories of content based on meaning, context, language patterns, and document characteristics rather than simple keyword matching.

In this lab, you will explore Microsoft's built-in Trainable Classifiers, create a custom Trainable Classifier, train the model using positive and negative samples, publish the classifier, and validate its ability to identify resumes, source code, and financial documents across Microsoft 365 workloads.

Upon successful completion, you will gain critical skills required by Information Protection Administrators, Data Security Engineers, Security Architects, Compliance Consultants, and Microsoft Security Evangelists deploying AI-powered data protection strategies.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand AI-Powered Data Classification

✅ Understand Trainable Classifier Concepts

✅ Explore Built-In Trainable Classifiers

✅ Understand Positive and Negative Samples

✅ Create Custom Trainable Classifiers

✅ Train Classification Models

✅ Validate Model Results

✅ Classify Resume Documents

✅ Classify Source Code Files

✅ Classify Financial Documents

✅ Review Classification Accuracy

✅ Prepare Classifiers for DLP and Auto-Labeling

---

# 🏢 Business Scenario

Contoso Financial Services is implementing a next-generation Data Protection Program.

While Microsoft Purview successfully identifies:

- Credit Card Numbers
- Passport Numbers
- Aadhaar Numbers
- PAN Numbers

the organization also needs protection for content that lacks specific identifiers, including:

| Content Type | Protection Requirement |
|--------------|------------------------|
| Resumes | Insider Risk |
| Source Code | Intellectual Property |
| Financial Reports | Confidential Business Data |
| Acquisition Plans | Restricted Information |

The Security Governance team has requested an AI-driven classification framework capable of recognizing business-critical content automatically.

As the Information Security Administrator, you have been tasked with creating and validating Trainable Classifiers within Microsoft Purview.

---

# 🏗️ Trainable Classifier Architecture

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A[Documents]
--> B[Microsoft Purview AI Engine]

B --> C[Machine Learning]

C --> D[Built-in Classifiers]

C --> E[Custom Classifiers]

D --> F[Resume Detection]
D --> G[Source Code Detection]
D --> H[Financial Data Detection]

E --> I[Organization-Specific Data]

F --> J[Content Explorer]
G --> J
H --> J
I --> J

J --> K[DLP]
J --> L[Auto Labeling]
J --> M[Insider Risk]
```

---

# 🔍 Understanding Trainable Classifiers

## What is a Trainable Classifier?

A Trainable Classifier uses Artificial Intelligence and Machine Learning to automatically recognize content categories based on semantic understanding rather than pattern matching.

Unlike Sensitive Information Types:

| Capability | SIT | Trainable Classifier |
|-------------|------|------|
| Regex Based | ✅ | ❌ |
| Pattern Matching | ✅ | ❌ |
| Semantic Understanding | ❌ | ✅ |
| Document Context | ❌ | ✅ |
| AI Classification | ❌ | ✅ |

---

# 📊 Common Built-In Trainable Classifiers

Microsoft Purview provides numerous built-in classifiers including:

| Classifier | Purpose |
|------------|----------|
| Resume | Job Applications |
| Source Code | Intellectual Property |
| Financial Documents | Financial Records |
| Harassment | Communication Compliance |
| Threats | User Conduct Monitoring |
| Legal Documents | Legal Content |
| Contracts | Business Agreements |

---

# 🧩 Lab Classification Scenarios

This lab focuses on three important business classifications:

---

## 📄 Resumes

Example Content:

```text
Name
Education
Experience
Certifications
Technical Skills
Employment History
```

---

## 💻 Source Code

Example Content:

```python
function login()
{
  validateUser();
}
```

```csharp
public class Employee
{
}
```

---

## 💰 Financial Data

Example Content:

```text
Revenue
Profit and Loss
Balance Sheet
Income Statement
Cash Flow Report
```

---

# 🛠️ Lab Tasks

| Task | Description |
|------------|-------------|
| Task 1 | Explore Built-In Classifiers |
| Task 2 | Review Training Concepts |
| Task 3 | Prepare Training Data |
| Task 4 | Create Custom Trainable Classifier |
| Task 5 | Upload Positive Samples |
| Task 6 | Upload Negative Samples |
| Task 7 | Train Model |
| Task 8 | Publish Classifier |
| Task 9 | Test Classification Results |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Built-In Trainable Classifiers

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
 └── Trainable Classifiers
```

---

## Step 3

Review built-in classifiers.

Examples:

```text
Resume
Source Code
Financial Data
Contracts
Harassment
Threats
```

---

## Expected Outcome

Understanding of available AI classification capabilities.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-BuiltIn-Classifiers.png
```

---

# 🛠️ Task 2 – Understand Training Methodology

---

Review the lifecycle:

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Training Data]
--> B[Positive Samples]

A --> C[Negative Samples]

B --> D[Machine Learning Model]

C --> D

D --> E[Classifier Training]

E --> F[Publishing]

F --> G[Production Use]
```

---

## Expected Outcome

Understanding of AI training workflow.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-Training-Workflow.png
```

---

# 🛠️ Task 3 – Prepare Training Data

---

Create document sets.

---

## Positive Samples

### Resume Documents

```text
Resume-01.docx
Resume-02.docx
Resume-03.docx
```

---

### Source Code Files

```text
Code-01.txt
Code-02.txt
Code-03.txt
```

---

### Financial Reports

```text
FinancialReport-01.docx
FinancialReport-02.docx
FinancialReport-03.docx
```

---

## Negative Samples

Create unrelated content.

Examples:

```text
Marketing Brochure
Company Newsletter
Meeting Notes
```

---

## Expected Outcome

Training dataset prepared.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-TrainingData.png
```

---

# 🛠️ Task 4 – Create Custom Trainable Classifier

---

Navigate:

```text
Data Classification
 └── Trainable Classifiers
```

---

Select:

```text
Create Trainable Classifier
```

---

Name:

```text
Contoso Confidential Financial Data
```

---

Description:

```text
Detects internal financial reporting documents
```

---

## Expected Outcome

Classifier created in draft mode.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-CustomClassifier.png
```

---

# 🛠️ Task 5 – Upload Positive Samples

---

Upload:

```text
FinancialReport-01.docx
FinancialReport-02.docx
FinancialReport-03.docx
```

---

Mark each as:

```text
Positive Example
```

---

## Expected Outcome

Positive dataset completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-PositiveSamples.png
```

---

# 🛠️ Task 6 – Upload Negative Samples

---

Upload:

```text
Marketing-Brochure.docx
Newsletter.docx
MeetingMinutes.docx
```

---

Mark as:

```text
Negative Example
```

---

## Expected Outcome

Negative training dataset completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-NegativeSamples.png
```

---

# 🛠️ Task 7 – Train the Classifier

---

Initiate training process.

Review:

```text
Training Status
Model Progress
Evaluation Metrics
```

---

## Expected Outcome

Classifier moves to trained state.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-TrainingCompleted.png
```

---

# 🛠️ Task 8 – Publish Classifier

---

Select:

```text
Publish
```

---

Confirm deployment.

---

## Expected Outcome

Classifier available across Purview workloads.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-PublishClassifier.png
```

---

# 🛠️ Task 9 – Validate Classification Results

---

Upload additional test files.

Examples:

```text
FinancialReport-Test.docx
Resume-Test.docx
SourceCode-Test.txt
```

---

Navigate:

```text
Content Explorer
```

Verify:

- Detection
- Classification
- Match Confidence

---

## Expected Outcome

Successful classification observed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ValidationResults.png
```

---

# 🛠️ Task 10 – Findings Report

---

Document findings.

| Classifier | Result |
|-----------|----------|
| Resume | Success |
| Source Code | Success |
| Financial Data | Success |
| Custom Financial Classifier | Success |

---

## Expected Outcome

Model validation documented.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Trainable Classifier creation and model training are currently performed through the Microsoft Purview Compliance Portal. PowerShell is primarily used for content preparation, SharePoint uploads, and validation workflows.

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

## Connect SharePoint

```powershell
Connect-PnPOnline `
-Url https://tenant.sharepoint.com/sites/PurviewLab `
-Interactive
```

---

## Upload Training Dataset

```powershell
Add-PnPFile `
-Path ".\FinancialReport-01.docx" `
-Folder "Shared Documents"
```

---

```powershell
Add-PnPFile `
-Path ".\Resume-01.docx" `
-Folder "Shared Documents"
```

---

```powershell
Add-PnPFile `
-Path ".\Code-01.txt" `
-Folder "Shared Documents"
```

---

## Verify Uploaded Content

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents"
```

---

## Export Training Inventory

```powershell
Get-PnPFolderItem `
-FolderSiteRelativeUrl "Shared Documents" |
Export-Csv .\ClassifierTrainingInventory.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-PnPOnline
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Microsoft 365 Developer Tenant

Train and validate classifiers in isolated environments.

---

## ✅ Reuse Training Documents

Training data can also support:

- DLP
- Sensitivity Labels
- Insider Risk
- eDiscovery Labs

---

## ✅ Keep Sample Sets Small

10–20 samples are sufficient for learning.

---

## ✅ Use Single SharePoint Site

Reduce storage consumption.

---

## ✅ Archive Lab Data

Reuse datasets across future Purview labs.

---

# 🔐 Security Best Practices

## Ensure Representative Samples

Training data should reflect real business content.

---

## Include Sufficient Negative Samples

Reduce false positive classifications.

---

## Validate Before Enforcement

Test classifiers prior to policy integration.

---

## Continuously Improve Training Sets

Refine models periodically.

---

## Integrate with Business Governance

Align classifiers to business classification frameworks.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Built-In Classifiers Reviewed | ✅ |
| Positive Samples Created | ✅ |
| Negative Samples Created | ✅ |
| Custom Classifier Created | ✅ |
| Training Completed | ✅ |
| Classifier Published | ✅ |
| Validation Successful | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What is a Trainable Classifier?
2. How does AI-based classification differ from SIT detection?
3. Why are positive samples required?
4. Why are negative samples required?
5. What business problems can Trainable Classifiers solve?
6. Which Purview services can consume classifier results?

---

# 📚 Further Learning Resources

## Microsoft Trainable Classifiers

```text
https://learn.microsoft.com/purview/trainable-classifiers-learn-about
```

---

## Create Trainable Classifiers

```text
https://learn.microsoft.com/purview/create-a-trainable-classifier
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

## Microsoft Purview Information Protection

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

✅ Built-In Classifiers Explored

✅ Resume Classification Validated

✅ Source Code Classification Validated

✅ Financial Data Classification Validated

✅ Custom AI Classifier Created

✅ Training Dataset Configured

✅ Model Published Successfully

✅ Content Classification Verified

✅ Ready for Lab 07 – Content Explorer Deep Dive

---

# 🎓 Key Takeaway

Trainable Classifiers represent the evolution of data security from simple pattern recognition to intelligent AI-driven content understanding. By leveraging machine learning and semantic analysis, Microsoft Purview can accurately classify documents such as resumes, source code, financial reports, legal contracts, and proprietary business content that traditional detection mechanisms cannot identify reliably. This capability is foundational for modern Data Security Posture Management (DSPM), Microsoft Copilot governance, Information Protection, and enterprise AI security architectures.
