# Missing Evidence and Technical Discrepancies Report (version 2)

Source: `FitZone-Portfolio-Preview.pdf` (13 pages, 25 embedded screenshots), now the primary source. Four screenshots (E1-E4) were kept from the earlier Word-based package because the new document does not repeat them. Nothing below was silently changed; where sources disagree, both versions are listed.

## 1. Security and privacy

| ID | Status | Finding |
| --- | --- | --- |
| S1 | Resolved in the new document | The earlier MariaDB screenshot showed a database password in plain text. The new screenshots (O5) list only user names and hosts. **If that earlier password was ever shared or uploaded, still change the `osticketuser` password** and update osTicket's database setting (`ost-config.php`) to match. |
| S2 | Resolved in the new document | The earlier Remote Desktop screenshots showed a public IP address. None of the 25 new screenshots shows one. Only private `172.16.0.x` addresses appear. |
| S3 | Low, check | Staff display name "Jane" appears at the top of O10-O12, and the sample ticket user email is `testuser@fitzone.local`. Confirm neither is a real person. |
| S4 | Low, check | A5 shows domain object GUIDs and SIDs. They are not secrets, but you can crop them if you prefer. |

Do not upload the raw screenshot folders (`AM_zip.zip`, `OS_Ticketing_zip.zip`). They are unreviewed originals and were not copied into this repository.

## 2. Discrepancies to resolve

| ID | Severity | What differs | How the repository handles it | Action |
| --- | --- | --- | --- | --- |
| N1 | Medium | Resource group: your instructions and earlier screenshots (E1, E3) say **FitZone-Gym**; the VM list (A1) and creation review (E2) say **FZ-ADMIN-RG**. | Both names are shown wherever it matters. | Check the Azure portal, then keep one name and add a one-line note if resources were moved. |
| N2 | Low | FZ-ADMIN-AM shows Windows 11 Pro **build 26200** in System Information (A3) but **build 26300** in phpinfo (O3). | Documented as Windows 11 Pro; build numbers are not claimed. | Run `winver` and note the version. A Windows update between captures could explain it. |
| N3 | Low | Bastion: A2 is the Bastion page of **FZ-DC01** (vnet-eastus2-2-bastion, Developer SKU, Succeeded). The earlier E3 is a configuration page for **FZ-ADMIN-AM** showing vnet-eastus2-1. No Bastion session appears anywhere. | Described as "provisioned", never as "connected through Bastion". | Add a session screenshot if you used it; otherwise leave as is. |
| N4 | Medium | The write-up says the "Cannot log in" ticket was created, assigned to IT, answered and closed. The screenshots (O11, O12) show only a different sample ticket, "Printer", which is unassigned. | Marked **Documented (needs screenshots)** and the difference is stated openly. | Add screenshots of the "Cannot log in" ticket steps, or re-word the PDF to say the screenshots show a sample ticket (it already says this once). |
| N5 | Low | The write-up says you connected as **it.test**. A13 shows the listing but not which account was used. | Stated as "listed from the client". | Add `whoami` plus the share listing as it.test. |
| N6 | Low | O6 shows two `extension=mysqli` lines, Notepad opened, then a clean check. The exact edit is not shown. | README describes only what is visible. | Add a sentence on what you changed. |
| N7 | Low | A12 shows the `icacls` grant succeeding, not the resulting permission listing. | Marked "Evidenced (resulting permission listing not shown)". | Optional: capture `icacls C:\FitZone-Shared`. |
| N8 | Low | The osTicket dashboard chart (O10) shows `NaN` labels. This is a new install with no history; the cause was not investigated. | Mentioned in the figure caption. | None needed. |
| N9 | Info | The raw capture name in `AM_zip.zip` mentions "Server IP 172.16.0.4", while A5 and A9 show the domain controller at 172.16.0.5. The earlier package listed 172.16.0.4 for the workstation. | Only 172.16.0.5 (proven) is used for the DC. The workstation address is not stated. | Confirm with `ipconfig` on each machine. |
| N10 | Info | O3's *Build System* line says Windows Server 2022 Datacenter. That is where PHP was compiled, not the host. | Explained in the O3 caption. | None. |

## 3. Layout issues in the preview PDF

These are formatting problems in `FitZone-IT-Support-Project.pdf` (copied unchanged from your preview):

- Page 2: the bullet "Joined FZ-ADMIN-AM to the domain" is overlapped by the screenshot below it.
- Page 4 and 5: the last bullets ("Connected with the it.test account...") run into the screenshot below.
- Page 12 to 13: the heading **Project Outcome** sits at the bottom of page 12 and its text starts on page 13. Add a page break before the heading.
- Several screenshots (A5, A6, A11) are very wide with small text; give them a full page width or crop to the key lines.

Fix these in your Word file, then use **Save As > PDF** and replace the PDF in the repository.

## 4. Missing evidence (not fabricated)

| Item | Status in README | What would fix it |
| --- | --- | --- |
| Resource group and virtual network creation | Partially evidenced | Redacted screenshots of both. (Raw captures such as `Resource Group.png` exist in `AM_zip.zip`; they were not used because they are unreviewed.) |
| Azure Bastion session | Evidenced for provisioning only | Screenshot of a session |
| RDP session | Documented only | Screenshot with the address cropped |
| Ticket assign / reply / close | Documented | Screenshots of the "Cannot log in" ticket |
| Share access as it.test | Not shown | `whoami` plus share listing |
| Networking fundamentals, VPN, storage accounts | Fundamentals / Needs additional evidence | Hands-on lab screenshots, or delete the rows |

## 5. Screenshot quality

All 25 images were extracted losslessly (PNG) from the PDF at their embedded resolution (A11 and A12 are about 1500-1780 px wide, others 680-1880 px). None needed rotating. The smallest, widest-aspect images (A12, 1500 x 80 px) are readable but thin. No stock or replacement images were used.
