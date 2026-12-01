# WilyTech — Windows Server Backup & Restore

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-Administration-blue)
![Lab](https://img.shields.io/badge/Lab-Core%20Objectives%20Completed-green)

## Project Overview

This hands-on enterprise simulation demonstrates Windows Server Backup administration, file recovery, Active Directory System State protection, scheduled backups, troubleshooting and operational auditing.

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | WilyTech (simulated enterprise) |
| Server | DC01 — Windows Server 2022 |
| Domain | ad.wilytech.test |
| Platform | VMware Workstation |
| Backup solution | Windows Server Backup |
| Destination | WilyTech-Backup (B:) |
| Capacity | 99.98 GiB |
| Test directory | `C:\WilyTech-Backup-Test` |
| Schedule | Daily at 11:00 PM |
| Backup mode | VSS Copy Backup |

## Results

- Manual backup and file recovery completed successfully (events 4 and 214).
- System State backup catalog includes Active Directory, SYSVOL and Registry.
- Scheduled backup configured (event 99); first automatic execution not verified.
- Inspected VSS writers reported Stable / No error.
- Backup audit report exported and validated.
- NTDS, DNS, DHCPServer, Netlogon and DFSR reported Running.
- Backup volume reported Healthy, with 85.03 GiB free.

## Implementation and Evidence

Expand each section to view all 45 screenshots.

### 1. Windows Server Backup Installation

Installation and initial access to Windows Server Backup.

<details>
<summary>View screenshots (3)</summary>

**01. Windows server backup feature selection**

![Windows server backup feature selection](screenshots/01-windows-server-backup-feature-selection.png)

**02. Windows server backup installation success**

![Windows server backup installation success](screenshots/02-windows-server-backup-installation-success.png)

**03. Windows server backup console**

![Windows server backup console](screenshots/03-windows-server-backup-console.png)

</details>

### 2. Backup Storage Configuration

A separate virtual backup volume B: was configured and verified.

<details>
<summary>View screenshots (6)</summary>

**04. Backup virtual disk configuration**

![Backup virtual disk configuration](screenshots/04-backup-virtual-disk-configuration.png)

**05. Backup disk added to vmware**

![Backup disk added to vmware](screenshots/05-backup-disk-added-to-vmware.png)

**06. New backup disk detected**

![New backup disk detected](screenshots/06-new-backup-disk-detected.png)

**07. Backup disk initialized**

![Backup disk initialized](screenshots/07-backup-disk-initialized.png)

**08. Backup volume created**

![Backup volume created](screenshots/08-backup-volume-created.png)

**09. Backup volume powershell verification**

![Backup volume powershell verification](screenshots/09-backup-volume-powershell-verification.png)

</details>

### 3. File Backup and Recovery

A manual backup was created, a test file was deleted, and file recovery was performed and validated.

<details>
<summary>View screenshots (11)</summary>

**10. Backup test files created**

![Backup test files created](screenshots/10-backup-test-files-created.png)

**11. Custom backup items selection**

![Custom backup items selection](screenshots/11-custom-backup-items-selection.png)

**12. Backup destination selected**

![Backup destination selected](screenshots/12-backup-destination-selected.png)

**13. Manual backup completed**

![Manual backup completed](screenshots/13-manual-backup-completed.png)

**14. Backup version verification**

![Backup version verification](screenshots/14-backup-version-verification.png)

**15. Backup items verification**

![Backup items verification](screenshots/15-backup-items-verification.png)

**16. Recoverable files verification**

![Recoverable files verification](screenshots/16-recoverable-files-verification.png)

**17. Accidental file deletion**

![Accidental file deletion](screenshots/17-accidental-file-deletion.png)

**18. File recovery options**

![File recovery options](screenshots/18-file-recovery-options.png)

**19. File recovery completed**

![File recovery completed](screenshots/19-file-recovery-completed.png)

**20. Restored file validation**

![Restored file validation](screenshots/20-restored-file-validation.png)

</details>

### 4. System State Backup

A backup including System State was created and its availability verified.

<details>
<summary>View screenshots (3)</summary>

**21. System state backup selection**

![System state backup selection](screenshots/21-system-state-backup-selection.png)

**22. System state backup completed**

![System state backup completed](screenshots/22-system-state-backup-completed.png)

**23. System state backup verification**

![System state backup verification](screenshots/23-system-state-backup-verification.png)

</details>

### 5. Scheduled Backup Configuration

A daily backup was configured for 11:00 PM. Policy and task configuration were inspected; automatic execution remains unverified.

<details>
<summary>View screenshots (9)</summary>

**24. Scheduled backup items**

![Scheduled backup items](screenshots/24-scheduled-backup-items.png)

**25. Scheduled backup time**

![Scheduled backup time](screenshots/25-scheduled-backup-time.png)

**26. Scheduled backup destination**

![Scheduled backup destination](screenshots/26-scheduled-backup-destination.png)

**27. Scheduled backup confirmation**

![Scheduled backup confirmation](screenshots/27-scheduled-backup-confirmation.png)

**28. Backup schedule success**

![Backup schedule success](screenshots/28-backup-schedule-success.png)

**29. Backup policy verification**

![Backup policy verification](screenshots/29-backup-policy-verification.png)

**30. Backup summary verification**

![Backup summary verification](screenshots/30-backup-summary-verification.png)

**31. Scheduled backup task verification**

![Scheduled backup task verification](screenshots/31-scheduled-backup-task-verification.png)

**32. Scheduled backup task details**

![Scheduled backup task details](screenshots/32-scheduled-backup-task-details.png)

</details>

### 6. Troubleshooting and VSS Health

An on-demand task error was investigated and VSS writers, including NTDS, were inspected.

<details>
<summary>View screenshots (5)</summary>

**33. Scheduled backup on demand error**

![Scheduled backup on demand error](screenshots/33-scheduled-backup-on-demand-error.png)

**34. Scheduled backup root cause analysis**

![Scheduled backup root cause analysis](screenshots/34-scheduled-backup-root-cause-analysis.png)

**35. Vss writers health check**

![Vss writers health check](screenshots/35-vss-writers-health-check.png)

**36. Vss writers status verification**

![Vss writers status verification](screenshots/36-vss-writers-status-verification.png)

**37. Ntds writer health verification**

![Ntds writer health verification](screenshots/37-ntds-writer-health-verification.png)

</details>

### 7. Backup Auditing and Reporting

Backup and recovery events were reviewed, exported to CSV and imported for validation.

<details>
<summary>View screenshots (3)</summary>

**38. Backup event logs verification**

![Backup event logs verification](screenshots/38-backup-event-logs-verification.png)

**39. Backup audit report export**

![Backup audit report export](screenshots/39-backup-audit-report-export.png)

**40. Backup audit report validation**

![Backup audit report validation](screenshots/40-backup-audit-report-validation..png)

</details>

### 8. Final Infrastructure Verification

Critical services, domain information, backup catalog and storage health were checked.

<details>
<summary>View screenshots (5)</summary>

**41. Post backup service health verification**

![Post backup service health verification](screenshots/41-post-backup-service-health-verification.png)

**42. Post backup active directory verification**

![Post backup active directory verification](screenshots/42-post-backup-active-directory-verification.png)

**43. Final backup versions verification**

![Final backup versions verification](screenshots/43-final-backup-versions-verification.png)

**44. System state backup content verification**

![System state backup content verification](screenshots/44-system-state-backup-content-verification.png)

**45. Backup storage health capacity**

![Backup storage health capacity](screenshots/45-backup-storage-health-capacity.png)

</details>

## PowerShell and Command-Line Tools

```powershell
wbadmin get versions -backupTarget:B:
wbadmin get items -version:12/01/2026-05:01 -backupTarget:B:
Get-WBPolicy
Get-WBSummary
vssadmin list writers
Get-Service NTDS,DNS,DHCPServer,Netlogon,DFSR
Get-ADDomain
Get-Volume -DriveLetter B
Get-WinEvent -LogName "Microsoft-Windows-Backup" -MaxEvents 50 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message |
    Export-Csv "C:\WilyTech-Reports\Backup-Audit-Report.csv" -NoTypeInformation
```

## Scope and Limitations

File recovery was tested. System State recovery was not performed; it requires an isolated recovery environment. Bare Metal Recovery was not enabled. The first automatic backup execution remains to be verified. A separate virtual volume is not a substitute for independent, off-site or offline backups in production.

## Skills Demonstrated

Windows Server administration, backup storage provisioning, file recovery, System State backup, backup scheduling, VSS diagnostics, PowerShell, event log analysis and technical documentation.
