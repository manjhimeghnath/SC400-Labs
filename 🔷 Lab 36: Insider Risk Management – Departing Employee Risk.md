# 🔷 Lab 36: Insider Risk Management – Departing Employee Risk

> ## 🚨 Detecting and Investigating Data Exfiltration Risks During Employee Offboarding Using Microsoft Purview Insider Risk Management

---

# 🎯 Executive Summary

Employee departures represent one of the highest-risk periods in an organization's security lifecycle. Whether voluntary resignations, retirements, contractor terminations, or workforce reductions, departing employees often retain access to sensitive business information until their final working day.

Industry investigations frequently reveal activities such as:

- Mass File Downloads
- Sensitive Document Access
- Cloud Storage Uploads
- USB Device Transfers
- Increased Sharing Activity
- Intellectual Property Collection
- Customer Data Export

Microsoft Purview Insider Risk Management provides specialized Departing Employee Risk policies that use HR signals, Microsoft 365 telemetry, Endpoint DLP events, and behavioral analytics to identify unusual activities before, during, and after employee departure events.

In this lab, you will configure a Departing Employee Risk policy, onboard employee resignation indicators, monitor risky activities, review alerts, investigate user behavior, and validate Insider Risk workflows.

This scenario closely reflects real-world Insider Threat programs implemented in banking, consulting, software development, pharmaceutical, healthcare, government, and technology organizations.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Departing Employee Risk Scenarios

✅ Configure Insider Risk Policies

✅ Understand Offboarding Monitoring

✅ Ingest Departure Indicators

✅ Monitor Exfiltration Behaviors

✅ Detect High-Risk Activities

✅ Review Risk Alerts

✅ Investigate Risk Timelines

✅ Analyze User Risk Scores

✅ Create Insider Risk Cases

✅ Apply Risk-Based Investigation Techniques

✅ Strengthen Insider Threat Programs

---

# 🏢 Business Scenario

Contoso Financial Services is preparing for a planned organizational restructuring.

HR provides notice that several employees will be leaving the organization over the next 30 days.

The Security Operations Center has identified common concerns:

| Activity | Risk |
|-----------|---------|
| Downloading Sensitive Files | High |
| USB Transfers | Critical |
| Cloud Uploads | Critical |
| Sharing Large Numbers of Files | High |
| Accessing Executive Data | Critical |
| Attempting to Circumvent DLP Controls | Critical |

The Chief Information Security Officer (CISO) requires a formal Insider Risk process to monitor departing employees and investigate suspicious activities prior to account deprovisioning.

As the Insider Risk Administrator, you are responsible for implementing Microsoft Purview Departing Employee Risk monitoring.

---

# 🏗️ Departing Employee Monitoring Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[HR Departure Signal]

--> B[Microsoft Purview Insider Risk]

B --> C[Risk Policy]

C --> D[Mass Downloads]

C --> E[USB Activity]

C --> F[Cloud Uploads]

C --> G[DLP Violations]

D --> H[Risk Scoring]

E --> H

F --> H

G --> H

H --> I[Alerts]

I --> J[Investigation]

