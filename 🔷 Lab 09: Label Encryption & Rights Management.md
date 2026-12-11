# 🔷 Lab 09: Label Encryption & Rights Management

> ## 🔐 Protecting Sensitive Information with Microsoft Purview Sensitivity Label Encryption and Usage Rights

---

# 🎯 Executive Summary

Data classification is only the first step in a comprehensive information protection strategy. To truly secure sensitive data, organizations must apply persistent protection controls that remain attached to the content regardless of where it travels.

Microsoft Purview Information Protection leverages Azure Rights Management Service (Azure RMS) to provide encryption, access control, expiration policies, and usage restrictions directly through Sensitivity Labels.

Unlike traditional perimeter security controls, label-based encryption remains with the document or email even if it is:

- Downloaded
- Emailed externally
- Shared through cloud services
- Copied to another device

In this lab, you will configure encryption settings within Sensitivity Labels, assign user permissions, implement content expiration controls, and validate commonly used protection mechanisms such as:

- View Only
- Do Not Forward
- Restricted Access
- Expiring Access

By the end of this lab, you will understand how Microsoft Purview encryption supports Zero Trust Data Security, Data Loss Prevention (DLP), Insider Risk Management, Microsoft 365 Copilot governance, and enterprise compliance requirements.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Rights Management Service (RMS)

✅ Understand Encryption-Based Protection

✅ Configure Encryption on Sensitivity Labels

✅ Configure User Access Rights

✅ Restrict Content Modification

✅ Implement View-Only Protection

✅ Configure Do Not Forward Protection

✅ Configure Expiring Access

✅ Validate Protected Documents

✅ Validate Protected Emails

✅ Understand Persistent Data Protection

✅ Support Microsoft Copilot Secure Data Access

---

# 🏢 Business Scenario

Contoso Financial Services is expanding its Information Protection program.

While classification labels are now deployed, leadership requires stronger protection for highly sensitive business information.

Examples include:

| Data Type | Protection Requirement |
|------------|------------|
| Financial Reports | View Only |
| Executive Reports | Do Not Forward |
| HR Files | Internal Access Only |
| M&A Documents | Expiring Access |
| Legal Agreements | Encryption Required |

The organization has mandated that all sensitive content be protected regardless of where it travels.

As the Information Security Administrator, you have been tasked with implementing encryption-based controls using Microsoft Purview Sensitivity Labels.

---

# 🏗️ Rights Management Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Document or Email]

--> B[Sensitivity Label]

B --> C[Azure Rights Management]

C --> D[Encryption]

C --> E[User Rights]

C --> F[Content Expiry]

C --> G[Do Not Forward]

D --> H[Protected Content]

E --> H

F --> H

G --> H

H --> I[Persistent Protection]
```

---

# 🔍 Understanding Microsoft Rights Management (RMS)

## What is RMS?

Azure Rights Management Service (Azure RMS) is the protection engine behind Microsoft Purview Information Protection.

It provides:

✅ Encryption

✅ Authentication

✅ Authorization

✅ Content Tracking

✅ Usage Restrictions

✅ Persistent Protection

---

# 📊 Common Rights Management Controls

| Permission | Description |
|------------|-------------|
| View | Read Content |
| Edit | Modify Content |
| Save | Save Changes |
| Print | Print Content |
| Copy | Copy Data |
| Export | Export Information |
| Full Control | Complete Access |

---

# 🔒 Sensitivity Label Protection Hierarchy

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Public]

--> B[Internal]

--> C[Confidential]

--> D[Highly Confidential]

D --> E[Encryption]

E --> F[View Only]

E --> G[Do Not Forward]

E --> H[Expiry Controls]
```

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Existing Labels |
| Task 2 | Create View Only Label |
| Task 3 | Configure User Rights |
| Task 4 | Configure Document Expiry |
| Task 5 | Create Do Not Forward Label |
| Task 6 | Publish Updated Labels |
| Task 7 | Protect Documents |
| Task 8 | Protect Emails |
| Task 9 | Validate Rights Enforcement |
| Task 10 | Create Findings Report |

---

# 🛠️ Task 1 – Review Existing Labels

---

## Step 1

Open Microsoft Purview Portal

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

Review labels created during Lab 08:

```text
Public
Internal
Confidential
Highly Confidential
```

---

## Expected Outcome

Understanding of current classification framework.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ExistingLabels.png
```

---

# 🛠️ Task 2 – Create Encrypted Highly Confidential Label

---

## Step 1

Edit:

```text
Highly Confidential
```

or create:

```text
Highly Confidential Protected
```

---

## Step 2

Enable:

```text
Encrypt Files and Emails
```

---

## Step 3

Assign users:

```text
All Internal Users
```

---

## Expected Outcome

Encryption enabled successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-EncryptionEnabled.png
```

---

# 🛠️ Task 3 – Configure View Only Rights

---

Select permissions:

```text
Viewer
```

---

Enable:

✅ Read

Disable:

❌ Edit

❌ Save As

❌ Print

❌ Export

❌ Copy

---

## Expected Outcome

View-only access configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ViewOnlyRights.png
```

---

# 🛠️ Task 4 – Configure Content Expiry

---

Enable:

```text
Content Expires
```

---

Configure:

```text
30 Days
```

---

## Use Cases

- Contracts
- Vendor Agreements
- Temporary Projects

---

## Expected Outcome

Access automatically revoked after expiry date.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-ContentExpiry.png
```

---

# 🛠️ Task 5 – Create Do Not Forward Email Protection

---

Create new label:

