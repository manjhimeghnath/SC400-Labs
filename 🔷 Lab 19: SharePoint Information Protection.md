# 🔷 Lab 19: SharePoint Information Protection

> ## 📂 Protecting SharePoint Online Content Through Label Inheritance and Secure Document Libraries

---

# 🎯 Executive Summary

Microsoft SharePoint Online serves as the central repository for enterprise content, making it one of the most critical locations for data protection and governance. While sensitivity labels applied to documents protect individual files, organizations must also ensure that SharePoint sites and document libraries inherit and enforce security controls consistently.

Microsoft Purview Information Protection enables organizations to:

✅ Apply Sensitivity Labels to SharePoint Sites

✅ Inherit Protection Across Workspaces

✅ Secure Document Libraries

✅ Restrict External Sharing

✅ Control Conditional Access

✅ Classify Content Automatically

✅ Improve Microsoft Copilot Data Governance

✅ Support Zero Trust Data Security

In this lab, you will configure SharePoint Information Protection controls, validate label inheritance, create protected document libraries, test access controls, and verify that site-level sensitivity settings are inherited throughout the SharePoint environment.

This lab introduces real-world governance practices used by security architects, compliance managers, Microsoft consultants, and information protection administrators.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand SharePoint Information Protection

✅ Understand Label Inheritance

✅ Apply Sensitivity Labels to SharePoint Sites

✅ Configure Protected Libraries

✅ Restrict External Sharing

✅ Configure Site-Level Governance

✅ Validate Inheritance Controls

✅ Understand Secure Collaboration Workspaces

✅ Protect Sensitive Business Content

✅ Improve Data Governance

✅ Support Microsoft Copilot Readiness

✅ Build Zero Trust SharePoint Controls

---

# 🏢 Business Scenario

Contoso Financial Services uses SharePoint Online to store the following sensitive information:

| Department | Data Stored |
|------------|-------------|
| Finance | Financial Reports |
| Human Resources | Employee Records |
| Legal | Contracts |
| Executive Leadership | Strategic Plans |
| Engineering | Source Code Documentation |

A recent security review identified:

- Inconsistent labeling
- Open document libraries
- External sharing risks
- Sensitive content accessible across multiple departments

As the Information Security Administrator, you are responsible for implementing SharePoint Information Protection controls that ensure inherited security settings and protected content repositories.

---

# 🏗️ SharePoint Protection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview Label]

--> B[SharePoint Site]

B --> C[Protected Library]

B --> D[Protected Folder]

B --> E[Protected Document]

C --> F[Label Inheritance]

D --> F

E --> F

F --> G[Access Control]

F --> H[External Sharing Control]

F --> I[Compliance Monitoring]

I --> J[Microsoft Copilot Governance]
```

---

# 🔍 Understanding Label Inheritance

## What is Label Inheritance?

Label inheritance ensures that security controls applied at higher levels extend downward into SharePoint resources.

### Example

```text
SharePoint Site
        ↓
Document Library
        ↓
Folder Structure
        ↓
Individual Documents
```

Protection settings automatically cascade through the content hierarchy.

---

# 📊 Benefits of Label Inheritance

| Benefit | Description |
|----------|-------------|
| Consistency | Standardized controls |
| Automation | Reduced manual effort |
| Governance | Stronger compliance |
| Protection | Reduced misconfiguration |
| Visibility | Better auditability |

---

# 🛡️ SharePoint Protection Hierarchy

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[SharePoint Site]

--> B[Protected Library]

--> C[Folders]

--> D[Documents]

D --> E[Encryption]

D --> F[DLP]

D --> G[Retention]

D --> H[Audit Logging]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Information Protection
- Microsoft 365 E5 Compliance
- Microsoft 365 Developer Tenant

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| SharePoint Administrator | Required |
| Compliance Administrator | Recommended |
| Information Protection Administrator | Recommended |

---

## Required Services

✅ SharePoint Online

✅ Microsoft Purview

✅ Sensitivity Labels

✅ Microsoft Entra ID

✅ Microsoft 365 Groups

---

## Required Labs Completed

✅ Labs 08–18

---

# 🛠️ Lab Tasks

| Task | Description |
|----------|-------------|
| Task 1 | Create Protected SharePoint Site |
| Task 2 | Apply Sensitivity Label |
| Task 3 | Configure Site Sharing Controls |
| Task 4 | Create Protected Document Library |
| Task 5 | Upload Classified Content |
| Task 6 | Validate Label Inheritance |
| Task 7 | Restrict External Sharing |
| Task 8 | Review Access Permissions |
| Task 9 | Analyze Protection Events |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Create Protected SharePoint Site

---

Navigate:

```text
SharePoint Admin Center
```

---

Create Site:

```text
Finance Protected Site
```

---

Template:

```text
Team Site
```

---

## Expected Outcome

New SharePoint site available.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ProtectedSite.png
```

