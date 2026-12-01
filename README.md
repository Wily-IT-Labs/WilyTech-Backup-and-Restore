# WilyTech — Windows Server Backup & Restore

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-Administration-blue)
![Lab](https://img.shields.io/badge/Lab-Core%20Objectives%20Completed-green)

## Project Overview

This hands-on lab simulates backup administration and file recovery in a Windows Server 2022 enterprise environment. The project demonstrates backup configuration, recovery operations, Active Directory System State protection, scheduled backups, PowerShell administration, and operational auditing.

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | WilyTech (simulated enterprise) |
| Server | DC01 — Windows Server 2022 |
| Domain | ad.wilytech.test |
| Platform | VMware Workstation |
| Backup solution | Windows Server Backup |
| Backup destination | WilyTech-Backup (B:) |
| Backup volume capacity | 99.98 GB (PowerShell binary units) |
| Test directory | `C:\WilyTech-Backup-Test` |
| Scheduled backup | Daily at 11:00 PM |
| Backup mode | VSS Copy Backup |

## Objectives and Results

| Objective | Result |
|---|---|
| Configure backup storage | Completed |
| Create file and folder backup | Completed |
| Perform file recovery | Completed |
| Create System State backup | Completed |
| Verify backup versions and catalog | Completed |
| Configure automatic backup schedule | Completed |
| Diagnose scheduled task restrictions | Completed |
| Verify VSS writer health | Completed for inspected writers |
| Audit backup and recovery events | Completed |
| Export and validate CSV audit report | Completed |
| Verify critical domain services | Completed |
| Verify first automatic backup execution | Pending |
| Perform System State recovery | Not performed — isolated recovery lab required |

## 1. Backup Storage and File Recovery

A separate virtual backup volume, B:, was configured as the destination for Windows Server Backup. A test directory was backed up, and a file recovery operation was performed. Windows Backup event 214 confirmed successful file recovery.

## 2. System State Backup

A second backup included System State. The backup catalog confirmed the availability of Active Directory (NTDS), SYSVOL, Registry, and selected files. This protects important domain controller components, but catalog verification does not replace a recovery test.

```powershell
wbadmin get versions -backupTarget:B:
wbadmin get items -version:12/01/2026-05:01 -backupTarget:B:
```

<details>
<summary>Backup versions and System State catalog evidence</summary>

![Backup versions](screenshots/43-final-backup-versions-verification.png)
![System State catalog](screenshots/44-system-state-backup-content-verification.png)

</details>

## 3. Scheduled Backup Configuration

Windows Server Backup was configured to run daily at 11:00 PM, including the test directory and System State, using B: as the destination. VSS Copy Backup was selected. Bare Metal Recovery was not enabled.

```powershell
Get-WBPolicy
Get-WBSummary
Get-ScheduledTask -TaskPath "\Microsoft\Windows\Backup\" |
    Select-Object TaskName, State
Get-ScheduledTaskInfo -TaskName "Microsoft-Windows-WindowsBackup" `
    -TaskPath "\Microsoft\Windows\Backup\"
```

The backup policy and scheduled task were verified. The first automatic execution was not yet verified at the end of the documented session.

## 4. Troubleshooting and VSS Verification

An attempt to manually start the scheduled backup task returned HRESULT `0x80041328`: the task settings do not allow an on-demand start. Inspection confirmed that the task was enabled but `AllowDemandStart` was false. This restriction was distinguished from a backup failure; the existing schedule was preserved.

```powershell
(Get-ScheduledTask -TaskName "Microsoft-Windows-WindowsBackup" `
    -TaskPath "\Microsoft\Windows\Backup\").Settings |
    Select-Object AllowDemandStart, Enabled, StartWhenAvailable

vssadmin list writers
vssadmin list writers | Select-String "Writer name: 'NTDS'" -Context 0,4
```

The inspected VSS writers, including NTDS, reported a stable state with no errors.

## 5. Backup Event Auditing and Reporting

The Windows Backup event log was reviewed to confirm backup completion, successful file recovery, and schedule configuration.

| Event ID | Observed meaning |
|---|---|
| 1 | Backup started |
| 4 | Backup finished successfully |
| 14 | Backup operation completed |
| 99 | Scheduled backup configured |
| 192 | Recovery started |
| 208 | File recovery completed |
| 214 | File recovery completed successfully |

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Backup" -MaxEvents 50 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message |
    Export-Csv "C:\WilyTech-Reports\Backup-Audit-Report.csv" -NoTypeInformation

Import-Csv "C:\WilyTech-Reports\Backup-Audit-Report.csv" |
    Format-Table TimeCreated, Id, LevelDisplayName, Message -AutoSize -Wrap
```

The audit report was generated and its contents were validated using PowerShell.

## 6. Post-Backup Domain Controller Validation

```powershell
Get-Service NTDS,DNS,DHCPServer,Netlogon,DFSR |
    Select-Object Name, Status, StartType

Get-ADDomain |
    Select-Object DNSRoot, NetBIOSName, PDCEmulator, InfrastructureMaster, RIDMaster
```

All five inspected services were running with automatic startup. Active Directory domain information and domain-level FSMO role holders were successfully queried. These checks confirm basic operational availability, not a comprehensive domain health assessment.

## 7. Backup Storage Health

```powershell
Get-Volume -DriveLetter B |
    Select-Object DriveLetter, FileSystemLabel, HealthStatus,
    @{Name="TotalGB";Expression={[math]::Round($_.Size/1GB,2)}},
    @{Name="UsedGB";Expression={[math]::Round(($_.Size-$_.SizeRemaining)/1GB,2)}},
    @{Name="FreeGB";Expression={[math]::Round($_.SizeRemaining/1GB,2)}}
```

| Metric | Observed value |
|---|---|
| Health status | Healthy |
| Total capacity | 99.98 GB |
| Used space | 14.95 GB |
| Free space | 85.03 GB |
| Available backup versions | 2 |

<details>
<summary>Storage health verification evidence</summary>

![Backup storage health](screenshots/45-backup-storage-health-capacity.png)

</details>

## Repository Structure

```text
WilyTech-Backup-and-Restore/
├── README.md
├── screenshots/       # Lab evidence
└── reports/           # Optional exported audit report
```

Browse the [screenshots directory](screenshots/) for additional lab evidence.

## Skills Demonstrated

- Windows Server Backup administration
- File and folder backup and recovery
- Active Directory System State backup
- Backup scheduling and monitoring
- PowerShell and wbadmin administration
- Task Scheduler troubleshooting
- Volume Shadow Copy Service (VSS) diagnostics
- Event log auditing and CSV reporting
- Domain controller service validation
- Backup storage capacity monitoring

## Production Considerations and Next Steps

- Verify the first scheduled backup and monitor subsequent executions.
- Test System State recovery in an isolated environment using an appropriate Active Directory recovery procedure.
- Define recovery point and recovery time objectives (RPO and RTO).
- Apply a 3-2-1 backup strategy with independent and offsite storage. A separate virtual disk on the same host is not sufficient protection against host failure.
- Restrict access to backup data and regularly test recovery procedures.

## Conclusion

The core lab objectives were completed, including successful file recovery, System State backup creation, backup catalog inspection, scheduled backup configuration, and operational auditing. The project demonstrates practical foundational skills relevant to IT Support and Junior System Administrator roles. Automatic execution and System State restoration remain separate validation tasks.
