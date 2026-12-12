# 🔷 Lab 44: Microsoft Copilot Data Security & Access Governance

> ## 🤖 Securing Microsoft Copilot Through Permissions Validation, Data Exposure Analysis, and Information Protection Controls

---

# 🎯 Executive Summary

Microsoft Copilot introduces a transformative AI-powered experience across Microsoft 365 by leveraging organizational content, user permissions, Microsoft Graph data, and collaboration workloads.

While Copilot significantly enhances productivity, it also creates a critical governance challenge:

> Copilot can only access content that users already have permission to access.

As a result, existing permission issues, excessive sharing, orphaned files, open SharePoint sites, and poorly governed data become visible through AI-assisted discovery.

Organizations must answer critical questions:

✅ What information can Copilot access?

✅ Who has access to sensitive content?

✅ Are permissions properly configured?

✅ Can sensitive information be exposed through prompts?

✅ Are sensitivity labels applied appropriately?

✅ Are DLP and Information Protection controls effective?

In this lab, you will perform a Microsoft Copilot Data Security Assessment by validating access permissions, identifying data exposure risks, reviewing information protection controls, and testing Copilot visibility scenarios.

This lab closely aligns with real-world Microsoft Copilot Readiness Assessments conducted by Microsoft Security Architects, Compliance Teams, Data Governance Officers, and Enterprise Security Consultants.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Copilot Security Architecture

✅ Understand Permission-Based Access

✅ Understand Data Exposure Risks

✅ Validate Copilot Access Permissions

✅ Assess SharePoint Exposure Risks

✅ Review OneDrive Security

✅ Review Teams Data Exposure

✅ Validate Sensitivity Labels

✅ Validate DLP Coverage

✅ Assess Copilot Readiness

✅ Build AI Governance Controls

✅ Improve Microsoft 365 Data Security Posture

---

# 🏢 Business Scenario

Contoso Financial Services is preparing for a company-wide rollout of Microsoft Copilot for Microsoft 365.

The CISO has requested a Copilot Security Assessment before deployment.

Concerns include:

| Risk Area | Concern |
|------------|---------|
| SharePoint Sites | Overshared Content |
| OneDrive Files | External Sharing |
| Teams Conversations | Sensitive Information |
| Permissions | Excessive Access |
| Financial Data | Exposure Risk |
| Customer Information | Compliance Risk |

The goal is to ensure that Copilot only surfaces information that users are legitimately authorized to access.

As a Microsoft Security Architect, your responsibility is to evaluate Copilot's security posture and identify areas requiring remediation.

---

# 🏗️ Microsoft Copilot Data Security Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Copilot]

--> B[Microsoft Graph]

B --> C[Exchange Online]

B --> D[SharePoint Online]

B --> E[OneDrive]

B --> F[Microsoft Teams]

C --> G[Permission Evaluation]

D --> G

E --> G

F --> G

G --> H[Data Access Decision]

H --> I[Copilot Response]

I --> J[User Access]
```

---

# 🔍 How Microsoft Copilot Access Works

## Fundamental Security Principle

Microsoft Copilot does **not** bypass permissions.

Copilot only accesses:

✅ Content the user already has permission to access

✅ Shared files and libraries available to the user

✅ Teams conversations available to the user

✅ OneDrive content shared with the user

✅ Exchange content within authorized scope

---

## Copilot Access Evaluation Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[User Prompt]

--> B[Copilot]

--> C[Microsoft Graph]

--> D[Permission Check]

D --> E[Content Authorized]

D --> F[Content Restricted]

E --> G[Returned To User]

F --> H[Not Accessible]
```

---

# 📊 Common Data Exposure Risks

| Risk | Impact |
|--------|--------|
| Everyone Access Permissions | High |
| Open SharePoint Libraries | High |
| Over-Sharing Links | High |
| External Sharing | Critical |
| Missing Sensitivity Labels | Medium |
| Unprotected Financial Data | High |
| Uncontrolled Teams Data | Medium |

---

# 🛡️ Microsoft Copilot Governance Framework

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Data Sources]

--> B[Permissions]

B --> C[Sensitivity Labels]

C --> D[DLP Policies]

D --> E[Copilot Access]

