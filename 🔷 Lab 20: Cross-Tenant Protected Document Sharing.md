# 🔷 Lab 20: Cross-Tenant Protected Document Sharing

> ## 🤝 Secure B2B Collaboration with Microsoft Purview Information Protection and Microsoft Entra External Identities

---

# 🎯 Executive Summary

Organizations increasingly collaborate with external partners, vendors, consultants, legal firms, auditors, and customers. Traditional file sharing methods often expose sensitive information to unauthorized access, data leakage, excessive permissions, and governance gaps.

Microsoft Purview Information Protection combined with Microsoft Entra B2B Collaboration enables organizations to securely share protected content across tenants while maintaining ownership and enforcing security policies.

Through Cross-Tenant Protected Document Sharing, organizations can:

✅ Securely Share Sensitive Documents

✅ Maintain Persistent Encryption

✅ Control External Access

✅ Restrict Downloading

✅ Prevent Unauthorized Sharing

✅ Revoke Access Instantly

✅ Audit External User Activities

✅ Maintain Compliance Requirements

✅ Enable Secure Multi-Organization Collaboration

This lab demonstrates how to securely share sensitivity-labeled and encrypted documents between two Microsoft 365 tenants while preserving Microsoft Purview protection and Rights Management controls.

By completing this lab, you will gain practical experience implementing enterprise-grade B2B collaboration scenarios commonly required in financial services, healthcare, legal, government, consulting, and multinational organizations.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Entra B2B Collaboration

✅ Understand Cross-Tenant Access Settings

✅ Understand Protected Document Sharing

✅ Configure External Identity Access

✅ Configure Microsoft Purview Rights Protection

✅ Share Protected Documents Across Tenants

✅ Validate External User Access

✅ Restrict Unauthorized Document Actions

✅ Audit Collaboration Activities

✅ Revoke Access to Shared Documents

✅ Support Zero Trust Collaboration

✅ Improve Microsoft Copilot Data Governance

---

# 🏢 Business Scenario

Contoso Financial Services is working on a strategic acquisition project with an external legal advisory firm.

The project requires sharing:

| Content Type | Protection Requirement |
|--------------|-----------------------|
| Contracts | Encrypted |
| M&A Documents | View Only |
| Executive Reports | Do Not Forward |
| Financial Models | Restricted Access |
| Legal Analysis | Tenant-Specific Access |

Security leadership requires:

✅ Secure External Collaboration

✅ Protection Beyond Organizational Boundaries

✅ Full Auditing

✅ Access Revocation Capability

✅ Controlled Sharing

As the Information Security Administrator, your responsibility is to establish a secure cross-tenant collaboration model without sacrificing governance or compliance.

---

# 🏗️ Cross-Tenant Protection Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Contoso Tenant]

--> B[Microsoft Purview Sensitivity Label]

--> C[Azure Rights Management]

--> D[Protected Document]

D --> E[Microsoft Entra B2B]

E --> F[Partner Tenant]

F --> G[External User]

G --> H[Restricted Access]

H --> I[Audit Logs]

I --> J[Compliance Reporting]
```

---

# 🔍 Understanding Cross-Tenant Protected Sharing

## What is Cross-Tenant Sharing?

Cross-Tenant Sharing allows users from separate Microsoft 365 tenants to access protected content using authenticated identities.

Example:

```text
Tenant A
  |
  | Protected File
  ↓
