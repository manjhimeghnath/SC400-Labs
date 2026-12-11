# 🔷 Lab 07: Content Explorer Deep Dive

> ## 🔍 Discovering, Investigating, and Analyzing Sensitive Data Across Microsoft 365 Using Microsoft Purview Content Explorer

---

# 🎯 Executive Summary

Microsoft Purview Content Explorer is one of the most valuable tools available to Information Security Administrators, Data Governance Teams, Compliance Officers, and Security Architects. It provides visibility into where sensitive information exists throughout the Microsoft 365 ecosystem and helps organizations understand their data security posture.

While previous labs focused on identifying sensitive information through Sensitive Information Types (SITs), Custom SITs, Document Fingerprinting, and Trainable Classifiers, Content Explorer provides the operational visibility layer that enables organizations to answer critical business questions:

- Where is sensitive information located?
- Which users own sensitive content?
- Which workloads contain the most sensitive data?
- Are sensitive documents growing over time?
- Which business units present the highest risk?

In this lab, you will perform a comprehensive investigation of sensitive content across Exchange Online, SharePoint Online, OneDrive for Business, and Microsoft Teams. You will also perform trend analysis, location-based analysis, and risk assessments using Microsoft Purview Content Explorer.

Upon completion, you will be capable of performing real-world data discovery assessments commonly delivered by Security Architects, Compliance Consultants, Microsoft FastTrack Engineers, and Purview Specialists.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Understand Microsoft Purview Content Explorer

✅ Explore Sensitive Information Discovery

✅ Analyze Data Locations

✅ Identify High-Risk Workloads

✅ Explore Sensitive Information Types

✅ Investigate Trainable Classifier Findings

✅ Analyze Document Fingerprints

✅ Understand Data Distribution

✅ Analyze Data Trends

✅ Create Data Risk Reports

✅ Build Data Discovery Baselines

✅ Support Future DLP and Information Protection Projects

---

# 🏢 Business Scenario

Contoso Financial Services has completed its initial data classification project and leadership has requested visibility into sensitive data exposure across the organization.

The Chief Information Security Officer (CISO) wants answers to:

- Which workloads contain sensitive information?
- Which departments generate the highest risk?
- Where do Credit Card Numbers exist?
- Where are Employee IDs stored?
- Are confidential documents being shared broadly?
- How much sensitive data is available to AI-powered services?

You have been assigned to conduct a full-scale Content Explorer assessment and produce an executive-ready findings report.

---

# 🏗️ Content Explorer Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Exchange Online]
--> E[Microsoft Purview Content Explorer]

B[SharePoint Online]
--> E

C[OneDrive]
--> E

D[Microsoft Teams]
--> E

E --> F[Sensitive Information Types]

E --> G[Trainable Classifiers]

E --> H[Document Fingerprints]

E --> I[Sensitivity Labels]

F --> J[Risk Analysis]
G --> J
H --> J
I --> J

J --> K[Data Security Dashboard]
```

---

# 🔍 Understanding Content Explorer

## What is Content Explorer?

Microsoft Purview Content Explorer provides:

- Sensitive Data Discovery
- Data Classification Visibility
- Workload Analysis
- Label Visibility
- Data Distribution Insights
- Risk Identification

Unlike Activity Explorer, which shows actions performed on data, Content Explorer focuses on the actual content and its sensitivity.

---

# 📊 Content Explorer Use Cases

| Use Case | Business Value |
|-----------|-------------|
| Data Discovery | Identify sensitive data |
| Compliance Assessment | Meet regulatory requirements |
| Data Protection Planning | Design DLP strategies |
| Copilot Readiness | Measure AI data exposure |
| Security Assessment | Discover risky content |
| Governance Programs | Improve classification accuracy |

---

# 🧩 Content Explorer Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Discover Data]
--> B[Identify Locations]

B --> C[Analyze Owners]

C --> D[Review Classifications]

D --> E[Calculate Risk]

E --> F[Generate Reports]

F --> G[Implement Controls]
```

---

# 🛠️ Lab Tasks

