\# Azure Project 1 — Enterprise Azure Infrastructure



\## Scenario

Company migrating on-premises infrastructure to Azure.



\## Architecture

\- Resource Group: RG-Homelab-Lab (Australia East)

\- Virtual Network: VNet-Homelab (10.0.0.0/16)

&#x20; - Default subnet: 10.0.0.0/24

\- DC01: Windows Server 2025 (10.0.0.10 static)

\- Client01: Windows 11 (domain joined)



\## Services configured



\### Compute

\- DC01: Windows Server 2025 — B2s (2 vCPU, 4GB)

\- Client01: Windows 11 — B2s (2 vCPU, 4GB)



\### Networking

\- VNet with subnet segmentation

\- NSG rules — VNet internal traffic allowed

\- Public IP for RDP access

\- Static private IP on DC01



\### Identity

\- Active Directory Domain Services (homelab.local)

\- 12 domain users across HR, Finance, IT, Sales

\- 7 security groups with AGDLP structure

\- 4 GPOs deployed (drives, USB, timeout, Control Panel)



\### Security

\- Microsoft Defender for Cloud enabled

\- NSG inbound rules configured

\- RBAC roles assigned:

&#x20; - Owner (Cloud Admin)

&#x20; - Virtual Machine Contributor (Helpdesk)

&#x20; - Reader (Read Only)



\### Monitoring

\- Azure Monitor metrics dashboard

\- CPU, Memory, Disk, Network tracked

\- Alert rule: CPU > 80% → email notification

\- Log Analytics Workspace: LAW-Homelab



\## Key commands used

\- New-ADOrganizationalUnit

\- New-ADUser (bulk via CSV)

\- New-ADGroup + Add-ADGroupMember

\- New-SmbShare + icacls

\- New-GPO + New-GPLink

