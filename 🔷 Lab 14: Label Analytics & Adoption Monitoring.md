# 🔷 Lab 14: Label Analytics & Adoption Monitoring

> ## 📊 Measuring Sensitivity Label Adoption, Usage Trends, and Information Protection Maturity with Microsoft Purview

---

# 🎯 Executive Summary

Deploying Sensitivity Labels is only the beginning of an Information Protection program. The true measure of success lies in understanding how effectively labels are being adopted, whether users are applying them correctly, and how sensitive data is evolving across the organization.

Microsoft Purview Label Analytics provides administrators with actionable insights into:

✅ Label Adoption Rates

✅ User Behavior

✅ Label Usage Trends

✅ Auto-Labeling Effectiveness

✅ Sensitive Data Growth

✅ Classification Coverage

✅ Unlabeled Content Risks

✅ Microsoft Copilot Data Readiness

Through analytics and reporting, organizations can measure Information Protection effectiveness, identify governance gaps, and continuously improve their data security posture.

In this lab, you will use Microsoft Purview Analytics, Activity Explorer, Content Explorer, and Information Protection Reports to assess sensitivity label adoption, monitor usage trends, identify high-risk data, and create executive-level reports.

This lab introduces operational governance practices commonly used by Security Architects, Compliance Officers, CISOs, SOC Teams, and Microsoft Purview Consultants.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Label Analytics

✅ Understand Information Protection Metrics

✅ Analyze Label Adoption

✅ Identify Classification Gaps

✅ Monitor Usage Trends

✅ Analyze User Labeling Behavior

✅ Track Auto-Labeling Success

✅ Identify Unlabeled Sensitive Content

✅ Evaluate Information Protection Maturity

✅ Support Executive Reporting

✅ Support Data Governance Programs

✅ Prepare Microsoft Copilot Readiness Assessments

---

# 🏢 Business Scenario

Contoso Financial Services has successfully implemented:

- Sensitivity Labels
- Auto-Labeling Policies
- Label Encryption
- Mandatory Labeling
- Container Labels

After six months, leadership wants to assess the effectiveness of the deployment.

The CISO requests answers to the following questions:

- Are users applying labels correctly?
- Which departments show the highest label adoption?
- How much sensitive data remains unlabeled?
- Which labels are most frequently used?
- Is Auto-Labeling working effectively?
- Is the company ready for Microsoft Copilot deployment?

As the Information Security Administrator, you have been tasked with building a Label Analytics assessment and presenting findings to leadership.

---

# 🏗️ Label Analytics Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Users]

--> B[Apply Sensitivity Labels]

B --> C[Microsoft Purview]

C --> D[Label Analytics]

C --> E[Activity Explorer]

C --> F[Content Explorer]

C --> G[Audit Logs]

D --> H[Adoption Reports]

E --> H

F --> H

G --> H

H --> I[Governance Decisions]

I --> J[Security Improvements]

I --> K[Microsoft Copilot Readiness]
```

---

# 🔍 Understanding Label Analytics

## What is Label Analytics?

Label Analytics provides visibility into how Sensitivity Labels are being used throughout Microsoft 365 workloads.

It helps answer key questions:

```text
Which labels are used?
Who is applying labels?
Which departments classify data?
How much data remains unprotected?
Are automated labels working?
```

---

# 📊 Key Metrics

| Metric | Purpose |
|----------|----------|
| Label Adoption | User engagement |
| Label Distribution | Protection coverage |
| Auto-Label Success Rate | Automation effectiveness |
| Label Changes | User behavior |
| Downgrades | Risk indicators |
| Unlabeled Content | Governance gaps |
| Protected Content | Security maturity |

---

# 📈 Information Protection Maturity Model

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[No Classification]

--> B[Manual Labeling]

--> C[Mandatory Labeling]

--> D[Auto Labeling]

--> E[Analytics Driven Governance]

--> F[AI-Powered Information Protection]
```

---

# ✅ Prerequisites

## Licensing

One of the following:

- Microsoft 365 E5
- Microsoft 365 E5 Compliance
- Microsoft Purview Information Protection
- Microsoft 365 Developer Tenant

---

## Required Labs Completed

✅ Lab 08 – Sensitivity Labels

✅ Lab 09 – Label Encryption

✅ Lab 10 – Auto-Labeling

