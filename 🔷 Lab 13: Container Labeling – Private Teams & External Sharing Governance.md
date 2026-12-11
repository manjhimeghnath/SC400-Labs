# 🔷 Lab 13: Container Labeling – Private Teams & External Sharing Governance

> ## 🔒 Securing Collaboration Workspaces Through Container-Based Sensitivity Labels in Microsoft Purview

---

# 🎯 Executive Summary

Modern organizations collaborate extensively using Microsoft Teams, SharePoint Online, and Microsoft 365 Groups. While document-level protection is important, it does not address the broader security risks that arise when entire collaboration environments are improperly configured.

Microsoft Purview Container Labeling extends sensitivity labels from files and emails to collaboration workspaces themselves. By applying sensitivity labels to Teams, Microsoft 365 Groups, and SharePoint Sites, security administrators can automatically enforce:

✅ Private Team Membership

✅ Guest Access Controls

✅ External Sharing Restrictions

✅ Site Privacy Enforcement

✅ Collaboration Governance

✅ Microsoft Copilot Data Access Boundaries

In this lab, you will build and deploy a container-based security model using Microsoft Purview Sensitivity Labels, create a highly secured private Microsoft Team, restrict external sharing, validate inherited SharePoint security settings, and establish a governance framework for sensitive business projects.

This lab introduces real-world workspace governance techniques commonly used by enterprise security architects, data governance teams, compliance officers, and Microsoft consulting professionals.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Container-Based Sensitivity Labels

✅ Understand Team Privacy Controls

✅ Create Private Teams using Sensitivity Labels

✅ Restrict External Sharing

✅ Restrict Guest Access

✅ Configure Microsoft 365 Group Governance

✅ Configure SharePoint Site Controls

✅ Understand Label Inheritance

✅ Govern High-Risk Workspaces

✅ Secure Sensitive Business Projects

✅ Improve Microsoft Copilot Data Governance

✅ Build Zero Trust Collaboration Environments

---

# 🏢 Business Scenario

Contoso Financial Services is launching a confidential merger and acquisition initiative.

Several concerns have been identified:

- Accidental guest invitations
- External data exposure
- Overly permissive SharePoint sharing
- Excessive access to highly sensitive content

The Executive Board has mandated that all merger-related workspaces operate under strict Zero Trust standards.

As the Information Security Administrator, you have been tasked with creating and enforcing a highly secure collaboration environment that:

✅ Uses Private Membership

✅ Restricts External Sharing

✅ Controls Guest Access

✅ Protects Associated SharePoint Sites

✅ Supports Future Microsoft Copilot Usage

---

# 🏗️ Container Label Security Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Sensitivity Label]

--> B[Microsoft Team]

--> C[Microsoft 365 Group]

--> D[SharePoint Site]

B --> E[Private Membership]

B --> F[Guest Access Restriction]

D --> G[External Sharing Restriction]

E --> H[Protected Workspace]

F --> H

G --> H

H --> I[Zero Trust Collaboration]

I --> J[Microsoft Copilot Data Governance]
```

---

# 🔍 Understanding Container Labeling

## What is Container Labeling?

Container Labeling applies sensitivity labels directly to collaborative workspaces rather than individual files.

Unlike document labels:

| Object | Protected By |
|----------|-------------|
| Word Document | File Label |
| Excel Workbook | File Label |
| Email | Message Label |
| Microsoft Team | Container Label |
| Microsoft 365 Group | Container Label |
| SharePoint Site | Container Label |

---

# 📊 Business Use Cases

| Workspace | Recommended Label |
|------------|-----------|
| HR Projects | Internal Workspace |
| Finance Team | Confidential Workspace |
| Executive Board | Highly Confidential Workspace |
| M&A Projects | Restricted Workspace |
| Legal Department | Confidential Workspace |

---

# 🛡️ Governance Model

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Public Team]

--> B[Internal Team]

--> C[Confidential Team]

--> D[Restricted Team]

D --> E[Private Membership]

D --> F[No Guest Access]

D --> G[No External Sharing]
```

---

# ✅ Lab Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft 365 E5 Compliance
- Microsoft 365 E5 Information Protection & Governance
- Microsoft 365 Developer Tenant

---

