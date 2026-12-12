# 🔷 Lab 35: Insider Risk Management – Data Theft Detection

> ## 🚨 Detecting Mass Downloads, USB Exfiltration, and Cloud Upload Activities Using Microsoft Purview Insider Risk Management

---

# 🎯 Executive Summary

One of the most common insider threat scenarios involves employees copying, downloading, or transferring sensitive organizational data before leaving the organization, changing roles, or engaging in unauthorized activities.

Modern insider threats rarely involve sophisticated hacking techniques. Instead, they often leverage legitimate access to:

- Download Sensitive Files
- Copy Data to USB Devices
- Upload Information to Personal Cloud Storage
- Transfer Intellectual Property
- Extract Customer Information
- Export Financial Records

Microsoft Purview Insider Risk Management (IRM) uses machine learning, behavioral analytics, endpoint telemetry, DLP signals, and user activity monitoring to identify risky behaviors that may indicate potential data theft.

In this lab, you will build a Data Theft Detection policy, generate simulated insider risk activities, investigate alerts, analyze user activity timelines, review evidence, and create an Insider Risk case using Microsoft Purview.

This scenario represents one of the most requested real-world insider risk use cases for financial services, consulting firms, technology companies, healthcare providers, manufacturing organizations, and public sector agencies.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Data Theft Detection Policies

✅ Understand Insider Risk Indicators

✅ Detect Mass Download Activity

✅ Detect USB Copy Activities

✅ Detect Cloud Upload Activities

✅ Analyze User Risk Timelines

✅ Investigate Insider Risk Alerts

✅ Review Supporting Evidence

✅ Build Insider Risk Cases

✅ Perform Risk Scoring Analysis

✅ Understand Exfiltration Techniques

✅ Support Data Security Operations (DSecOps)

---

# 🏢 Business Scenario

Contoso Financial Services is preparing for quarterly workforce restructuring.

The security team identified a recurring concern:

Employees leaving the organization frequently access and transfer sensitive content shortly before departure.

Recent investigations discovered:

| User Activity | Risk Level |
|--------------|------------|
| Downloading Hundreds of Files | High |
| Copying Data to USB | Critical |
| Uploading Files to Cloud Storage | Critical |
| Excessive Access to Financial Data | High |
| Unauthorized Data Transfers | Critical |

The Chief Information Security Officer (CISO) requires deployment of Insider Risk Management policies capable of identifying early indicators of potential data theft.

As the Insider Risk Analyst, your responsibility is to detect suspicious activities, investigate alerts, assess risk, and document findings.

---

# 🏗️ Data Theft Detection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Activity]

--> B[Mass Downloads]

--> C[USB Copy]

--> D[Cloud Upload]

B --> E[Microsoft Purview IRM]

C --> E

D --> E

E --> F[Risk Indicators]

F --> G[Risk Score]

G --> H[Alert]

H --> I[Investigation]

I --> J[Insider Risk Case]
```

---

# 🔍 Understanding Insider Data Theft Indicators

## What is Data Theft Detection?

Data Theft Detection identifies suspicious attempts to move sensitive organizational information outside approved locations.

Examples:

### Mass Download

```text
Downloading Hundreds of Files
Downloading Sensitive Libraries
Downloading Confidential Information
```

### USB Copy

```text
Copying Files To Removable Devices
Transferring Sensitive Data
Portable Storage Exfiltration
```

### Cloud Upload

```text
Uploading Files To Cloud Services
Uploading To Personal Storage
External Data Transfer
```

---

# 📊 Common Insider Risk Signals

| Activity | Risk Indicator |
|------------|---------------|
| Mass Downloads | Data Collection |
| USB Copy | Physical Exfiltration |
| Cloud Upload | External Transfer |
| DLP Violations | Policy Bypass |
| Browser Uploads | Data Exposure |
| Sensitive Site Access | High-Value Content |

---

# 🛡️ Insider Risk Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Activity]

--> B[Risk Indicator]

--> C[Insider Risk Policy]

--> D[Alert Generated]

--> E[Evidence Collection]

--> F[Risk Analysis]

--> G[Case Creation]

--> H[Remediation]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Insider Risk Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Solutions

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Insider Risk Administrator | Required |
| Insider Risk Analyst | Required |
| Compliance Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview Insider Risk Management

✅ Endpoint DLP

✅ Microsoft Defender for Endpoint

✅ Microsoft Entra ID

✅ Activity Explorer

✅ Audit Logging

✅ Microsoft Purview Compliance Portal

---

## Recommended Previous Labs

✅ Lab 25 – Endpoint DLP Fundamentals

✅ Lab 26 – Endpoint DLP Advanced Controls

✅ Lab 28 – Endpoint DLP Investigation

✅ Lab 34 – Insider Risk Foundation

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Insider Risk Templates |
| Task 2 | Create Data Theft Detection Policy |
| Task 3 | Configure Risk Indicators |
| Task 4 | Configure Mass Download Detection |
| Task 5 | Configure USB Copy Detection |
| Task 6 | Configure Cloud Upload Detection |
| Task 7 | Generate Risk Activities |
| Task 8 | Review Alerts |
| Task 9 | Investigate Insider Risk Case |
| Task 10 | Create Investigation Findings Report |

---

# 🛠️ Task 1 – Review Insider Risk Templates

Navigate:

```text
Microsoft Purview
 └── Insider Risk Management
      └── Policies
