# 🔷 Lab 33: Event-Based Retention Management

> ## 📅 Automating Information Retention Based on Employee Termination and Contract End Events with Microsoft Purview

---

# 🎯 Executive Summary

Traditional retention policies are often based on creation dates, modification dates, or label assignment dates. However, many regulatory and business requirements require records to be retained based on business events rather than document age.

Examples include:

- Employee Termination
- Contract Expiration
- Vendor Offboarding
- Project Closure
- Customer Account Closure
- Litigation Resolution
- Asset Retirement
- Regulatory Filing Completion

Microsoft Purview Event-Based Retention enables organizations to retain content until a specific business event occurs and then begin the retention period.

This approach ensures retention is aligned with actual business processes rather than arbitrary dates.

In this lab, you will configure Event-Based Retention using Microsoft Purview Records Management, create retention labels tied to employee termination and contract end events, trigger retention events, and validate lifecycle governance workflows.

This lab introduces advanced information governance capabilities frequently used in HR, Legal, Compliance, Financial Services, Healthcare, Government, and Enterprise Records Management programs.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Event-Based Retention

✅ Understand Business-Driven Retention Models

✅ Create Event-Based Retention Labels

✅ Configure Event Types

✅ Create Employee Termination Events

✅ Create Contract End Events

✅ Trigger Retention Periods

✅ Review Event Processing

✅ Understand Regulatory Lifecycle Requirements

✅ Support Records Governance Programs

✅ Improve Compliance Readiness

✅ Implement Advanced Information Lifecycle Controls

---

# 🏢 Business Scenario

Contoso Financial Services manages thousands of employees and hundreds of vendor contracts.

Regulatory advisors have identified retention requirements such as:

| Record Type | Retention Requirement |
|-------------|----------------------|
| Employee Personnel Files | 7 Years After Termination |
| Employee Performance Records | 5 Years After Departure |
| Vendor Agreements | 7 Years After Contract End |
| Customer Contracts | 7 Years After Expiration |
| Compliance Certifications | 5 Years After Expiry |
| Legal Agreements | 10 Years After Termination |

The Compliance Office requires retention periods to begin only after specific business events occur.

As the Records Management Administrator, you are responsible for implementing Microsoft Purview Event-Based Retention.

---

# 🏗️ Event-Based Retention Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Business Record]

--> B[Retention Label]

B --> C[Event-Based Retention]

C --> D[Employee Termination Event]

C --> E[Contract End Event]

D --> F[Retention Clock Starts]

E --> F

F --> G[Retention Period]

G --> H[Disposition Review]

H --> I[Final Disposition]
```

---

# 🔍 Understanding Event-Based Retention

## What is Event-Based Retention?

Unlike standard retention policies that begin immediately when content is created, Event-Based Retention delays the start of the retention period until a predefined business event occurs.

### Example

```text
Employee Hired
       ↓
Personnel Records Created
       ↓
Employee Leaves Company
       ↓
Termination Event Triggered
       ↓
7-Year Retention Starts
```

---

# 📊 Traditional vs Event-Based Retention

| Feature | Standard Retention | Event-Based Retention |
|----------|-----------------|------------------|
| Starts on Creation | ✅ | ❌ |
| Starts on Event | ❌ | ✅ |
| HR Use Cases | Limited | Excellent |
| Legal Use Cases | Limited | Excellent |
| Contract Lifecycle | Limited | Excellent |
| Regulatory Tracking | Good | Excellent |

---

# 🛡️ Event Processing Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Retention Label Assigned]

--> B[Event Awaiting Trigger]

--> C[Business Event Created]

--> D[Event Matched]

--> E[Retention Timer Starts]

--> F[Retention Period Completes]

--> G[Disposition Review]

--> H[Final Action]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Records Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Information Governance

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| Records Management Administrator | Required |
| Records Reviewer | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Records Management

✅ Data Lifecycle Management

✅ SharePoint Online

✅ OneDrive

✅ Exchange Online

✅ Audit Logging

---

## Recommended Previous Labs

✅ Lab 29 – Retention Labels

✅ Lab 30 – Retention Policies

✅ Lab 31 – Records Management

✅ Lab 32 – Disposition Reviews

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Event-Based Retention Concepts |
| Task 2 | Create Employee Termination Event Type |
| Task 3 | Create Contract End Event Type |
| Task 4 | Create Employee Retention Label |
| Task 5 | Create Contract Retention Label |
| Task 6 | Publish Event-Based Labels |
| Task 7 | Apply Labels to Records |
| Task 8 | Create Retention Events |
| Task 9 | Review Event Processing |
| Task 10 | Create Governance Findings Report |

---

# 🛠️ Task 1 – Review Event-Based Retention

Navigate:

```text
Microsoft Purview

