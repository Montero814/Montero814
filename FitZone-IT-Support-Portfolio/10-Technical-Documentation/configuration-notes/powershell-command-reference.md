# PowerShell Command Reference

Commands below are visible in the project screenshots. Figure IDs point to the evidence.

## Azure VMs and Active Directory (FZ-DC01)

```powershell
Get-ComputerInfo | Select WindowsProductName, WindowsVersion, OsBuildNumber   # A4
Get-ADUser -Filter * | Select Name, SamAccountName                            # A5
Get-ADDomainController                                                        # A5
New-ADUser ...  /  New-ADGroup ...  /  Add-ADGroupMember ...                  # A6 (password read as secure string)
Get-ADUser it.test                                                            # A6
Get-ADGroupMember -Identity "IT Support"                                      # A7
Get-DnsServerZone                                                             # A10
```

## DNS and domain join (FZ-ADMIN-AM)

```powershell
Get-CimInstance Win32_ComputerSystem | Select Name, Domain, PartOfDomain      # A8
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.0.5   # A9
ipconfig /flushdns                                                            # A9
nslookup fitzone.local                                                        # A9
```

## File share

```powershell
New-SmbShare -Name "FitZone-Shared" -Path "C:\FitZone-Shared" -ChangeAccess "FITZONE\IT Support" -FullAccess "FITZONE\Domain Admins"   # A11
Get-SmbShareAccess -Name "FitZone-Shared"                                     # A11
icacls "C:\FitZone-Shared" /grant "FITZONE\IT Support:(OI)(CI)M" "FITZONE\Domain Admins:(OI)(CI)F" /T   # A12
Test-Path "\\FZ-DC01\FitZone-Shared"                                        # A12
Get-ChildItem \\172.16.0.5\FitZone-Shared                                   # A13
```

## Web stack and database (FZ-ADMIN-AM)

```powershell
Get-Service Apache2.4                                                         # O1
C:\php\php.exe -v                                                            # O2
Get-Service *MariaDB*                                                         # O4
Get-Process *mysql*                                                           # O4
Select-String -Path C:\php\php.ini -Pattern "extension=mysqli"               # O6
C:\php\php.exe -m | findstr mysqli                                           # O6
Get-ChildItem C:\Apache24\htdocs\osticket\setup*                           # O9
attrib C:\Apache24\htdocs\osticket\include\ost-config.php                  # O9
```

```sql
SHOW DATABASES;                     -- O5
SELECT User, Host FROM mysql.user;  -- O5
```