## Required Permissions

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Teams Administrator | Recommended |
| SharePoint Administrator | Recommended |

---

## Required Configurations

✅ Microsoft Teams Enabled

✅ Microsoft 365 Groups Enabled

✅ SharePoint Online Enabled

✅ Existing Sensitivity Labels Configured

✅ Container Labeling Enabled

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Existing Sensitivity Labels |
| Task 2 | Create Restricted Workspace Label |
| Task 3 | Configure Private Team Settings |
| Task 4 | Configure External Sharing Restrictions |
| Task 5 | Configure Guest Access Restrictions |
| Task 6 | Publish Container Label |
| Task 7 | Create Protected Team |
| Task 8 | Validate Microsoft 365 Group Controls |
| Task 9 | Validate SharePoint Controls |
| Task 10 | Create Governance Findings Report |

---

# 🛠️ Task 1 – Review Existing Container Labels

Navigate to:

```text
Microsoft Purview Portal
https://compliance.microsoft.com
```

---

Select:

```text
Information Protection
 └── Labels
```

---

Review:

```text
Internal Workspace
Confidential Workspace
```

---

## Expected Outcome

Baseline labels available.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ExistingContainerLabels.png
```

---

# 🛠️ Task 2 – Create Restricted Workspace Label

---

Create New Label:

```text
Restricted Workspace
```

---

Description:

```text
Used for highly sensitive collaboration environments.
```

---

Applicable To:

✅ Groups & Sites

---

## Expected Outcome

Restricted Workspace label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-RestrictedLabel.png
```

---

# 🛠️ Task 3 – Configure Private Team Settings

---

Within Label Configuration:

Select:

```text
Privacy = Private
```

---

Disable:

```text
Public Membership
```

---

## Expected Outcome

Private Team enforcement enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-PrivateSettings.png
```

---

# 🛠️ Task 4 – Configure External Sharing Restrictions

---

Navigate to Label Settings:

```text
External Sharing
```

---

Configure:

```text
External Sharing = Disabled
```

---

Apply to:

✅ Team

✅ Group

✅ SharePoint Site

---

## Expected Outcome

External collaboration blocked.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-SharingRestrictions.png
```

---

# 🛠️ Task 5 – Configure Guest Access Restrictions

---

Configure:

```text
Guest Access Disabled
```

---

Verify:

```text
Guests Cannot Be Added
```

---

## Expected Outcome

Guest users restricted.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-GuestRestrictions.png
```

---

# 🛠️ Task 6 – Publish Restricted Workspace Label

---

Navigate:

```text
Information Protection
 └── Label Policies
```

---

Update Policy:

```text
Workspace Protection Policy
```

---

Include:

```text
Restricted Workspace
```

---

Assign:

```text
All Administrators
```

---

Publish.

---

## Expected Outcome

Label available during Team creation.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-LabelPublished.png
```

---

# 🛠️ Task 7 – Create Protected Microsoft Team

---

Open:

```text
Microsoft Teams Admin Center
```

---

Create Team:

```text
M&A Project Team
```

---

Apply Label:

```text
Restricted Workspace
```

---

Verify:

✅ Private Team

✅ Guest Access Disabled

✅ External Sharing Disabled

---

## Expected Outcome

Protected Team operational.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-ProtectedTeam.png
```

---

# 🛠️ Task 8 – Validate Microsoft 365 Group Controls

---

Navigate:

```text
Microsoft Entra Admin Center
```

---

Review Group:

```text
M&A Project Team
```

---

Verify:

✅ Private Membership

✅ Restricted Access

✅ No Guest Membership

---

## Expected Outcome

Governance controls inherited.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-M365GroupValidation.png
```

---

# 🛠️ Task 9 – Validate SharePoint Site Security

---

Navigate:

```text
SharePoint Admin Center
```

---

Review Team Site.

Verify:

✅ Sharing Disabled

✅ Guest Invitations Blocked

✅ Inherited Container Label

---

## Expected Outcome

