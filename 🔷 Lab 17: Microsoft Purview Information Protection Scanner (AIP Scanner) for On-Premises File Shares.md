# 🔷 Lab 17: Microsoft Purview Information Protection Scanner (AIP Scanner) for On-Premises File Shares

> ## 🖥️ Discovering, Classifying, and Protecting Sensitive Data Stored on Legacy File Servers

---

# 🎯 Executive Summary

Many organizations have adopted Microsoft 365 and Microsoft Purview, yet vast amounts of sensitive data continue to reside in on-premises file servers, network shares, and legacy repositories.

Examples include:

- HR Documents
- Financial Records
- Legal Contracts
- Customer Information
- Intellectual Property
- Source Code

These repositories often lack visibility, classification, protection, and governance controls.

The Microsoft Purview Information Protection Scanner (formerly Azure Information Protection Scanner) enables organizations to scan, classify, label, and protect content stored in on-premises file shares and SharePoint Server environments without requiring immediate content migration to Microsoft 365.

In this lab, you will deploy and configure the Microsoft Purview Information Protection Scanner, scan on-premises file shares, identify sensitive information, apply labels automatically, and review classification results.

This hands-on exercise simulates a real-world enterprise discovery and classification project used by security architects, compliance consultants, information protection administrators, and Microsoft security practitioners.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Information Protection Scanner

✅ Understand Hybrid Data Protection Strategies

✅ Deploy the Scanner

✅ Configure Scanner Nodes

✅ Connect Scanner to Microsoft Purview

✅ Scan On-Premises File Shares

✅ Discover Sensitive Information

✅ Apply Sensitivity Labels Automatically

✅ Classify Legacy Data Repositories

✅ Analyze Results

✅ Build Hybrid Data Governance Capabilities

✅ Prepare for Enterprise Data Migration Projects

---

# 🏢 Business Scenario

Contoso Financial Services has begun implementing Microsoft Purview Information Protection; however, significant volumes of sensitive information remain stored on legacy file servers.

Examples include:

| Repository | Content |
|------------|----------|
| HR File Share | Employee Records |
| Finance Share | Financial Reports |
| Legal Share | Contracts |
| IT Engineering Share | Source Code |
| Procurement Share | Vendor Agreements |

The organization must identify and classify sensitive information without disrupting business operations.

As the Information Security Administrator, you are responsible for deploying the Microsoft Purview Information Protection Scanner and generating visibility into on-premises data risk.

---

# 🏗️ Purview Information Protection Scanner Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[On-Prem File Server]

--> B[Shared Folders]

--> C[Purview Information Protection Scanner]

C --> D[Sensitive Information Types]

C --> E[Trainable Classifiers]

C --> F[Document Fingerprinting]

D --> G[Classification]

E --> G

F --> G

G --> H[Sensitivity Labels]

H --> I[Microsoft Purview]

I --> J[Compliance Reporting]
```

---

# 🔍 Understanding the Information Protection Scanner

## What is the Information Protection Scanner?

The Microsoft Purview Information Protection Scanner is a scanning service installed on a Windows Server that:

- Connects to Microsoft Purview
- Scans local file systems
- Scans UNC file shares
- Identifies sensitive content
- Applies sensitivity labels
- Generates classification reports

---

# 📊 Supported Repositories

| Repository | Supported |
|------------|-----------|
| Windows File Shares | ✅ |
| Network Shares | ✅ |
| DFS Shares | ✅ |
| SharePoint Server | ✅ |
| NAS Storage | ✅ |
| SMB Shares | ✅ |

---

# 🏭 Typical Enterprise Use Cases

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Legacy File Share]

--> B[Discovery]

--> C[Classification]

--> D[Labeling]

--> E[Protection]

--> F[Migration Readiness]

--> G[Compliance Reporting]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Information Protection
- Microsoft 365 E5 Compliance
- Microsoft 365 E5 Information Protection & Governance

---

## Infrastructure Requirements

### Scanner Server

| Component | Requirement |
|------------|-------------|
| Operating System | Windows Server 2022 / 2019 |
| CPU | 4+ vCPU |
| RAM | 8 GB Minimum |
| Disk | 50 GB Available |
| PowerShell | 5.1+ |

---

## Required Roles

| Role | Requirement |
|------------|-------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Information Protection Administrator | Required |

---

## Required Connectivity

Scanner Server must reach:

```text
Microsoft Purview Services
Microsoft Entra ID
Microsoft 365
```

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Prepare File Repository |
| Task 2 | Create Scanner Service Account |
| Task 3 | Install Information Protection Scanner |
| Task 4 | Configure Scanner Profile |
| Task 5 | Register Scanner Node |
| Task 6 | Configure File Repository |
| Task 7 | Run Discovery Scan |
| Task 8 | Apply Sensitivity Labels |
| Task 9 | Review Classification Results |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Prepare File Repository

---

Create folder structure:

```text
D:\PurviewLab\FileShares

