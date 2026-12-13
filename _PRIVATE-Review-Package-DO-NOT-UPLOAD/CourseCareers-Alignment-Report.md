# CourseCareers Alignment Report (version 2)

The alignment table in the main README is the working version. Changes from version 1, based on the new project document:

| Topic | Before | Now | Why |
| --- | --- | --- | --- |
| Azure Bastion | Partially evidenced | Evidenced (provisioning) | A2 shows provisioning state Succeeded. |
| Windows Server 2022 on FZ-DC01 | Not claimed | Evidenced | A4 `Get-ComputerInfo`. |
| Domain join | Evidenced (post-restart check missing) | Evidenced | A8 shows PartOfDomain True. |
| NTFS permissions | Needs additional evidence | Evidenced (listing not shown) | A12 `icacls` output. |
| Ticket handling (assign, reply, close) | Needs additional evidence | Documented (needs screenshots) | The project document states it was completed; no screenshots. |
| RDP | Evidenced | Documented | The new screenshots no longer show Remote Desktop windows. |
| Resource groups | Evidenced | Partially evidenced | Resource group name conflicts (N1). |

Rows for networking fundamentals, VPN concepts and Azure storage accounts are unchanged. Check them against your syllabus and delete any that are not part of your course.