```text
Confidential - Do Not Forward
```

---

Enable:

```text
Email Protection
```

---

Configure:

```text
Do Not Forward
```

---

## Expected Outcome

Recipients cannot:

- Forward
- Copy
- Export

Protected email content.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-DoNotForwardLabel.png
```

---

# 🛠️ Task 6 – Publish Protection Labels

---

Navigate:

```text
Information Protection
 └── Label Policies
```

---

Update:

```text
Corporate Label Policy
```

---

Add:

```text
Highly Confidential Protected

Confidential - Do Not Forward
```

---

Publish.

---

## Expected Outcome

Labels available in Microsoft Office apps.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-LabelPublishing.png
```

---

# 🛠️ Task 7 – Protect a Document

---

Create:

```text
BoardStrategy.docx
```

---

Apply:

```text
Highly Confidential Protected
```

---

Attempt:

✅ Open

❌ Copy

❌ Print

❌ Export

---

## Expected Outcome

Protection enforced successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-ProtectedDocument.png
```

---

# 🛠️ Task 8 – Protect an Email

---

Open Outlook.

Create email.

Apply:

```text
Confidential - Do Not Forward
```

---

Send to test user.

---

Confirm inability to:

- Forward
- Copy
- Print

---

## Expected Outcome

Do Not Forward control functioning.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ProtectedEmail.png
```

---

# 🛠️ Task 9 – Validate Rights Management

---

Test with:

```text
Authorized User
Unauthorized User
External User
```

---

Document observations.

| Action | Authorized | Unauthorized |
|----------|------------|--------------|
| Open | ✅ | ❌ |
| Copy | ❌ | ❌ |
| Print | ❌ | ❌ |
| Forward | ❌ | ❌ |

---

## Expected Outcome

Rights enforcement validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-RightsValidation.png
```

---

# 🛠️ Task 10 – Findings Report

---

Document findings.

| Control | Result |
|-----------|--------|
| RMS Encryption | Success |
| View Only | Success |
| Do Not Forward | Success |
| Expiry Control | Success |

---

## Expected Outcome

Protected content baseline established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Sensitivity Label encryption and RMS configurations are primarily managed through Microsoft Purview. PowerShell is commonly used for validation, policy review, inventory collection, and configuration verification.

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
-Scopes Directory.Read.All
```

---

## View Available Labels

```powershell
Get-Label
```

---

## Review Label Policies

```powershell
Get-LabelPolicy
```

---

## Review Label Configuration

```powershell
Get-Label |
Format-List Name,Guid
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

## Review RMS Templates

```powershell
Get-RMSTemplate
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Encryption Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Creates Content]

--> B[Apply Sensitivity Label]

--> C[Azure RMS Encryption]

--> D[Assign User Rights]

--> E[Protected Content]

--> F[Access Validation]

--> G[Secure Consumption]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Microsoft 365 Developer Tenant

Perform encryption testing without impacting production.

---

## ✅ Reuse Existing Labels

Extend Label Lab rather than creating new taxonomies.

---

## ✅ Use Small Test Files

No need for large datasets.

---

## ✅ Use Test Accounts

3–5 users sufficient.

---

## ✅ Reuse Existing Documents

Leverage documents created during:

- SIT Labs
- Content Explorer Labs
- Classification Labs

---

# 🔐 Security Best Practices

## Protect High-Impact Data First

Prioritize:

- Financial Data
- HR Records
- Executive Communications
- Legal Documents

---

## Apply Least Privilege

Grant minimum required permissions.

---

## Enable Expiry for Temporary Access

Reduces long-term risk exposure.

---

## Use Do Not Forward for Sensitive Email

Prevents accidental sharing.

---

## Integrate with DLP

Combine encryption with DLP policies.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| RMS Encryption Enabled | ✅ |
| User Rights Configured | ✅ |
| View Only Tested | ✅ |
| Do Not Forward Tested | ✅ |
| Expiry Policy Configured | ✅ |
| Protected Document Validated | ✅ |
| Protected Email Validated | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Azure Rights Management Service (RMS)?
2. How does encryption differ from classification?
3. What protection does "View Only" provide?
4. What happens when content expires?
5. What is the purpose of "Do Not Forward"?
6. Why is persistent protection important?
7. How do encryption labels support Microsoft Copilot governance?

---

# 📚 Further Learning Resources

## Microsoft Purview Encryption

```text
https://learn.microsoft.com/purview/encryption-sensitivity-labels
```

---

## Azure Rights Management

```text
https://learn.microsoft.com/azure/information-protection/what-is-azure-rms
```

---

## Microsoft Purview Sensitivity Labels

```text
https://learn.microsoft.com/purview/sensitivity-labels
```

---

## Microsoft Information Protection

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

✅ RMS Encryption Configured

✅ Protected Sensitivity Labels Created

✅ User Rights Assigned

✅ View Only Restrictions Verified

✅ Do Not Forward Protection Validated

✅ Expiration Controls Implemented

✅ Document Protection Tested

✅ Email Protection Tested

✅ Ready for Lab 10 – Auto-Labeling Policies

---

# 🎓 Key Takeaway

Sensitivity Label Encryption transforms classification into enforceable security controls. By leveraging Azure Rights Management Service (RMS), organizations can ensure that confidential information remains protected regardless of location, device, or sharing method. Encryption, user rights, expiration controls, and Do Not Forward capabilities form the foundation of persistent data security, making them critical building blocks for Zero Trust, Microsoft Copilot protection, DLP enforcement, and enterprise information governance.