Tenant B User
```

The file remains encrypted while usage rights continue to be enforced.

---

# 📊 Protection Features

| Feature | Supported |
|----------|------------|
| Encryption | ✅ |
| Document Protection | ✅ |
| Rights Management | ✅ |
| View Only Access | ✅ |
| Do Not Forward | ✅ |
| Access Revocation | ✅ |
| Activity Logging | ✅ |
| Conditional Access Support | ✅ |

---

# 🛡️ Zero Trust B2B Collaboration Model

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[External User]

--> B[Identity Validation]

--> C[Conditional Access]

--> D[Rights Validation]

--> E[Protected Content]

--> F[Audit Monitoring]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Information Protection
- Microsoft Entra ID P1/P2
- Microsoft 365 E5 Compliance

---

## Required Tenants

### Tenant A

```text
Contoso Tenant
```

### Tenant B

```text
Partner Tenant
```

Examples:

```text
Legal Firm
Consulting Partner
Vendor Organization
```

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Information Protection Administrator | Required |
| Entra Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Microsoft Entra ID

✅ Microsoft 365 Groups

✅ SharePoint Online

✅ OneDrive for Business

✅ Azure Rights Management

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Configure B2B Collaboration |
| Task 2 | Configure Cross-Tenant Access Settings |
| Task 3 | Create Protected Document |
| Task 4 | Configure Rights Protection |
| Task 5 | Invite External User |
| Task 6 | Share Protected Content |
| Task 7 | Validate External Access |
| Task 8 | Test Rights Enforcement |
| Task 9 | Review Audit Activity |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Configure Microsoft Entra B2B Collaboration

---

Navigate:

```text
Microsoft Entra Admin Center

External Identities
 └── External Collaboration Settings
```

---

Enable:

✅ B2B Collaboration

✅ Guest Invitations

✅ External Access

---

## Expected Outcome

B2B collaboration enabled.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-B2BCollaboration.png
```

---

# 🛠️ Task 2 – Configure Cross-Tenant Access Settings

---

Navigate:

```text
Microsoft Entra Admin Center

External Identities
 └── Cross-Tenant Access
```

---

Add Partner Tenant.

---

Configure:

```text
Inbound Trust
Outbound Trust
```

---

Allow:

✅ B2B Collaboration

✅ User Access

---

## Expected Outcome

Cross-tenant trust established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-CrossTenantAccess.png
```

---

# 🛠️ Task 3 – Create Protected Document

---

Create document:

```text
M&A Strategy Report.docx
```

---

Apply Label:

```text
Highly Confidential
```

---

Enable:

```text
Encryption
```

---

## Expected Outcome

Protected document ready for sharing.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ProtectedDocument.png
```

---

# 🛠️ Task 4 – Configure Rights Protection

---

Configure permissions:

```text
Read Only
```

---

Disable:

❌ Print

❌ Save As

❌ Copy

❌ Forward

---

Grant Access:

```text
PartnerUser@ExternalTenant.com
```

---

## Expected Outcome

Rights assigned successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-RightsConfiguration.png
```

---

# 🛠️ Task 5 – Invite External User

---

Navigate:

```text
Microsoft Entra Admin Center

Users
 └── New Guest User
```

---

Invite:

```text
PartnerUser@ExternalTenant.com
```

---

Accept invitation.

---

## Expected Outcome

External identity established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-GuestInvitation.png
```

---

# 🛠️ Task 6 – Share Protected Content

---

Upload document to:

```text
SharePoint Online
```

or

```text
OneDrive for Business
```

---

Share with:

```text
PartnerUser@ExternalTenant.com
```

---

Access Permissions:

```text
View Only
```

---

## Expected Outcome

Protected document shared.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-DocumentSharing.png
```

---

# 🛠️ Task 7 – Validate External Access

---

Sign in as:

```text
PartnerUser
```

---

Verify:

✅ Access Granted

✅ Content Viewable

✅ Document Opens Successfully

---

## Expected Outcome

External collaboration functional.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-ExternalAccess.png
```

---

# 🛠️ Task 8 – Test Rights Enforcement

---

Attempt:

❌ Print

❌ Download

❌ Copy

❌ Save As

❌ Forward

---

Expected Result:

```text
Blocked by Rights Management
```

---

## Expected Outcome

Protection enforced successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-RightsValidation.png
```

---

# 🛠️ Task 9 – Review Audit Activities

---

Navigate:

```text
Microsoft Purview

Audit
```

---

Review:

```text
Document Opened
Guest User Access
Sharing Activity
Policy Enforcement
```

---

## Expected Outcome

Cross-tenant activities logged.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-AuditLogs.png
```

---

# 🛠️ Task 10 – Create Findings Report

---

Document findings:

| Feature | Result |
|----------|--------|
| B2B Collaboration | Success |
| Cross-Tenant Access | Success |
| Protected Sharing | Success |
| Rights Enforcement | Success |
| Audit Logging | Success |

