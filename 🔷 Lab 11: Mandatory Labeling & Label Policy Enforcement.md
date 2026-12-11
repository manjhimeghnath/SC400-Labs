# 🔷 Lab 11: Mandatory Labeling & Label Policy Enforcement

> ## 🏷️ Enforcing Enterprise-Wide Data Classification Through Microsoft Purview Mandatory Labeling Policies

---

# 🎯 Executive Summary

One of the biggest challenges organizations face after deploying Sensitivity Labels is ensuring users consistently classify their content. Even with awareness programs and security training, users may forget or intentionally avoid applying appropriate labels.

Microsoft Purview Mandatory Labeling solves this challenge by enforcing data classification requirements directly within Microsoft Office applications including:

- Microsoft Word
- Microsoft Excel
- Microsoft PowerPoint
- Microsoft Outlook

Mandatory Labeling ensures users cannot save or send documents and emails without assigning an appropriate sensitivity label.

In this lab, you will configure Label Policies to require users to classify content, enforce mandatory labeling in Office applications, configure default labels, require justification for label downgrades, and validate end-user experiences.

By completing this lab, you will establish one of the most important capabilities required for Zero Trust Data Protection, Microsoft Copilot Data Governance, Information Protection, and enterprise compliance programs.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Mandatory Labeling

✅ Understand Label Policy Architecture

✅ Configure Label Publishing Policies

✅ Enforce Sensitivity Labels in Office Apps

✅ Configure Mandatory Labeling

✅ Set Default Sensitivity Labels

✅ Configure Label Downgrade Justification

✅ Validate Office Application Enforcement

✅ Test Outlook Labeling Controls

✅ Improve Data Classification Compliance

✅ Strengthen Microsoft Copilot Data Governance

✅ Support Regulatory Compliance Requirements

---

# 🏢 Business Scenario

Contoso Financial Services recently deployed a Sensitivity Label taxonomy:

| Label |
|---------|
| Public |
| Internal |
| Confidential |
| Highly Confidential |

However, security audits reveal that many users continue to create unlabeled content.

Leadership has identified:

- Unclassified Financial Reports
- Unlabeled Customer Information
- Sensitive Email Communications
- Documents Accessible by AI Services Without Classification

The Chief Information Security Officer (CISO) mandates that all content must be classified before being saved or shared.

As the Information Security Administrator, you must configure Mandatory Labeling and enforce classification across Microsoft Office applications.

---

# 🏗️ Mandatory Labeling Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[User Creates Content]

--> B[Microsoft Office Application]

B --> C[Label Policy]

C --> D[Mandatory Labeling]

D --> E[User Selects Label]

E --> F[Content Saved]

F --> G[Microsoft Purview]

G --> H[DLP]

G --> I[Encryption]

G --> J[Content Explorer]

G --> K[Microsoft Copilot Governance]
```

---

# 🔍 Understanding Mandatory Labeling

## What is Mandatory Labeling?

Mandatory Labeling is a Sensitivity Label Policy setting that requires users to classify content before:

- Saving Documents
- Sending Emails
- Sharing Files

Without classification:

```text
Save Operation = Blocked

Email Send = Blocked
```

until a valid sensitivity label is applied.

---

# 📊 Benefits of Mandatory Labeling

| Benefit | Description |
|----------|-------------|
| Consistent Classification | Every file classified |
| User Awareness | Improves security culture |
| DLP Readiness | Enables policy enforcement |
| Compliance | Meets governance requirements |
| Copilot Readiness | Improves AI data visibility |
| Reduced Human Error | Eliminates forgotten labels |

---

# 🛡️ Mandatory Labeling Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Create Document]

--> B[Attempt Save]

--> C[Label Applied?]

C -- No --> D[Prompt User]

D --> E[Select Label]

E --> F[Save Allowed]

C -- Yes --> F
```

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Existing Labels |
| Task 2 | Create Enterprise Label Policy |
| Task 3 | Enable Mandatory Labeling |
| Task 4 | Configure Default Labels |
| Task 5 | Configure Downgrade Justification |
| Task 6 | Publish Policy |
| Task 7 | Test Word Label Enforcement |
| Task 8 | Test Outlook Label Enforcement |
| Task 9 | Validate User Experience |
| Task 10 | Create Compliance Findings Report |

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

