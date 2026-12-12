# 🔷 Lab 45: Microsoft Purview DSPM for AI

> ## 🤖 Discovering Sensitive Data, Identifying AI Risks, and Assessing Microsoft Copilot Readiness with Data Security Posture Management (DSPM) for AI

---

# 🎯 Executive Summary

As organizations rapidly adopt Generative AI technologies such as Microsoft Copilot, a new challenge emerges:

> "Do we truly understand what data AI can discover and expose?"

Many organizations have spent years accumulating files, emails, Teams conversations, SharePoint content, OneDrive documents, and business records without fully understanding:

- Where sensitive data resides
- Who can access it
- Whether it is overshared
- Which users have excessive permissions
- How AI can surface this information

Microsoft Purview DSPM for AI (Data Security Posture Management for AI) provides visibility into:

✅ Sensitive Data Discovery

✅ Data Exposure Analysis

✅ AI Risk Identification

✅ Copilot Readiness Assessments

✅ Overshared Content

✅ Data Ownership Risks

✅ Permission Risks

✅ Security Recommendations

DSPM for AI enables organizations to proactively assess and reduce risk before deploying Microsoft Copilot across the enterprise.

In this lab, you will perform a complete AI security posture assessment using Microsoft Purview DSPM for AI, identify sensitive data exposures, analyze AI-related risks, and validate organizational readiness for Microsoft Copilot.

This lab reflects the exact methodology used by Microsoft Security Architects, Compliance Leaders, Governance Teams, and Enterprise Security Consultants during Microsoft Copilot readiness engagements.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand DSPM for AI Architecture

✅ Discover Sensitive Data

✅ Identify AI Data Exposure Risks

✅ Analyze Overshared Content

✅ Assess Microsoft Copilot Readiness

✅ Investigate Permission Risks

✅ Review Data Security Posture

✅ Prioritize AI Security Risks

✅ Build AI Governance Models

✅ Improve Information Protection

✅ Strengthen Zero Trust Data Security

✅ Create AI Security Assessment Reports

---

# 🏢 Business Scenario

Contoso Financial Services is preparing for an enterprise rollout of:

- Microsoft 365 Copilot
- Security Copilot
- AI-Assisted Knowledge Search

Executive leadership requires answers to critical questions:

| Security Question | Importance |
|------------------|-----------|
| Where is sensitive data located? | Critical |
| What data is overshared? | Critical |
| Can Copilot access confidential information? | Critical |
| Are permissions properly configured? | High |
| Are DLP controls effective? | High |
| Is the organization Copilot-ready? | Critical |

The Board of Directors has requested a formal Copilot Security Readiness Assessment before production deployment.

As a Microsoft Purview Security Architect, your responsibility is to conduct the assessment and deliver actionable recommendations.

---

# 🏗️ Purview DSPM for AI Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview DSPM for AI]

--> B[Data Discovery]

--> C[Permissions Analysis]

--> D[Oversharing Analysis]

--> E[AI Risk Detection]

B --> F[Sensitive Data]

C --> G[Access Risks]

D --> H[Exposure Risks]

E --> I[Copilot Readiness]

I --> J[Recommendations]

J --> K[Risk Reduction]
```

---

# 🔍 Understanding DSPM for AI

## What is DSPM for AI?

DSPM (Data Security Posture Management) for AI helps organizations understand and reduce risks associated with AI systems accessing organizational information.

DSPM continuously evaluates:

✅ Sensitive Data Exposure

✅ Copilot Accessibility

✅ Data Classification Coverage

✅ Permission Hygiene

✅ AI Security Risks

✅ Governance Readiness

---

# 📊 DSPM for AI Assessment Areas

| Assessment Area | Description |
|-----------------|------------|
| Sensitive Data Discovery | Identify Regulated Data |
| Oversharing Analysis | Detect Excessive Permissions |
| Data Security Risks | Exposure Risk Assessment |
| Copilot Readiness | AI Adoption Readiness |
| Information Protection | Label Coverage Review |
| DLP Effectiveness | Protection Validation |

---

# 🛡️ AI Security Governance Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Data Discovery]

--> B[Classify Sensitive Content]

--> C[Analyze Permissions]

--> D[Detect Oversharing]

--> E[Assess AI Risks]

--> F[Copilot Readiness]

--> G[Remediation]

--> H[AI Rollout]
```