---

## Security Outcome

✅ Secure B2B Collaboration Enabled

✅ Sensitive Data Protected

✅ Rights Management Enforced

✅ Compliance Requirements Maintained

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

## Install Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser

Install-Module PnP.PowerShell -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes User.ReadWrite.All,Directory.Read.All
```

---

## View Existing Guest Users

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'"
```

---

## Create Guest User Invitation

```powershell
New-MgInvitation `
-InvitedUserEmailAddress "PartnerUser@partnertenant.com" `
-InviteRedirectUrl "https://myapplications.microsoft.com" `
-SendInvitationMessage
```

---

## View Cross-Tenant Settings

```powershell
Get-MgPolicyCrossTenantAccessPolicy
```

---

## Connect SharePoint

```powershell
Connect-PnPOnline `
-Url https://tenant-admin.sharepoint.com `
-Interactive
```

---

## View Sharing Sites

```powershell
Get-PnPTenantSite
```

---

## Export Guest User Inventory

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'" |
Export-Csv .\GuestUsers.csv `
-NoTypeInformation
```

---

## Export Site Inventory

```powershell
Get-PnPTenantSite |
Export-Csv .\CrossTenantSites.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-PnPOnline
```

---

# 📊 Protected Sharing Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Protected Document]

--> B[SharePoint Online]

--> C[Guest User]

--> D[Entra Authentication]

--> E[Rights Verification]

--> F[Protected Access]

--> G[Audit Logs]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Developer Tenants

Create both tenants within Microsoft Developer Program.

---

## ✅ Use Test Guest Accounts

Avoid creating multiple external accounts.

---

## ✅ Reuse Existing Documents

Use:

- Contracts
- Financial Reports
- HR Documents
- M&A Reports

from previous labs.

---

## ✅ Share Small Files

Reduce storage consumption.

---

## ✅ Leverage Existing Labels

Avoid creating additional classification models.

---

# 🔐 Security Best Practices

## Apply Least Privilege Access

Grant only required rights.

---

## Use View-Only Permissions

Default recommendation for external sharing.

---

## Restrict Guest Invitations

Use approved domains only.

---

## Review Audit Logs Regularly

Monitor external collaboration.

---

## Revoke Access When Projects End

Reduce long-term exposure.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| B2B Collaboration Enabled | ✅ |
| Cross-Tenant Trust Configured | ✅ |
| Protected Document Created | ✅ |
| Rights Assigned | ✅ |
| Guest User Invited | ✅ |
| Secure Sharing Validated | ✅ |
| Audit Logs Reviewed | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Microsoft Entra B2B Collaboration?
2. How does protected document sharing differ from normal sharing?
3. Why is Rights Management important for external users?
4. How does Microsoft Purview protect documents across tenants?
5. What risks are reduced through View-Only controls?
6. Why should audit logging be monitored during B2B projects?
7. How does secure external collaboration support Zero Trust?

---

# 📚 Further Learning Resources

## Microsoft Entra B2B Collaboration

```text
https://learn.microsoft.com/entra/external-id/what-is-b2b
```

---

## Cross-Tenant Access Settings

```text
https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview
```

---

## Microsoft Purview Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Rights Management

```text
https://learn.microsoft.com/azure/information-protection
```

---

## SharePoint External Sharing

```text
https://learn.microsoft.com/sharepoint/external-sharing-overview
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Cross-Tenant Collaboration Configured

✅ Protected Documents Shared Securely

✅ Rights Management Enforced

✅ Audit Logging Validated

✅ External Access Controlled

✅ B2B Governance Implemented

✅ Zero Trust Collaboration Achieved

✅ Ready for Lab 21 – Data Loss Prevention (DLP) Fundamentals

---

# 🎓 Key Takeaway

Cross-Tenant Protected Document Sharing enables organizations to collaborate securely with external partners while maintaining complete control over sensitive information. By combining Microsoft Entra B2B Collaboration, Microsoft Purview Information Protection, Azure Rights Management, and auditing capabilities, organizations can establish a secure external collaboration framework that supports business agility without compromising security, compliance, or governance.