| Task | Description |
|------------|-------------|
| Task 1 | Verify Required Permissions |
| Task 2 | Access Content Explorer |
| Task 3 | Review Sensitive Information Types |
| Task 4 | Analyze Sensitive Data Locations |
| Task 5 | Investigate Trainable Classifier Results |
| Task 6 | Review Sensitivity Labels |
| Task 7 | Analyze Workload Distribution |
| Task 8 | Evaluate Data Trends |
| Task 9 | Perform Risk Analysis |
| Task 10 | Create Executive Findings Report |

---

# 🛠️ Task 1 – Verify Content Explorer Permissions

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
Settings
 └── Roles and Scopes
```

---

## Step 3

Verify membership in:

```text
Content Explorer Content Viewer
```

or

```text
Compliance Administrator
```

---

## Expected Outcome

User has sufficient permissions to access sensitive content insights.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ContentExplorerPermissions.png
```

---

# 🛠️ Task 2 – Launch Content Explorer

---

Navigate:

```text
Data Classification
 └── Content Explorer
```

---

Observe:

- Locations
- Workloads
- Sensitive Information Types
- Content Counts

---

## Expected Outcome

Content Explorer loads successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-ContentExplorerDashboard.png
```

---

# 🛠️ Task 3 – Investigate Sensitive Information Types

---

Expand findings for:

```text
Credit Card Numbers
Passport Numbers
Aadhaar Numbers
PAN Numbers
```

---

Review:

- Item Count
- Workload
- Location

---

## Expected Outcome

Sensitive Information Types visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-SITResults.png
```

---

# 🛠️ Task 4 – Analyze Data Locations

---

Review data across:

```text
Exchange Online
SharePoint Online
OneDrive
Microsoft Teams
```

---

Document:

| Workload | Sensitive Data Present |
|----------|-----------|
| Exchange | Yes |
| SharePoint | Yes |
| OneDrive | Yes |
| Teams | Yes |

---

## Expected Outcome

Sensitive content locations documented.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-DataLocations.png
```

---

# 🛠️ Task 5 – Review Trainable Classifier Results

---

Investigate:

```text
Resume
Source Code
Financial Documents
```

---

Review discovered items.

---

## Expected Outcome

AI-classified content identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-TrainableClassifierResults.png
```

---

# 🛠️ Task 6 – Review Sensitivity Labels

---

Expand:

```text
Public
Internal
Confidential
Highly Confidential
```

---

Analyze:

- Count
- Locations
- Owners

---

## Expected Outcome

Label deployment understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-SensitivityLabels.png
```

---

# 🛠️ Task 7 – Analyze Workload Distribution

---

Create summary.

| Workload | Sensitive Items |
|-----------|-----------|
| Exchange | X |
| SharePoint | X |
| Teams | X |
| OneDrive | X |

---

Identify highest-risk workload.

---

## Expected Outcome

Workload exposure documented.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-WorkloadAnalysis.png
```

---

# 🛠️ Task 8 – Analyze Data Trends

---

Review growth of:

```text
Sensitive Information Types
Custom SITs
Trainable Classifiers
```

---

Questions to answer:

- Is sensitive content increasing?
- Which content category grows fastest?
- Which business unit generates most sensitive information?

---

## Expected Outcome

Data growth trends identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-DataTrends.png
```

---

# 🛠️ Task 9 – Perform Risk Assessment

---

Evaluate:

| Risk Area | Observation |
|------------|-------------|
| Unlabeled Data | |
| Highly Sensitive Data | |
| Resume Data | |
| Source Code | |
| Financial Data | |

---

Classify findings:

```text
Low Risk
Medium Risk
High Risk
Critical Risk
```

---

## Expected Outcome

Data security risk profile established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RiskAssessment.png
```

---

# 🛠️ Task 10 – Executive Findings Report

---

Prepare summary:

```text
Total Sensitive Documents
Highest Risk Workload
Most Common SIT
Most Sensitive Department
Recommended Actions
```

---

Sample Recommendation:

```text
Implement Auto Labeling
Deploy DLP Policies
Protect Sensitive AI Data Access
Review Unlabeled Data
```

---

## Expected Outcome

Executive assessment completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-ExecutiveReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Content Explorer itself is a Microsoft Purview portal-based feature. PowerShell is primarily used to collect supporting workload information, inventory content locations, and support data analysis activities.