---

# ✅ Prerequisites

## Licensing Requirements

### Required

- Microsoft 365 E5
- Microsoft Purview DSPM for AI
- Microsoft Purview Compliance Suite

---

### Recommended

- Microsoft 365 Copilot
- Microsoft Purview Information Protection
- Microsoft Purview DLP
- Microsoft Defender for Cloud Apps

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Security Administrator | Required |
| Compliance Administrator | Required |
| Information Protection Administrator | Recommended |
| SharePoint Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ DSPM for AI

✅ Microsoft 365 Copilot

✅ SharePoint Online

✅ OneDrive

✅ Teams

✅ Exchange Online

✅ DLP

✅ Sensitivity Labels

✅ Audit Logging

---

## Recommended Previous Labs

✅ Lab 18 – Sensitivity Labels

✅ Lab 21 – DLP Fundamentals

✅ Lab 42 – Activity Explorer

✅ Lab 43 – Alert Policies

✅ Lab 44 – Microsoft Copilot Data Security

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review DSPM for AI Dashboard |
| Task 2 | Perform Sensitive Data Discovery |
| Task 3 | Review Sensitive Information Types |
| Task 4 | Analyze Overshared Content |
| Task 5 | Review Permission Risks |
| Task 6 | Investigate AI Risk Insights |
| Task 7 | Perform Copilot Readiness Assessment |
| Task 8 | Prioritize Risk Findings |
| Task 9 | Create Remediation Recommendations |
| Task 10 | Build Executive Security Assessment Report |

---

# 🛠️ Task 1 – Review DSPM for AI Dashboard

Navigate:

```text
Microsoft Purview
 └── DSPM for AI
```

---

Review:

✅ Security Overview

✅ Data Risks

✅ Exposure Risks

✅ AI Insights

✅ Recommendations

---

## Expected Outcome

Baseline AI security posture understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-DSPMOverview.png
```

---

# 🛠️ Task 2 – Perform Sensitive Data Discovery

Review:

✅ Financial Records

✅ Credit Card Data

✅ PII

✅ Healthcare Records

✅ Confidential Documents

---

Identify:

```text
High-Risk Information
```

---

## Expected Outcome

Sensitive content inventory created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-SensitiveDataDiscovery.png
```

---

# 🛠️ Task 3 – Review Sensitive Information Types

Analyze:

```text
Financial Data

GDPR Data

PCI Data

HIPAA Data
```

---

Review:

✅ Volume

✅ Locations

✅ Business Impact

---

## Expected Outcome

Sensitive data exposure identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-SITAnalysis.png
```

---

# 🛠️ Task 4 – Analyze Overshared Content

Review:

✅ Everyone Access

✅ Anonymous Links

✅ External Sharing

✅ Excessive Permissions

---

Validate:

```text
Copilot Accessible Content
```

---

## Expected Outcome

Oversharing risks identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-OversharedContent.png
```

---

# 🛠️ Task 5 – Review Permission Risks

Analyze:

✅ SharePoint Access

✅ Teams Membership

✅ OneDrive Sharing

✅ Security Groups

---

Identify:

```text
Permission Misconfigurations
```

---

## Expected Outcome

Access governance issues discovered.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-PermissionRisks.png
```

---

# 🛠️ Task 6 – Investigate AI Risk Insights

Review:

✅ AI Exposure Findings

✅ Data Access Risks

✅ Business Impact

✅ Security Scores

---

## Expected Outcome

AI-specific security concerns identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-AIRiskInsights.png
```

---

# 🛠️ Task 7 – Perform Copilot Readiness Assessment

Review:

✅ Accessible Content

✅ Protected Content

✅ Label Coverage

✅ DLP Coverage

✅ Governance Status

---

## Expected Outcome

Copilot readiness validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-CopilotReadiness.png
```

---

# 🛠️ Task 8 – Prioritize Risk Findings

Create Risk Matrix:

| Risk | Severity |
|--------|--------|
| Overshared Sites | High |
| Anonymous Links | High |
| Missing Labels | Medium |
| Unprotected PII | Critical |
| Excessive Permissions | High |

---

## Expected Outcome

Prioritized remediation plan established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-RiskPrioritization.png
```

---

# 🛠️ Task 9 – Create Remediation Recommendations

Examples:

