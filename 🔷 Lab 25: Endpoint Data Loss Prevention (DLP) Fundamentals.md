# 🔷 Lab 25: Endpoint Data Loss Prevention (DLP) Fundamentals

> ## 🖥️ Preventing Sensitive Data Exfiltration Through USB Devices, Clipboard Actions, and Browser Uploads with Microsoft Purview Endpoint DLP

---

# 🎯 Executive Summary

Organizations have traditionally focused Data Loss Prevention (DLP) efforts on cloud services such as Exchange Online, SharePoint Online, OneDrive, and Microsoft Teams. However, one of the largest sources of data leakage continues to be endpoint devices where users interact directly with sensitive information.

Microsoft Purview Endpoint DLP extends DLP controls to Windows devices and enables organizations to monitor, audit, warn, block, and investigate risky user activities involving sensitive information.

Endpoint DLP can help organizations detect and control:

✅ USB File Transfers

✅ Clipboard Operations

✅ Browser Uploads

✅ Printing Activities

✅ Network Share Transfers

✅ Local File Copy Operations

✅ Remote Access Applications

✅ Sensitive Data Exfiltration Attempts

In this lab, you will configure Microsoft Purview Endpoint DLP, onboard a Windows device, create monitoring policies, and validate detections involving USB devices, clipboard activities, and browser uploads.

This lab introduces foundational endpoint data protection techniques commonly used by Security Operations Centers (SOC), Insider Risk teams, Data Protection Officers, and Microsoft Security Architects.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Endpoint DLP

✅ Understand Endpoint Data Exfiltration Risks

✅ Configure Endpoint DLP Policies

✅ Monitor USB Activities

✅ Monitor Clipboard Operations

✅ Monitor Browser Upload Activities

✅ Understand Sensitive Data Detection

✅ Review Endpoint Evidence

✅ Investigate DLP Incidents

✅ Analyze Activity Explorer Events

✅ Prepare for Insider Risk Integration

✅ Strengthen Zero Trust Data Protection

---

# 🏢 Business Scenario

Contoso Financial Services recently implemented Microsoft Purview DLP across:

- Exchange Online
- Microsoft Teams
- SharePoint Online
- OneDrive for Business

While cloud protections are working successfully, a recent internal audit uncovered concerns regarding endpoint activity.

Examples include:

| Activity | Risk |
|-----------|-------------|
| Copying customer records to USB drives | High |
| Uploading sensitive files to websites | Critical |
| Copying financial information to clipboard | High |
| Transferring source code externally | Critical |
| Exporting reports to unmanaged locations | Medium |

The CISO has mandated implementation of Endpoint DLP monitoring to gain visibility into endpoint data movement activities before introducing enforcement controls.

As the Information Protection Administrator, your responsibility is to deploy Endpoint DLP monitoring and investigate endpoint activities involving sensitive information.

---

# 🏗️ Endpoint DLP Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Windows Endpoint]

--> B[Microsoft Defender for Endpoint]

B --> C[Microsoft Purview Endpoint DLP]

C --> D[Sensitive Data Detection]

D --> E[USB Activity]

D --> F[Clipboard Activity]

D --> G[Browser Upload Activity]

E --> H[Policy Evaluation]
F --> H
G --> H

H --> I[Audit]
H --> J[Warn]
H --> K[Block]

I --> L[Activity Explorer]
J --> L
K --> L
```

---

# 🔍 Understanding Endpoint DLP

## What is Endpoint DLP?

Microsoft Purview Endpoint DLP provides data protection controls directly on managed Windows endpoints.

Unlike traditional DLP that protects cloud workloads, Endpoint DLP focuses on:

```text
User Actions

File Transfers

Removable Media

Clipboard Usage

Browser Activity

Printing Activity