Verify labels exist:

```text
Public
Internal
Confidential
Highly Confidential
```

---

## Expected Outcome

Classification hierarchy verified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-LabelsReview.png
```

---

# 🛠️ Task 2 – Create Enterprise Label Policy

---

Navigate:

```text
Information Protection
 └── Label Policies
```

---

Create:

```text
Corporate Mandatory Labeling Policy
```

---

Select labels:

✅ Public

✅ Internal

✅ Confidential

✅ Highly Confidential

---

## Expected Outcome

Label policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-PolicyCreation.png
```

---

# 🛠️ Task 3 – Enable Mandatory Labeling

---

Within Label Policy:

Enable:

```text
Require users to apply a label to email and documents
```

---

Configuration:

```text
Mandatory Labeling = Enabled
```

---

## Expected Outcome

Label requirement activated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-MandatoryLabeling.png
```

---

# 🛠️ Task 4 – Configure Default Labels

---

Set Default Label:

```text
Internal
```

---

Applied to:

```text
Word
Excel
PowerPoint
Outlook
```

---

Benefits:

- Faster user adoption
- Reduced classification effort

---

## Expected Outcome

Default classification applied automatically.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-DefaultLabel.png
```

---

# 🛠️ Task 5 – Enable Label Downgrade Justification

---

Enable:

```text
Require users to provide justification
```

When:

```text
Label removed

OR

Label downgraded
```

---

Example:

```text
Highly Confidential
     ↓
Internal
```

Requires explanation.

---

## Expected Outcome

Label downgrades monitored.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-DowngradeJustification.png
```

---

# 🛠️ Task 6 – Publish Policy

---

Scope:

```text
All Users
```

---

Publish Policy.

---

Wait:

```text
1-24 Hours
```

for policy propagation.

---

## Expected Outcome

Policy distributed across Microsoft 365.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-PolicyPublished.png
```

---

# 🛠️ Task 7 – Test Word Label Enforcement

---

Open:

```text
Microsoft Word
```

---

Create:

```text
FinancialReport.docx
```

---

Attempt to save without label.

---

Expected Behavior:

```text
Label Required Prompt Appears
```

---

Apply:

```text
Confidential
```

---

Save file.

---

## Expected Outcome

Mandatory labeling enforced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-WordValidation.png
```

---

# 🛠️ Task 8 – Test Outlook Label Enforcement

---

Open:

```text
Microsoft Outlook
```

---

Create email.

---

Attempt to send without label.

---

Expected:

```text
Sensitivity Label Required
```

---

Apply:

```text
Internal
```

---

Send email.

---

## Expected Outcome

Email classification enforced.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-OutlookValidation.png
```

---

# 🛠️ Task 9 – Validate Downgrade Justification

---

Open protected document.

Change:

```text
Highly Confidential
```

to

```text
Internal
```

---

Expected:

```text
Justification Prompt
```

---

Provide reason.

---

Review audit logs.

---

## Expected Outcome