✅ Lab 11 – Mandatory Labeling

✅ Lab 12 – Teams Labels

✅ Lab 13 – Container Labeling

---

## Required Roles

| Role | Requirement |
|---------|----------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Information Protection Administrator | Recommended |
| Security Administrator | Recommended |

---

# 🛠️ Lab Tasks

| Task | Description |
|------------|-------------|
| Task 1 | Review Label Analytics Dashboard |
| Task 2 | Analyze Label Adoption |
| Task 3 | Review Label Distribution |
| Task 4 | Analyze Auto-Labeling Trends |
| Task 5 | Review Activity Explorer |
| Task 6 | Analyze Unlabeled Content |
| Task 7 | Evaluate Department Usage |
| Task 8 | Assess Information Protection Maturity |
| Task 9 | Create Executive Dashboard |
| Task 10 | Create Governance Recommendations |

---

# 🛠️ Task 1 – Review Label Analytics Dashboard

---

Navigate to:

```text
Microsoft Purview
 └── Information Protection
      └── Analytics
```

---

Review:

- Label Usage
- Label Distribution
- Trends
- User Activity

---

## Expected Outcome

Understanding of current protection posture.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-AnalyticsDashboard.png
```

---

# 🛠️ Task 2 – Analyze Label Adoption

---

Review:

```text
Public
Internal
Confidential
Highly Confidential
```

---

Identify:

- Most Frequently Used Label
- Least Frequently Used Label

---

Document findings.

---

## Expected Outcome

Label adoption patterns identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-LabelAdoption.png
```

---

# 🛠️ Task 3 – Review Label Distribution

---

Analyze:

| Label | File Count |
|---------|---------|
| Public | X |
| Internal | X |
| Confidential | X |
| Highly Confidential | X |

---

Review:

- Distribution consistency
- Classification coverage

---

## Expected Outcome

Label coverage understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-LabelDistribution.png
```

---

# 🛠️ Task 4 – Analyze Auto-Labeling Trends

---

Navigate:

```text
Information Protection
```

Review:

```text
Auto-Labeling Policies
```

---

Analyze:

- Auto-Applied Labels
- User Applied Labels
- Suggested Labels

---

## Expected Outcome

Automation effectiveness measured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-AutoLabelingTrends.png
```

---

# 🛠️ Task 5 – Review Activity Explorer

---

Navigate:

```text
Data Classification
 └── Activity Explorer
```

---

Analyze:

- Label Applied
- Label Changed
- Label Removed

---

Review:

```text
Last 30 Days
```

---

## Expected Outcome

User behavior visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ActivityExplorer.png
```

---

# 🛠️ Task 6 – Identify Unlabeled Sensitive Data

---

Navigate:

```text
Content Explorer
```

---

Review:

```text
Sensitive Information Types
```

without labels.

---

Document:

| Data Type | Label Status |
|------------|-------------|
| Credit Card | Unlabeled |
| PAN | Labeled |
| Aadhaar | Labeled |

---

## Expected Outcome

Governance gaps identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-UnlabeledContent.png
```

---

# 🛠️ Task 7 – Analyze Department Usage

---

Review:

```text
HR
Finance
Legal
IT
Operations
```

---

Determine:

- Highest Adoption
- Lowest Adoption

---

## Expected Outcome

Business-unit usage trends identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-DepartmentUsage.png
```

---

# 🛠️ Task 8 – Assess Information Protection Maturity

---

Evaluate:

| Area | Maturity |
|---------|----------|
| Labeling | |
| Auto Labeling | |
| Encryption | |
| Teams Governance | |
| DLP Readiness | |

---

Assign:

```text
Basic
Intermediate
Advanced
Optimized
```

---

## Expected Outcome

Current maturity level documented.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-MaturityAssessment.png
```

---

# 🛠️ Task 9 – Build Executive Dashboard

---

Include:

✅ Label Adoption Rate

✅ Top Labels

✅ Unprotected Data

✅ Department Ranking

✅ Auto-Label Success Rate

✅ Risk Indicators

---

## Expected Outcome