---

# 🛠️ Task 2 – Apply Sensitivity Label

---

Navigate:

```text
Site Information
```

---

Apply Label:

```text
Confidential Workspace
```

or

```text
Highly Confidential Workspace
```

---

Verify:

✅ Label Assigned

✅ Privacy Updated

✅ External Sharing Adjusted

---

## Expected Outcome

Site protection activated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-SiteLabelApplied.png
```

---

# 🛠️ Task 3 – Configure Site Sharing Controls

---

Navigate:

```text
SharePoint Admin Center

Active Sites
 └── Site Settings
```

---

Configure:

```text
External Sharing = Disabled
```

---

Verify:

✅ Internal Users Only

---

## Expected Outcome

Site-level sharing restricted.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-SharingSettings.png
```

---

# 🛠️ Task 4 – Create Protected Library

---

Create Document Library:

```text
Financial Reports
```

---

Create Library:

```text
Executive Documents
```

---

Verify:

```text
Inherited Site Controls
```

---

## Expected Outcome

Protected repositories available.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ProtectedLibraries.png
```

---

# 🛠️ Task 5 – Upload Classified Documents

---

Upload:

```text
FinancialReport.docx

BoardStrategy.docx

Contract.docx

BudgetForecast.xlsx
```

---

Apply Labels:

```text
Confidential

Highly Confidential
```

---

## Expected Outcome

Protected content uploaded.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ClassifiedDocuments.png
```

---

# 🛠️ Task 6 – Validate Label Inheritance

---

Review:

```text
Site Settings
```

and

```text
Document Libraries
```

---

Verify:

✅ Privacy Inherited

✅ Sharing Controls Inherited

✅ Label Association Maintained

---

## Expected Outcome

Inheritance functioning properly.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-LabelInheritance.png
```

---

# 🛠️ Task 7 – Test External Sharing Restrictions

---

Attempt:

```text
Share with Gmail User
```

or

```text
External Account
```

---

Expected Result:

```text
Sharing Blocked
```

---

## Expected Outcome

External sharing protection validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-SharingRestriction.png
```

---

# 🛠️ Task 8 – Review Access Permissions

---

Navigate:

```text
Site Permissions
```

---

Review:

✅ Owners

✅ Members

✅ Visitors

---

Validate least privilege access.

---

## Expected Outcome

Access controls reviewed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-PermissionsReview.png
```

---

# 🛠️ Task 9 – Analyze Protection Events

---

Navigate:

```text
Microsoft Purview

Activity Explorer
```

---

Review:

```text
Label Changes
File Uploads
File Access
Sharing Attempts
```

---

## Expected Outcome

Protection activity visible.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-ActivityExplorer.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document:

### Site Assessment

✅ Site Labeled

✅ Libraries Protected

✅ Sharing Restricted

✅ Documents Classified

✅ Access Controlled

---

### Recommendations

✅ Expand Library Protection

✅ Enable Auto Labeling

✅ Integrate SharePoint DLP

✅ Monitor Activity Explorer

---

## Expected Outcome

Governance assessment completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Required Modules

```powershell
Install-Module PnP.PowerShell -Scope CurrentUser

