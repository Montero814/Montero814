# Lab 09: PowerShell Troubleshooting

[Back to main README](../README.md) | [Previous: Apache, PHP & MariaDB](../08-Apache-PHP-MariaDB/README.md) | [Next: Technical Documentation](../10-Technical-Documentation/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Collect the problems met in this project and show how each was diagnosed and verified with PowerShell and command-line tools.

## Environment

Domain controller FZ-DC01 and client FZ-ADMIN-AM, with osTicket on FZ-ADMIN-AM. See Labs 03 to 08.

## Technologies Used

- PowerShell 5.1
- `nslookup`, `ipconfig`
- MariaDB client
- PHP command line

## Implementation

For each issue: read the exact message, check the current state, change one thing, and test again.

## Configuration

Full commands are in the [PowerShell command reference](../10-Technical-Documentation/configuration-notes/powershell-command-reference.md).

## Troubleshooting

| Issue | Action | Result |
| --- | --- | --- |
| Client could not use the domain's DNS with its default server | Set the client DNS to the domain controller and flushed the cache | fitzone.local resolved (A9) |
| Domain join rejected the credentials | Retried with the correct domain credentials | Client joined the domain (A8) |
| Share sign-in blocked by "password must be changed" | Updated the test account's password-change setting | it.test connected to the share |
| osTicket installer reported MySQLi missing | Enabled required PHP extensions and rechecked | Required prerequisites passed (O7) |
| PHP warned that MySQLi was loaded twice | Found duplicate php.ini entries and corrected the file | MySQLi loaded without warnings (O6) |

## Actual Results

Every problem above has a recorded fix and a verification step.

## Screenshot Evidence

### Figure A9. Client DNS pointed at the domain controller

![Figure A9: Client DNS pointed at the domain controller](screenshots/A9-dns-client-configuration-nslookup.png)

*`Set-DnsClientServerAddress` points the client's Ethernet adapter to **172.16.0.5**, `ipconfig /flushdns` clears the cache, and `nslookup fitzone.local` returns **172.16.0.5** from server fz-dc01.*

### Figure A12. NTFS permissions applied with icacls

![Figure A12: NTFS permissions applied with icacls](screenshots/A12-ntfs-permissions-icacls.png)

*`icacls` grants **IT Support** Modify and **Domain Admins** Full control (both inherited by files and subfolders) on `C:\FitZone-Shared`. The command reports 1 file processed and 0 failed, and `Test-Path` on the share path returns **True**.*

### Figure O6. Duplicate MySQLi entry diagnosed

![Figure O6: Duplicate MySQLi entry diagnosed](screenshots/O6-mysqli-duplicate-troubleshooting.png)

*PHP warns that module `mysqli` is already loaded. `Select-String` finds `extension=mysqli` twice in `C:\php\php.ini` (lines 913 and 949). After the file was edited in Notepad, the final `php.exe -m | findstr mysqli` check prints `mysqli` with no warning.*


## Skills Demonstrated

- Systematic troubleshooting
- PowerShell administration and verification
- Documenting problems and fixes
