# 🔷 Lab 27: Endpoint DLP for Windows – Device Groups & User Notifications

> ## 🖥️ Building Targeted Endpoint Data Protection Policies Using Device Groups and User Awareness Controls

---

# 🎯 Executive Summary

Organizations rarely apply the same data protection controls to every endpoint. Different departments, users, device types, and business functions often require different levels of protection.

For example:

- HR Devices Handle Employee Records
- Finance Devices Manage Financial Information
- Legal Devices Store Contracts
- Executive Devices Process Strategic Documents
- Developer Workstations Contain Source Code

Microsoft Purview Endpoint DLP allows organizations to deploy targeted protection policies using Device Groups and User Notification mechanisms.

By leveraging:

✅ Device Groups

✅ Microsoft Defender for Endpoint

✅ Endpoint DLP Policies

✅ Sensitivity Labels

✅ Policy Tips

✅ User Justification Workflows

organizations can tailor controls based on business risk while educating users and reducing accidental data leakage.

In this lab, you will configure Device Groups, create targeted Endpoint DLP policies, implement user notifications, test enforcement behavior, and validate event visibility through Microsoft Purview Activity Explorer.

This lab introduces operational practices commonly used by Security Operations Centers (SOCs), Insider Risk Teams, Security Architects, and Enterprise Data Protection Programs.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Device Group Based DLP

✅ Understand User Awareness Controls

✅ Create Device Groups

✅ Configure Targeted Endpoint Policies

✅ Configure User Notifications

✅ Configure Business Justifications

✅ Configure Policy Tips

✅ Validate Targeted Device Enforcement

✅ Review Endpoint Evidence

✅ Analyze Activity Explorer Events

✅ Support Insider Risk Investigations

✅ Implement Zero Trust Endpoint Protection

---

# 🏢 Business Scenario

Contoso Financial Services manages multiple endpoint categories.

| Department | Device Category | Data Sensitivity |
|------------|----------------|------------------|
| Finance | Finance Devices | High |
| HR | HR Workstations | High |
| Legal | Legal Devices | Critical |
| IT | Admin Systems | Medium |
| Executive Team | Executive Laptops | Critical |

The security team wants to:

✅ Apply stronger controls to Finance and HR

✅ Deploy tailored DLP policies

✅ Improve user awareness

✅ Capture justification reasons

✅ Increase compliance visibility

As the Information Protection Administrator, you are responsible for implementing Device Group-based Endpoint DLP protection and user notification workflows.

---

# 🏗️ Device Group Protection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Windows Devices]

--> B[Microsoft Defender for Endpoint]

B --> C[Device Groups]

C --> D[Finance Devices]

C --> E[HR Devices]

C --> F[Executive Devices]

D --> G[Endpoint DLP Policy]

E --> G

F --> G

G --> H[User Notification]

G --> I[Justification Request]

G --> J[Policy Enforcement]

J --> K[Activity Explorer]
```

---

# 🔍 Understanding Device Groups

## What are Device Groups?

Device Groups allow administrators to categorize endpoints based on:

- Department
- Geographic Location
- Business Function
- Device Risk
- Security Classification

This enables granular policy assignment rather than organization-wide enforcement.

---

# 📊 Example Device Group Strategy

| Device Group | DLP Level |
|--------------|------------|
| Finance | Strict |
| HR | Strict |
| Legal | Strict |
| Executive | Very Strict |
| Standard Users | Moderate |

---

# 🛡️ User Notification Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Action]

--> B[Sensitive Data Detected]

--> C[Policy Match]

--> D[Display Policy Tip]

D --> E[User Warning]

E --> F[Business Justification]

F --> G[Allow or Block]

G --> H[Audit Record]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Defender for Endpoint P2
- Microsoft Purview DLP
- Microsoft Purview Compliance Solutions

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Security Administrator | Required |
| Compliance Administrator | Required |
| Endpoint Administrator | Recommended |

---

## Required Services

✅ Microsoft Defender for Endpoint

✅ Microsoft Purview

✅ Microsoft Entra ID

✅ Microsoft Intune

✅ Activity Explorer

✅ Audit Logging

---

## Required Labs Completed

✅ Lab 18 – Information Protection for Windows Devices

✅ Lab 25 – Endpoint DLP Fundamentals

✅ Lab 26 – Endpoint DLP Advanced Controls

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Defender Device Inventory |
| Task 2 | Create Device Groups |
| Task 3 | Create Endpoint DLP Policy |
| Task 4 | Assign Policy to Device Groups |
| Task 5 | Configure User Notifications |
| Task 6 | Configure Business Justification |
| Task 7 | Test Endpoint Activity |
| Task 8 | Review User Experience |
| Task 9 | Analyze Activity Explorer Events |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Device Inventory

Navigate:

```text
Microsoft Defender Portal