J --> K[Case Management]
```

---

# 🔍 Understanding Departing Employee Risk

## What is a Departing Employee Risk Policy?

A Departing Employee policy focuses on users who are:

- Resigning
- Retiring
- Being Offboarded
- Completing Temporary Assignments
- Leaving Contractual Roles

The objective is to identify unusual activities occurring immediately before departure.

---

## Common Insider Risk Indicators

### Data Collection

```text
Mass Downloads
Large SharePoint Exports
OneDrive Synchronizations
```

### Data Transfer

```text
USB Transfers
Cloud Uploads
Email Sharing
```

### Security Violations

```text
DLP Overrides
Policy Bypass Attempts
Unauthorized Access
```

---

# 📊 Risk Indicator Categories

| Indicator | Risk Type |
|------------|-----------|
| Mass Download | Data Collection |
| USB Copy | Data Exfiltration |
| Browser Upload | External Transfer |
| Excessive Sharing | Collaboration Risk |
| DLP Violations | Security Policy Risk |
| Sensitive Site Access | Data Exposure |

---

# 🛡️ Departing Employee Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Employee Departure Registered]

--> B[Risk Monitoring Begins]

--> C[Risk Indicators Collected]

--> D[Risk Score Generated]

--> E[Alert Generated]

--> F[Investigation]

--> G[Case Created]

--> H[Mitigation Actions]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview Insider Risk Management
- Microsoft 365 E5 Compliance
- Microsoft Purview Compliance Suite

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Insider Risk Administrator | Required |
| Insider Risk Analyst | Recommended |
| Compliance Administrator | Recommended |
| HR Data Integrator | Optional |

---

## Required Services

✅ Microsoft Purview Insider Risk Management

✅ Microsoft Defender for Endpoint

✅ Endpoint DLP

✅ Microsoft Entra ID

✅ Activity Explorer

✅ Audit Logging

✅ Microsoft 365 Telemetry

---

## Recommended Previous Labs

✅ Lab 34 – Insider Risk Foundation

✅ Lab 35 – Data Theft Detection

✅ Lab 25 – Endpoint DLP Fundamentals

✅ Lab 28 – Endpoint DLP Investigation

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Insider Risk Templates |
| Task 2 | Configure Departure Indicators |
| Task 3 | Create Departing Employee Policy |
| Task 4 | Configure Risk Indicators |
| Task 5 | Register Test Departing Employee |
| Task 6 | Generate Risk Activities |
| Task 7 | Review Alerts |
| Task 8 | Investigate User Timeline |
| Task 9 | Create Insider Risk Case |
| Task 10 | Create Investigation Findings Report |

---

# 🛠️ Task 1 – Review Insider Risk Templates

Navigate:

```text
Microsoft Purview
 └── Insider Risk Management
      └── Policies
```

---

Review Template:

```text
Departing Employee
```

---

Review:

✅ Policy Scope

✅ Indicators

✅ Risk Thresholds

---

## Expected Outcome

Template requirements understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-PolicyTemplates.png
```

---

# 🛠️ Task 2 – Configure Departure Indicators

Navigate:

```text
Insider Risk Settings
 └── Indicators
```

---

Enable:

✅ HR Departure Indicator

✅ User Departure Tracking

✅ Elevated Monitoring Window

---

## Expected Outcome

Departure indicators configured.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-DepartureIndicators.png
```

---

# 🛠️ Task 3 – Create Departing Employee Policy

Create Policy:

```text
Departing Employee Monitoring Policy
```

---

Template:

```text
Departing Employee
```

---

Users:

```text
Pilot User Group
```

---

## Expected Outcome

Monitoring policy created.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-DeparturePolicy.png
```

---

# 🛠️ Task 4 – Configure Risk Indicators

Enable:

✅ Mass Downloads

✅ USB Transfers

✅ Browser Uploads

✅ Sensitive Information Access

✅ DLP Violations

✅ File Sharing Activities

---

Threshold:

```text
Medium Risk
```

---

## Expected Outcome

Indicators configured successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-RiskIndicators.png
```

---

# 🛠️ Task 5 – Register Test Departing Employee

Simulate:

```text
Employee Departure Date
```

---

Example:

```text
Jane.Doe@contoso.com

Departure Date:
30 Days From Today
```

---

## Expected Outcome

User entered monitoring scope.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-DepartureRegistration.png
```

---

# 🛠️ Task 6 – Generate Risk Activities

Perform:

✅ Download Multiple Files

✅ Access Sensitive Libraries

✅ Copy Files To USB

✅ Attempt Browser Uploads

✅ Trigger DLP Events

---

Files:

```text
ExecutiveStrategy.docx

FinancialReport.xlsx

CustomerData.csv

SourceCodeRepository.zip
```

---

## Expected Outcome

Risk signals generated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-ActivityGeneration.png
```

---

# 🛠️ Task 7 – Review Alerts

Navigate:

```text
Insider Risk Management
 └── Alerts
```

---

Review:

✅ Severity

✅ User

✅ Triggered Indicators

✅ Risk Score

✅ Activity Summary

---

## Expected Outcome

Risk alerts available.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-Alerts.png
```

---

# 🛠️ Task 8 – Investigate User Timeline

Review:

```text
Alert Timeline

Downloaded Files

USB Activity

Cloud Uploads

Policy Violations
```

---

Correlate:

✅ User Behavior

✅ Device Events

✅ DLP Events

✅ Endpoint Activities

---

## Expected Outcome

Timeline investigation completed.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-InvestigationTimeline.png
```

---

# 🛠️ Task 9 – Create Insider Risk Case

Create Case:

```text
Potential Data Exfiltration Before Departure
```

---

Document:

✅ User

✅ Indicators

✅ Risk Level

✅ Evidence

✅ Recommendation

---

## Expected Outcome

Case management validated.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-CaseManagement.png
```