Records Management
 └── Events
```

---

Review:

✅ Event Types

✅ Event Lifecycle

✅ Trigger Mechanisms

✅ Event Processing

---

## Expected Outcome

Understanding of event-driven retention established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-EventManagement.png
```

---

# 🛠️ Task 2 – Create Employee Termination Event Type

Navigate:

```text
Records Management
 └── Event Types
```

---

Create Event Type:

```text
Employee Termination
```

---

Description:

```text
Triggers retention for former employee records.
```

---

## Expected Outcome

Termination event created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-TerminationEvent.png
```

---

# 🛠️ Task 3 – Create Contract End Event Type

Create Event Type:

```text
Contract End Date
```

---

Description:

```text
Triggers retention for expired contracts.
```

---

## Expected Outcome

Contract event configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ContractEvent.png
```

---

# 🛠️ Task 4 – Create Employee Records Label

Create Label:

```text
Employee Records Retention
```

---

Configure:

```text
Retain Content

7 Years After Event
```

---

Event:

```text
Employee Termination
```

---

## Expected Outcome

Employee retention label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-EmployeeRetentionLabel.png
```

---

# 🛠️ Task 5 – Create Contract Retention Label

Create Label:

```text
Contract Retention Label
```

---

Configure:

```text
7 Years After Event
```

---

Event:

```text
Contract End Date
```

---

## Expected Outcome

Contract retention label created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-ContractRetentionLabel.png
```

---

# 🛠️ Task 6 – Publish Event-Based Labels

Create Policy:

```text
Event-Based Records Policy
```

---

Publish To:

✅ SharePoint

✅ OneDrive

✅ Exchange

---

## Expected Outcome

Labels available for assignment.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-PolicyPublished.png
```

---

# 🛠️ Task 7 – Apply Labels to Records

Label Documents:

```text
EmployeeFile.docx

TerminationReview.pdf

VendorContract.pdf

CustomerAgreement.docx
```

---

Assign:

| File | Label |
|--------|--------|
| EmployeeFile.docx | Employee Records Retention |
| VendorContract.pdf | Contract Retention Label |

---

## Expected Outcome

Records waiting for business events.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-LabelsApplied.png
```

---

# 🛠️ Task 8 – Create Retention Events

Navigate:

```text
Records Management
 └── Events
```

---

Create Event:

```text
Employee Termination
```

---

Asset ID:

```text
EMP001
```

---

Create Another Event:

```text
Contract End Date
```

---

Asset ID:

```text
CON001
```

---

## Expected Outcome

Retention clock starts.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-EventsTriggered.png
```

---

# 🛠️ Task 9 – Review Event Processing

Review:

```text
Event Status

Retention Processing

Retention Start Date

Asset Matching
```

---

Verify:

✅ Event Processed

✅ Content Matched

✅ Retention Triggered

---

## Expected Outcome

Event lifecycle validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-EventProcessing.png
```

---

# 🛠️ Task 10 – Create Governance Findings Report

Document:

| Event Type | Status |
|-----------|---------|
| Employee Termination | Processed |
| Contract End Date | Processed |
| Retention Started | Yes |
| Governance Verified | Yes |

---

## Governance Outcome

