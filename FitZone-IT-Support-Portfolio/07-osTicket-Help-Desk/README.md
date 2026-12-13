# Lab 07: osTicket Help Desk

[Back to main README](../README.md) | [Previous: Network File Shares & Permissions](../06-Network-File-Shares-Permissions/README.md) | [Next: Apache, PHP & MariaDB](../08-Apache-PHP-MariaDB/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Install the osTicket help desk and show it working: prerequisites, installation, secured configuration, staff panel and a ticket.

## Environment

| Item | Detail |
| --- | --- |
| Host | FZ-ADMIN-AM (Windows 11 Pro) |
| Application | osTicket 1.18.5 |
| Stack | Apache 2.4, PHP 8.3.37, MariaDB 11.8 |
| URL | `http://localhost/osticket/` (staff panel: `/scp`) |

## Technologies Used

- osTicket 1.18.5
- Apache 2.4, PHP 8.3, MariaDB
- PowerShell

## Implementation

1. Ran the osTicket installer and confirmed the required prerequisites passed (Figure O7).
2. Completed the installation (Figure O8).
3. Renamed the `setup` folder to `setup.bak` and made `ost-config.php` read-only (Figure O9).
4. Signed in to the staff control panel (Figure O10).
5. Logged a sample ticket and checked the open queue (Figures O11 and O12).

**Help desk workflow documented in the project write-up (completed):** signed in to the staff control panel, created an employee support ticket "Cannot log in", assigned it to IT, posted a technician response, and closed the ticket. The screenshots in this repository show a *separate sample ticket* ("Printer") in the queue; screenshots of the "Cannot log in" ticket steps are not included (see review report N4).

## Configuration

```powershell
Get-ChildItem C:\Apache24\htdocs\osticket\setup*
attrib C:\Apache24\htdocs\osticket\include\ost-config.php
```
The `setup` folder shows as `setup.bak`, and the `R` attribute is set on `ost-config.php`.

## Troubleshooting

| Problem | Action | Result |
| --- | --- | --- |
| osTicket installer reported MySQLi missing | Enabled required PHP extensions and rechecked | Required prerequisites passed |
| PHP warned that MySQLi was loaded twice | Found duplicate php.ini entries and corrected the file | MySQLi loaded without warnings |

## Actual Results

osTicket 1.18.5 installed, the installation files were secured, the staff panel opened, and a sample Printer ticket appears in the open queue next to the default welcome ticket.

## Screenshot Evidence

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


## Skills Demonstrated

- Help desk (ITSM) setup
- Ticket logging and queue management
- Basic post-install hardening (setup folder, read-only config)