Sensitive Data Movement
```

---

# 📊 Common Endpoint DLP Activities

| Activity | Detect | Audit | Block |
|------------|---------|--------|--------|
| USB Copy | ✅ | ✅ | ✅ |
| Clipboard Copy | ✅ | ✅ | ✅ |
| Browser Upload | ✅ | ✅ | ✅ |
| File Print | ✅ | ✅ | ✅ |
| Network Share Transfer | ✅ | ✅ | ✅ |

---

# 🛡️ Endpoint DLP Detection Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Action]

--> B[Sensitive File]

--> C[Endpoint DLP Engine]

--> D[Policy Match]

D --> E[Audit]

D --> F[Warn]

D --> G[Restrict]

E --> H[Activity Explorer]

F --> H

G --> H
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview DLP
- Microsoft Defender for Endpoint P2
- Microsoft 365 E5 Compliance

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Security Administrator | Recommended |
| Endpoint Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Microsoft Defender for Endpoint

✅ Microsoft Intune

✅ Windows 10 / Windows 11

✅ Activity Explorer

✅ Audit Logging

---

## Required Labs Completed

✅ Lab 18 – Information Protection for Windows Devices

✅ Lab 21 – DLP Fundamentals

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Verify Device Onboarding |
| Task 2 | Review Endpoint DLP Settings |
| Task 3 | Create Endpoint DLP Policy |
| Task 4 | Configure USB Monitoring |
| Task 5 | Configure Clipboard Monitoring |
| Task 6 | Configure Browser Upload Monitoring |
| Task 7 | Test USB Activity |
| Task 8 | Test Clipboard Activity |
| Task 9 | Review Endpoint Events |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Verify Defender for Endpoint Onboarding

Navigate to:

```text
Microsoft Defender Portal

Assets
 └── Devices
```

---

Verify:

✅ Device Onboarded

✅ Device Healthy

✅ Device Reporting

---

## Expected Outcome

Endpoint successfully integrated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-DefenderDevice.png
```

---

# 🛠️ Task 2 – Review Endpoint DLP Settings

Navigate:

```text
Microsoft Purview

Data Loss Prevention
 └── Endpoint DLP Settings
```

---

Review:

```text
Device Coverage

Supported Activities

Onboarded Devices
```

---

## Expected Outcome

Endpoint DLP environment validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-EndpointDLPSettings.png
```

---

# 🛠️ Task 3 – Create Endpoint DLP Policy

Navigate:

```text
Data Loss Prevention
 └── Policies
```

---

Create:

```text
Endpoint Data Protection Policy
```

---

Locations:

✅ Devices

---

Mode:

```text
Audit Only
```

---

## Expected Outcome

Endpoint DLP policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-DLPPolicy.png
```

---

# 🛠️ Task 4 – Configure USB Activity Monitoring

Add Activity:

```text
Copy To Removable USB Device
```

---

Condition:

```text
Sensitive Information Detected
```

---

Action:

```text
Audit Activity
```

---

## Expected Outcome

USB monitoring enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-USBMonitoring.png
```

---

# 🛠️ Task 5 – Configure Clipboard Monitoring

Configure Activity:

```text
Copy Sensitive Information To Clipboard
```

---

Action:

```text
Audit Activity
```

---

## Expected Outcome

Clipboard monitoring configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ClipboardMonitoring.png
```

---

# 🛠️ Task 6 – Configure Browser Upload Monitoring

Configure Activity:

```text
Upload To Browser
```

---

Applications:

```text
Microsoft Edge

Google Chrome
```

---

Action:

```text
Audit Activity
```

---

## Expected Outcome

Browser monitoring active.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-BrowserMonitoring.png
```

---

# 🛠️ Task 7 – Test USB Monitoring

Create document:

```text
CustomerFinancialData.docx
```

---

Include:

```text
Credit Card Information

Banking Information
```

---

Copy to USB device.

---

## Expected Outcome

Endpoint DLP policy match recorded.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-USBActivity.png
```

---

# 🛠️ Task 8 – Test Clipboard Monitoring

Open sensitive document.

Copy content:

```text
Customer PII

Credit Card Data
```

---

Paste into:

```text
Notepad
```

---

## Expected Outcome

Clipboard activity captured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ClipboardActivity.png
```

---

# 🛠️ Task 9 – Review Endpoint DLP Events

Navigate:

```text
Microsoft Purview

