# Lab 02: Azure Virtual Machines & Networking

[Back to main README](../README.md) | [Previous: Azure Cloud Administration](../01-Azure-Cloud-Administration/README.md) | [Next: Windows Server Administration](../03-Windows-Server-Administration/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Describe the two Windows virtual machines, their roles and the private network they share.

## Environment

| Computer | Role | Operating system |
| --- | --- | --- |
| FZ-DC01 | Domain controller and DNS server | Windows Server 2022 Datacenter Azure Edition (build 20348) |
| FZ-ADMIN-AM | Administration client and osTicket web server | Windows 11 Pro (version 10.0.26200 build 26200) |

Private addressing: the domain controller is **172.16.0.5** (Figures A5, A9, A13).

## Technologies Used

- Microsoft Azure virtual machines and virtual networking
- Windows Server 2022, Windows 11 Pro
- PowerShell (`Get-ComputerInfo`), System Information

## Implementation

1. Verified the server edition on FZ-DC01 with `Get-ComputerInfo` (Figure A4).
2. Verified the client edition on FZ-ADMIN-AM in System Information (Figure A3).
3. Used the private address of FZ-DC01 for DNS and the file share in later labs.

## Configuration

```powershell
Get-ComputerInfo | Select WindowsProductName, WindowsVersion, OsBuildNumber
```

## Troubleshooting

The creation review screen (E2) and the VM list (A1) show a different resource group name than the project notes. See review report items N1 and N2.

## Actual Results

The role and operating system of each machine are confirmed by screenshots: Windows Server 2022 on FZ-DC01 and Windows 11 Pro on FZ-ADMIN-AM.

## Screenshot Evidence

### Figure A1. Azure virtual machines running

![Figure A1: Azure virtual machines running](screenshots/A1-azure-vm-list-running.png)

*The Azure portal lists **FZ-ADMIN-AM** and **FZ-DC01**, both in **East US 2**, both **Running**, size Standard_D2alds_v6. The resource group column reads **FZ-ADMIN-RG** (see discrepancy N1 in the review report).*

### Figure A3. System Information on FZ-ADMIN-AM

![Figure A3: System Information on FZ-ADMIN-AM](screenshots/A3-windows-11-system-information-fz-admin-am.png)

*System Information shows **Microsoft Windows 11 Pro**, version 10.0.26200 build 26200, system name **FZ-ADMIN-AM**, a Microsoft virtual machine (UEFI).*

### Figure A4. FZ-DC01 Windows Server 2022 version

![Figure A4: FZ-DC01 Windows Server 2022 version](screenshots/A4-windows-server-2022-version-fz-dc01.png)

*`Get-ComputerInfo` on FZ-DC01 returns **Windows Server 2022 Datacenter Azure Edition**, build 20348.*

### Figure E2. FZ-ADMIN-AM creation review (earlier evidence)

![Figure E2: FZ-ADMIN-AM creation review (earlier evidence)](screenshots/E2-azure-vm-review-fz-admin-am.png)

*The review screen before creating **FZ-ADMIN-AM** (Windows 11 Pro, East US 2). The username was blurred. Carried over from the earlier version of the project document.*


## Skills Demonstrated

- Windows virtual machine administration
- Verifying system information with PowerShell and System Information
