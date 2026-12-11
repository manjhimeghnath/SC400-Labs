# 🔷 Lab 01: Microsoft Purview Environment Deployment

> ## 🚀 Building the Foundation for Enterprise Data Security with Microsoft Purview

---

# 🎯 Executive Summary

Microsoft Purview serves as the central platform for data security, information protection, compliance, governance, and risk management across Microsoft 365 environments.

In this foundational lab, you will deploy and validate a Microsoft Purview environment, verify licensing readiness, assign administrative roles using Role-Based Access Control (RBAC), and familiarize yourself with the Purview portal and its security capabilities.

Upon successful completion of this lab, you will possess the fundamental skills required to administer Microsoft Purview and prepare for advanced SC-401 activities such as Data Classification, Sensitivity Labels, DLP, Insider Risk Management, Information Governance, and AI Data Security.

---

# 🧠 Learning Objectives

By completing this lab, you will be able to:

✅ Access Microsoft Purview Portal

✅ Validate Microsoft 365 Licensing

✅ Understand Purview Security Architecture

✅ Configure RBAC Roles

✅ Assign Security & Compliance Administrators

✅ Verify Microsoft Entra Integration

✅ Navigate Information Protection Features

✅ Prepare Environment for Future Labs

---

# 🏢 Business Scenario

Contoso Financial Services is preparing for a company-wide rollout of Microsoft Purview to secure sensitive information, protect AI workloads, enforce compliance requirements, and implement a Zero Trust data security strategy.

As the Information Security Administrator, you have been tasked with:

- Deploying Microsoft Purview
- Validating licensing readiness
- Establishing administrative permissions
- Reviewing security and compliance controls
- Preparing the environment for future governance initiatives

---

# 🏗️ Purview Environment Architecture

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A[Microsoft 365 Tenant]
--> B[Microsoft Entra ID]

B --> C[Microsoft Purview Portal]

C --> D[Information Protection]
C --> E[Data Loss Prevention]
C --> F[Insider Risk Management]
C --> G[Audit]
C --> H[eDiscovery]
C --> I[Compliance Manager]
C --> J[Data Lifecycle Management]

D --> K[Exchange Online]
D --> L[SharePoint Online]
D --> M[OneDrive]
D --> N[Microsoft Teams]
```

---

# 🔍 Understanding the Components

## 🟦 Microsoft 365 Tenant

The Microsoft 365 Tenant acts as the security boundary for all Microsoft cloud workloads and identities.

Examples:

- Exchange Online
- SharePoint Online
- OneDrive
- Teams
- Entra ID

---

## 🟨 Microsoft Entra ID

Provides:

- Authentication
- Authorization
- Conditional Access
- Identity Governance

Microsoft Purview consumes user identities and groups directly from Entra ID.

---

## 🟩 Microsoft Purview

Microsoft Purview provides:

- Data Classification
- Sensitivity Labels
- Data Loss Prevention
- Records Management
- Insider Risk
- eDiscovery
- Audit
- AI Data Security

---

## 🟪 Role-Based Access Control (RBAC)

RBAC ensures administrators receive only necessary permissions.

Common Roles:

| Role | Purpose |
|--------|----------|
| Global Administrator | Full Access |
| Compliance Administrator | Compliance Management |
| Compliance Data Administrator | Compliance Operations |
| Information Protection Administrator | Labels and Classification |
| DLP Compliance Management | DLP Administration |
| Insider Risk Management Admin | Insider Risk |
| Organization Management | Full Purview Access |

---

# ✅ Prerequisites

## Licensing

One of the following licenses:

- Microsoft 365 E5
- Microsoft 365 E5 Compliance
- Microsoft 365 E5 Information Protection
- Microsoft 365 E5 Insider Risk
- Microsoft 365 Developer Tenant

---

## Required Accounts

| Account | Permission |
|----------|-----------|
| Global Administrator | Required |
| Security Administrator | Recommended |
| Compliance Administrator | Required |

---

## Required Software

- Microsoft Edge
- PowerShell 7.x
- Microsoft Graph PowerShell
- Exchange Online PowerShell Module

---

# 📋 Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Verify Licensing |
| Task 2 | Access Purview Portal |
| Task 3 | Review Available Solutions |
| Task 4 | Configure RBAC |
| Task 5 | Validate Roles |
| Task 6 | Verify Purview Readiness |
| Task 7 | Baseline Documentation |

---

# 🛠️ Task 1 – Verify Microsoft 365 Licensing

---

## Step 1

Login to:

```text
https://admin.microsoft.com
```

---

## Step 2

Navigate to:

```text
Billing
 └── Licenses
```

---

## Step 3

Verify active licenses.

Examples:

- Microsoft 365 E5
- E5 Compliance
- E5 Security

---

## Expected Outcome

You should see active license assignments.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-License-Verification.png
```

---

# 🛠️ Task 2 – Access Microsoft Purview Portal

---

## Step 1

Browse to:

```text
https://compliance.microsoft.com
```

---

## Step 2

Review:

