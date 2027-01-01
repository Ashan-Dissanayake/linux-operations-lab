
# Recovery Procedures

## 1. Objective

Restore sufficient filesystem capacity after identifying the root cause of the disk full incident.

## 2. Recovery Safety

Before making changes:

- Confirm the affected filesystem.
- Identify the files responsible for storage consumption.
- Verify file ownership and purpose.
- Check backup and retention requirements.
- Collect diagnostic evidence.
- Confirm authorization.
- Assess the impact of deleting or modifying files.

Never delete unknown files from system or application directories.

## 3. Log File Recovery

If excessive log accumulation is identified:

1. Identify the responsible log file.
2. Determine whether the application is actively writing to it.
3. Inspect the logging configuration.
4. Confirm log retention requirements.
5. Use the application's supported log rotation procedure.

Inspect log files:

```bash
sudo ls -lh /var/log
```

Inspect log rotation configuration:

```bash
sudo cat /etc/logrotate.conf
```

Inspect configured rotation rules:

```bash
sudo ls /etc/logrotate.d/
```

Test logrotate configuration:

```bash
sudo logrotate -d /etc/logrotate.conf
```

If an approved rotation is required:

```bash
sudo logrotate -f /etc/logrotate.conf
```

Important:

Do not manually delete active log files. Log rotation should preserve application logging behavior and correctly handle file reopening.

## 4. System Journal Recovery

Inspect journal storage:

```bash
sudo journalctl --disk-usage
```

Example: Remove archived journal entries older than 14 days.

```bash
sudo journalctl --vacuum-time=14d
```

Alternatively, limit archived journal storage:

```bash
sudo journalctl --vacuum-size=500M
```

Important:

Use a retention policy approved for the environment. Vacuuming journal files does not remove every active journal entry.

## 5. Temporary File Recovery

Inspect:

```bash
sudo du -sh /tmp /var/tmp
```

Identify candidate files:

```bash
sudo find /tmp -xdev -type f -mtime +7 -ls 2>/dev/null
```

After verifying ownership, usage, and retention requirements, remove only approved temporary files.

Example:

```bash
sudo rm -i /tmp/example-temporary-file
```

Do not blindly remove all files from /tmp or /var/tmp. Active applications may depend on them.

## 6. Package Cache Recovery

### Rocky Linux

Inspect cache:

```bash
sudo dnf clean all
```

### Ubuntu

Inspect cache:

```bash
sudo apt clean
```

These commands remove package manager cache data, not installed applications.

## 7. Deleted Files Held Open

If deleted files are still held open:

Inspect:

```bash
sudo lsof +L1
```

Identify the responsible process.

Preferred recovery:

1. Determine why the file was deleted.
2. Check whether the process supports reopening its log files.
3. Use the application's supported log reopening mechanism.
4. If necessary, perform an authorized service restart.
5. Verify that the deleted file descriptor has been released.

Example:

```bash
sudo systemctl restart application.service
```

Only restart the service after evaluating operational impact.

Do not kill unknown processes.

## 8. Inode Exhaustion Recovery

If inode exhaustion is identified:

1. Identify the directory containing excessive files.
2. Determine which application owns those files.
3. Identify the retention and cleanup policy.
4. Confirm which files are safe to remove.
5. Remove approved unnecessary files using application-specific cleanup procedures.

Inspect:

```bash
df -i
```

```bash
sudo find /var -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -nr | head -20
```

Avoid deleting files from application or database directories without understanding their purpose.

## 9. Database Storage Recovery

If database storage growth is identified:

1. Identify the database storage directory.
2. Inspect database logs and backup retention.
3. Identify the storage growth source.
4. Use database-specific maintenance operations.
5. Verify database integrity after recovery.

Important:

Never manually delete database data files, transaction logs, WAL files, or internal storage files.

Use the database vendor's supported maintenance and recovery procedures.

## 10. Filesystem and Storage Recovery

If filesystem errors or storage device failures are identified:

1. Identify the affected block device.
2. Inspect kernel logs.
3. Verify storage device health.
4. Check backup availability.
5. Plan filesystem repair or storage replacement.
6. Perform repair using an appropriate maintenance procedure.

Important:

Do not run filesystem repair commands against a mounted, active filesystem. Use the filesystem-specific offline repair procedure and appropriate maintenance window.

## 11. Recovery Documentation

Record:

- Recovery action performed.
- Files or directories cleaned.
- Storage recovered.
- Commands executed.
- Configuration changes.
- Services restarted.
- Recovery timestamp.
- Verification results.

## 12. Rollback

If a recovery action causes unexpected problems:

1. Stop further cleanup operations.
2. Preserve remaining diagnostic evidence.
3. Restore files from an approved backup if required.
4. Restore previous configuration.
5. Restart affected services if necessary.
6. Verify application and filesystem functionality.
7. Escalate if recovery is unsuccessful.
