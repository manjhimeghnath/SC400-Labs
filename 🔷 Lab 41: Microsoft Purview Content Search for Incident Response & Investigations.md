# 🔷 Lab 41: Microsoft Purview Content Search for Incident Response & Investigations

> ## 🔎 Discovering, Collecting, and Preserving Evidence Across Microsoft 365 for Security Investigations and Incident Response

---

# 🎯 Executive Summary

When a security incident, insider threat, regulatory inquiry, legal request, or compliance investigation occurs, organizations must rapidly locate and analyze relevant information across Microsoft 365.

Potential evidence may exist across:

✅ Exchange Online Mailboxes

✅ Microsoft Teams Messages

✅ SharePoint Online Sites

✅ OneDrive for Business

✅ Microsoft 365 Groups

✅ Attachments and Documents

✅ Regulatory Records

✅ Insider Risk Investigations

Microsoft Purview Content Search provides a centralized investigation capability that allows security teams, compliance administrators, legal departments, incident responders, and auditors to locate information across an organization's Microsoft 365 estate.

Content Search serves as a foundational capability for:

- Incident Response
- Insider Risk Investigations
- Security Operations
- Data Breach Investigations
- Regulatory Audits
- eDiscovery Investigations
- Legal Hold Operations
- Forensic Analysis

In this lab, you will create Content Searches, investigate security incidents, locate evidence across workloads, validate search scopes, export search results, and build a professional investigation workflow.

This lab closely mirrors real-world investigations performed by SOC teams, compliance investigators, legal teams, digital forensics analysts, and cybersecurity auditors.

---

# 🧠 Learning Objectives

After completing this lab, you will be able to:

✅ Understand Microsoft Purview Content Search

✅ Configure Investigation Searches

✅ Search Exchange Mailboxes

✅ Search Teams Communications

✅ Search SharePoint Documents

✅ Search OneDrive Content

✅ Build Search Conditions

✅ Export Search Results

✅ Support Incident Response

✅ Support Compliance Investigations

✅ Support Insider Risk Cases

✅ Develop Digital Investigation Skills

---

# 🏢 Business Scenario

Contoso Financial Services receives an alert indicating that a departing employee may have accessed sensitive financial information before resigning.

Evidence may exist in:

- Exchange Email
- Teams Conversations
- OneDrive Files
- SharePoint Libraries
- Attachments
- Compliance Records

The Incident Response Team requires the ability to quickly locate and preserve potentially relevant information.

The CISO requests an enterprise-wide investigation using Microsoft Purview Content Search.

As the Compliance Investigator, your responsibility is to search, identify, preserve, and document evidence associated with the investigation.

---

# 🏗️ Content Search Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Microsoft Purview Content Search]

--> B[Exchange Online]

--> C[Microsoft Teams]

--> D[SharePoint Online]

--> E[OneDrive]

B --> F[Search Results]

C --> F

D --> F

E --> F

F --> G[Investigation]

G --> H[Evidence Collection]

H --> I[Incident Response]
```

---

# 🔍 Understanding Content Search

## What is Content Search?

Microsoft Purview Content Search is an investigation capability that enables organizations to locate information stored across Microsoft 365 services.

Content Search can locate:

```text
Emails

Teams Messages

Documents

Attachments

Metadata

Conversations

Records

Files
```

---

# 📊 Common Investigation Scenarios

| Scenario | Content Search Usage |
|-----------|-------------|
| Insider Risk | User Communications |
| Data Theft | File Activity Investigation |
| Regulatory Audit | Records Discovery |
| Security Incident | Evidence Collection |
| HR Investigation | User Communications |
| Legal Matter | Case Discovery |

---

# 🛡️ Investigation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD

A[Investigation Request]

--> B[Content Search]

--> C[Evidence Identification]

--> D[Search Results]

--> E[Export Evidence]

--> F[Analysis]

--> G[Investigation Report]
```

---

# ✅ Prerequisites

## Licensing Requirements

One of the following:

- Microsoft 365 E5
- Microsoft Purview eDiscovery Standard
- Microsoft Purview eDiscovery Premium
- Microsoft Purview Compliance Suite

---

## Required Roles

| Role | Requirement |
|---------|------------|
| Global Administrator | Required |
| Compliance Administrator | Required |
| eDiscovery Manager | Recommended |
| Content Search Administrator | Recommended |
| Security Administrator | Recommended |

