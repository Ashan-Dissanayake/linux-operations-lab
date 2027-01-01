
# Disk Full - Troubleshooting Runbook

## Overview

This runbook provides a systematic troubleshooting procedure for diagnosing and resolving disk space exhaustion incidents on Linux servers.

The objective is to identify the root cause of disk space consumption, safely recover available storage, and verify filesystem availability after recovery.

## Objectives

- Identify filesystem capacity and disk utilization issues.
- Investigate disk space exhaustion.
- Identify large files and directories.
- Investigate log files and temporary storage consumption.
- Identify deleted files still held open by processes.
- Perform safe disk space recovery.
- Verify filesystem availability after recovery.
- Implement preventive storage management practices.

## Scope

This runbook covers the following areas:

1. Filesystem capacity and utilization.
2. Directory and file size analysis.
3. Log file consumption.
4. Temporary file storage.
5. Deleted files held open by processes.
6. Inode exhaustion.
7. Disk space recovery.
8. Post-recovery verification.
9. Storage monitoring and prevention.

## Prerequisites

- Linux server access.
- SSH access (if troubleshooting remotely).
- Basic Linux command-line knowledge.
- Appropriate permissions to inspect filesystems and system directories.
- Sufficient permissions to perform authorized cleanup operations.

## Troubleshooting Workflow

```mermaid
flowchart TD
    A[Disk Full Alert] --> B[Initial Assessment]
    B --> C[Filesystem Inspection]
    C --> D[Disk Usage Analysis]
    D --> E[Large File Investigation]
    E --> F[Log and Temporary File Analysis]
    F --> G[Inode and Open File Inspection]
    G --> H[Root Cause Identification]
    H --> I[Recovery Procedure]
    I --> J[Verification]
    J --> K[Storage Recovered]
```

## Runbook Sections

| File | Description |
|---|---|
| 01-incident-overview.md | Incident definition and impact |
| 02-initial-assessment.md | Initial investigation |
| 03-diagnostic-procedures.md | Detailed diagnostic commands |
| 04-root-cause-analysis.md | Root cause identification |
| 05-recovery-procedures.md | Recovery actions |
| 06-verification.md | Post-recovery validation |
| 07-prevention.md | Preventive measures |

## Environment

- Operating System: Rocky Linux / Ubuntu
- Shell: Bash
- Filesystem Utilities: df, du, lsblk, find
- Storage Utilities: lsblk, blkid, findmnt
- Log Management: journalctl
- Process Inspection: lsof, ps
- Package Management: DNF / APT

## Important Notes

- Always identify the affected filesystem before cleanup.
- Collect diagnostic evidence before deleting files.
- Do not delete system files without understanding their purpose.
- Avoid manually deleting active application log files.
- Do not delete files from /var/lib without identifying their ownership and purpose.
- Verify available disk space after recovery.
- Record all cleanup and recovery actions.

## Success Criteria

The incident is considered resolved when:

- Filesystem utilization is within acceptable limits.
- Sufficient free disk space is available.
- Critical system services are functioning.
- Application operations are working correctly.
- Inode availability is sufficient.
- No unexpected storage consumption continues.
- Monitoring indicates stable filesystem utilization.