Assets
 └── Devices
```

---

Review:

✅ Device Health

✅ Device Tags

✅ Device Risk Levels

✅ Device Groups

---

## Expected Outcome

Endpoint inventory identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-DeviceInventory.png
```

---

# 🛠️ Task 2 – Create Device Groups

Navigate:

```text
Microsoft Defender Portal

Settings
 └── Endpoints
      └── Device Groups
```

---

Create:

```text
Finance Devices

HR Devices

Executive Devices
```

---

Assign endpoints.

---

## Expected Outcome

Device groups established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-DeviceGroups.png
```

---

# 🛠️ Task 3 – Create Endpoint DLP Policy

Navigate:

```text
Microsoft Purview

Data Loss Prevention
 └── Policies
```

---

Create:

```text
Finance Device Protection Policy
```

---

Policy Scope:

```text
Endpoint Devices
```

---

## Expected Outcome

Policy created successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-DLPPolicy.png
```

---

# 🛠️ Task 4 – Assign Policy to Device Groups

Scope Policy:

```text
Finance Devices
```

---

Add Conditions:

```text
Financial Information

Credit Card Data

Banking Information
```

---

## Expected Outcome

Policy targeted successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-PolicyAssignment.png
```

---

# 🛠️ Task 5 – Configure User Notifications

Enable:

✅ Policy Tips

✅ User Warnings

✅ Toast Notifications

✅ DLP Alerts

---

Example Message:

```text
Sensitive information detected. This action may violate organizational policy.
```

---

## Expected Outcome

User awareness configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-UserNotification.png
```

---

# 🛠️ Task 6 – Configure Business Justification

Enable:

```text
Allow Override with Business Justification
```

---

Required Input:

```text
Business Reason
```

Examples:

```text
Approved Client Transfer

Authorized Financial Review
```

---

## Expected Outcome

User override workflow operational.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-JustificationWorkflow.png
```

---

# 🛠️ Task 7 – Test Endpoint Activity

Open:

```text
FinancialData.xlsx
```

---

Attempt:

✅ Copy To USB

✅ Browser Upload

✅ Copy To Clipboard

---

Observe:

```text
Policy Tip

User Notification

Justification Request
```

---

## Expected Outcome

Policy matched successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-ActivityTest.png
```

---

# 🛠️ Task 8 – Review User Experience

Validate:

| Action | Outcome |
|-----------|--------|
| USB Copy | Warning |
| Browser Upload | Warning |
| Clipboard Copy | Warning |
| Override | Requires Justification |

---

## Expected Outcome

User guidance functioning properly.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-UserExperience.png
```

---

# 🛠️ Task 9 – Analyze Activity Explorer Events

Navigate:

```text
Microsoft Purview