✅ Reduce Sharing

✅ Remove Anonymous Links

✅ Apply Sensitivity Labels

✅ Expand DLP Coverage

✅ Reduce Permissions

✅ Review External Access

---

## Expected Outcome

Actionable remediation strategy produced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RemediationPlan.png
```

---

# 🛠️ Task 10 – Build Executive Security Assessment Report

Document:

### Security Strengths

✅ Labels Implemented

✅ DLP Enabled

✅ Governance Active

---

### Risks

✅ Overshared Content

✅ Permission Creep

✅ Sensitive Data Exposure

---

### Readiness Score

```text
Copilot Ready with Remediation Required
```

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-ExecutiveAssessment.png
```

---

# ⚙️ Automation Section (PowerShell)

> DSPM for AI is primarily managed through Microsoft Purview. PowerShell is used to collect supporting evidence for access reviews, permissions validation, and governance verification.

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

## Review Groups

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
Export-Csv .\DSPMUsers.csv `
-NoTypeInformation
```

---

## Export Group Inventory

```powershell
Get-MgGroup |
Export-Csv .\DSPMGroups.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 DSPM for AI Assessment Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Data Discovery]

--> B[Sensitive Data Identification]

--> C[Permission Analysis]

--> D[Oversharing Detection]

--> E[AI Risk Assessment]

--> F[Copilot Readiness]

--> G[Remediation]

--> H[Secure AI Adoption]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Start With Pilot Assessments

Review critical departments first.

---

## ✅ Reuse Existing Purview Policies

Leverage existing labels and DLP controls.

---

## ✅ Avoid Full Tenant Scans Initially

Target high-risk repositories.

---

## ✅ Focus on High-Value Content

Financial and regulated data first.

---

## ✅ Use Existing Test Environment

Reuse Microsoft 365 lab tenant.

---

# 🔐 Security Best Practices

## Apply Least Privilege

Reduce unnecessary permissions.

---

## Monitor Oversharing Continuously

Regularly review sharing configurations.

---

## Expand Sensitivity Label Coverage

Improve AI data governance.

---

## Strengthen DLP Controls

Protect sensitive information from exposure.

---

## Perform Copilot Readiness Reviews Quarterly

Maintain strong AI governance posture.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| DSPM Dashboard Reviewed | ✅ |
| Sensitive Data Discovered | ✅ |
| Permission Risks Identified | ✅ |
| Overshared Content Detected | ✅ |
| AI Risks Reviewed | ✅ |
| Copilot Readiness Assessed | ✅ |
| Remediation Actions Defined | ✅ |
| Executive Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is DSPM for AI?
2. Why is sensitive data discovery important before Copilot deployment?
3. How can oversharing increase AI exposure risks?
4. What is the relationship between permissions and Copilot access?
5. How does DSPM improve Microsoft Copilot readiness?
6. Why should DLP and Sensitivity Labels be reviewed before AI deployment?
7. What are the most common AI governance risks?

---

# 📚 Further Learning Resources

## Microsoft Purview DSPM for AI

```text
https://learn.microsoft.com/purview/dspm-overview
```

---

## Data Security Posture Management

```text
https://learn.microsoft.com/purview/data-security-posture-management
```

---

## Microsoft Copilot Security

```text
https://learn.microsoft.com/microsoft-365-copilot/microsoft-365-copilot-privacy
```

---

## Microsoft Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Microsoft Purview DLP

```text
https://learn.microsoft.com/purview/dlp-learn-about-dlp
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Sensitive Data Discovery Completed

✅ AI Security Risks Identified

✅ Permission Assessment Performed

✅ Oversharing Risks Analyzed

✅ Copilot Readiness Validated

✅ Governance Recommendations Produced

✅ Executive Security Report Delivered

✅ Ready for Lab 46 – Microsoft Purview Capstone Project: End-to-End Compliance, Data Security & AI Governance Assessment

---

# 🎓 Key Takeaway

Microsoft Purview DSPM for AI provides organizations with the visibility necessary to confidently adopt AI technologies such as Microsoft Copilot. By identifying sensitive data, uncovering oversharing risks, analyzing permissions, validating protection controls, and assessing AI security posture, DSPM enables organizations to reduce risk, strengthen governance, and accelerate secure AI transformation while maintaining compliance, privacy, and Zero Trust data security principles.
