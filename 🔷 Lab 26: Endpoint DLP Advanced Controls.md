# 🔷 Lab 26: Endpoint DLP Advanced Controls

> ## 🚫 Preventing Data Exfiltration Through USB Devices, Printing, and Screen Capture with Microsoft Purview Endpoint DLP

---

# 🎯 Executive Summary

Monitoring endpoint activities provides valuable visibility into how users interact with organizational data. However, for highly regulated industries and sensitive environments, monitoring alone is insufficient. Organizations must move from observation to enforcement.

Microsoft Purview Endpoint DLP enables organizations to actively block high-risk actions involving sensitive information, including:

✅ USB File Copying

✅ Printing Sensitive Documents

✅ Screen Capture Activities

✅ Browser Uploads

✅ Network Share Transfers

✅ Clipboard Operations

✅ Cloud Uploads

By combining Sensitivity Labels, Sensitive Information Types (SITs), Microsoft Defender for Endpoint, and Endpoint DLP policies, organizations can prevent unauthorized movement of sensitive information at the endpoint layer.

In this lab, you will configure advanced Endpoint DLP enforcement controls that monitor and block sensitive information from being copied to removable media, printed, or captured through screenshots while maintaining user awareness and audit visibility.

This lab closely mirrors real-world deployments used in banking, healthcare, defense, research institutes, government agencies, and regulated industries implementing Zero Trust Data Protection.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Advanced Endpoint DLP

✅ Configure Endpoint Enforcement Policies

✅ Block USB Data Transfers

✅ Block Printing of Sensitive Content

✅ Block Screen Capture Activity

✅ Create Endpoint DLP Rules

✅ Configure User Notifications

✅ Understand Endpoint Evidence Collection

✅ Review DLP Enforcement Events

✅ Investigate Endpoint Violations

✅ Support Insider Risk Programs

✅ Strengthen Zero Trust Data Protection

---

# 🏢 Business Scenario

Contoso Financial Services recently deployed monitoring-based Endpoint DLP policies and discovered several risky activities.

Security investigations identified:

| Activity | Risk |
|-----------|---------|
| Copying customer records to USB devices | Critical |
| Printing financial reports | High |
| Capturing screenshots of executive documents | High |
| Exporting source code | Critical |
| Saving sensitive files externally | High |

The organization has decided to move from Monitoring Mode to Enforcement Mode.

As the Microsoft Information Protection Administrator, your responsibility is to deploy and validate advanced Endpoint DLP controls capable of actively preventing data exfiltration.

---

# 🏗️ Advanced Endpoint DLP Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Protected Document]

--> B[Windows Endpoint]

--> C[Microsoft Defender for Endpoint]

--> D[Microsoft Purview Endpoint DLP]

D --> E[USB Activity]

D --> F[Print Activity]

D --> G[Screen Capture]

E --> H[Policy Evaluation]

F --> H

G --> H

H --> I[Audit]

H --> J[Warn User]

H --> K[Block Activity]

K --> L[Activity Explorer]

L --> M[Incident Investigation]
```

---

# 🔍 Understanding Endpoint DLP Enforcement

## Endpoint DLP Enforcement Levels

Microsoft Purview supports multiple control levels:

| Mode | Action |
|---------|----------|
| Audit Only | Monitor |
| Audit + Notify | Alert User |
| Audit + Warn | User Override |
| Block | Prevent Action |

---

# 📊 Advanced Endpoint Activities

| Activity | Monitor | Warn | Block |
|------------|----------|-----------|----------|
| USB Copy | ✅ | ✅ | ✅ |
| Printing | ✅ | ✅ | ✅ |
| Screen Capture | ✅ | ✅ | ✅ |
| Browser Upload | ✅ | ✅ | ✅ |
| Network Share Copy | ✅ | ✅ | ✅ |

---

# 🛡️ Endpoint Protection Decision Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Action]

--> B[Sensitive Data Detected]

--> C[DLP Policy Evaluation]

C --> D[Allow]

C --> E[Warn]

C --> F[Block]

F --> G[Audit Event]

G --> H[Activity Explorer]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Defender for Endpoint P2
- Microsoft Purview DLP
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

✅ Lab 25 – Endpoint DLP Fundamentals

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Existing Endpoint DLP Policies |
| Task 2 | Create Enforcement Policy |
| Task 3 | Configure USB Blocking |
| Task 4 | Configure Print Blocking |
| Task 5 | Configure Screen Capture Blocking |
| Task 6 | Configure User Notifications |
| Task 7 | Test USB Enforcement |
| Task 8 | Test Print Enforcement |
| Task 9 | Review Enforcement Events |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Existing Endpoint DLP Policies

Navigate:

```text
Microsoft Purview

Data Loss Prevention
 └── Policies
```

---

Review:

```text
Endpoint Monitoring Policies
```

created in Lab 25.

---

## Expected Outcome

Existing policies identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ExistingPolicies.png
```

---

# 🛠️ Task 2 – Create Endpoint Enforcement Policy

Create New Policy:

```text
Endpoint DLP Enforcement Policy
```

---

Locations:

✅ Devices

---

Mode:

```text
Enforce
```

---

## Expected Outcome

Endpoint enforcement policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-EnforcementPolicy.png
```

---

# 🛠️ Task 3 – Configure USB Blocking

Add Activity:

```text
Copy To USB Device
```

---

Condition:

```text
Sensitive Information Types

OR

Highly Confidential Label
```

---

Action:

```text
Block
```

---

User Message:

```text
Copying sensitive information to removable media is prohibited.
```

---

## Expected Outcome

USB enforcement active.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-USBBlocking.png
```

---

# 🛠️ Task 4 – Configure Print Blocking

Add Activity:

```text
Print Document
```

---

Condition:

