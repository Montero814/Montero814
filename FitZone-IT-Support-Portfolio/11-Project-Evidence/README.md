# Lab 11: Project Evidence

[Back to main README](../README.md) | [Previous: Technical Documentation](../10-Technical-Documentation/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Provide the complete set of project screenshots with figure IDs, so each claim in the other READMEs can be checked.

## Environment

See the [main README](../README.md#technical-environment).

## Technologies Used

Microsoft Azure, Windows Server 2022, Windows 11 Pro, Active Directory, DNS, SMB/NTFS, PowerShell, Apache, PHP, MariaDB, osTicket.

## Implementation

Figures **A1-A13** (Azure and Active Directory) and **O1-O12** (osTicket) come from the current project document ([FitZone-IT-Support-Project.pdf](../FitZone-IT-Support-Project.pdf)). Figures **E1-E4** come from the earlier version of the document and are kept because the current document does not repeat them.

## Configuration

Not applicable.

## Troubleshooting

Image quality notes: screenshots are enlarged captures from screen recordings, so small terminal text is soft in a few places. Passwords were masked or removed and public IP addresses and account details were cropped out before inclusion.

## Actual Results

29 screenshots, none replaced or invented.

## Screenshot Evidence

## Azure and Active Directory

### Figure A1. Azure virtual machines running

![Figure A1: Azure virtual machines running](screenshots/A1-azure-vm-list-running.png)

*The Azure portal lists **FZ-ADMIN-AM** and **FZ-DC01**, both in **East US 2**, both **Running**, size Standard_D2alds_v6. The resource group column reads **FZ-ADMIN-RG** (see discrepancy N1 in the review report).*

### Figure A2. Azure Bastion provisioned for FZ-DC01

![Figure A2: Azure Bastion provisioned for FZ-DC01](screenshots/A2-azure-bastion-provisioned-fz-dc01.png)

*The Bastion page for **FZ-DC01** shows the Bastion **vnet-eastus2-2-bastion**, SKU **Developer** and Provisioning State **Succeeded**. The portal notes that the Developer SKU is not recommended for production, which is acceptable for this training lab.*

### Figure A3. System Information on FZ-ADMIN-AM

![Figure A3: System Information on FZ-ADMIN-AM](screenshots/A3-windows-11-system-information-fz-admin-am.png)

*System Information shows **Microsoft Windows 11 Pro**, version 10.0.26200 build 26200, system name **FZ-ADMIN-AM**, a Microsoft virtual machine (UEFI).*

### Figure A4. FZ-DC01 Windows Server 2022 version

![Figure A4: FZ-DC01 Windows Server 2022 version](screenshots/A4-windows-server-2022-version-fz-dc01.png)

*`Get-ComputerInfo` on FZ-DC01 returns **Windows Server 2022 Datacenter Azure Edition**, build 20348.*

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

### Figure A9. Client DNS pointed at the domain controller

![Figure A9: Client DNS pointed at the domain controller](screenshots/A9-dns-client-configuration-nslookup.png)

*`Set-DnsClientServerAddress` points the client's Ethernet adapter to **172.16.0.5**, `ipconfig /flushdns` clears the cache, and `nslookup fitzone.local` returns **172.16.0.5** from server fz-dc01.*

### Figure A10. DNS zones hosted on FZ-DC01

![Figure A10: DNS zones hosted on FZ-DC01](screenshots/A10-dns-server-zones.png)

*`Get-DnsServerZone` lists the primary zones **fitzone.local** and **_msdcs.fitzone.local** (both Active Directory-integrated) and the default reverse lookup zones.*

### Figure A11. SMB share and share permissions

![Figure A11: SMB share and share permissions](screenshots/A11-smb-share-permissions.png)

*`New-SmbShare` creates **FitZone-Shared** on `C:\FitZone-Shared` with **FITZONE\Domain Admins** Full access and **FITZONE\IT Support** Change access. `Get-SmbShareAccess` confirms both entries.*

### Figure A12. NTFS permissions applied with icacls

![Figure A12: NTFS permissions applied with icacls](screenshots/A12-ntfs-permissions-icacls.png)

*`icacls` grants **IT Support** Modify and **Domain Admins** Full control (both inherited by files and subfolders) on `C:\FitZone-Shared`. The command reports 1 file processed and 0 failed, and `Test-Path` on the share path returns **True**.*

### Figure A13. Shared folder test file listed from the client

![Figure A13: Shared folder test file listed from the client](screenshots/A13-remote-access-to-shared-folder.png)

*From the client, `Get-ChildItem \\172.16.0.5\FitZone-Shared` lists **Test.txt** (0 bytes).*


## osTicket help desk

### Figure O1. Apache 2.4 service running

![Figure O1: Apache 2.4 service running](screenshots/O1-apache-service-running.png)

*`Get-Service Apache2.4` reports the service as **Running** on FZ-ADMIN-AM.*

### Figure O2. PHP 8.3.37 installed

![Figure O2: PHP 8.3.37 installed](screenshots/O2-php-version.png)

*`C:\php\php.exe -v` reports **PHP 8.3.37 (cli)**.*

### Figure O3. phpinfo served by Apache

![Figure O3: phpinfo served by Apache](screenshots/O3-phpinfo-apache-handler.png)

*The `phpinfo()` page is served by Apache (Server API **Apache 2.0 Handler**). The System line reads Windows NT **FZ-ADMIN-AM** (Windows 11). The *Build System* line names Windows Server 2022 Datacenter because that is the machine where The PHP Group compiled this PHP build; it does not describe the host running it.*

### Figure O4. MariaDB service and process running

![Figure O4: MariaDB service and process running](screenshots/O4-mariadb-service-running.png)

*`Get-Service *MariaDB*` shows **MariaDB** Running, and `Get-Process *mysql*` shows the **mysqld** process.*

### Figure O5. osticket database and dedicated database user

![Figure O5: osticket database and dedicated database user](screenshots/O5-osticket-database-and-user.png)

*`SHOW DATABASES` lists the **osticket** database. `SELECT User, Host FROM mysql.user` lists the dedicated local user **osticketuser@localhost**. No password is shown.*

### Figure O6. Duplicate MySQLi entry diagnosed

![Figure O6: Duplicate MySQLi entry diagnosed](screenshots/O6-mysqli-duplicate-troubleshooting.png)

*PHP warns that module `mysqli` is already loaded. `Select-String` finds `extension=mysqli` twice in `C:\php\php.ini` (lines 913 and 949). After the file was edited in Notepad, the final `php.exe -m | findstr mysqli` check prints `mysqli` with no warning.*

### Figure O7. osTicket prerequisites passing

![Figure O7: osTicket prerequisites passing](screenshots/O7-osticket-prerequisites.png)

*The osTicket 1.18.5 installer shows the required items passing: **PHP 8.2 or greater (8.3.37)** and the **MySQLi extension (module loaded)**. Three optional recommended items (Intl, APCu, Zend OPcache) are not installed.*

### Figure O8. osTicket 1.18.5 installation complete

![Figure O8: osTicket 1.18.5 installation complete](screenshots/O8-osticket-installation-complete.png)

*The installer's *Congratulations!* page confirms the installation and lists the post-install step of removing write access from `ost-config.php`.*

### Figure O9. Setup folder renamed and config file read-only

![Figure O9: Setup folder renamed and config file read-only](screenshots/O9-setup-folder-renamed-config-readonly.png)

*The `setup` folder appears as **setup.bak**, and `attrib` shows the **R** (read-only) attribute on `include\ost-config.php`.*

### Figure O10. osTicket staff control panel

![Figure O10: osTicket staff control panel](screenshots/O10-osticket-staff-dashboard.png)

*The staff control panel dashboard after sign-in. The activity chart axis shows `NaN` because there was no ticket history yet.*

### Figure O11. Sample Printer ticket

![Figure O11: Sample Printer ticket](screenshots/O11-sample-printer-ticket.png)

*Ticket **#783942** "Printer": status Open, priority Normal, department Support, source Phone, user Test User. This is a separate **sample ticket**; it is unassigned and is not the "Cannot log in" ticket described in the workflow.*

### Figure O12. Open ticket queue

![Figure O12: Open ticket queue](screenshots/O12-open-ticket-queue.png)

*The Open queue lists two tickets: the sample **Printer** ticket (#783942) and the default **osTicket Installed!** ticket (#117950).*


## Earlier evidence (previous version of the project document)

### Figure E1. Azure deployment complete for FZ-DC01 (earlier evidence)

![Figure E1: Azure deployment complete for FZ-DC01 (earlier evidence)](screenshots/E1-azure-deployment-complete-fz-dc01.png)

*The deployment completed successfully in the Azure portal. Carried over from the earlier version of the project document.*

### Figure E2. FZ-ADMIN-AM creation review (earlier evidence)

![Figure E2: FZ-ADMIN-AM creation review (earlier evidence)](screenshots/E2-azure-vm-review-fz-admin-am.png)

*The review screen before creating **FZ-ADMIN-AM** (Windows 11 Pro, East US 2). The username was blurred. Carried over from the earlier version of the project document.*

### Figure E3. Azure Bastion configuration page (earlier evidence)

![Figure E3: Azure Bastion configuration page (earlier evidence)](screenshots/E3-azure-bastion-configuration-page.png)

*The Bastion configuration page for **FZ-ADMIN-AM** with SKU choices and the Deploy Bastion button. Carried over from the earlier version of the project document.*

### Figure E4. Organizational unit creation (earlier evidence)

![Figure E4: Organizational unit creation (earlier evidence)](screenshots/E4-organizational-unit-creation.png)

*PowerShell output for creating and listing the **FitZone Employees** OU. Carried over from the earlier version of the project document.*


## Skills Demonstrated

- Evidence-based documentation