✅ Event-Based Retention Operational

✅ Employee Lifecycle Governance Enabled

✅ Contract Lifecycle Governance Enabled

✅ Compliance Controls Improved

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Event-Based Retention is primarily managed through Microsoft Purview Records Management and Compliance PowerShell.

## Install Exchange Online Module

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Compliance Session

```powershell
Connect-IPPSSession
```

---

## View Existing Compliance Labels

```powershell
Get-ComplianceTag
```

---

## Review Retention Policies

```powershell
Get-RetentionCompliancePolicy
```

---

## Review Retention Rules

```powershell
Get-RetentionComplianceRule
```

---

## Export Retention Labels

```powershell
Get-ComplianceTag |
Export-Csv .\EventBasedLabels.csv `
-NoTypeInformation
```

---

## Export Retention Policies

```powershell
Get-RetentionCompliancePolicy |
Export-Csv .\EventRetentionPolicies.csv `
-NoTypeInformation
```

---

## Review Label Configurations

```powershell
Get-ComplianceTag |
Format-Table Name,RetentionDuration
```

---

## Disconnect Session

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Event-Based Retention Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Record Created]

--> B[Event-Based Label Applied]

--> C[Waiting For Event]

--> D[Employee Termination]

--> E[Contract Expiration]

D --> F[Retention Starts]

E --> F

F --> G[Retention Complete]

G --> H[Disposition Review]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Records

Use employee and contract records from previous labs.

---

## ✅ Use Sample Asset IDs

Avoid creating large datasets.

---

## ✅ Pilot Event Types First

Validate functionality before expanding.

---

## ✅ Use Existing SharePoint Libraries

Reuse prior governance environments.

---

## ✅ Single Developer Tenant

Perform all Records Management labs in one environment.

---

# 🔐 Security Best Practices

## Standardize Event Naming

Use consistent event definitions.

---

## Align Events With Business Processes

Work closely with HR and Legal teams.

---

## Verify Asset IDs

Ensure events are linked correctly.

---

## Monitor Event Processing

Detect unmatched events quickly.

---

## Audit Retention Triggers

Maintain evidence for compliance audits.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Employee Event Type Created | ✅ |
| Contract Event Type Created | ✅ |
| Event-Based Labels Created | ✅ |
| Labels Published | ✅ |
| Records Labeled | ✅ |
| Events Triggered | ✅ |
| Event Processing Verified | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Event-Based Retention?
2. How does Event-Based Retention differ from standard retention?
3. Why are employee termination events important for records management?
4. Why should contract records be retained after expiration?
5. What role do Asset IDs play in event processing?
6. How does Event-Based Retention support compliance requirements?
7. What risks exist if retention begins before business events occur?

---

# 📚 Further Learning Resources

## Microsoft Purview Event-Based Retention

```text
https://learn.microsoft.com/purview/event-driven-retention
```

---

## Microsoft Purview Records Management

```text
https://learn.microsoft.com/purview/records-management
```

---

## Retention Labels

```text
https://learn.microsoft.com/purview/create-retention-labels
```

---

## Disposition Reviews

```text
https://learn.microsoft.com/purview/disposition
```

---

## Data Lifecycle Management

```text
https://learn.microsoft.com/purview/data-lifecycle-management
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Employee Termination Events Configured

✅ Contract End Events Configured

✅ Event-Based Retention Labels Created

✅ Event Lifecycle Validated

✅ Retention Triggering Verified

✅ Governance Controls Operational

✅ Compliance Readiness Improved

✅ Ready for Lab 34 – File Plan Manager & Advanced Records Classification

---

# 🎓 Key Takeaway

Event-Based Retention provides one of the most powerful information governance capabilities in Microsoft Purview by aligning retention schedules with real-world business events rather than document creation dates. Whether managing employee records, contracts, legal agreements, or regulatory documentation, Event-Based Retention ensures organizations meet compliance obligations while maintaining an accurate, business-driven information lifecycle management strategy.