```text
Highly Confidential

Financial Data

Healthcare Data
```

---

Action:

```text
Block
```

---

## Expected Outcome

Printing restrictions enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-PrintBlocking.png
```

---

# 🛠️ Task 5 – Configure Screen Capture Blocking

Add Activity:

```text
Screen Capture
```

---

Condition:

```text
Sensitive Content
```

---

Action:

```text
Block
```

---

Examples:

```text
Snipping Tool

Print Screen

Screen Capture Utilities
```

---

## Expected Outcome

Screen capture protection enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ScreenCaptureBlocking.png
```

---

# 🛠️ Task 6 – Configure User Notifications

Enable:

✅ Policy Tips

✅ User Warning

✅ Business Justification

✅ Incident Reporting

---

Notification Example:

```text
Access to this action is restricted because sensitive information was detected.
```

---

## Expected Outcome

User awareness configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-UserNotifications.png
```

---

# 🛠️ Task 7 – Test USB Blocking

Open:

```text
FinancialReport.docx
```

---

Attempt:

```text
Copy To USB Device
```

---

Expected:

```text
Operation Blocked
```

---

## Expected Outcome

USB protection validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-USBTest.png
```

---

# 🛠️ Task 8 – Test Printing Restrictions

Open:

```text
ExecutiveStrategy.docx
```

---

Attempt:

```text
Print
```

---

Expected:

```text
Print Blocked
```

---

## Expected Outcome

Print protection enforced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-PrintTest.png
```

---

# 🛠️ Task 9 – Review Enforcement Events

Navigate:

```text
Microsoft Purview

Activity Explorer
```

---

Review:

✅ USB Blocked

✅ Print Attempt Blocked

✅ Screen Capture Event

✅ User Notifications

✅ DLP Violations

---

## Expected Outcome

Endpoint enforcement visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ActivityExplorer.png
```

---

# 🛠️ Task 10 – Create Findings Report

Document:

| Activity | Result |
|-----------|--------|
| USB Copy | Blocked |
| Print Activity | Blocked |
| Screen Capture | Blocked |
| User Notification | Success |
| Audit Event | Logged |

---

## Security Outcome

✅ Active Data Protection Enabled

✅ Data Exfiltration Reduced

✅ Endpoint Enforcement Operational

✅ Insider Risk Visibility Increased

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Review Defender Health

```powershell
Get-MpComputerStatus
```

---

## Verify Device Registration

```powershell
dsregcmd /status
```

---

## View Removable Storage Devices

```powershell
Get-Volume |
Where-Object {
$_.DriveType -eq 'Removable'
}
```

---

## Review Connected Devices

```powershell
Get-PnpDevice
```

---

## View Running Defender Services

```powershell
Get-Service |
Where-Object {
$_.DisplayName -like "*Defender*"
}
```

---

## Review Security Event Logs

```powershell
Get-WinEvent `
-LogName Security `
-MaxEvents 100
```

---

## Export Endpoint Information

```powershell
Get-ComputerInfo |
Export-Csv .\EndpointInformation.csv `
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

## Review Removable Media Events

```powershell
Get-WinEvent `
-LogName Microsoft-Windows-DriverFrameworks-UserMode/Operational `
-MaxEvents 100
```

---

# 📊 Endpoint DLP Enforcement Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Sensitive File]

--> B[User Activity]

B --> C[USB Copy]

B --> D[Print]

B --> E[Screen Capture]

C --> F[DLP Policy]

D --> F

E --> F

F --> G[Block Action]

G --> H[Audit Event]

H --> I[Activity Explorer]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Begin in Audit Mode

Observe behavior before blocking.

---

## ✅ Use Existing Endpoint VM

Reuse previous Endpoint DLP lab environment.

---

## ✅ Use Test USB Devices

Dedicated non-production media only.

---

## ✅ Reuse Existing Documents

Use:

- Financial Data
- PHI Data
- PII Data
- Executive Reports

created in earlier labs.

---

## ✅ Single Endpoint for Learning

One Windows device is sufficient.

---

# 🔐 Security Best Practices

## Deploy Gradually

Monitor first, then block.

---

## Require Business Justification

Allow exception workflows where appropriate.

---

## Focus On Critical Data

Prioritize:

- Financial Records
- Healthcare Data
- Source Code
- Executive Documents

---

## Integrate With Insider Risk Management

Improve user behavior visibility.

---

## Monitor Activity Explorer Daily

Review policy effectiveness.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Enforcement Policy Created | ✅ |
| USB Blocking Enabled | ✅ |
| Print Blocking Enabled | ✅ |
| Screen Capture Protection Enabled | ✅ |
| User Notifications Configured | ✅ |
| Enforcement Tested | ✅ |
| Audit Events Logged | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. How does Endpoint DLP differ from traditional DLP?
2. Why should organizations move from monitoring to enforcement?
3. What risks do USB devices pose?
4. Why is screen capture protection important?
5. How does Endpoint DLP support Insider Risk Management?
6. Why should enforcement begin in Audit Mode?
7. What activities can Endpoint DLP block?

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

## Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Advanced Endpoint DLP Implemented

✅ USB Copy Blocking Enabled

✅ Print Restrictions Configured

✅ Screen Capture Protections Activated

✅ Audit Logs Verified

✅ User Awareness Enabled

✅ Enforcement Mode Validated

✅ Ready for Lab 27 – Endpoint DLP Incident Investigation & Forensics

---

# 🎓 Key Takeaway

Advanced Endpoint DLP transforms endpoints from passive monitoring systems into active enforcement points within a Zero Trust architecture. By blocking sensitive information from being copied to USB devices, printed, or captured through screenshots, organizations significantly reduce data exfiltration risks while improving insider threat visibility, compliance posture, and enterprise data protection maturity.
