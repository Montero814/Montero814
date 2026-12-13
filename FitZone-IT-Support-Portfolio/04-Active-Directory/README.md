# Lab 04: Active Directory

[Back to main README](../README.md) | [Previous: Windows Server Administration](../03-Windows-Server-Administration/README.md) | [Next: DNS Configuration](../05-DNS-Configuration/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Create the directory structure and accounts for FitZone Gym: organizational units, a test user and a global security group.

## Environment

| Object | Detail |
| --- | --- |
| Domain | fitzone.local |
| OUs | FitZone Employees; IT Department (under FitZone Employees) |
| User | it.test (IT Test User), UPN it.test@fitzone.local |
| Group | IT Support (Global, Security) |
| Client joined | FZ-ADMIN-AM |

## Technologies Used

- Active Directory Domain Services
- Active Directory PowerShell module
- Remote Desktop

## Implementation

1. Created the **FitZone Employees** OU and the **IT Department** OU beneath it (Figure E4 and the paths in A6).
2. Created the user **it.test** and the **IT Support** global security group in the IT Department OU, then added the user to the group (Figure A6).
3. Verified membership with `Get-ADGroupMember` (Figure A7).
4. Joined **FZ-ADMIN-AM** to the domain and verified it (Figure A8).

## Configuration

```powershell
$Password = Read-Host "Enter a temporary password" -AsSecureString
New-ADUser -Name "IT Test User" -GivenName "IT" -Surname "Test" -SamAccountName "it.test" `
  -UserPrincipalName "it.test@fitzone.local" -Path "OU=IT Department,OU=FitZone Employees,DC=fitzone,DC=local" `
  -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
New-ADGroup -Name "IT Support" -SamAccountName "IT Support" -GroupScope Global -GroupCategory Security `
  -Path "OU=IT Department,OU=FitZone Employees,DC=fitzone,DC=local"
Add-ADGroupMember -Identity "IT Support" -Members "it.test"
Get-ADGroupMember -Identity "IT Support"
Get-CimInstance Win32_ComputerSystem | Select Name, Domain, PartOfDomain
```
The password is read as a secure string and is never written in the command.

## Troubleshooting

The test account was created with *change password at next logon*, which later blocked the first share sign-in with the message "password must be changed". Updating the account's password-change setting fixed it (see Lab 09).

## Actual Results

The OUs, user and group exist, **it.test** is a member of **IT Support**, and **FZ-ADMIN-AM** reports `PartOfDomain True` for fitzone.local.

## Screenshot Evidence

### Figure A5. FZ-DC01 verified as domain controller

![Figure A5: FZ-DC01 verified as domain controller](screenshots/A5-domain-controller-verification.png)

*`Get-ADUser` lists the accounts in the domain, including the test user **it.test**. `Get-ADDomainController` shows **FZ-DC01.fitzone.local**, forest and domain **fitzone.local**, IPv4 **172.16.0.5**, global catalog **True**, and the FSMO roles (SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster).*

### Figure A6. Creating the test user and IT Support group

![Figure A6: Creating the test user and IT Support group](screenshots/A6-create-test-user-and-security-group.png)

*PowerShell creates the user **it.test** in the **IT Department** OU under **FitZone Employees**, creates the global security group **IT Support** in the same OU, and adds the user to the group. The temporary password is entered as a masked secure string and is not visible.*

### Figure A7. it.test is a member of IT Support

![Figure A7: it.test is a member of IT Support](screenshots/A7-group-membership-it-support.png)

*`Get-ADGroup`-style output shows **IT Support** as a **Global** **Security** group in the IT Department OU. `Get-ADGroupMember -Identity "IT Support"` lists **it.test** (IT Test User) as a member.*

### Figure A8. FZ-ADMIN-AM joined to fitzone.local

![Figure A8: FZ-ADMIN-AM joined to fitzone.local](screenshots/A8-domain-join-verification.png)

*`Get-CimInstance Win32_ComputerSystem` on FZ-ADMIN-AM returns Domain **fitzone.local** and PartOfDomain **True**, confirming the join after the restart.*

### Figure E4. Organizational unit creation (earlier evidence)

![Figure E4: Organizational unit creation (earlier evidence)](screenshots/E4-organizational-unit-creation.png)

*PowerShell output for creating and listing the **FitZone Employees** OU. Carried over from the earlier version of the project document.*


## Skills Demonstrated

- Organizational units, user accounts and security groups
- Group membership management and verification
- Domain joining