Leadership-ready dashboard produced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ExecutiveDashboard.png
```

---

# 🛠️ Task 10 – Create Governance Recommendations

---

Example Recommendations

### High Priority

```text
Expand Auto Labeling
```

### Medium Priority

```text
User Awareness Training
```

### Long-Term

```text
Microsoft Copilot Readiness Assessment
```

---

## Expected Outcome

Governance roadmap established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-Recommendations.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Label Analytics is primarily a Microsoft Purview reporting capability. PowerShell is commonly used for inventory collection, reporting support, policy analysis, and administrative auditing.

---

## Install Required Modules

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser

Install-Module Microsoft.Graph -Scope CurrentUser
```

---

## Connect Exchange Online

```powershell
Connect-ExchangeOnline
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes AuditLog.Read.All,Directory.Read.All
```

---

## Review Published Labels

```powershell
Get-Label
```

---

## Review Label Policies

```powershell
Get-LabelPolicy
```

---

## Export Label Inventory

```powershell
Get-Label |
Export-Csv .\LabelInventory.csv -NoTypeInformation
```

---

## Export Label Policies

```powershell
Get-LabelPolicy |
Export-Csv .\LabelPolicies.csv -NoTypeInformation
```

---

## Export Tenant Users

```powershell
Get-MgUser -All |
Select DisplayName,Department,UserPrincipalName |
Export-Csv .\UserInventory.csv -NoTypeInformation
```

---

## Export Microsoft 365 Groups

```powershell
Get-MgGroup |
Export-Csv .\GroupInventory.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Analytics Review Process

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Sensitivity Labels]

--> B[Label Analytics]

--> C[Adoption Analysis]

--> D[Usage Trends]

--> E[Governance Insights]

--> F[Security Improvements]

--> G[Executive Reporting]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Lab Environment

No new infrastructure required.

---

## ✅ Use Existing Labels

Leverage labels created during Labs 08–13.

---

## ✅ Leverage Native Reports

Avoid third-party reporting tools.

---

## ✅ Use Small Pilot Groups

Validate adoption before enterprise rollout.

---

## ✅ Export Reports Periodically

Avoid duplicate storage consumption.

---

# 🔐 Security Best Practices

## Monitor Label Adoption Monthly

Identify weak adoption trends early.

---

## Investigate Label Downgrades

Potential insider risk indicator.

---

## Monitor Unlabeled Sensitive Content

High governance priority.

---

## Review Auto-Labeling Effectiveness

Reduce manual classification dependence.

---

## Include Analytics in Security Reviews

Support continuous improvement.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Label Analytics Dashboard Reviewed | ✅ |
| Adoption Analysis Completed | ✅ |
| Label Distribution Reviewed | ✅ |
| Auto-Labeling Effectiveness Measured | ✅ |
| Activity Explorer Reviewed | ✅ |
| Unlabeled Content Identified | ✅ |
| Executive Dashboard Created | ✅ |
| Governance Recommendations Developed | ✅ |

---

# 🎯 Knowledge Check

1. What is Label Analytics?
2. Why is label adoption important?
3. How can unlabeled content increase organizational risk?
4. What insights can Activity Explorer provide?
5. Why should Auto-Labeling performance be measured?
6. How does label analytics help Microsoft Copilot readiness?
7. What metrics should be reported to executive leadership?

---

# 📚 Further Learning Resources

## Microsoft Purview Information Protection Analytics

```text
https://learn.microsoft.com/purview/information-protection-analytics
```

---

## Activity Explorer

```text
https://learn.microsoft.com/purview/data-classification-activity-explorer
```

---

## Content Explorer

```text
https://learn.microsoft.com/purview/data-classification-content-explorer
```

---

## Sensitivity Labels

```text
https://learn.microsoft.com/purview/sensitivity-labels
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

✅ Label Adoption Measured

✅ Label Usage Trends Analyzed

✅ Auto-Labeling Effectiveness Evaluated

✅ Unlabeled Content Identified

✅ Risk Indicators Reviewed

✅ Executive Dashboard Developed

✅ Governance Recommendations Produced

✅ Ready for Lab 15 – Exchange Online Message Encryption (OME)

---

# 🎓 Key Takeaway

Sensitivity Labels provide protection, but Label Analytics provides visibility. By monitoring adoption, usage trends, user behavior, and classification coverage, organizations can continuously improve their Information Protection programs. Analytics-driven governance enables Security Architects and Information Security Administrators to make informed decisions, reduce data exposure risks, improve Microsoft Copilot readiness, and mature their overall Data Security Posture.