├── HR
├── Finance
├── Legal
├── Engineering
└── Procurement
```

---

Populate folders using files created in previous labs:

✅ Employee Records

✅ Contracts

✅ Financial Reports

✅ Source Code Samples

✅ Customer Data

---

## Expected Outcome

On-prem repository ready for classification.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-FileRepository.png
```

---

# 🛠️ Task 2 – Create Scanner Service Account

---

Create a dedicated service account:

```text
svc-purviewscanner
```

---

Permissions:

✅ Local Administrator

✅ Read Access to File Shares

✅ Log On as Service

---

## Expected Outcome

Scanner service account available.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-ServiceAccount.png
```

---

# 🛠️ Task 3 – Install Information Protection Scanner

---

On Scanner Server:

Download and install:

```text
Microsoft Purview Information Protection Client
```

---

Verify installation:

```text
Microsoft Purview Information Protection Scanner
```

appears in services.

---

## Expected Outcome

Scanner software installed successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ScannerInstall.png
```

---

# 🛠️ Task 4 – Create Scanner Profile

---

Navigate:

```text
Microsoft Purview Portal
```

---

Select:

```text
Information Protection
 └── Scanner
```

---

Create Profile:

```text
OnPrem-Lab-Scanner
```

---

Mode:

```text
Discovery
```

---

## Expected Outcome

Scanner profile created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ScannerProfile.png
```

---

# 🛠️ Task 5 – Register Scanner Node

---

Register Scanner Server.

Specify:

```text
Profile:
OnPrem-Lab-Scanner
```

---

Verify node registration.

---

## Expected Outcome

Scanner node connected to Microsoft Purview.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ScannerNode.png
```

---

# 🛠️ Task 6 – Configure Repository

---

Add Repository:

```text
\\Server\FileShares
```

---

Include:

```text
HR
Finance
Legal
Engineering
Procurement
```

---

Configure:

```text
Scan All Files
```

---

## Expected Outcome

Repository configured for scanning.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-RepositoryConfig.png
```

---

# 🛠️ Task 7 – Run Discovery Scan

---

Start Scanner.

Review:

```text
Queued Files
Processed Files
Discovered Data
```

---

Monitor:

```text
Scanner Status
```

---

## Expected Outcome

Content analyzed successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-DiscoveryScan.png
```

---

# 🛠️ Task 8 – Apply Sensitivity Labels

---

Update Scanner Profile:

```text
Enforce Labeling
```

---

Apply Labels:

| Content Type | Label |
|-------------|-----------|
| Financial Records | Confidential |
| Contracts | Confidential |
| Source Code | Highly Confidential |
| Employee Records | Highly Confidential |

---

Run Scan Again.

---

## Expected Outcome

Files labeled automatically.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-AutoLabeling.png
```

---

# 🛠️ Task 9 – Review Classification Results

---

Review:

```text
Scanner Reports
Content Explorer
Information Protection Analytics
```

---

Document:

| Repository | Sensitive Files |
|------------|---------------|
| HR | X |
| Finance | X |
| Legal | X |
| Engineering | X |

---

## Expected Outcome

Sensitive content discovered and classified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ClassificationResults.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document:

### Discovery Results

```text
Total Files Scanned
Sensitive Files Found
Files Labeled
High Risk Locations
```

---

### Recommendations

✅ Label Legacy Content

✅ Protect Source Code

✅ Restrict Sensitive Shares

✅ Prepare Migration Strategy

---

## Expected Outcome

Executive assessment completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Verify Scanner Installation

```powershell
Get-Service *AIP*
```

---

## Verify Scanner Account

```powershell
Get-LocalUser
```

---

## Create Repository Folder Structure

```powershell
New-Item -ItemType Directory `
-Path D:\PurviewLab\FileShares\HR
```