E --> F[Governed AI Access]
```

---

# ✅ Prerequisites

## Licensing Requirements

### Required

- Microsoft 365 E5
- Microsoft Purview Information Protection
- Microsoft Purview DLP

---

### Recommended

- Microsoft 365 Copilot
- Microsoft Purview Compliance Suite
- Microsoft Purview Audit Premium

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Security Administrator | Required |
| Compliance Administrator | Required |
| SharePoint Administrator | Recommended |
| Information Protection Administrator | Recommended |

---

## Required Services

✅ Microsoft 365 Copilot

✅ Microsoft Graph

✅ Microsoft Purview

✅ SharePoint Online

✅ OneDrive

✅ Exchange Online

✅ Microsoft Teams

✅ DLP

✅ Sensitivity Labels

✅ Audit Logging

---

## Recommended Previous Labs

✅ Lab 18 – Sensitivity Labels

✅ Lab 21 – GDPR DLP

✅ Lab 25 – Endpoint DLP

✅ Lab 40 – Audit

✅ Lab 42 – Activity Explorer

✅ Lab 43 – Alert Policies

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Copilot Data Security Architecture |
| Task 2 | Validate SharePoint Permissions |
| Task 3 | Review OneDrive Sharing |
| Task 4 | Analyze Teams Data Exposure |
| Task 5 | Validate Sensitivity Labels |
| Task 6 | Review DLP Policies |
| Task 7 | Perform Copilot Access Validation |
| Task 8 | Review Audit Evidence |
| Task 9 | Build Exposure Risk Assessment |
| Task 10 | Create Copilot Security Findings Report |

---

# 🛠️ Task 1 – Review Copilot Architecture

Navigate:

```text
Microsoft Learn

Microsoft Copilot Documentation
```

---

Understand:

✅ Microsoft Graph

✅ Permissions Model

✅ Data Access Controls

✅ Security Boundaries

---

## Expected Outcome

Baseline Copilot architecture understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-CopilotArchitecture.png
```

---

# 🛠️ Task 2 – Validate SharePoint Permissions

Navigate:

```text
SharePoint Admin Center
```

---

Review:

✅ Site Permissions

✅ Members

✅ Owners

✅ Visitors

✅ Anonymous Sharing

---

Identify:

```text
Overshared Sites
```

---

## Expected Outcome

SharePoint exposure risks identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-SharePointPermissions.png
```

---

# 🛠️ Task 3 – Review OneDrive Sharing

Navigate:

```text
OneDrive Admin Center
```

---

Review:

✅ Shared Files

✅ Guest Access

✅ Sharing Links

✅ External Sharing

---

## Expected Outcome

OneDrive risk assessment completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-OneDriveReview.png
```

---

# 🛠️ Task 4 – Analyze Teams Data Exposure

Review:

✅ Teams Membership

✅ Private Channels

✅ Shared Channels

✅ Sensitive Conversations

---

Determine:

```text
Who has access?
```

---

## Expected Outcome

Teams information exposure identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-TeamsExposure.png
```

---

# 🛠️ Task 5 – Validate Sensitivity Labels

Review:

```text
Confidential

Highly Confidential

Finance

PII Protected
```

---

Validate:

✅ Label Coverage

✅ Label Assignment

✅ Encryption Controls

---

## Expected Outcome

Information Protection posture reviewed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-SensitivityLabels.png
```

---

# 🛠️ Task 6 – Review DLP Policies

Review:

✅ Financial Data

✅ PII Protection

✅ Endpoint DLP

✅ Data Exfiltration Controls

---

Validate:

```text
Copilot-Relevant Data Protections
```

---

## Expected Outcome

DLP effectiveness verified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-DLPValidation.png
```

---

# 🛠️ Task 7 – Perform Copilot Access Validation

Using Test User:

Attempt prompts:

```text
Show sensitive financial reports.

Summarize strategic projects.

List customer records.

Find confidential files.
```

---

Validate:

✅ Accessible Content

✅ Restricted Content

✅ Permission Boundaries

---

## Expected Outcome

Copilot follows access permissions.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-CopilotValidation.png
```

---

# 🛠️ Task 8 – Review Audit Evidence

Navigate:

```text
Microsoft Purview Audit
```

---

Review:

✅ File Access

✅ Sharing Events

✅ User Activities

✅ Administrative Changes

---

## Expected Outcome

Audit evidence collected.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-AuditEvidence.png
```

---

# 🛠️ Task 9 – Build Exposure Risk Assessment

Document:

| Risk Area | Exposure |
|------------|---------|
| SharePoint | Medium |
| OneDrive | Medium |
| Teams | Low |
| Labels | Strong |
| DLP | Strong |

---

Prioritize remediation.

---

## Expected Outcome

Copilot readiness assessment completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RiskAssessment.png
```

