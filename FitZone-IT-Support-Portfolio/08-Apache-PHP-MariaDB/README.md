# Lab 08: Apache, PHP & MariaDB

[Back to main README](../README.md) | [Previous: osTicket Help Desk](../07-osTicket-Help-Desk/README.md) | [Next: PowerShell Troubleshooting](../09-PowerShell-Troubleshooting/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Build the web stack osTicket needs and make PHP, Apache and MariaDB work together.

## Environment

| Component | Detail |
| --- | --- |
| Apache | 2.4, Windows service Apache2.4 |
| PHP | 8.3.37 at `C:\php`, loaded through the Apache 2.0 Handler |
| MariaDB | 11.8, service MariaDB, `osticket` database, local user `osticketuser` |
| Host | FZ-ADMIN-AM |

## Technologies Used

- Apache 2.4
- PHP 8.3 and the MySQLi extension
- MariaDB
- PowerShell

## Implementation

1. Installed Apache as a Windows service and confirmed it is running (Figure O1).
2. Installed PHP 8.3.37 and integrated it with Apache (Figures O2 and O3).
3. Installed MariaDB, confirmed the service and process (Figure O4), and created the `osticket` database and a dedicated local database user (Figure O5).
4. Enabled the PHP MySQLi extension and fixed a duplicate-entry warning (Figure O6).

## Configuration

```powershell
Get-Service Apache2.4
C:\php\php.exe -v
Get-Service *MariaDB*
Get-Process *mysql*
C:\php\php.exe -m | findstr mysqli
Select-String -Path C:\php\php.ini -Pattern "extension=mysqli"
```
```sql
SHOW DATABASES;
SELECT User, Host FROM mysql.user;
```

## Troubleshooting

PHP printed `Module "mysqli" is already loaded`. `Select-String` showed `extension=mysqli` on two lines of `php.ini` (913 and 949). After correcting the file, the check no longer prints a warning. The exact edit is not visible in the screenshot (review report N6).

## Actual Results

Apache, PHP and MariaDB all run, PHP is served through Apache, the `osticket` database and user exist, and MySQLi loads cleanly.

## Screenshot Evidence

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


## Skills Demonstrated

- Web server, runtime and database administration
- Reading warning text and fixing configuration files
- Verifying services with PowerShell
