# FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB

**Aspiring IT Support Professional** | Arlette Montero | CourseCareers IT Support Project

![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-lab-0078D4) ![Windows Server 2022](https://img.shields.io/badge/Windows%20Server-2022-0078D6) ![Active Directory](https://img.shields.io/badge/Active%20Directory-fitzone.local-5E5E5E) ![osTicket](https://img.shields.io/badge/osTicket-help%20desk-orange)

A hands-on lab that builds a small Windows domain in Microsoft Azure and adds an open-source help desk. Claims in this repository are backed by a screenshot or by the project document in [FitZone-IT-Support-Project.pdf](FitZone-IT-Support-Project.pdf). Where the document states something that no screenshot shows, the README says so.

## Contents

1. [Introduction](#introduction)
2. [Project overview](#project-overview)
3. [Business scenario](#business-scenario)
4. [Project objectives](#project-objectives)
5. [Technical environment](#technical-environment)
6. [Technologies and tools](#technologies-and-tools)
7. [Azure architecture overview](#azure-architecture-overview)
8. [CourseCareers alignment](#coursecareers-alignment)
9. [Individual lab navigation](#individual-lab-navigation)
10. [Screenshot evidence](#screenshot-evidence)
11. [Troubleshooting examples](#troubleshooting-examples)
12. [Results](#results)
13. [Technical skills demonstrated](#technical-skills-demonstrated)
14. [Lessons learned](#lessons-learned)
15. [Project limitations and future improvements](#project-limitations-and-future-improvements)

## Introduction

I am an aspiring IT support professional building practical skills through the CourseCareers IT Support program. This repository documents one complete lab: a simulated gym business ("FitZone Gym") with a Windows Server domain controller, a domain-joined administrator workstation, a shared folder and an osTicket help desk, all hosted in Microsoft Azure.

This is training work. It shows what I built and tested in a lab; it is not professional IT employment experience.

## Project overview

The project has two connected parts:

- **Azure and Active Directory:** two Windows virtual machines, Active Directory Domain Services, DNS, domain joining, directory objects and a permission-controlled shared folder.
- **Help desk:** the open-source osTicket system installed on the admin workstation with Apache, PHP and MariaDB, with a sample ticket in the staff queue.

## Business scenario

FitZone Gym is a fictional business that needs central user accounts, controlled access to shared files and a way to track employee support requests. The lab builds those three things: a Windows domain (`fitzone.local`), a secured network share, and a ticketing system. It is a training lab, not a production environment.

## Project objectives

- Deploy and remotely administer Windows virtual machines in Azure
- Build a domain with organizational units, users and security groups
- Join a client computer to the domain and configure DNS
- Share a folder using SMB and NTFS permissions
- Install osTicket on Apache, PHP and MariaDB, and work a support ticket

## Technical environment

| Component | Configuration | Purpose |
| --- | --- | --- |
| Cloud platform | Microsoft Azure (East US 2) | Hosts the lab resources |
| Resource group | FitZone-Gym per project notes; **FZ-ADMIN-RG** in the current VM list (A1) | Holds the lab resources (name under review, see [review report](#project-limitations-and-future-improvements)) |
| Domain | fitzone.local | Central Windows domain |
| Domain controller | FZ-DC01, Windows Server 2022 Datacenter Azure Edition, 172.16.0.5 | Active Directory, DNS, file share |
| Admin workstation | FZ-ADMIN-AM, Windows 11 Pro | Administration and osTicket host |
| Directory objects | FitZone Employees OU; IT Department OU; it.test; IT Support group | Organizes users and access |
| File sharing | `C:\FitZone-Shared`, SMB and NTFS | Controlled access to shared files |
| Help desk | osTicket 1.18.5 on Apache 2.4, PHP 8.3.37, MariaDB 11.8 | IT support ticketing |
| Remote administration | PowerShell, Remote Desktop, Azure Bastion (Developer SKU) | Configuration and management |

## Technologies and tools

Microsoft Azure | Windows Server 2022 | Windows 11 Pro | Active Directory Domain Services | DNS | PowerShell | RDP | SMB file sharing | NTFS permissions | Apache 2.4 | PHP 8.3 | MariaDB | osTicket | Azure Bastion

## Azure architecture overview

```mermaid
flowchart TB
    subgraph Azure["Microsoft Azure - East US 2"]
        subgraph RG["Resource group (FitZone-Gym / FZ-ADMIN-RG, see report)"]
            DC["FZ-DC01<br/>Windows Server 2022<br/>AD DS, DNS, SMB share<br/>172.16.0.5"]
            ADM["FZ-ADMIN-AM<br/>Windows 11 Pro<br/>Apache, PHP, MariaDB, osTicket"]
            BAS["Azure Bastion<br/>Developer SKU, provisioned for FZ-DC01"]
        end
    end
    ADM -- "DNS + domain join (fitzone.local)" --> DC
    ADM -- "SMB: FitZone-Shared" --> DC
    BAS -.->|"secure RDP/SSH option"| DC
    ADMIN([Administrator, Remote Desktop]) --> ADM
    ADMIN --> DC
```

See [Lab 01](01-Azure-Cloud-Administration/README.md) and [Lab 02](02-Azure-Virtual-Machines-Networking/README.md).

## CourseCareers alignment

Status key: **Evidenced** = shown in screenshots. **Documented** = stated in the project document but not shown in a screenshot. **Partially evidenced** = some of the topic is shown. **Fundamentals / Conceptual Lab** = studied as a concept, no hands-on evidence in this project. **Needs additional evidence** = not demonstrated here. Delete any row that is not part of your course syllabus.

| Course topic | Related FitZone project folder | Evidence available | Completion status |
| --- | --- | --- | --- |
| Azure resource groups | [01](01-Azure-Cloud-Administration/README.md) | E1, A1 (group name differs, see report) | Partially evidenced |
| Azure virtual networks | [02](02-Azure-Virtual-Machines-Networking/README.md) | A2 (vnet-eastus2-2-bastion), A9 (private addressing) | Partially evidenced (creation steps not captured) |
| Windows virtual machine deployment | [01](01-Azure-Cloud-Administration/README.md), [02](02-Azure-Virtual-Machines-Networking/README.md) | A1, A3, A4, E1, E2 | Evidenced |
| Remote access with RDP | [02](02-Azure-Virtual-Machines-Networking/README.md) | Project document states remote administration; no RDP screenshot in the current set | Documented |
| Azure Bastion | [01](01-Azure-Cloud-Administration/README.md) | A2 (provisioning succeeded), E3 | Evidenced (provisioning); connection session not shown |
| Windows Server administration | [03](03-Windows-Server-Administration/README.md) | A4, A5 | Evidenced |
| Active Directory fundamentals | [04](04-Active-Directory/README.md) | A5, A6, A7 | Evidenced |
| OUs, users and security groups | [04](04-Active-Directory/README.md) | A6, A7, E4 | Evidenced |
| DNS and name resolution | [05](05-DNS-Configuration/README.md) | A9, A10 | Evidenced |
| Domain join | [04](04-Active-Directory/README.md), [05](05-DNS-Configuration/README.md) | A8 | Evidenced |
| File shares and SMB permissions | [06](06-Network-File-Shares-Permissions/README.md) | A11, A13 | Evidenced |
| Folder (NTFS) permissions | [06](06-Network-File-Shares-Permissions/README.md) | A12 (grant command and success output) | Evidenced (resulting permission listing not shown) |
| osTicket installation | [07](07-osTicket-Help-Desk/README.md) | O7, O8, O9 | Evidenced |
| Test ticket and ticket queue | [07](07-osTicket-Help-Desk/README.md) | O10, O11, O12 | Evidenced |
| Ticket handling (assign, reply, close) | [07](07-osTicket-Help-Desk/README.md) | Stated in the project document for the "Cannot log in" ticket; no screenshots | Documented (needs screenshots) |
| Web stack: Apache, PHP, MariaDB | [08](08-Apache-PHP-MariaDB/README.md) | O1-O6 | Evidenced |
| Troubleshooting with PowerShell | [09](09-PowerShell-Troubleshooting/README.md) | A9, O6 | Evidenced |
| Technical documentation | [10](10-Technical-Documentation/README.md) | This repository and the PDF | Evidenced |
| Networking fundamentals (TCP/IP, OSI, DHCP, subnets, ports) | None in this project | None | Fundamentals / Conceptual Lab |
| VPN and remote access concepts | None in this project | None | Fundamentals / Conceptual Lab |
| Azure storage accounts | None in this project | None | Needs additional evidence |

## Individual lab navigation

| # | Lab | What it covers | Figures |
| --- | --- | --- | --- |
| 01 | [Azure Cloud Administration](01-Azure-Cloud-Administration/README.md) | VM deployment, region, Azure Bastion | A1, A2, E1, E3 |
| 02 | [Azure Virtual Machines & Networking](02-Azure-Virtual-Machines-Networking/README.md) | VM roles, operating systems, private addressing | A1, A3, A4, E2 |
| 03 | [Windows Server Administration](03-Windows-Server-Administration/README.md) | FZ-DC01 domain controller | A4, A5 |
| 04 | [Active Directory](04-Active-Directory/README.md) | OUs, test user, security group, domain join | A5-A8, E4 |
| 05 | [DNS Configuration](05-DNS-Configuration/README.md) | DNS client, nslookup, zones | A8, A9, A10 |
| 06 | [Network File Shares & Permissions](06-Network-File-Shares-Permissions/README.md) | SMB share, NTFS permissions, remote access | A11, A12, A13 |
| 07 | [osTicket Help Desk](07-osTicket-Help-Desk/README.md) | Installer, secured config, staff panel, tickets | O7-O12 |
| 08 | [Apache, PHP & MariaDB](08-Apache-PHP-MariaDB/README.md) | Web stack and mysqli troubleshooting | O1-O6 |
| 09 | [PowerShell Troubleshooting](09-PowerShell-Troubleshooting/README.md) | Problems seen and fixes | A9, A12, O6 |
| 10 | [Technical Documentation](10-Technical-Documentation/README.md) | Environment, command reference, troubleshooting log | n/a |
| 11 | [Project Evidence](11-Project-Evidence/README.md) | Complete screenshot set | A1-A13, O1-O12, E1-E4 |

Project write-up: [FitZone-IT-Support-Project.pdf](FitZone-IT-Support-Project.pdf)

## Screenshot evidence

Click any image to open it full size. The full set with captions is in [Project Evidence](11-Project-Evidence/README.md).

**Azure and Active Directory**

<table>
<tr><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A1-azure-vm-list-running.png"><img src="11-Project-Evidence/screenshots/A1-azure-vm-list-running.png" width="230" alt="Figure A1: Azure virtual machines running"></a><br><sub><b>A1</b> Azure virtual machines running</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A2-azure-bastion-provisioned-fz-dc01.png"><img src="11-Project-Evidence/screenshots/A2-azure-bastion-provisioned-fz-dc01.png" width="230" alt="Figure A2: Azure Bastion provisioned for FZ-DC01"></a><br><sub><b>A2</b> Azure Bastion provisioned for FZ-DC01</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A5-domain-controller-verification.png"><img src="11-Project-Evidence/screenshots/A5-domain-controller-verification.png" width="230" alt="Figure A5: FZ-DC01 verified as domain controller"></a><br><sub><b>A5</b> FZ-DC01 verified as domain controller</sub></td></tr>
<tr><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A7-group-membership-it-support.png"><img src="11-Project-Evidence/screenshots/A7-group-membership-it-support.png" width="230" alt="Figure A7: it.test is a member of IT Support"></a><br><sub><b>A7</b> it.test is a member of IT Support</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A9-dns-client-configuration-nslookup.png"><img src="11-Project-Evidence/screenshots/A9-dns-client-configuration-nslookup.png" width="230" alt="Figure A9: Client DNS pointed at the domain controller"></a><br><sub><b>A9</b> Client DNS pointed at the domain controller</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A11-smb-share-permissions.png"><img src="11-Project-Evidence/screenshots/A11-smb-share-permissions.png" width="230" alt="Figure A11: SMB share and share permissions"></a><br><sub><b>A11</b> SMB share and share permissions</sub></td></tr>
<tr><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A12-ntfs-permissions-icacls.png"><img src="11-Project-Evidence/screenshots/A12-ntfs-permissions-icacls.png" width="230" alt="Figure A12: NTFS permissions applied with icacls"></a><br><sub><b>A12</b> NTFS permissions applied with icacls</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A13-remote-access-to-shared-folder.png"><img src="11-Project-Evidence/screenshots/A13-remote-access-to-shared-folder.png" width="230" alt="Figure A13: Shared folder test file listed from the client"></a><br><sub><b>A13</b> Shared folder test file listed from the client</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/A8-domain-join-verification.png"><img src="11-Project-Evidence/screenshots/A8-domain-join-verification.png" width="230" alt="Figure A8: FZ-ADMIN-AM joined to fitzone.local"></a><br><sub><b>A8</b> FZ-ADMIN-AM joined to fitzone.local</sub></td></tr>
</table>

**osTicket help desk**

<table>
<tr><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O1-apache-service-running.png"><img src="11-Project-Evidence/screenshots/O1-apache-service-running.png" width="230" alt="Figure O1: Apache 2.4 service running"></a><br><sub><b>O1</b> Apache 2.4 service running</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O3-phpinfo-apache-handler.png"><img src="11-Project-Evidence/screenshots/O3-phpinfo-apache-handler.png" width="230" alt="Figure O3: phpinfo served by Apache"></a><br><sub><b>O3</b> phpinfo served by Apache</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O6-mysqli-duplicate-troubleshooting.png"><img src="11-Project-Evidence/screenshots/O6-mysqli-duplicate-troubleshooting.png" width="230" alt="Figure O6: Duplicate MySQLi entry diagnosed"></a><br><sub><b>O6</b> Duplicate MySQLi entry diagnosed</sub></td></tr>
<tr><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O8-osticket-installation-complete.png"><img src="11-Project-Evidence/screenshots/O8-osticket-installation-complete.png" width="230" alt="Figure O8: osTicket 1.18.5 installation complete"></a><br><sub><b>O8</b> osTicket 1.18.5 installation complete</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O10-osticket-staff-dashboard.png"><img src="11-Project-Evidence/screenshots/O10-osticket-staff-dashboard.png" width="230" alt="Figure O10: osTicket staff control panel"></a><br><sub><b>O10</b> osTicket staff control panel</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O11-sample-printer-ticket.png"><img src="11-Project-Evidence/screenshots/O11-sample-printer-ticket.png" width="230" alt="Figure O11: Sample Printer ticket"></a><br><sub><b>O11</b> Sample Printer ticket</sub></td></tr>
<tr><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O12-open-ticket-queue.png"><img src="11-Project-Evidence/screenshots/O12-open-ticket-queue.png" width="230" alt="Figure O12: Open ticket queue"></a><br><sub><b>O12</b> Open ticket queue</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O9-setup-folder-renamed-config-readonly.png"><img src="11-Project-Evidence/screenshots/O9-setup-folder-renamed-config-readonly.png" width="230" alt="Figure O9: Setup folder renamed and config file read-only"></a><br><sub><b>O9</b> Setup folder renamed and config file read-only</sub></td><td align="center" valign="top"><a href="11-Project-Evidence/screenshots/O5-osticket-database-and-user.png"><img src="11-Project-Evidence/screenshots/O5-osticket-database-and-user.png" width="230" alt="Figure O5: osticket database and dedicated database user"></a><br><sub><b>O5</b> osticket database and dedicated database user</sub></td></tr>
</table>

Screenshots are cropped captures from my screen recordings. Passwords were masked or removed, and public IP addresses and account details were cropped out.

## Troubleshooting examples

| Problem | What I did | Result |
| --- | --- | --- |
| Client could not use the domain's DNS with its default server | Set the client DNS to the domain controller and flushed the cache ([A9](05-DNS-Configuration/README.md)) | fitzone.local resolved |
| Domain join rejected the credentials | Retried with the correct domain credentials ([A8](04-Active-Directory/README.md)) | Client joined the domain |
| Share sign-in blocked by "password must be changed" | Updated the test account's password-change setting | it.test connected to the share |
| osTicket installer reported MySQLi missing | Enabled required PHP extensions and rechecked ([O7](07-osTicket-Help-Desk/README.md)) | Required prerequisites passed |
| PHP warned that MySQLi was loaded twice | Found two `extension=mysqli` lines in php.ini and corrected the file ([O6](08-Apache-PHP-MariaDB/README.md)) | MySQLi loaded without warnings |

More detail: [PowerShell Troubleshooting](09-PowerShell-Troubleshooting/README.md) and the [troubleshooting log](10-Technical-Documentation/configuration-notes/troubleshooting-log.md).

## Results

The lab delivers a working domain, a permission-controlled file share and an osTicket help desk, and gave me practice diagnosing problems and verifying each fix.

- Two Azure VMs (FZ-DC01 and FZ-ADMIN-AM) running in East US 2, with Azure Bastion provisioned.
- `fitzone.local` created, FZ-ADMIN-AM joined to it, and DNS verified with `nslookup`.
- FitZone Employees and IT Department OUs, the it.test user and the IT Support global security group created, and it.test added to the group.
- `C:\FitZone-Shared` shared over SMB (Domain Admins Full, IT Support Change) with matching NTFS permissions, and `Test.txt` listed from the client.
- Apache, PHP 8.3.37 and MariaDB installed and verified, osTicket 1.18.5 installed and secured, and a sample ticket visible in the staff queue.

## Technical skills demonstrated

- Azure VM deployment and remote administration
- Windows Server 2022 administration
- Active Directory user, group and OU management
- DNS configuration and connectivity testing
- File share and NTFS/SMB permission management
- PowerShell administration and verification
- Web application and database setup (Apache, PHP, MariaDB)
- Help desk ticket handling and troubleshooting

## Lessons learned

- DNS has to point at the domain controller before a workstation can find and join the domain.
- OUs and security groups give structure to identity management, and share and NTFS permissions together control who can open a folder.
- A web application sits on several parts (web server, PHP runtime and extensions, database) that must all agree. Reading the exact warning text and checking `php.ini` turned a confusing message into a solvable problem.
- Read the error, check the current state, change one thing, and test again.

## Project limitations and future improvements

**Limitations**

- Single domain controller, built for learning; not a production design.
- The workflow of assigning, replying to and closing the "Cannot log in" ticket is described in the project document, but the screenshots show only a separate sample Printer ticket.
- No Azure Bastion connection session and no resource group or virtual network creation steps are shown.
- The resource group name differs between screenshots (FitZone-Gym and FZ-ADMIN-RG); this is still to be checked in the Azure portal.
- Some terminal text in the enlarged screenshots is small.

**Possible future improvements**

- Add a second domain controller and document backup and recovery.
- Add Group Policy examples and more user accounts.
- Capture the full ticket lifecycle (assign, reply, close) with screenshots.
- Capture a Bastion session, the folder Security tab and `whoami` while signed in as it.test.

---

*Created by Arlette Montero, Aspiring IT Support Professional. Lab environment only; no real FitZone Gym business or customer data is used.*