```powershell
New-Item -ItemType Directory `
-Path D:\PurviewLab\FileShares\Finance
```

```powershell
New-Item -ItemType Directory `
-Path D:\PurviewLab\FileShares\Legal
```

```powershell
New-Item -ItemType Directory `
-Path D:\PurviewLab\FileShares\Engineering
```

---

## Review Shared Folders

```powershell
Get-SmbShare
```

---

## Review Scanner Service

```powershell
Get-Service |
Where-Object {
$_.DisplayName -like "*Scanner*"
}
```

---

## Start Scanner Service

```powershell
Start-Service "AIPScanner"
```

---

## Monitor Scanner Service

```powershell
Get-Service "AIPScanner"
```

---

## Review Scanner Event Logs

```powershell
Get-WinEvent `
-LogName Application `
-MaxEvents 100
```

---

## Export Scan Results

```powershell
Get-ChildItem `
D:\PurviewLab\FileShares `
-Recurse |
Export-Csv .\FileInventory.csv -NoTypeInformation
```

---

# 📊 Hybrid Data Protection Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[On-Prem Data]

--> B[Purview Scanner]

--> C[Content Classification]

--> D[Sensitivity Labels]

--> E[Purview Analytics]

--> F[DLP Readiness]

--> G[Migration Readiness]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Windows Server Lab

Avoid provisioning dedicated systems.

---

## ✅ Reuse Previous Lab Documents

Leverage files created in:

- SIT Labs
- Label Labs
- Document Fingerprinting Labs

---

## ✅ Scan Small Datasets First

Validate configuration before full scans.

---

## ✅ Use Discovery Mode Initially

Avoid accidental labeling.

---

## ✅ Single Scanner Node for Lab

No need for multiple scanners.

---

# 🔐 Security Best Practices

## Use Dedicated Scanner Accounts

Never use personal admin accounts.

---

## Start in Discovery Mode

Understand data before enforcing labels.

---

## Scan High-Risk Shares First

Prioritize:

- HR
- Finance
- Legal
- Engineering

---

## Review Classification Results

Validate before production deployment.

---

## Protect Scanner Credentials

Treat scanner accounts as privileged identities.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Scanner Installed | ✅ |
| Service Account Configured | ✅ |
| Scanner Profile Created | ✅ |
| Repository Configured | ✅ |
| Discovery Scan Completed | ✅ |
| Sensitive Data Found | ✅ |
| Labels Applied | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is the Microsoft Purview Information Protection Scanner?
2. Why is on-premises data discovery important?
3. Which repositories can the scanner analyze?
4. Why start in Discovery Mode?
5. What risks exist in legacy file shares?
6. How does the scanner support migration projects?
7. How does scanner data contribute to Purview governance?

---

# 📚 Further Learning Resources

## Microsoft Purview Information Protection Scanner

```text
https://learn.microsoft.com/purview/deploy-scanner
```

---

## Scanner Configuration

```text
https://learn.microsoft.com/purview/deploy-scanner-configure-install
```

---

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Sensitivity Labels

```text
https://learn.microsoft.com/purview/sensitivity-labels
```

---

## Microsoft Learn SC-401

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Scanner Deployed

✅ On-Prem File Shares Scanned

✅ Sensitive Data Discovered

✅ Classification Applied

✅ Legacy Repository Visibility Achieved

✅ Hybrid Governance Validated

✅ Executive Findings Produced

✅ Ready for Lab 18 – Information Protection for Windows Endpoints

---

# 🎓 Key Takeaway

The Microsoft Purview Information Protection Scanner extends modern data protection capabilities into legacy on-premises environments, enabling organizations to identify, classify, and protect sensitive information wherever it resides. For organizations operating in hybrid environments, the scanner provides a critical bridge between traditional file repositories and modern Microsoft Purview governance, supporting compliance, migration readiness, and enterprise-wide data security initiatives.