Activity Explorer
```

---

Review:

✅ USB Copy Activity

✅ Clipboard Actions

✅ Browser Upload Attempts

✅ DLP Rule Matches

---

## Expected Outcome

Endpoint telemetry visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ActivityExplorer.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document:

| Activity | Detection Status |
|-----------|----------------|
| USB Copy | Detected |
| Clipboard Action | Detected |
| Browser Upload | Detected |
| Policy Match | Successful |
| Activity Logging | Successful |

---

## Security Outcome

✅ Endpoint Visibility Established

✅ User Activity Monitored

✅ Data Movement Tracked

✅ DLP Monitoring Operational

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Review Defender Status

```powershell
Get-MpComputerStatus
```

---

## Review Device Registration

```powershell
dsregcmd /status
```

---

## View Defender Services

```powershell
Get-Service |
Where-Object {
$_.DisplayName -like "*Defender*"
}
```

---

## Review Device Information

```powershell
Get-ComputerInfo
```

---

## Review Removable Drives

```powershell
Get-Volume |
Where-Object {
$_.DriveType -eq 'Removable'
}
```

---

## View Running Endpoint Components

```powershell
Get-Process |
Where-Object {
$_.ProcessName -like "*Sense*"
}
```

---

## Export Endpoint Information

```powershell
Get-ComputerInfo |
Export-Csv .\EndpointInventory.csv `
-NoTypeInformation
```

---

## Export Defender Status

```powershell
Get-MpComputerStatus |
Export-Csv .\DefenderHealth.csv `
-NoTypeInformation
```

---

## Review Device Event Logs

```powershell
Get-WinEvent `
-LogName Security `
-MaxEvents 100
```

---

# 📊 Endpoint DLP Monitoring Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Sensitive Content]

--> B[User Activity]

--> C[USB]

--> D[Clipboard]

--> E[Browser Upload]

C --> F[Endpoint DLP]

D --> F

E --> F

F --> G[Policy Evaluation]

G --> H[Activity Explorer]

G --> I[Audit Logs]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Start with Audit Mode

Understand behavior before implementing restrictions.

---

## ✅ Use Existing Windows Lab VM

Avoid deploying additional endpoints.

---

## ✅ Use Test USB Devices

Dedicated lab media only.

---

## ✅ Reuse Existing Documents

Use:

- Financial Data
- PII Files
- Healthcare Files
- Contracts

from previous labs.

---

## ✅ Single Endpoint for Learning

One Windows device is sufficient.

---

# 🔐 Security Best Practices

## Begin with Monitoring

Avoid immediate blocking.

---

## Tune Policies Before Enforcement

Reduce false positives.

---

## Protect High-Risk Data

Prioritize:

- Financial Information
- Healthcare Data
- Customer Information
- Source Code

---

## Integrate with Insider Risk

Improve threat visibility.

---

## Monitor Browser Activities

Common exfiltration channel.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Endpoint Onboarded | ✅ |
| Endpoint DLP Configured | ✅ |
| USB Monitoring Enabled | ✅ |
| Clipboard Monitoring Enabled | ✅ |
| Browser Monitoring Enabled | ✅ |
| Activity Explorer Events Visible | ✅ |
| DLP Matches Generated | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Endpoint DLP?
2. Why is endpoint visibility important?
3. Which activities can Endpoint DLP monitor?
4. Why should Audit Mode be used first?
5. What risks do USB devices pose?
6. How do browser uploads contribute to data loss risks?
7. How does Endpoint DLP support Insider Risk Management?

---

# 📚 Further Learning Resources

## Microsoft Purview Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Endpoint DLP Settings

```text
https://learn.microsoft.com/purview/endpoint-dlp-getting-started
```

---

## Microsoft Defender for Endpoint

```text
https://learn.microsoft.com/defender-endpoint/
```

---

## Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Endpoint DLP Implemented

✅ USB Monitoring Configured

✅ Clipboard Monitoring Configured

✅ Browser Upload Monitoring Configured

✅ Device Telemetry Collected

✅ Activity Explorer Validated

✅ Endpoint Visibility Established

✅ Ready for Lab 26 – Endpoint DLP Enforcement & Blocking Controls

---

# 🎓 Key Takeaway

Microsoft Purview Endpoint DLP extends data protection directly to Windows devices where users interact with information daily. By providing visibility into USB usage, clipboard operations, browser uploads, and other endpoint behaviors, organizations can detect risky activities, strengthen Zero Trust data protection, support insider risk investigations, and significantly reduce the likelihood of sensitive information leaving corporate control.
