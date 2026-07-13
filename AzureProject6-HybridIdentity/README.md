\# Azure Project 6 — Hybrid Identity



\## Scenario

Company has on-premises Active Directory and 

is migrating to Azure — hybrid identity required.



\## What was built

\- On-premises: Windows Server 2025 AD DS (homelab.local)

\- Cloud: Microsoft Entra ID tenant

\- Azure AD Connect installed on DC01

\- On-prem users synced to Entra ID

\- Hybrid identity established between AD and Entra ID



\## Users synced

\- 12 ABC Corp users across HR, Finance, IT, Sales

\- Security groups synced to Entra ID

\- UPN format: username@homelab.local



\## Key concepts demonstrated

\- Directory synchronisation (AD → Entra ID)

\- Hybrid identity architecture

\- Cloud and on-prem identity coexistence

\- Azure AD Connect configuration

\- Identity management across environments



\## Architecture

On-premises AD (homelab.local)

&#x20;       ↓

Azure AD Connect (sync engine on DC01)

&#x20;       ↓

Microsoft Entra ID (cloud directory)

