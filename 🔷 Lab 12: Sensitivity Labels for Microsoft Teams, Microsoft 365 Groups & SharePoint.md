# 🔷 Lab 12: Sensitivity Labels for Microsoft Teams, Microsoft 365 Groups & SharePoint

> ## 🏢 Extending Information Protection Beyond Documents to Collaboration Workspaces

---

# 🎯 Executive Summary

Organizations often focus on protecting individual files and emails while overlooking the collaboration environments where sensitive information is created, discussed, and shared.

Microsoft Purview Sensitivity Labels can be applied not only to documents and emails, but also to:

- Microsoft Teams
- Microsoft 365 Groups
- SharePoint Online Sites

When applied to containers, sensitivity labels enable administrators to govern:

✅ Privacy Settings

✅ External Sharing

✅ Guest Access

✅ Managed Device Access

✅ Conditional Access Integration

✅ Site Security Controls

✅ Team Collaboration Governance

✅ Microsoft Copilot Data Exposure

In this lab, you will configure container-based sensitivity labels and apply them to Microsoft Teams, Microsoft 365 Groups, and SharePoint Online sites. You will validate privacy settings, external sharing restrictions, and collaboration controls while establishing a secure foundation for enterprise collaboration.

By completing this lab, you will understand how Microsoft Purview extends data protection from individual files to enterprise collaboration environments.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Container-Based Sensitivity Labels

✅ Understand Team Classification

✅ Protect Microsoft Teams

✅ Protect Microsoft 365 Groups

✅ Protect SharePoint Sites

✅ Configure Privacy Settings

✅ Restrict External Sharing

✅ Control Guest Access

✅ Govern Collaboration Workspaces

✅ Secure Business Projects

✅ Reduce Data Exposure Risks

✅ Prepare Microsoft Copilot Governance Controls

---

# 🏢 Business Scenario

Contoso Financial Services manages several business initiatives involving sensitive information.

Examples include:

| Business Unit | Collaboration Requirement |
|--------------|--------------------------|
| HR Department | Internal Only |
| Finance Team | Restricted Access |
| M&A Project | Highly Confidential |
| Legal Team | External Sharing Blocked |
| Executive Board | Maximum Protection |

The organization currently allows unrestricted Teams and SharePoint site creation, increasing the risk of accidental exposure of sensitive information.

As the Information Security Administrator, you have been tasked with implementing sensitivity labels that automatically apply protection settings to Microsoft Teams, Microsoft 365 Groups, and SharePoint Online.

---

# 🏗️ Container Label Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Sensitivity Label]

--> B[Microsoft Teams]

--> C[Microsoft 365 Group]

--> D[SharePoint Site]

B --> E[Privacy Controls]

C --> F[Membership Controls]

D --> G[Sharing Controls]

E --> H[Protected Collaboration Workspace]

F --> H

G --> H

H --> I[Microsoft Copilot Governance]
```

---

# 🔍 Understanding Container Labels

## What are Container Labels?

Container labels are sensitivity labels applied directly to collaboration environments rather than individual files.

Supported Containers:

| Container | Supported |
|------------|-----------|
| Microsoft Teams | ✅ |
| Microsoft 365 Groups | ✅ |
| SharePoint Online Sites | ✅ |

---

## Container Controls

Sensitivity Labels can automatically enforce:

| Security Setting | Supported |
|------------------|-----------|
| Private Team | ✅ |
| Public Team | ✅ |
| Guest Access Restrictions | ✅ |
| External Sharing Restrictions | ✅ |
| Site Privacy Controls | ✅ |
| Managed Device Access | ✅ |

---

# 📊 Classification Model

This lab uses four workspace classifications:

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Public Workspace]

--> B[Internal Workspace]

--> C[Confidential Workspace]

--> D[Highly Confidential Workspace]
```

---

# 🔐 Recommended Workspace Controls

| Label | Privacy | External Sharing |
|---------|----------|----------------|
| Public | Public | Allowed |
| Internal | Private | Limited |
| Confidential | Private | Blocked |
| Highly Confidential | Private | Completely Disabled |

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Enable Container Labeling |
| Task 2 | Create Internal Collaboration Label |
| Task 3 | Create Confidential Collaboration Label |
| Task 4 | Configure Privacy Controls |
| Task 5 | Configure External Sharing Restrictions |
| Task 6 | Publish Container Labels |
| Task 7 | Create Protected Team |
| Task 8 | Create Protected Microsoft 365 Group |
| Task 9 | Validate SharePoint Controls |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Enable Container Labeling

---

## Step 1

Open:

```text
https://compliance.microsoft.com
```

---

## Step 2

Navigate:

```text
Information Protection
 └── Labels
```

---

## Step 3

Ensure licensing supports:

```text
Container Labels
Microsoft Teams Protection
Microsoft 365 Groups Protection
SharePoint Site Labeling
```

---

## Expected Outcome

Environment ready for container protection.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ContainerLabelingReady.png
```

---

# 🛠️ Task 2 – Create Internal Collaboration Label

---

Create Label:

```text
Internal Workspace
```

---

Settings:

| Setting | Value |
|----------|---------|
| Privacy | Private |
| Guest Access | Allowed |
| Sharing | Internal Users |

---

## Expected Outcome

Internal collaboration label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-InternalWorkspaceLabel.png
```

---

# 🛠️ Task 3 – Create Confidential Collaboration Label

---

Create Label:

```text
Confidential Workspace
```

---

Settings:

| Setting | Value |
|----------|--------|
| Privacy | Private |
| Guest Access | Disabled |
| External Sharing | Blocked |

---

## Expected Outcome