Classification downgrades tracked.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-JustificationPrompt.png
```

---

# 🛠️ Task 10 – Create Compliance Findings Report

---

Document findings.

| Feature | Status |
|----------|---------|
| Mandatory Labeling | Success |
| Default Label | Success |
| Downgrade Justification | Success |
| Word Enforcement | Success |
| Outlook Enforcement | Success |

---

## Expected Outcome

Compliance baseline established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> ⚠️ Mandatory Labeling Policy configuration is primarily performed through Microsoft Purview Compliance Portal. PowerShell is commonly used for validation, reporting, policy inventory, and administrative auditing.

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

## View Published Labels

```powershell
Get-Label
```

---

## View Label Policies

```powershell
Get-LabelPolicy
```

---

## Export Labels

```powershell
Get-Label |
Export-Csv .\LabelsInventory.csv -NoTypeInformation
```

---

## Export Label Policies

```powershell
Get-LabelPolicy |
Export-Csv .\LabelPolicyInventory.csv -NoTypeInformation
```

---

## Review Label Details

```powershell
Get-Label |
Format-List Name,DisplayName,Guid
```

---

## Review Policy Details

```powershell
Get-LabelPolicy |
Format-List Name,Guid
```

---

## Disconnect Sessions

```powershell
Disconnect-ExchangeOnline -Confirm:$false

Disconnect-MgGraph
```

---

# 📊 Mandatory Labeling Enforcement Process

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Document Created]

--> B[Label Policy Evaluation]

--> C{Label Assigned?}

C -- No --> D[Prompt User]

D --> E[Apply Label]

E --> F[Save Allowed]

C -- Yes --> F

F --> G[Protection Controls Applied]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Labels

Create policies using labels developed in Labs 08–10.

---

## ✅ Use Developer Tenant

Ideal environment for testing policy behavior.

---

## ✅ Reuse Existing Test Documents

No need to create new datasets.

---

## ✅ Use Small User Groups

3–5 users are sufficient for validation.

---

## ✅ Apply Policies to Test Users First

Validate before expanding scope.

---

# 🔐 Security Best Practices

## Apply Mandatory Labeling Organization-Wide

Ensure complete classification coverage.

---

## Require Justification for Downgrades

Support audit and compliance requirements.

---

## Establish Label Governance Committee

Standardize classification decisions.

---

## Review Classification Activity Regularly

Monitor adoption rates.

---

## Combine with Auto-Labeling

User-driven + Automated protection provides optimal coverage.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Label Policy Created | ✅ |
| Mandatory Labeling Enabled | ✅ |
| Default Label Configured | ✅ |
| Downgrade Justification Enabled | ✅ |
| Word Enforcement Tested | ✅ |
| Outlook Enforcement Tested | ✅ |
| Policy Published | ✅ |
| Findings Documented | ✅ |

---

# 🎯 Knowledge Check

1. What is Mandatory Labeling?
2. How does Mandatory Labeling improve security posture?
3. What business value does a default label provide?
4. Why require downgrade justification?
5. Which Office applications support Mandatory Labeling?
6. How does Mandatory Labeling improve Microsoft Copilot governance?
7. Why should Mandatory Labeling be combined with Auto-Labeling?

---

# 📚 Further Learning Resources

## Microsoft Purview Label Policies

```text
https://learn.microsoft.com/purview/create-sensitivity-labels
```

---

## Sensitivity Labels Documentation

```text
https://learn.microsoft.com/purview/sensitivity-labels
```

---

## Information Protection

```text
https://learn.microsoft.com/purview/information-protection
```

---

## Auto-Labeling Policies

```text
https://learn.microsoft.com/purview/apply-sensitivity-label-automatically
```

---

## Microsoft Learn SC-401

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Mandatory Labeling Configured

✅ Label Policies Published

✅ Default Labels Applied

✅ Downgrade Justification Enabled

✅ Office Application Enforcement Validated

✅ Outlook Protection Validated

✅ Compliance Controls Established

✅ Ready for Lab 12 – Sensitivity Labels for Microsoft Teams, SharePoint, and Microsoft 365 Groups

---

# 🎓 Key Takeaway

Mandatory Labeling transforms data classification from an optional user action into an enforced organizational control. By requiring sensitivity labels across Microsoft Office applications, organizations ensure consistent classification, improve security visibility, strengthen regulatory compliance, and establish a trustworthy foundation for DLP, Insider Risk Management, Microsoft Copilot governance, and Zero Trust Data Protection strategies.