---

## Required Services

✅ Microsoft Purview

✅ Content Search

✅ Exchange Online

✅ Microsoft Teams

✅ SharePoint Online

✅ OneDrive for Business

✅ Audit Logging

✅ Microsoft Entra ID

---

## Recommended Previous Labs

✅ Lab 34 – Insider Risk Foundation

✅ Lab 38 – Communication Compliance Integration

✅ Lab 40 – Microsoft Purview Audit

---

# 🛠️ Lab Tasks

| Task | Description |
|---------|-------------|
| Task 1 | Review Content Search Capabilities |
| Task 2 | Create Investigation Search |
| Task 3 | Search Exchange Online |
| Task 4 | Search Teams Messages |
| Task 5 | Search SharePoint Documents |
| Task 6 | Search OneDrive Files |
| Task 7 | Review Search Results |
| Task 8 | Export Investigation Data |
| Task 9 | Build Investigation Evidence Timeline |
| Task 10 | Create Incident Response Report |

---

# 🛠️ Task 1 – Review Content Search Capabilities

Navigate:

```text
Microsoft Purview
 └── Content Search
```

---

Review:

✅ Search Locations

✅ Search Permissions

✅ Export Options

✅ Investigation Workflow

---

## Expected Outcome

Content Search environment understood.

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-ContentSearchOverview.png
```

---

# 🛠️ Task 2 – Create Investigation Search

Navigate:

```text
Content Search
 └── New Search
```

---

Name:

```text
Departing Employee Investigation
```

---

Description:

```text
Investigation of sensitive information access and communications.
```

---

## Expected Outcome

Search created successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-SearchCreation.png
```

---

# 🛠️ Task 3 – Search Exchange Online

Select Location:

```text
Exchange Mailboxes
```

---

Query Examples:

```text
financial report

confidential

customer data
```

---

## Expected Outcome

Relevant mail content located.

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-ExchangeSearch.png
```

---

# 🛠️ Task 4 – Search Teams Messages

Include:

```text
Teams Chats

Teams Channel Conversations
```

---

Keywords:

```text
download

transfer

confidential

sensitive
```

---

## Expected Outcome

Relevant communications identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-TeamsSearch.png
```

---

# 🛠️ Task 5 – Search SharePoint Documents

Select:

```text
Specific SharePoint Site
```

---

Search:

```text
Financial Documents

Customer Records

Contracts
```

---

## Expected Outcome

Documents discovered successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-SharePointSearch.png
```

---

# 🛠️ Task 6 – Search OneDrive Files

Select:

```text
Target User OneDrive
```

---

Search:

```text
Downloads

Customer Data

Financial Records
```

---

## Expected Outcome

OneDrive evidence identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-06-OneDriveSearch.png
```

---

# 🛠️ Task 7 – Review Search Results

Review:

✅ Item Count

✅ User

✅ Locations

✅ Matching Keywords

✅ File Types

---

## Expected Outcome

Evidence identified.

---

# 📸 Screenshot Placeholder

```text
Screenshot-07-SearchResults.png
```

---

# 🛠️ Task 8 – Export Investigation Data

Select:

```text
Export Results
```

---

Export:

✅ Metadata

✅ Search Report

✅ Matching Items

---

## Expected Outcome

Evidence exported successfully.

---

# 📸 Screenshot Placeholder

```text
Screenshot-08-ExportResults.png
```

---

# 🛠️ Task 9 – Build Investigation Timeline

Document:

✅ Email Activity

✅ Teams Conversations

✅ File Access

✅ Search Evidence

✅ Related Audit Events

---

## Expected Outcome

Investigation chronology established.

---

# 📸 Screenshot Placeholder

```text
Screenshot-09-Timeline.png
```

---

# 🛠️ Task 10 – Create Incident Response Report

Document:

| Investigation Area | Result |
|-------------------|---------|
| Exchange Search | Completed |
| Teams Search | Completed |
| SharePoint Search | Completed |
| OneDrive Search | Completed |
| Evidence Export | Completed |

---

## Incident Outcome

✅ Evidence Preserved

✅ Investigation Completed

✅ Audit Readiness Improved

✅ Compliance Obligations Supported

---

# 📸 Screenshot Placeholder

```text
Screenshot-10-FindingsReport.png
```

