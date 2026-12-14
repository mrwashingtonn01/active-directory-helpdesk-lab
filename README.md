
# Active Directory & Help Desk Home Lab

## Project Overview

This project demonstrates hands-on experience building and managing a simulated enterprise IT environment using Windows Server, Active Directory, and Windows 11.

The lab focuses on common Help Desk responsibilities, including user account management, authentication troubleshooting, network resource access, security permissions, and Group Policy administration.

## Technologies Used

- Windows Server 2022
- Windows 11
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Group Policy Management (GPMC)
- Domain Name System (DNS)
- PowerShell
- NTFS and SMB file sharing

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | org.example.test |
| Domain Controller VM | AD-LAB-DC02 |
| Client Workstation VM | AD-LAB-PC01 |
| Server IP Address | 192.168.56.10 |
| Client IP Address | 192.168.56.20 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.56.10 |
| Network Type | Host-only |

## Network Architecture

```mermaid
flowchart TD
    A["Windows Server 2022<br/>Domain Controller / DNS<br/>192.168.56.10"]
    B["VirtualBox Host-Only Network<br/>192.168.56.0/24"]
    C["Windows 11 Workstation<br/>192.168.56.20"]
    A --- B
    B --- C
```

## Phase 1: Active Directory Infrastructure

- Configured a Windows Server domain controller.
- Installed Active Directory Domain Services.
- Configured static IP addressing and DNS.
- Created organizational units for Human Resources, IT, Finance, and Sales.
- Created employee accounts and security groups.
- Joined a Windows 11 workstation to the domain.
- Verified domain authentication using employee accounts.

## Phase 2: Simulated Help Desk Tickets

| Scenario | Resolution |
|---|---|
| Password Reset | Reset an employee password and required a password change at the next login. |
| Account Lockout | Configured an account lockout policy, reproduced a lockout, and restored account access. |
| Disabled Account | Disabled an employee account, verified login restrictions, and restored access. |
| User Management | Created and organized employee accounts within departmental organizational units. |
| Group Management | Assigned employees to departmental security groups. |

## Phase 3: Shared Folder Security

Configured a departmental HR network share using share permissions and NTFS permissions.

- Restricted access to authorized HR employees.
- Removed unnecessary permissions.
- Configured security group-based access.
- Verified that an unauthorized IT employee was denied access.
- Verified that an authorized HR employee could access, create, and modify files.

This exercise demonstrated role-based access control and the principle of least privilege.

## Phase 4: Group Policy Administration

Created and configured a Group Policy Object to automatically map the HR shared folder as the H: drive.

- Linked the GPO to the Human Resources organizational unit.
- Configured automatic network drive mapping.
- Refreshed Group Policy using `gpupdate /force`.
- Verified successful drive mapping for an HR employee.
- Confirmed that the drive was not mapped for an IT employee.

## Commands Practiced

| Command | Purpose |
|---|---|
| ipconfig /all | Review network configuration |
| whoami | Verify the currently authenticated user |
| gpupdate /force | Refresh Group Policy |
| net accounts /domain | Verify domain account policies |
| Get-ADUser | Retrieve Active Directory user information |
| nltest | Verify domain controller discovery |

## Skills Demonstrated

- Active Directory administration
- User account troubleshooting
- Password reset and account recovery
- Security group management
- Windows Server administration
- Domain authentication
- Basic network and DNS configuration
- NTFS and share permissions
- Group Policy administration
- Network drive mapping
- Technical troubleshooting and documentation

## Project Outcome

Successfully built and tested a simulated corporate domain environment, gaining practical experience with common Help Desk and enterprise IT support responsibilities.

This project was completed in a virtual home lab for professional development and preparation for an entry-level IT Support or Help Desk role.
