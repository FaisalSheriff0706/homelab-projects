# IT Infrastructure & Systems Administration Portfolio

Hands-on homelab projects demonstrating enterprise IT administration, 
Active Directory, Azure cloud infrastructure, and hybrid identity 
management — built to simulate real-world helpdesk and sysadmin scenarios.

## About
Self-directed lab environment simulating "ABC Corporation" — a fictional 
company with HR, Finance, IT, and Sales departments — built on both 
on-premises (Windows Server AD) and Azure cloud infrastructure to 
demonstrate hybrid enterprise IT skills.

## Projects

### 🖥️ [Lab 1 — Enterprise Active Directory](./Lab1-EnterpriseAD)
Built a full enterprise AD environment from scratch: OU structure, 
12 users across 4 departments, 7 security groups, NTFS-secured 
department shares, fine-grained password policy, and 4 GPOs 
(drive mapping, USB restriction, Control Panel lockdown, screen timeout).

**Skills:** Active Directory, Group Policy, PowerShell, NTFS permissions

### 🎫 [Lab 2 — Helpdesk Ticket Simulation](./Lab2-HelpdeskTickets)
10 realistic IT support tickets resolved end-to-end via ServiceNow, 
covering account lockouts, drive mapping issues, DNS failures, 
printer troubleshooting, shared folder permissions, onboarding, 
offboarding, and performance diagnostics.

**Skills:** Troubleshooting, ITSM/ServiceNow, root cause analysis, 
documentation

### ☁️ [Azure Project 1 — Cloud Infrastructure](./AzureProject1-Infrastructure)
Deployed and secured enterprise infrastructure on Azure: resource 
groups, VNet, NSG rules, Azure Monitor alerting, RBAC role 
assignments, and Microsoft Defender for Cloud.

**Skills:** Azure IaaS, networking, RBAC, cloud security monitoring

### 🔗 [Azure Project 6 — Hybrid Identity](./AzureProject6-HybridIdentity)
Connected on-premises Active Directory to Microsoft Entra ID using 
Entra Cloud Sync, establishing hybrid identity across on-prem and 
cloud environments for 12 synced users.

**Skills:** Entra ID, Cloud Sync, hybrid identity architecture

## Tech Stack
`Windows Server 2025` `Active Directory` `Group Policy` `PowerShell` 
`Microsoft Azure` `Microsoft Entra ID` `ServiceNow` `VirtualBox`