Install-Module Microsoft.Graph -Scope CurrentUser
```

---

## Connect SharePoint Online

```powershell
Connect-PnPOnline `
-Url https://tenant-admin.sharepoint.com `
-Interactive
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Sites.Read.All,Group.Read.All
```

---

## List SharePoint Sites

```powershell
Get-PnPTenantSite
```

---

## Review Active Sites

```powershell
Get-PnPTenantSite |
Select Url,Title
```

---

## List Site Libraries

```powershell
Get-PnPList
```

---

## Review Site Permissions

```powershell
Get-PnPGroup
```

---

## Export Site Inventory

```powershell
Get-PnPTenantSite |
Export-Csv .\SharePointSites.csv `
-NoTypeInformation
```

---

## Export Library Inventory

```powershell
Get-PnPList |
Export-Csv .\Libraries.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-PnPOnline

Disconnect-MgGraph
```

---

# 📊 SharePoint Information Protection Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Sensitivity Label]

--> B[SharePoint Site]

--> C[Document Library]

--> D[Protected Content]

--> E[Inheritance]

--> F[Access Control]

--> G[Governance]

--> H[Microsoft Copilot Protection]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing SharePoint Sites

Avoid creating multiple site collections.

---

## ✅ Use Previous Lab Documents

Reuse:

- Contracts
- Financial Reports
- HR Files
- Source Code Documentation

---

## ✅ Single Developer Tenant

Perform all SharePoint labs in one environment.

---

## ✅ Minimize Storage Consumption

Use small sample datasets.

---

## ✅ Reuse Existing Labels

Avoid creating duplicate taxonomy structures.

---

# 🔐 Security Best Practices

## Apply Labels at Site Creation

Prevent governance gaps.

---

## Restrict External Sharing for Sensitive Sites

Especially:

- HR
- Finance
- Legal
- Executive Teams

---

## Validate Inheritance Frequently

Ensure policies remain consistent.

---

## Review Site Permissions Quarterly

Maintain least privilege controls.

---

## Monitor SharePoint Activity

Use Activity Explorer regularly.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| SharePoint Site Created | ✅ |
| Sensitivity Label Applied | ✅ |
| Library Protection Enabled | ✅ |
| Label Inheritance Validated | ✅ |
| External Sharing Disabled | ✅ |
| Permissions Reviewed | ✅ |
| Activity Logging Verified | ✅ |
| Findings Report Completed | ✅ |

---

# 🎯 Knowledge Check

1. What is SharePoint Information Protection?
2. What is label inheritance?
3. Why should document libraries be protected?
4. How does site labeling affect sharing settings?
5. Why are protected libraries important for compliance?
6. How does SharePoint Information Protection support Microsoft Copilot governance?
7. What risks exist if inheritance is not enforced?

---

# 📚 Further Learning Resources

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## SharePoint Online Security

```text
https://learn.microsoft.com/sharepoint/security-for-sharepoint-server
```

---

## SharePoint External Sharing

```text
https://learn.microsoft.com/sharepoint/external-sharing-overview
```

---

## Sensitivity Labels for Groups and Sites

```text
https://learn.microsoft.com/purview/sensitivity-labels-teams-groups-sites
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

✅ SharePoint Information Protection Implemented

✅ Sensitivity Labels Applied

✅ Protected Libraries Created

✅ Label Inheritance Validated

✅ External Sharing Restricted

✅ Permissions Reviewed

✅ Governance Controls Verified

✅ Ready for Lab 20 – Cross-Tenant Protected Document Sharing

---

# 🎓 Key Takeaway

SharePoint Online is one of the most critical repositories for enterprise information. By combining sensitivity labels, label inheritance, protected libraries, external sharing controls, and Microsoft Purview governance, organizations can ensure that sensitive information remains consistently protected throughout its lifecycle. These capabilities form a foundational component of Zero Trust Data Security and play a crucial role in Microsoft Copilot readiness, compliance, and enterprise information governance.
