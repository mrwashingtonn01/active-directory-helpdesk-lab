
# Help Desk Ticket Documentation

## Overview

This document contains simulated IT support tickets completed within my Active Directory home lab. Each scenario demonstrates troubleshooting, resolution, and verification procedures relevant to enterprise IT support.

---

## Ticket #001 - Password Reset

**Category:** Account Management  
**User:** John Smith  
**Department:** IT  
**Status:** Resolved

### Reported Issue
The employee forgot their domain password and could not sign in to their workstation.

### Resolution
1. Opened Active Directory Users and Computers.
2. Located the employee's domain account.
3. Reset the account password.
4. Enabled the requirement to change the password at the next logon.

### Verification
Successfully signed in using the temporary password, completed the required password change, and verified the authenticated user using `whoami`.

---

## Ticket #002 - Account Lockout

**Category:** Authentication  
**User:** John Smith  
**Department:** IT  
**Status:** Resolved

### Reported Issue
The employee's account became locked after multiple unsuccessful login attempts.

### Troubleshooting and Resolution
1. Configured a domain account lockout threshold of five unsuccessful attempts.
2. Reproduced the account lockout on the Windows 11 workstation.
3. Located the affected account in Active Directory.
4. Confirmed the account was locked.
5. Unlocked the account through its account properties.

### Verification
The employee successfully authenticated after the account was unlocked.

---

## Ticket #003 - Disabled User Account

**Category:** Account Management  
**User:** John Smith  
**Department:** IT  
**Status:** Resolved

### Reported Issue
A disabled employee account was unable to authenticate to the domain.

### Troubleshooting and Resolution
1. Checked the employee account in Active Directory.
2. Verified the account status using PowerShell.
3. Confirmed that the account was disabled.
4. Re-enabled the employee account.

### Verification
Confirmed that authentication was restricted while the account was disabled and that access was restored after enabling the account.

[View account troubleshooting screenshots](lab-screenshots/02-helpdesk-tickets)

---

## Ticket #004 - Departmental Shared Folder Security

**Category:** Access Management  
**Department:** Human Resources  
**Status:** Resolved

### Request
Configure a secure departmental network share that allows authorized HR employees to access and modify files while restricting unauthorized employees.

### Resolution
1. Created a departmental shared folder.
2. Configured SMB share permissions.
3. Removed unnecessary access permissions.
4. Configured NTFS permissions.
5. Granted the HR security group appropriate access.
6. Retained administrative and system permissions.

### Verification

| Test User | Expected Result | Actual Result |
|---|---|---|
| John Smith - IT | Access denied | Access denied |
| Sarah Johnson - HR | Access granted | Access granted |
| Sarah Johnson - HR | File modification permitted | Successful |

![Successful File Modification](lab-screenshots/03-shared-folder-permissions/30-hr-file-modification-successful.png)

[View shared folder security screenshots](lab-screenshots/03-shared-folder-permissions)

---

## Ticket #005 - Automatic Network Drive Mapping

**Category:** Group Policy / Network Resources  
**Type:** Change Request  
**Department:** Human Resources  
**Status:** Completed

### Request
Provide HR employees with automatic access to their departmental network drive when signing in to a domain workstation.

### Resolution
1. Created a Group Policy Object.
2. Linked the GPO to the Human Resources organizational unit.
3. Configured drive mapping under User Configuration.
4. Assigned the HR network share to drive letter H:.
5. Refreshed Group Policy using `gpupdate /force`.

### Verification
- Confirmed the H: drive appeared for the HR employee.
- Confirmed the H: drive did not appear for the IT employee.

![Successful Network Drive Mapping](lab-screenshots/04-group-policy/32-gpo-hr-drive-mapping-successful.png)

![Unauthorized User Verification](lab-screenshots/04-group-policy/33-gpo-drive-mapping-unauthorized-user.png)

[View Group Policy screenshots](lab-screenshots/04-group-policy)

---

## Professional IT Support Practices

In a production environment, account and permission changes should follow organizational security policies, including:

- Verifying employee identities.
- Obtaining appropriate authorization.
- Applying the principle of least privilege.
- Protecting employee credentials.
- Verifying successful resolution.
- Documenting actions before closing tickets.
- Escalating issues outside the technician's authority.

## Conclusion

These simulated support scenarios provided practical experience in Active Directory administration, authentication troubleshooting, access management, Group Policy, and technical documentation.

[Return to Project Overview](README.md)