Activity Explorer
```

---

Review:

✅ USB Activity

✅ Notifications

✅ Justification Entries

✅ Endpoint DLP Matches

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

Document:

| Feature | Result |
|-----------|--------|
| Device Groups | Success |
| Policy Assignment | Success |
| User Notifications | Success |
| Justification Workflow | Success |
| Activity Logging | Success |

---

## Security Outcome

✅ Risk-Based Policy Assignment

✅ User Awareness Improved

✅ Endpoint Visibility Increased

✅ Governance Strengthened

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Device Information

```powershell
Get-ComputerInfo
```

---

## View Defender Health

```powershell
Get-MpComputerStatus
```

---

## Verify Device Registration

```powershell
dsregcmd /status
```

---

## View Logged-On User

```powershell
whoami
```

---

## Review Connected Devices

```powershell
Get-PnpDevice
```

---

## Review Removable Devices

```powershell
Get-Volume |
Where-Object {
$_.DriveType -eq 'Removable'
}
```

---

## Review Local Administrators

```powershell
Get-LocalGroupMember `
-Group Administrators
```

---

## Export Endpoint Information

```powershell
Get-ComputerInfo |
Export-Csv .\EndpointInventory.csv `
-NoTypeInformation
```

---

## Export Defender Health

```powershell
Get-MpComputerStatus |
Export-Csv .\DefenderStatus.csv `
-NoTypeInformation
```

---

## Review Security Events

```powershell
Get-WinEvent `
-LogName Security `
-MaxEvents 100
```

---

# 📊 Endpoint DLP Notification Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Action]

--> B[Sensitive Data]

--> C[Device Group Policy]

--> D[Policy Tip]

--> E[User Notification]

--> F[Business Justification]

--> G[Activity Explorer]

--> H[Compliance Review]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Windows VM

Reuse previous Endpoint DLP labs.

---

## ✅ Reuse Existing Documents

Use:

- Financial Files
- PII Files
- PHI Files
- Executive Documents

created in previous labs.

---

## ✅ Start in Audit Mode

Understand user behavior before blocking.

---

## ✅ Small Device Groups

Use test devices only.

---

## ✅ Single Developer Tenant

Avoid unnecessary licensing costs.

---

# 🔐 Security Best Practices

## Use Device Groups Strategically

Apply policies according to risk levels.

---

## Enable User Education

Inform users before blocking actions.

---

## Require Business Justification

Support exception management.

---

## Review Override Activities

Monitor unusual behavior patterns.

---

## Integrate With Insider Risk Management

Correlate endpoint activity with user risk signals.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Device Groups Created | ✅ |
| Endpoint Policy Created | ✅ |
| Policy Assignment Completed | ✅ |
| User Notifications Enabled | ✅ |
| Business Justification Enabled | ✅ |
| Endpoint Activities Tested | ✅ |
| Activity Explorer Reviewed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What are Device Groups in Microsoft Defender?
2. Why should Endpoint DLP policies be targeted?
3. What purpose do Policy Tips serve?
4. Why require business justification?
5. How does Activity Explorer support investigations?
6. How can Device Groups reduce operational impact?
7. How does Endpoint DLP support Zero Trust principles?

---

# 📚 Further Learning Resources

## Microsoft Purview Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Microsoft Defender Device Groups

```text
https://learn.microsoft.com/defender-endpoint/machine-groups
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

✅ Device Groups Configured

✅ Endpoint DLP Policies Assigned

✅ User Notifications Enabled

✅ Business Justification Workflows Configured

✅ Endpoint Activities Monitored

✅ Activity Explorer Validated

✅ Risk-Based Controls Implemented

✅ Ready for Lab 28 – Endpoint DLP Incident Investigation & Forensics

---

# 🎓 Key Takeaway

Endpoint DLP becomes significantly more effective when combined with risk-based device targeting and user awareness mechanisms. By leveraging Device Groups, targeted policies, business justifications, and user notifications, organizations can balance security enforcement with productivity while building a mature Zero Trust data protection strategy. These capabilities also provide valuable context for Insider Risk Management, compliance investigations, and Microsoft Purview data governance programs.
