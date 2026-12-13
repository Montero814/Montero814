# Lab 05: DNS Configuration

[Back to main README](../README.md) | [Previous: Active Directory](../04-Active-Directory/README.md) | [Next: Network File Shares & Permissions](../06-Network-File-Shares-Permissions/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Make the client resolve the domain through the domain controller's DNS so it can find and join fitzone.local.

## Environment

| Item | Detail |
| --- | --- |
| DNS server | FZ-DC01, 172.16.0.5 |
| Client | FZ-ADMIN-AM (Ethernet adapter) |
| Zones | fitzone.local, _msdcs.fitzone.local and reverse zones |

## Technologies Used

- Windows DNS Server
- DNS client configuration
- PowerShell and `nslookup`

## Implementation

1. Pointed the client's DNS server address to the domain controller (Figure A9).
2. Flushed the resolver cache and tested `nslookup fitzone.local`, which returned 172.16.0.5 (Figure A9).
3. Listed the DNS zones hosted on FZ-DC01 (Figure A10).
4. Joined the client to the domain and verified the result (Figure A8, Lab 04).

## Configuration

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 172.16.0.5
ipconfig /flushdns
nslookup fitzone.local
Get-DnsServerZone
```

## Troubleshooting

| Problem | Action | Result |
| --- | --- | --- |
| Client could not use the domain's DNS with its default server | Set the client DNS to the domain controller and flushed the cache | fitzone.local resolved |
| Domain join rejected the credentials | Retried with the correct domain credentials | Client joined the domain |

## Actual Results

`nslookup fitzone.local` resolved to 172.16.0.5 and the client joined the domain.

## Screenshot Evidence

### Figure A9. Client DNS pointed at the domain controller

![Figure A9: Client DNS pointed at the domain controller](screenshots/A9-dns-client-configuration-nslookup.png)

*`Set-DnsClientServerAddress` points the client's Ethernet adapter to **172.16.0.5**, `ipconfig /flushdns` clears the cache, and `nslookup fitzone.local` returns **172.16.0.5** from server fz-dc01.*

### Figure A10. DNS zones hosted on FZ-DC01

![Figure A10: DNS zones hosted on FZ-DC01](screenshots/A10-dns-server-zones.png)

*`Get-DnsServerZone` lists the primary zones **fitzone.local** and **_msdcs.fitzone.local** (both Active Directory-integrated) and the default reverse lookup zones.*

### Figure A8. FZ-ADMIN-AM joined to fitzone.local

![Figure A8: FZ-ADMIN-AM joined to fitzone.local](screenshots/A8-domain-join-verification.png)

*`Get-CimInstance Win32_ComputerSystem` on FZ-ADMIN-AM returns Domain **fitzone.local** and PartOfDomain **True**, confirming the join after the restart.*


## Skills Demonstrated

- DNS client configuration and connectivity testing
- Name resolution troubleshooting
- Domain join troubleshooting
