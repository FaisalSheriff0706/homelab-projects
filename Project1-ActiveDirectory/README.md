\# Project 1 — Windows Server 2022 Active Directory Lab



\## Environment

\- DC01: Windows Server 2022 — 4GB RAM, 2 vCPU, 60GB disk

\- Client01: Windows 11 Pro — 4GB RAM, 2 vCPU, 60GB disk

\- Ubuntu01: Ubuntu Server 24.04 — 2GB RAM, 1 vCPU, 20GB disk

\- Network: VirtualBox host-only adapter (192.168.56.0/24)

\- Domain: homelab.local



\## What was built



\### Active Directory Structure

\- Forest: homelab.local

\- OUs: IT, Sales, Management, Disabled Users

\- Users: 6 test users bulk-created via PowerShell from CSV

\- Groups: IT-Helpdesk, IT-Admins, Sales-Staff, All-Staff



\### Group Policy Objects

| GPO Name | Linked to | What it does |

|----------|-----------|-------------|

| IT-PasswordPolicy | IT OU | Min 10 char password |

| IT-UserPolicy | IT OU | Blocks Control Panel |

| IT-DriveMapping | IT OU | Maps H: drive for IT-Helpdesk group |

| IT-PrinterDeploy | IT OU | Deploys IT-Printer automatically |

| IT-Wallpaper | IT OU | Enforces corporate wallpaper |

| IT-LogonScript | IT OU | Runs batch + PS script at login |

| IT-SoftwareDeploy | IT OU | Installs 7-Zip via MSI |

| IT-EnableRDP | IT OU | Enables RDP on all IT computers |

| BitLocker-Policy | Domain | Backs up recovery keys to AD |



\### PowerShell scripts used

\- Bulk user creation from CSV using New-ADUser

\- Password reset: Set-ADAccountPassword

\- Account unlock: Unlock-ADAccount

\- Group management: Add-ADGroupMember

\- User queries: Get-ADUser, Search-ADAccount



\### Key tasks completed

\- Account lockout investigation using Event Viewer (Event ID 4740)

\- BitLocker enable + recovery key retrieval from AD

\- Delegation of Control for helpdesk staff

\- AD Recycle Bin enable + deleted user restore

\- RDP from DC01 to Client01

\- DNS troubleshooting with nslookup and ipconfig



\## Key commands reference

```powershell

\# Bulk create users from CSV

Import-Csv "C:\\users.csv" | ForEach-Object {

&#x20;   New-ADUser -Name "$($\_.FirstName) $($\_.LastName)" `

&#x20;       -SamAccountName $\_.Username `

&#x20;       -UserPrincipalName "$($\_.Username)@homelab.local" `

&#x20;       -Path "OU=$($\_.OU),DC=homelab,DC=local" `

&#x20;       -AccountPassword (ConvertTo-SecureString $\_.Password -AsPlainText -Force) `

&#x20;       -Enabled $true

}



\# Find all locked accounts

Search-ADAccount -LockedOut | Select Name, SamAccountName



\# Unlock account

Unlock-ADAccount -Identity jsmith



\# Reset password

Set-ADAccountPassword -Identity jsmith -Reset `

\-NewPassword (ConvertTo-SecureString "NewP@ss123" -AsPlainText -Force)

```

## ABC Corporation Enterprise Scenario

Simulated a 150-employee company with 4 departments.

### OU Structure
- ABC → Users (HR, Finance, IT, Sales)
- ABC → Computers
- ABC → Servers  
- ABC → Groups

### Users created: 12 across all departments
### Security groups: HR-Staff, Finance-Staff, 
IT-Staff, Sales-Staff, IT-Admins, Managers, All-Staff

### Shared folders with NTFS permissions
- \\DC01\HR — HR-Staff only
- \\DC01\Finance — Finance-Staff only
- \\DC01\IT — IT-Staff only
- \\DC01\Sales — Sales-Staff only

### Group Policy Objects deployed
- ABC-DisableUSB — blocks USB storage for all staff
- ABC-ScreenTimeout — 10 min lock for all staff
- ABC-DriveMappings — H/F/I/S drives by department
- Restrict-ControlPanel-NonIT — blocks HR/Finance/Sales
- Fine-Grained Password Policy — 14 char for IT-Admins