---

# 🛠️ Task 10 – Create Investigation Findings Report

Document:

| Indicator | Result |
|-----------|---------|
| Mass Download | Detected |
| USB Activity | Detected |
| Cloud Upload | Detected |
| Alert Generated | Success |
| Case Created | Success |

---

## Security Outcome

✅ Offboarding Monitoring Operational

✅ Risk Activities Correlated

✅ Investigations Validated

✅ Insider Risk Coverage Improved

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Insider Risk Management is administered through Microsoft Purview. PowerShell is primarily used for user inventory validation, audit review, and endpoint evidence collection.

## Install Required Modules

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser

Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes User.Read.All,AuditLog.Read.All
```

---

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## Review Users

```powershell
Get-MgUser -All
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Export-Csv .\UserInventory.csv `
-NoTypeInformation
```

---

## Review Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## Review Endpoint Information

```powershell
Get-ComputerInfo
```

---

## Review Connected Devices

```powershell
Get-PnpDevice
```

---

## Export Endpoint Information

```powershell
Get-ComputerInfo |
Export-Csv .\EndpointEvidence.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Departing Employee Monitoring Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Departure Event]

--> B[Insider Risk Monitoring]

--> C[Risk Indicators]

--> D[Mass Downloads]

--> E[USB Copy]

--> F[Cloud Upload]

D --> G[Risk Score]

E --> G

F --> G

G --> H[Alert]

H --> I[Investigation]

I --> J[Case]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Use Existing Test Users

Create simulated departing employees.

---

## ✅ Reuse Existing Endpoint Environment

Leverage Endpoint DLP labs.

---

## ✅ Use Existing Test Files

Reuse:

- Financial Files
- PII Files
- PHI Files
- Contracts
- Executive Reports

---

## ✅ Simulate Activities Safely

Avoid production information.

---

## ✅ Pilot Before Production Rollout

Start with small user groups.

---

# 🔐 Security Best Practices

## Monitor High-Risk User Groups

Focus on:

- Departing Employees
- Contractors
- Privileged Users

---

## Correlate Indicators

Avoid decisions based on one event.

---

## Integrate DLP and Endpoint Signals

Increase detection accuracy.

---

## Protect User Privacy

Enforce role-based investigations.

---

## Review Alerts Daily

Maintain operational readiness.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Departure Policy Created | ✅ |
| Indicators Configured | ✅ |
| Monitoring Enabled | ✅ |
| Test Activities Generated | ✅ |
| Alerts Triggered | ✅ |
| Investigation Completed | ✅ |
| Case Created | ✅ |
| Findings Report Created | ✅ |

---

# 🎯 Knowledge Check

1. Why are departing employees considered a high-risk insider threat category?
2. What activities commonly indicate possible data theft during offboarding?
3. How do Insider Risk indicators differ from DLP violations?
4. Why should risk scores be reviewed before escalation?
5. How does Endpoint DLP contribute to Insider Risk detection?
6. Why is privacy protection important during investigations?
7. How can organizations improve offboarding security?

---

# 📚 Further Learning Resources

## Microsoft Purview Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Departing Employee Policies

```text
https://learn.microsoft.com/purview/insider-risk-management-policies
```

---

## Insider Risk Indicators

```text
https://learn.microsoft.com/purview/insider-risk-management-settings
```

---

## Endpoint DLP

```text
https://learn.microsoft.com/purview/endpoint-dlp-learn-about
```

---

## Activity Explorer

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

✅ Departing Employee Risk Policy Implemented

✅ Offboarding Monitoring Enabled

✅ Risk Indicators Configured

✅ Insider Risk Alerts Generated

✅ User Activity Investigated

✅ Case Management Validated

✅ Security Monitoring Improved

✅ Ready for Lab 37 – Priority User Monitoring & High-Risk Executive Protection

---

# 🎓 Key Takeaway

Departing Employee Risk Management is one of the most valuable Insider Risk scenarios available in Microsoft Purview. By combining HR departure signals, Endpoint DLP telemetry, DLP violations, sensitive data access patterns, and behavioral analytics, organizations can detect potential data exfiltration activities early, investigate effectively, and reduce the likelihood of sensitive business information leaving with departing personnel. This capability forms a critical component of modern Zero Trust Data Security and Insider Threat Management programs.
