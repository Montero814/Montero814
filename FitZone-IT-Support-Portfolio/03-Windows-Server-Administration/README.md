# Lab 03: Windows Server Administration

[Back to main README](../README.md) | [Previous: Azure Virtual Machines & Networking](../02-Azure-Virtual-Machines-Networking/README.md) | [Next: Active Directory](../04-Active-Directory/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Administer the Windows Server 2022 domain controller FZ-DC01 and verify its role in the fitzone.local domain.

## Environment

| Item | Detail |
| --- | --- |
| Server | FZ-DC01 (FZ-DC01.fitzone.local), IPv4 172.16.0.5 |
| Operating system | Windows Server 2022 Datacenter Azure Edition |
| Domain and forest | fitzone.local |
| Roles | AD DS, DNS server, global catalog, FSMO roles (A5) |

## Technologies Used

- Windows Server 2022
- Active Directory Domain Services
- PowerShell (`Get-ADDomainController`, `Get-ADUser`)

## Implementation

1. Installed Active Directory Domain Services and created the **fitzone.local** domain.
2. Verified FZ-DC01 as the domain controller with `Get-ADDomainController` (Figure A5).
3. Listed domain accounts with `Get-ADUser` (Figure A5).

## Configuration

```powershell
Get-ADUser -Filter * | Select Name, SamAccountName
Get-ADDomainController
```

## Troubleshooting

No problems are documented for this lab.

## Actual Results

`Get-ADDomainController` reports FZ-DC01 as an enabled, writable domain controller and global catalog for fitzone.local, holding the four listed operations master roles.

## Screenshot Evidence

### Figure A4. FZ-DC01 Windows Server 2022 version

![Figure A4: FZ-DC01 Windows Server 2022 version](screenshots/A4-windows-server-2022-version-fz-dc01.png)

*`Get-ComputerInfo` on FZ-DC01 returns **Windows Server 2022 Datacenter Azure Edition**, build 20348.*

### Figure A5. FZ-DC01 verified as domain controller

![Figure A5: FZ-DC01 verified as domain controller](screenshots/A5-domain-controller-verification.png)

*`Get-ADUser` lists the accounts in the domain, including the test user **it.test**. `Get-ADDomainController` shows **FZ-DC01.fitzone.local**, forest and domain **fitzone.local**, IPv4 **172.16.0.5**, global catalog **True**, and the FSMO roles (SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster).*


## Skills Demonstrated

- Windows Server administration
- Active Directory Domain Services installation and verification
- PowerShell verification