---

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser

Install-Module PnP.PowerShell -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Directory.Read.All,Reports.Read.All
```

---

## Connect Exchange Online

```powershell
Connect-ExchangeOnline
```

---

## Connect SharePoint

```powershell
Connect-PnPOnline `
-Url https://tenant.sharepoint.com/sites/PurviewLab `
-Interactive
```

---

## List SharePoint Sites

```powershell
Get-PnPTenantSite |
Select Title,Url
```

---

## List Mailboxes

```powershell
Get-Mailbox |
Select DisplayName,PrimarySmtpAddress
```

---

## Export SharePoint Inventory

```powershell
Get-PnPTenantSite |
Export-Csv .\SharePointInventory.csv -NoTypeInformation
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Select DisplayName,UserPrincipalName |
Export-Csv .\UserInventory.csv -NoTypeInformation
```

---

## Export Mailbox Inventory

```powershell
Get-Mailbox |
Select DisplayName,PrimarySmtpAddress |
Export-Csv .\MailboxInventory.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false

Disconnect-PnPOnline
```

---

# 📊 Content Explorer Analysis Framework

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Sensitive Data Discovery]

A --> B[Where is Data Located?]

B --> C[Who Owns the Data?]

C --> D[How Sensitive is it?]

D --> E[Business Impact]

E --> F[Protection Strategy]

F --> G[DLP]

F --> H[Auto Labeling]

F --> I[Insider Risk]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Lab Data

Reuse:

- SIT Test Files
- Fingerprint Documents
- Trainable Classifier Samples

from previous labs.

---

## ✅ Avoid Excessive Test Users

5–10 users sufficient.

---

## ✅ Use One Unified SharePoint Site

Minimize storage growth.

---

## ✅ Reuse Single Purview Tenant

Perform all SC-401 labs within one environment.

---

## ✅ Archive Reports Instead of Duplicating Data

Reduce storage consumption.

---

# 🔐 Security Best Practices

## Apply Least Privilege

Limit Content Explorer access.

---

## Review Sensitive Content Regularly

Perform monthly assessments.

---

## Monitor AI Accessible Content

Important for Copilot readiness.

---

## Prioritize High-Risk Data

Focus on:

- Financial Data
- Source Code
- HR Data
- Customer Information

---

## Remediate Unlabeled Sensitive Content

Implement protection controls quickly.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Content Explorer Accessible | ✅ |
| SIT Data Reviewed | ✅ |
| Workloads Analyzed | ✅ |
| Trainable Classifiers Reviewed | ✅ |
| Labels Investigated | ✅ |
| Data Trends Evaluated | ✅ |
| Risk Assessment Performed | ✅ |
| Executive Report Generated | ✅ |

---

# 🎯 Knowledge Check

1. What is the purpose of Content Explorer?
2. How does Content Explorer differ from Activity Explorer?
3. Which workloads can be analyzed?
4. Why is data location analysis important?
5. What insights can Trainable Classifiers provide?
6. How does Content Explorer support Copilot Security readiness?
7. Why should risk assessments be conducted regularly?

---

# 📚 Further Learning Resources

## Microsoft Purview Content Explorer

```text
https://learn.microsoft.com/purview/data-classification-content-explorer
```

---

## Microsoft Purview Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Microsoft Purview Data Classification

```text
https://learn.microsoft.com/purview/data-classification
```

---

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Microsoft Learn SC-401

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Content Explorer Navigation Mastered

✅ Sensitive Data Discovery Completed

✅ Workload Exposure Identified

✅ Sensitive Information Locations Mapped

✅ Data Trend Analysis Performed

✅ Risk Assessment Conducted

✅ Executive Findings Report Created

✅ Ready for Lab 08 – Sensitivity Labels Fundamentals

---

# 🎓 Key Takeaway

Content Explorer is the visibility engine of Microsoft Purview Information Protection. It transforms classification data into actionable intelligence by showing where sensitive information resides, who owns it, how it is distributed across Microsoft 365 workloads, and which areas pose the greatest organizational risk. For Security Architects, Compliance Consultants, and Microsoft Security Evangelists, mastery of Content Explorer is essential because effective protection begins with complete visibility of enterprise data.