- Solutions
- Reports
- Roles & Scopes
- Data Classification
- Insider Risk
- DLP

---

## Expected Outcome

Microsoft Purview Home Dashboard appears.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-Purview-Home.png
```

---

# 🛠️ Task 3 – Explore Purview Solutions

Navigate through:

```text
Data Security
 ├── Information Protection
 ├── Data Loss Prevention
 ├── Insider Risk
 ├── Audit
 ├── eDiscovery
 └── Data Lifecycle
```

---

## Expected Outcome

Administrator becomes familiar with available Purview workloads.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-Purview-Solutions.png
```

---

# 🛠️ Task 4 – Configure Compliance Roles

---

## Step 1

Navigate:

```text
Settings
 └── Roles and Scopes
```

---

## Step 2

Open:

```text
Role Groups
```

---

## Step 3

Review:

- Compliance Administrator
- Organization Management
- Information Protection Administrator

---

## Step 4

Assign your administrative account.

---

## Expected Outcome

Administrative roles successfully assigned.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-RBAC-Configuration.png
```

---

# 🛠️ Task 5 – Validate Permissions

Logout.

Login again.

Verify access to:

✅ Information Protection

✅ DLP

✅ Insider Risk

✅ Audit

✅ Roles & Scopes

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-Role-Validation.png
```

---

# 🛠️ Task 6 – Verify Microsoft Entra Integration

Navigate:

```text
Microsoft Entra Admin Center
```

Confirm:

- Users
- Groups
- Licenses
- Security Groups

exist and synchronize properly.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-Entra-Validation.png
```

---

# 🛠️ Task 7 – Environment Readiness Review

Document:

| Component | Status |
|------------|---------|
| Tenant Active | ✅ |
| Purview Accessible | ✅ |
| E5 Licensing | ✅ |
| RBAC Configured | ✅ |
| Entra ID Functional | ✅ |

---

# 📊 Automation Section (PowerShell)

---

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph -Scopes User.Read.All,Directory.Read.All
```

---

## View Tenant Information

```powershell
Get-MgOrganization
```

---

## View Subscribed Licenses

```powershell
Get-MgSubscribedSku
```

---

## List Licensed Users

```powershell
Get-MgUser -All |
Select DisplayName,UserPrincipalName
```

---

## Connect to Exchange Online

```powershell
Connect-ExchangeOnline
```

---

## View Role Groups

```powershell
Get-RoleGroup
```

---

## Add User To Compliance Administrator

```powershell
Add-RoleGroupMember `
-Identity "Compliance Administrator" `
-Member admin@contoso.com
```

---

## Verify Role Membership

```powershell
Get-RoleGroupMember `
-Identity "Compliance Administrator"
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Microsoft 365 Developer Tenant

Provides free learning environment.

---

## ✅ Create Test Users Only

Avoid assigning licenses unnecessarily.

---

## ✅ Use Trial Licensing

Leverage:

- M365 E5 Trial
- Purview Trial

for labs.

---

## ✅ Reuse Same Tenant

Create all SC-401 labs in a single tenant.

---

## ✅ Remove Unused Licenses

Regularly reclaim test licenses.

---

# 🔐 Security Best Practices

### Principle of Least Privilege

Assign the minimum permission necessary.

---

### Use Role Groups

Never assign Global Administrator unless absolutely required.

---

### Enable MFA

Protect administrative accounts.

---

### Separate Admin Accounts

Use dedicated:

- User Account
- Administrator Account

---

### Regular Permission Reviews

Review role assignments monthly.

---

# ✅ Validation Checklist

| Validation Item | Status |
|-----------------|---------|
| Tenant Access Verified | ✅ |
| Purview Portal Accessible | ✅ |
| Licensing Confirmed | ✅ |
| RBAC Configured | ✅ |
| Roles Tested | ✅ |
| Entra Integration Verified | ✅ |

---

# 🎯 Knowledge Check

Answer the following:

1. What is Microsoft Purview?
2. What is RBAC?
3. Why should Global Administrator use be minimized?
4. Which role manages Data Loss Prevention?
5. What is the relationship between Entra ID and Purview?

---

# 📚 Further Learning Resources

## Microsoft Learn

Microsoft Purview Documentation

```text
https://learn.microsoft.com/purview
```

---

## Microsoft Entra Documentation

```text
https://learn.microsoft.com/entra
```

---

## Microsoft Compliance Documentation

```text
https://learn.microsoft.com/microsoft-365/compliance
```

---

## SC-401 Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Microsoft Purview Environment Deployed

✅ Licensing Validated

✅ RBAC Configured

✅ Compliance Roles Assigned

✅ Purview Navigation Completed

✅ Environment Ready for Lab 02 – Implement & Manage Data Classification

---

## 🎓 Key Takeaway

This lab establishes the foundational Microsoft Purview environment required for all future SC-401 activities. Proper licensing, role assignment, and understanding of the Purview portal are critical prerequisites before implementing classification, labeling, DLP, Insider Risk Management, retention, and AI data security controls.
