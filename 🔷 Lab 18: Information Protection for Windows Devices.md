# 🔷 Lab 18: Information Protection for Windows Devices

> ## 🖥️ Extending Microsoft Purview Protection Controls to Windows Endpoints, Microsoft Edge, and Microsoft Office Applications

---

# 🎯 Executive Summary

Modern data protection extends beyond cloud services and collaboration platforms. Sensitive information is frequently accessed, modified, copied, uploaded, and shared directly from endpoint devices.

Microsoft Purview Information Protection integrates with:

✅ Windows Endpoints

✅ Microsoft Edge Browser

✅ Microsoft Office Applications

✅ Microsoft Defender for Endpoint

✅ Endpoint Data Loss Prevention (DLP)

✅ Microsoft Entra ID

This integration allows organizations to enforce sensitivity labels, prevent unauthorized data handling, monitor user activities, and protect sensitive information directly where users interact with data.

In this lab, you will configure Microsoft Purview Information Protection capabilities on Windows devices, validate protection enforcement through Microsoft Edge and Office applications, integrate endpoints with Microsoft Purview and Microsoft Defender for Endpoint, and test policy enforcement for sensitive information handling.

This lab represents a critical step toward implementing a Zero Trust Data Security architecture and preparing for Endpoint DLP, Insider Risk Management, and Microsoft Copilot Data Protection controls.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Endpoint Information Protection

✅ Understand Microsoft Purview Endpoint Integration

✅ Configure Sensitivity Labels on Windows Devices

✅ Validate Microsoft Edge Protection Controls

✅ Validate Microsoft Office Protection Controls

✅ Understand Endpoint Data Exposure Risks

✅ Apply Information Protection Policies

✅ Integrate with Microsoft Defender for Endpoint

✅ Understand Device-Based Enforcement

✅ Support Microsoft Copilot Security Controls

✅ Prepare for Endpoint DLP Deployment

✅ Build Zero Trust Endpoint Protection

---

# 🏢 Business Scenario

Contoso Financial Services has successfully deployed:

- Sensitivity Labels
- Auto Labeling
- Exchange Encryption
- Teams Protection
- SharePoint Protection

However, security assessments reveal new risks:

| Activity | Risk |
|-----------|--------|
| Copying Data to USB | High |
| Uploading Sensitive Files | High |
| Browser-Based Sharing | High |
| Unauthorized Downloads | Medium |
| Unmanaged Device Access | Critical |

Leadership requires endpoint-level controls that ensure sensitive information remains protected regardless of how it is accessed or handled.

As the Information Security Administrator, you are responsible for extending Microsoft Purview protection to Windows devices and user applications.

---

# 🏗️ Endpoint Information Protection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Windows Endpoint]

--> B[Microsoft Office]

--> C[Microsoft Edge]

--> D[Microsoft Defender for Endpoint]

B --> E[Sensitivity Labels]

C --> E

D --> E

E --> F[Microsoft Purview]

F --> G[Classification]

F --> H[Protection]

F --> I[Monitoring]