---

# 🛠️ Task 10 – Create Copilot Security Findings Report

Document:

### Security Strengths

✅ Permissions Reviewed

✅ Labels Applied

✅ DLP Active

✅ Audit Enabled

---

### Risks Identified

✅ Oversharing

✅ External Sharing

✅ Access Governance Gaps

---

### Recommendations

✅ Reduce Excessive Permissions

✅ Expand Label Coverage

✅ Review Sharing Policies

✅ Improve Governance

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Directory.Read.All,AuditLog.Read.All
```

---

## Connect Compliance Session

```powershell
Connect-IPPSSession
```

---

## Review Users

```powershell
Get-MgUser -All
```

---

## Review Microsoft 365 Groups

```powershell
Get-MgGroup
```

---

## Review Sensitivity Labels

```powershell
Get-Label
```

---

## Review Retention Labels

```powershell
Get-ComplianceTag
```

---

## Review Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Export-Csv .\CopilotUsers.csv `
-NoTypeInformation
```

---

## Export Group Membership

```powershell
Get-MgGroup |
Export-Csv .\CopilotGroups.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Copilot Security Assessment Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Copilot User]

--> B[Prompt]

--> C[Microsoft Graph]

--> D[Permission Check]

--> E[Sensitivity Controls]

--> F[DLP Controls]

--> G[Response Generated]

--> H[Governed Access]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Microsoft 365 Tenant

No need to create additional environments.

---

## ✅ Reuse Existing Security Policies

Leverage DLP and Sensitivity Labels already created.

---

## ✅ Assess Small User Groups First

Conduct pilot validation.

---

## ✅ Focus on High-Risk Sites

Review critical repositories before broad assessments.

---

## ✅ Use Existing Test Data

Avoid importing unnecessary content.

---

# 🔐 Security Best Practices

## Implement Least Privilege

Remove excessive access.

---

## Label Sensitive Content

Improve AI data governance.

---

## Monitor Oversharing

Review SharePoint and OneDrive regularly.

---

## Maintain Strong DLP Controls

Protect sensitive information surfaced by AI.

---

## Monitor Copilot Adoption

Validate security continuously.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| SharePoint Permissions Reviewed | ✅ |
| OneDrive Sharing Reviewed | ✅ |
| Teams Access Reviewed | ✅ |
| Sensitivity Labels Validated | ✅ |
| DLP Policies Verified | ✅ |
| Copilot Access Tested | ✅ |
| Exposure Assessment Completed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. Does Microsoft Copilot bypass existing permissions?
2. Why is permission hygiene important before Copilot deployment?
3. How can oversharing affect Copilot responses?
4. Why are Sensitivity Labels important for AI governance?
5. How does DLP support Copilot security?
6. Which Microsoft 365 workloads should be assessed before deployment?
7. What are the most common Copilot data exposure risks?

---

# 📚 Further Learning Resources

## Microsoft Copilot Security & Compliance

```text
https://learn.microsoft.com/microsoft-365-copilot/microsoft-365-copilot-privacy
```

---

## Microsoft Copilot Data Security

```text
https://learn.microsoft.com/microsoft-365-copilot/microsoft-365-copilot-extensibility-overview
```

---

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Microsoft Purview DLP

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## Microsoft Purview Data Security Posture Management

```text
https://learn.microsoft.com/purview/dspm-overview
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Copilot Security Architecture Reviewed

✅ Permissions Validated

✅ SharePoint Exposure Assessed

✅ OneDrive Sharing Analyzed

✅ Teams Exposure Reviewed

✅ DLP Controls Verified

✅ Copilot Access Validation Completed

✅ Copilot Readiness Assessment Created

✅ Ready for Lab 45 – Microsoft Purview DSPM for AI & Copilot Risk Assessment

---

# 🎓 Key Takeaway

Microsoft Copilot does not create new access permissions; it amplifies the visibility of existing permissions. Therefore, successful Copilot deployments depend on strong information governance, clean permission structures, Sensitivity Labels, DLP controls, and ongoing monitoring. By validating access paths, data exposure risks, and governance controls before deployment, organizations can confidently adopt Microsoft Copilot while maintaining compliance, minimizing risk, and supporting Zero Trust Data Security principles.
