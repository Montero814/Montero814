# Environment Reference

| Item | Value | Evidence |
| --- | --- | --- |
| Cloud region | East US 2 | A1 |
| Resource group | FitZone-Gym (project notes, E1, E3); FZ-ADMIN-RG (A1, E2). Unresolved, see review report N1 | A1, E1-E3 |
| VM size | Standard_D2alds_v6 | A1 |
| Domain | fitzone.local | A5 |
| Domain controller | FZ-DC01, 172.16.0.5, Windows Server 2022 Datacenter Azure Edition (build 20348) | A4, A5 |
| Administration client | FZ-ADMIN-AM, Windows 11 Pro (10.0.26200) | A3 |
| OUs | FitZone Employees; IT Department | A6, E4 |
| Test user / group | it.test; IT Support (Global, Security) | A6, A7 |
| DNS | Primary zones fitzone.local, _msdcs.fitzone.local | A10 |
| Share | `C:\FitZone-Shared` as FitZone-Shared | A11 |
| Web stack | Apache 2.4, PHP 8.3.37, MariaDB 11.8 | O1-O5 |
| Help desk | osTicket 1.18.5 at `http://localhost/osticket/` | O8 |
| Bastion | Developer SKU, vnet-eastus2-2-bastion, provisioned for FZ-DC01 | A2 |