Confidential collaboration label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ConfidentialWorkspaceLabel.png
```

---

# 🛠️ Task 4 – Configure Privacy Settings

---

Within Label Configuration:

Enable:

```text
Private Team
Private Group
Private Site
```

---

Disable:

```text
Public Access
```

---

## Expected Outcome

Workspace privacy enforced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-PrivacySettings.png
```

---

# 🛠️ Task 5 – Configure External Sharing Restrictions

---

Configure:

```text
Block External Sharing
```

---

Apply to:

✅ Teams

✅ Groups

✅ SharePoint Sites

---

## Expected Outcome

External collaboration restricted.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-SharingControls.png
```

---

# 🛠️ Task 6 – Publish Labels

---

Navigate:

```text
Information Protection
 └── Label Policies
```

---

Publish:

```text
Internal Workspace
Confidential Workspace
```

---

Assign:

```text
All Users
```

---

## Expected Outcome

Container labels available.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-PolicyPublished.png
```

---

# 🛠️ Task 7 – Create Protected Microsoft Team

---

Open:

```text
Microsoft Teams
```

---

Create:

```text
Finance Team
```

---

Apply Label:

```text
Confidential Workspace
```

---

Verify:

```text
Private Team
Guest Access Disabled
```

---

## Expected Outcome

Protected Team created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-ProtectedTeam.png
```

---

# 🛠️ Task 8 – Create Protected Microsoft 365 Group

---

Create Group:

```text
Executive Leadership Group
```

---

Apply:

```text
Confidential Workspace
```

---

Verify:

```text
Private Membership
Restricted Collaboration
```

---

## Expected Outcome

Protected M365 Group created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ProtectedGroup.png
```

---

# 🛠️ Task 9 – Validate SharePoint Site Controls

---

Navigate:

```text
SharePoint Admin Center
```

---

Review:

```text
Associated Team Site
```

---

Verify:

✅ Sharing Restrictions

✅ Privacy Enforcement

✅ Guest Access Limitation

---

## Expected Outcome

SharePoint controls inherited from label.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-SharePointValidation.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document:

| Workspace | Label Applied |
|------------|--------------|
| Finance Team | Confidential Workspace |
| Leadership Group | Confidential Workspace |
| SharePoint Site | Confidential Workspace |

---

## Security Findings

✅ Private Access Enforced

✅ External Sharing Blocked

✅ Guest Access Restricted

✅ Collaboration Governance Implemented

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Container sensitivity labels are primarily configured through Microsoft Purview and Microsoft Entra Admin Center. PowerShell is widely used for validation, reporting, Teams administration, and SharePoint verification.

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

## Connect SharePoint Online

```powershell
Connect-PnPOnline `
-Url https://tenant-admin.sharepoint.com `
-Interactive
```

---

## Review Sensitivity Labels

```powershell
Get-Label
```

---

## View Microsoft 365 Groups

```powershell
Get-MgGroup
```

---

## View Teams

```powershell
Get-Team
```

---

## Export Team Inventory

```powershell
Get-Team |
Export-Csv .\TeamsInventory.csv -NoTypeInformation
```

---

## Export Microsoft 365 Groups

```powershell
Get-MgGroup |
Export-Csv .\M365Groups.csv -NoTypeInformation
```

---

## Export Site Collection Inventory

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

# 📊 Collaboration Governance Flow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Create Team / Group]

--> B[Apply Container Label]

--> C[Privacy Controls]

--> D[Sharing Controls]

--> E[Guest Access Controls]

--> F[Protected Collaboration Environment]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Developer Tenant

Avoid creating additional tenants.

---

## ✅ Reuse Existing Teams

Use lab workspaces throughout SC-401 labs.

---

## ✅ Create Small Test Groups

3–5 users are sufficient.

---

## ✅ Single SharePoint Test Site

Use a common lab site collection.

---

## ✅ Reuse Existing Labels

Extend Label Taxonomy from Labs 08–11.

---

# 🔐 Security Best Practices

## Use Private Teams by Default

Reduce accidental exposure.

---

## Restrict Guest Access

Allow only when justified.

---

## Apply Labels During Workspace Creation

Prevent governance gaps.

---

## Review Sharing Settings Quarterly

Monitor collaboration risks.

---

## Protect High-Risk Teams

Examples:

- HR
- Finance
- Legal
- M&A
- Executive Leadership

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Container Labels Created | ✅ |
| Teams Protection Configured | ✅ |
| Microsoft 365 Group Protection Enabled | ✅ |
| SharePoint Controls Enforced | ✅ |
| Privacy Controls Applied | ✅ |
| Guest Access Restricted | ✅ |
| External Sharing Blocked | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What are Container-Based Sensitivity Labels?
2. How do they differ from Document Labels?
3. Which Microsoft services support container labels?
4. Why should sensitive Teams be private?
5. What risks does guest access introduce?
6. How do workspace labels improve Microsoft Copilot governance?
7. Why is SharePoint inheritance important?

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

## SharePoint Online Security

```text
https://learn.microsoft.com/sharepoint/security-for-sharepoint-server
```

---

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## SC-401 Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Container Labels Configured

✅ Protected Microsoft Teams Created

✅ Protected Microsoft 365 Groups Configured

✅ SharePoint Security Controls Applied

✅ Privacy Governance Implemented

✅ External Sharing Controls Validated

✅ Collaboration Security Baseline Established

✅ Ready for Lab 13 – Container Labeling Advanced Governance Scenarios

---

# 🎓 Key Takeaway

Sensitivity Labels for Microsoft Teams, Microsoft 365 Groups, and SharePoint Online extend information protection beyond individual files and emails into entire collaboration environments. By governing privacy, sharing, membership, and guest access at the workspace level, organizations create secure collaboration zones that reduce data exposure, improve Microsoft Copilot readiness, and strengthen their Zero Trust data security architecture.