```

---

Review:

✅ Data Theft

✅ Data Leaks

✅ Security Policy Violations

✅ Departing Employee

✅ Priority User

---

## Expected Outcome

Baseline templates understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-PolicyTemplates.png
```

---

# 🛠️ Task 2 – Create Data Theft Detection Policy

Select:

```text
Create Policy
```

---

Template:

```text
Data Theft
```

---

Policy Name:

```text
Endpoint Data Theft Detection
```

---

Scope:

```text
Pilot User Group
```

---

## Expected Outcome

Data Theft policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-PolicyCreation.png
```

---

# 🛠️ Task 3 – Configure Risk Indicators

Enable:

✅ Mass Downloads

✅ USB Activity

✅ Browser Uploads

✅ Sensitive Content Transfers

✅ DLP Violations

---

Risk Threshold:

```text
Medium
```

---

## Expected Outcome

Indicators configured successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-RiskIndicators.png
```

---

# 🛠️ Task 4 – Configure Mass Download Detection

Configure:

```text
SharePoint Downloads

OneDrive Downloads

Document Libraries
```

---

Threshold:

```text
Large Volume Download
```

---

## Expected Outcome

Mass file collection detection enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-MassDownloadSettings.png
```

---

# 🛠️ Task 5 – Configure USB Copy Detection

Enable:

```text
Copy To USB Device
```

---

Sources:

✅ Endpoint DLP

✅ Defender for Endpoint

---

## Expected Outcome

USB telemetry integrated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-USBDetection.png
```

---

# 🛠️ Task 6 – Configure Cloud Upload Detection

Enable:

```text
Browser Upload

Cloud Transfer Activity
```

---

Examples:

```text
Personal OneDrive

Dropbox

Google Drive

External Storage Services
```

---

## Expected Outcome

Cloud activity monitoring enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-CloudUploadDetection.png
```

---

# 🛠️ Task 7 – Generate Risk Activities

Perform:

✅ Download Multiple Documents

✅ Copy Files to USB

✅ Upload Files Through Browser

✅ Access Sensitive Data

---

Documents:

```text
FinancialReport.xlsx

CustomerPII.csv

ExecutiveStrategy.docx

ContractRepository.zip
```

---

## Expected Outcome

Risk signals generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-RiskActivities.png
```

---

# 🛠️ Task 8 – Review Alerts

Navigate:

```text
Insider Risk Management
 └── Alerts
```

---

Review:

✅ Severity

✅ User

✅ Risk Score

✅ Activity Type

✅ Affected Files

---

## Expected Outcome

Insider Risk alerts generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-Alerts.png
```

---

# 🛠️ Task 9 – Investigate Insider Risk Case

Open Alert.

Review:

```text
User Timeline

Device Activity

Sensitive Files

Risk Factors
```

---

Analyze:

✅ Download Activity

✅ USB Events

✅ Upload Actions

✅ DLP Correlation

---

Create Case.

---

## Expected Outcome

Complete investigation performed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RiskCaseInvestigation.png
```

---