---

# ⚙️ Automation Section (PowerShell)

> Content Search operations are primarily managed through Microsoft Purview Compliance Portal. PowerShell supports search validation, permissions review, and investigation preparation.

## Install Exchange Online Module

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## Review Compliance Role Groups

```powershell
Get-RoleGroup
```

---

## Review Search Permissions

```powershell
Get-ManagementRoleAssignment
```

---

## Verify Audit Logging

```powershell
Get-AdminAuditLogConfig
```

---

## Review Mailboxes

```powershell
Get-EXOMailbox
```

---

## Export Mailbox Inventory

```powershell
Get-EXOMailbox |
Export-Csv .\MailboxInventory.csv `
-NoTypeInformation
```

---

## Export Compliance Roles

```powershell
Get-RoleGroup |
Export-Csv .\ComplianceRoles.csv `
-NoTypeInformation
```

---

## Disconnect Session

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Content Search Investigation Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR

A[Security Incident]

--> B[Content Search]

--> C[Evidence Discovery]

--> D[Search Results]

--> E[Export Evidence]

--> F[Timeline Analysis]

--> G[Investigation Report]
```

---

# 💰 Cost Optimization Best Practices

## ✅ Reuse Existing Investigation Data

Leverage files and communications from earlier labs.

---

## ✅ Use Pilot Investigations

Search specific users before expanding scope.

---

## ✅ Target Keyword Searches

Reduce export volume.

---

## ✅ Use Existing Microsoft 365 Services

Avoid creating duplicate workloads.

---

## ✅ Single Developer Tenant

Perform all investigations within one lab environment.

---

# 🔐 Security Best Practices

## Apply Least Privilege

Restrict investigation permissions.

---

## Preserve Search Results

Maintain evidence integrity.

---

## Use Targeted Searches

Minimize unnecessary data exposure.

---

## Export Evidence Securely

Protect investigation artifacts.

---

## Correlate With Audit Logs

Strengthen investigation accuracy.

---

# ✅ Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Content Search Configured | ✅ |
| Investigation Search Created | ✅ |
| Exchange Search Completed | ✅ |
| Teams Search Completed | ✅ |
| SharePoint Search Completed | ✅ |
| OneDrive Search Completed | ✅ |
| Search Results Reviewed | ✅ |
| Evidence Exported | ✅ |
| Incident Response Report Created | ✅ |

---

# 🎯 Knowledge Check

1. What is Microsoft Purview Content Search?
2. Which Microsoft 365 workloads can be searched?
3. Why is Content Search critical during incident response?
4. How does Content Search support Insider Risk investigations?
5. Why should evidence exports be protected?
6. How can Content Search complement Audit logs?
7. What are the benefits of targeted search scopes?

---

# 📚 Further Learning Resources

## Microsoft Purview Content Search

```text
https://learn.microsoft.com/purview/ediscovery-content-search
```

---

## Microsoft Purview eDiscovery

```text
https://learn.microsoft.com/purview/ediscovery
```

---

## Microsoft Purview Audit

```text
https://learn.microsoft.com/purview/audit-solutions-overview
```

---

## Insider Risk Management

```text
https://learn.microsoft.com/purview/insider-risk-management
```

---

## Communication Compliance

```text
https://learn.microsoft.com/purview/communication-compliance
```

---

## SC-401 Certification Learning Path

```text
https://learn.microsoft.com/credentials/certifications/sc-401
```

---

# 🏁 Lab Completion

✅ Content Search Configured

✅ Exchange Investigation Completed

✅ Teams Investigation Completed

✅ SharePoint Investigation Completed

✅ OneDrive Investigation Completed

✅ Evidence Exported

✅ Investigation Timeline Built

✅ Incident Response Workflow Validated

✅ Ready for Lab 42 – eDiscovery (Standard) Case Management & Legal Investigation

---

# 🎓 Key Takeaway

Microsoft Purview Content Search is one of the most powerful investigation tools available within Microsoft 365. By enabling investigators to quickly locate communications, emails, files, and records across Exchange, Teams, SharePoint, and OneDrive, organizations can accelerate incident response, strengthen insider risk investigations, support legal and compliance obligations, and establish a defensible forensic process. Content Search forms the foundation for advanced eDiscovery, Insider Risk Management, Audit investigations, and enterprise compliance operations.