SharePoint site secured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-SharePointValidation.png
```

---

# 🛠️ Task 10 – Governance Findings Report

---

Document Findings:

| Control | Result |
|-----------|--------|
| Private Team | Success |
| Guest Access Restriction | Success |
| External Sharing Restriction | Success |
| M365 Group Protection | Success |
| SharePoint Governance | Success |

---

## Security Outcome

✅ Zero Trust Workspace Created

✅ High-Risk Collaboration Protected

✅ Unauthorized Sharing Prevented

✅ Governance Controls Applied

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Container Label creation is performed within Microsoft Purview. PowerShell is primarily used for validation, inventory collection, Teams administration, and SharePoint verification.

---

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module MicrosoftTeams -Scope CurrentUser

Install-Module PnP.PowerShell -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Group.Read.All,Directory.Read.All
```

---

## Connect Microsoft Teams

```powershell
Connect-MicrosoftTeams
```

---

## Connect SharePoint

```powershell
Connect-PnPOnline `
-Url https://tenant-admin.sharepoint.com `
-Interactive
```

---

## List Teams

```powershell
Get-Team
```

---

## View Team Settings

```powershell
Get-Team `
-DisplayName "M&A Project Team"
```

---

## List Microsoft 365 Groups

```powershell
Get-MgGroup
```

---

## Export Team Inventory

```powershell
Get-Team |
Export-Csv .\TeamsInventory.csv -NoTypeInformation
```

---

## Export Group Inventory

```powershell
Get-MgGroup |
Export-Csv .\M365Groups.csv -NoTypeInformation
```

---

## Export SharePoint Sites

```powershell
Get-PnPTenantSite |
Export-Csv .\SharePointSites.csv -NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MicrosoftTeams

Disconnect-MgGraph

Disconnect-PnPOnline
```

---

# 📊 Container Label Protection Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Create Workspace]

--> B[Apply Container Label]

--> C[Private Team]

--> D[Guest Restriction]

--> E[External Sharing Restriction]

--> F[Protected Team Site]

--> G[Secure Collaboration]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Teams

Use Team environments created in Lab 12.

---

## ✅ Use Developer Tenant

Avoid provisioning production environments.

---

## ✅ Maintain Single SharePoint Lab Site

Reduces administration overhead.

---

## ✅ Small Test Group Membership

3–5 users sufficient.

---

## ✅ Reuse Existing Labels

Extend label hierarchy created in previous labs.

---

# 🔐 Security Best Practices

## Use Private Teams by Default

Public Teams should be exception-based.

---

## Restrict External Sharing on Sensitive Projects

Especially for:

- Finance
- HR
- Executive Leadership
- M&A

---

## Disable Guest Access for Critical Projects

Reduces exposure risk.

---

## Review Workspace Labels Quarterly

Maintain governance effectiveness.

---

## Integrate with Conditional Access

Enhance workspace security.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Restricted Workspace Label Created | ✅ |
| Private Team Configured | ✅ |
| Guest Access Disabled | ✅ |
| External Sharing Disabled | ✅ |
| Microsoft 365 Group Protected | ✅ |
| SharePoint Site Secured | ✅ |
| Governance Controls Validated | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What is Container Labeling?
2. How does Container Labeling differ from File Labeling?
3. Why should sensitive projects use Private Teams?
4. What risks does external sharing create?
5. Why disable guest access for M&A projects?
6. How do container labels support Microsoft Copilot governance?
7. How does SharePoint inherit workspace controls?

---

# 📚 Further Learning Resources

## Microsoft Purview Container Labels

```text
https://learn.microsoft.com/purview/sensitivity-labels-teams-groups-sites
```

---

## Microsoft Teams Security

```text
https://learn.microsoft.com/microsoftteams/security-compliance-overview
```

---

## SharePoint Sharing Controls

```text
https://learn.microsoft.com/sharepoint/external-sharing-overview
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

✅ Container Label Created

✅ Private Team Enforced

✅ Guest Access Restricted

✅ External Sharing Disabled

✅ Microsoft 365 Group Protected

✅ SharePoint Site Secured

✅ Collaboration Governance Implemented

✅ Ready for Lab 14 – Label Analytics & Adoption Monitoring

---

# 🎓 Key Takeaway

Container Labeling elevates Microsoft Purview Information Protection from document-level security to workspace-level governance. By controlling privacy, guest access, external sharing, and collaboration settings through sensitivity labels, organizations can build secure collaboration zones aligned with Zero Trust principles while significantly reducing data exposure risks and improving Microsoft Copilot governance readiness.