G --> J[Protected Data Lifecycle]
```

---

# 🔍 Understanding Endpoint Information Protection

## Why Endpoint Protection Matters

Sensitive information is most vulnerable when actively used by end users.

Examples include:

- Editing Documents
- Copying Sensitive Data
- Uploading Files
- Emailing Content
- Browser-Based Interactions
- AI Prompt Interactions

Microsoft Purview extends protection controls directly to user endpoints.

---

# 📊 Protection Components

| Component | Function |
|------------|-----------|
| Microsoft Office | Label Enforcement |
| Microsoft Edge | Browser Protection |
| Windows Device | Endpoint Controls |
| Purview Labels | Classification |
| Defender for Endpoint | Device Visibility |
| Endpoint DLP | Data Protection |

---

# 🛡️ Protection Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Opens Sensitive File]

--> B[Sensitivity Label Detected]

--> C[Office Enforcement]

--> D[Edge Enforcement]

--> E[Endpoint DLP]

--> F[Monitoring]

--> G[Protection Applied]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft 365 E5 Compliance
- Microsoft 365 E5 Security
- Microsoft Defender for Endpoint P2
- Microsoft Purview Information Protection

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Recommended |
| Security Administrator | Recommended |
| Endpoint Administrator | Recommended |

---

## Required Applications

✅ Microsoft Office 365 Apps

✅ Microsoft Edge

✅ Windows 11 / Windows 10

✅ Microsoft Defender for Endpoint

✅ Microsoft Purview

---

## Required Labs Completed

✅ Labs 08–17

---

# 🛠️ Lab Tasks

| Task | Description |
|----------|-------------|
| Task 1 | Verify Device Enrollment |
| Task 2 | Validate Sensitivity Label Availability |
| Task 3 | Configure Office Protection |
| Task 4 | Configure Microsoft Edge Integration |
| Task 5 | Test Protected Documents |
| Task 6 | Validate Label Enforcement |
| Task 7 | Integrate Endpoint with Defender |
| Task 8 | Review Endpoint Activity |
| Task 9 | Analyze Protection Events |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Verify Windows Device Enrollment

---

Navigate:

```text
Microsoft Intune Admin Center
```

---

Review:

```text
Devices
 └── Windows Devices
```

---

Verify:

✅ Device Enrolled

✅ Device Compliant

✅ Defender Healthy

---

## Expected Outcome

Endpoint ready for protection testing.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-DeviceEnrollment.png
```

---

# 🛠️ Task 2 – Validate Sensitivity Labels

---

Open:

```text
Microsoft Word
```

---

Verify labels are visible:

```text
Public

Internal

Confidential

Highly Confidential
```

---

## Expected Outcome

Label synchronization successful.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-LabelAvailability.png
```

---

# 🛠️ Task 3 – Configure Office Protection

---

Open:

```text
Word
Excel
PowerPoint
Outlook
```

---

Create:

```text
FinancialReport.docx
```

Apply:

```text
Confidential
```

---

Verify:

✅ Label Applied

✅ Encryption Active

---

## Expected Outcome

Office integration functional.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-OfficeProtection.png
```

---

# 🛠️ Task 4 – Configure Microsoft Edge Integration

---

Launch:

```text
Microsoft Edge
```

---

Sign in using:

```text
Microsoft Entra Account
```

---

Access:

```text
SharePoint Online

OneDrive

Teams Files
```

---

Open protected document.

Verify:

✅ Access Granted

✅ Label Preserved

✅ Protection Maintained

---

## Expected Outcome

Browser integration functioning.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-EdgeAccess.png
```

---

# 🛠️ Task 5 – Test Protected Documents

---

Open:

```text
Confidential Document
```

---

Attempt:

```text
Copy Content
Print Document
Save As
Export File
```

---

Document behavior.

---

## Expected Outcome

Protection controls enforced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ProtectedDocument.png
```

---

# 🛠️ Task 6 – Validate Label Enforcement

---

Attempt to remove label.

---

Expected Behavior:

```text
Justification Required
```

OR

```text
Operation Blocked
```

---

## Expected Outcome

Label protection enforced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-LabelEnforcement.png
```

---

# 🛠️ Task 7 – Integrate with Defender for Endpoint

---

Navigate:

```text
Microsoft Defender Portal
```

---

Review:

```text
Assets
 └── Devices
```

---

Validate:

✅ Device Present

✅ Healthy Status

✅ Risk Level Available

---

## Expected Outcome

Endpoint connected successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-DefenderIntegration.png
```

---

# 🛠️ Task 8 – Review Endpoint Activity

---

Navigate:

```text
Microsoft Purview

Activity Explorer
```

---

Review:

```text
File Access

Label Application

File Modification

Policy Events
```

---

## Expected Outcome

