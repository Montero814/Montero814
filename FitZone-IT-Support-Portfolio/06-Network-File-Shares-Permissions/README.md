# Lab 06: Network File Shares & Permissions

[Back to main README](../README.md) | [Previous: DNS Configuration](../05-DNS-Configuration/README.md) | [Next: osTicket Help Desk](../07-osTicket-Help-Desk/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Create a shared folder on the domain controller, control access with SMB and NTFS permissions, and verify access from the domain-joined client.

## Environment

| Item | Detail |
| --- | --- |
| File server | FZ-DC01 |
| Folder | `C:\FitZone-Shared` |
| Share name | FitZone-Shared (SMB) |
| Share permissions | Domain Admins: Full; IT Support: Change |
| NTFS permissions | Domain Admins: Full control; IT Support: Modify (inherited by files and subfolders) |
| Test file | Test.txt |
| Client | FZ-ADMIN-AM |

## Technologies Used

- SMB file sharing
- NTFS permissions (`icacls`)
- Active Directory security groups
- PowerShell

## Implementation

1. Created `C:\FitZone-Shared` on FZ-DC01 and shared it as **FitZone-Shared** with Full access for Domain Admins and Change access for IT Support (Figure A11).
2. Applied matching NTFS permissions with `icacls` (Figure A12).
3. Created a test file and listed it from FZ-ADMIN-AM over the network (Figure A13).

## Configuration

```powershell
New-SmbShare -Name "FitZone-Shared" -Path "C:\FitZone-Shared" -ChangeAccess "FITZONE\IT Support" -FullAccess "FITZONE\Domain Admins"
Get-SmbShareAccess -Name "FitZone-Shared"
icacls "C:\FitZone-Shared" /grant "FITZONE\IT Support:(OI)(CI)M" "FITZONE\Domain Admins:(OI)(CI)F" /T
Test-Path "\\FZ-DC01\FitZone-Shared"
Get-ChildItem \\172.16.0.5\FitZone-Shared
```

| Account | Share access | NTFS rights |
| --- | --- | --- |
| FITZONE\Domain Admins | Full | Full control (F) |
| FITZONE\IT Support | Change | Modify (M) |

## Troubleshooting

| Problem | Action | Result |
| --- | --- | --- |
| Share sign-in blocked by "password must be changed" | Updated the test account's password-change setting | it.test connected to the share |

## Actual Results

The share and NTFS permissions were applied and `Test.txt` was listed from the client over the network.

**Note:** A12 shows the `icacls` grant succeeding, not a listing of the resulting permissions. A13 does not show which account was signed in (see review report N5).

## Screenshot Evidence

### Figure A11. SMB share and share permissions

![Figure A11: SMB share and share permissions](screenshots/A11-smb-share-permissions.png)

*`New-SmbShare` creates **FitZone-Shared** on `C:\FitZone-Shared` with **FITZONE\Domain Admins** Full access and **FITZONE\IT Support** Change access. `Get-SmbShareAccess` confirms both entries.*

### Figure A12. NTFS permissions applied with icacls

![Figure A12: NTFS permissions applied with icacls](screenshots/A12-ntfs-permissions-icacls.png)

*`icacls` grants **IT Support** Modify and **Domain Admins** Full control (both inherited by files and subfolders) on `C:\FitZone-Shared`. The command reports 1 file processed and 0 failed, and `Test-Path` on the share path returns **True**.*

### Figure A13. Shared folder test file listed from the client

![Figure A13: Shared folder test file listed from the client](screenshots/A13-remote-access-to-shared-folder.png)

*From the client, `Get-ChildItem \\172.16.0.5\FitZone-Shared` lists **Test.txt** (0 bytes).*


## Skills Demonstrated

- SMB share configuration
- NTFS permission management
- Permission design with security groups