# 🛠️ Task 10 – Create Investigation Findings Report

Document:

| Indicator | Status |
|-----------|---------|
| Mass Download | Detected |
| USB Copy | Detected |
| Cloud Upload | Detected |
| Alert Generated | Success |
| Case Created | Success |

---

## Security Outcome

✅ Data Theft Detection Active

✅ Insider Risk Monitoring Operational

✅ Risk Activities Correlated

✅ Investigations Validated

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Insider Risk policies are managed primarily through Microsoft Purview portals. PowerShell is commonly used to support endpoint validation, evidence gathering, and audit reviews.

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,Directory.Read.All
```

---

## Connect Compliance Session

```powershell
Connect-IPPSSession
```

---

## Review Compliance Role Groups

```powershell
Get-RoleGroup
```

---

## Review Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Review Endpoint Information

```powershell
Get-ComputerInfo
```

---

## Review Removable Media

```powershell
Get-Volume |
Where-Object {
$_.DriveType -eq 'Removable'
}
```

---

## Review Device Registration

```powershell
dsregcmd /status
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Export-Csv .\InsiderRiskUsers.csv `
-NoTypeInformation
```

---

## Export Endpoint Information

```powershell
Get-ComputerInfo |
Export-Csv .\EndpointInformation.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Data Theft Detection Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Mass Download]

--> D[Risk Indicators]

B[USB Copy]

--> D

C[Cloud Upload]

--> D

D --> E[Risk Score]

E --> F[Alert]

F --> G[Investigation]

G --> H[Risk Case]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Endpoint Lab

Reuse previous Endpoint DLP infrastructure.

---

## ✅ Use Test Documents Only

Never utilize production data.

---

## ✅ Simulate Activities Safely

Use controlled lab scenarios.

---

## ✅ Pilot User Groups

Minimize licensing and operational overhead.

---

## ✅ Reuse Existing Files

Use content from:

- DLP Labs
- Endpoint DLP Labs
- Information Protection Labs

---

# 🔐 Security Best Practices

## Start With Pilot Users

Validate policies before organization-wide deployment.

---

## Tune Risk Thresholds Carefully

Avoid excessive false positives.

---

## Correlate Multiple Indicators

One event alone rarely indicates malicious intent.

---

## Monitor Departing Employees

High-risk population for data theft scenarios.

---

## Protect Sensitive Content with Labels

Improve insider risk detection accuracy.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Data Theft Policy Created | ✅ |
| Risk Indicators Enabled | ✅ |
| Mass Download Detection Configured | ✅ |
| USB Copy Detection Configured | ✅ |
| Cloud Upload Detection Configured | ✅ |
| Alerts Generated | ✅ |
| Investigation Completed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is a Data Theft Detection policy?
2. Why are mass downloads considered an insider risk signal?
3. How does USB activity contribute to risk scoring?
4. Why should cloud uploads be monitored?
5. How are Insider Risk alerts generated?
6. Why should multiple indicators be correlated?
7. How does Insider Risk complement Endpoint DLP?

---

# 📚 Further Learning Resources

## Microsoft Purview Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Insider Risk Policies

```text
https://learn.microsoft.com/purview/insider-risk-management-policies
```

---

## Data Theft Policy Templates

```text
https://learn.microsoft.com/purview/insider-risk-management-settings
```

---

## Endpoint DLP Integration

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Microsoft Defender for Endpoint

```text
https://learn.microsoft.com/defender-endpoint/
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Data Theft Detection Policy Implemented

✅ Mass Download Monitoring Enabled

✅ USB Activity Detection Enabled

✅ Cloud Upload Monitoring Enabled

✅ Alerts Generated Successfully

✅ Insider Risk Investigation Completed

✅ Risk Cases Established

✅ Ready for Lab 36 – Departing Employee Insider Risk Management

---

# 🎓 Key Takeaway

Data Theft Detection is one of the most important Insider Risk Management scenarios within Microsoft Purview. By correlating mass downloads, USB transfers, cloud uploads, DLP violations, and endpoint activities, organizations gain the visibility needed to identify potential insider threats early, investigate effectively, and protect high-value data before it leaves organizational control. This capability forms a critical pillar of Zero Trust Data Security and modern Data Security Operations (DSecOps).