Endpoint activities observable.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ActivityExplorer.png
```

---

# 🛠️ Task 9 – Analyze Protection Events

---

Review:

| Event | Status |
|-----------|---------|
| Label Applied | Success |
| Protected File Opened | Success |
| Browser Access | Success |
| User Activity Logged | Success |

---

## Expected Outcome

Protection lifecycle validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ProtectionEvents.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document:

### Device Assessment

✅ Labels Available

✅ Office Integrated

✅ Edge Integrated

✅ Activity Logged

✅ Defender Connected

---

### Recommendations

✅ Deploy Endpoint DLP

✅ Enable Insider Risk

✅ Expand Device Coverage

---

## Expected Outcome

Endpoint protection baseline documented.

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

## View Defender Status

```powershell
Get-MpComputerStatus
```

---

## View Windows Security Settings

```powershell
Get-MpPreference
```

---

## Confirm Entra Join Status

```powershell
dsregcmd /status
```

---

## View Logged-In User

```powershell
whoami
```

---

## Verify Office Applications

```powershell
Get-ItemProperty `
HKLM:\Software\Microsoft\Office\ClickToRun\Configuration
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

## Review Recent Protection Events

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
Export-Csv .\DefenderStatus.csv `
-NoTypeInformation
```

---

# 📊 Windows Endpoint Protection Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Windows Device]

--> B[Microsoft Office]

--> C[Protected Content]

--> D[Sensitivity Labels]

--> E[Microsoft Purview]

--> F[Monitoring]

--> G[Governance]

--> H[Endpoint DLP Ready]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Windows VM

Avoid deploying additional devices.

---

## ✅ Reuse Previous Lab Documents

Use:

- Financial Reports
- HR Files
- Contracts
- Source Code Samples

---

## ✅ Single Endpoint for Learning

One Windows VM sufficient.

---

## ✅ Use Microsoft Developer Tenant

Avoid production usage.

---

## ✅ Leverage Existing Labels

Reuse existing classification structure.

---

# 🔐 Security Best Practices

## Ensure Devices are Managed

Only compliant devices should access sensitive content.

---

## Use Microsoft Edge Enterprise Controls

Maintain security consistency.

---

## Integrate with Defender for Endpoint

Improve visibility and threat correlation.

---

## Apply Least Privilege

Limit local administrator usage.

---

## Enable Endpoint DLP

Protect sensitive information at the point of use.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Windows Device Enrolled | ✅ |
| Labels Available | ✅ |
| Office Protection Verified | ✅ |
| Edge Integration Verified | ✅ |
| Protected Documents Tested | ✅ |
| Label Enforcement Validated | ✅ |
| Defender Integration Confirmed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. Why is endpoint protection important for Microsoft Purview?
2. How do Office applications interact with sensitivity labels?
3. What role does Microsoft Edge play in information protection?
4. Why integrate Defender for Endpoint?
5. How does endpoint visibility support DLP strategies?
6. How do protected documents behave on endpoints?
7. Why is Microsoft Copilot readiness tied to endpoint protection?

---

# 📚 Further Learning Resources

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Microsoft Edge Enterprise

```text
https://learn.microsoft.com/deployedge/
```

---

## Microsoft Defender for Endpoint

```text
https://learn.microsoft.com/defender-endpoint/
```

---

## Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Microsoft Purview Activity Explorer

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

✅ Windows Endpoint Protection Validated

✅ Office Application Protection Tested

✅ Microsoft Edge Integration Verified

✅ Sensitivity Label Enforcement Confirmed

✅ Endpoint Visibility Established

✅ Defender Integration Verified

✅ Information Protection Extended to Endpoints

✅ Ready for Lab 19 – SharePoint Online Information Protection

---

# 🎓 Key Takeaway

Information protection is most effective when it follows the user and the data to the endpoint. By integrating Microsoft Purview with Windows devices, Microsoft Office applications, Microsoft Edge, and Microsoft Defender for Endpoint, organizations establish end-to-end protection that extends classification, labeling, monitoring, and governance beyond cloud services into daily user activities. This foundation is critical for Endpoint DLP, Insider Risk Management, Microsoft Copilot governance, and enterprise Zero Trust architectures.
