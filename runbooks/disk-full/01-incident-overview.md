
# Incident Overview - Disk Full

## 1. Incident Description

A Disk Full incident occurs when a filesystem reaches or approaches its available storage capacity.

When a filesystem runs out of available space, applications and system services may fail to create or modify files.

This can affect application availability, logging, database operations, package management, and overall system stability.

A disk full condition can also occur when all available inodes are consumed, even if filesystem storage capacity is still available.

## 2. Common Symptoms

- Disk usage reaches 100%.
- Applications fail to write files.
- Database operations fail.
- Application logs cannot be written.
- SSH sessions or system operations become unstable.
- Package installation or updates fail.
- Temporary file creation fails.
- Services fail to start or restart.
- Applications report No space left on device.

## 3. Potential Causes

### Log File Consumption

- Application logs grow continuously.
- System logs consume excessive storage.
- Log rotation is not configured correctly.
- Debug logging remains enabled.

### Application Data Growth

- Application-generated files accumulate.
- Upload directories consume excessive storage.
- Temporary application files are not removed.
- Application backups accumulate.

### Temporary File Accumulation

- Temporary files remain in /tmp.
- Temporary files remain in /var/tmp.
- Failed processes leave unnecessary files.

### Package and Cache Consumption

- Package manager caches accumulate.
- Old package metadata remains stored.
- Downloaded package files are not cleaned.

### Database Storage Growth

- Database files increase in size.
- Database logs accumulate.
- Database backups consume excessive storage.
- Database temporary files grow unexpectedly.

### Deleted Files Held Open

- A process continues holding a deleted file open.
- Disk space is not released until the process closes the file descriptor.

### Inode Exhaustion

- Large numbers of small files consume available inodes.
- Filesystem cannot create additional files despite having free disk space.

## 4. Incident Impact

Possible operational impacts:

- Applications cannot write data.
- Database transactions fail.
- Logging becomes unavailable.
- System updates fail.
- Application deployments fail.
- Critical services become unstable.
- Data integrity risks increase.

## 5. Incident Severity

| Severity | Description |
|---|---|
| Critical | Root or critical application filesystem exhausted, affecting production services |
| High | Important application or database filesystem exhausted |
| Medium | Filesystem approaching capacity with limited operational impact |
| Low | Non-critical filesystem experiencing increased utilization |

## 6. Initial Information Collection

Record the following information:

- Incident detection time.
- Hostname.
- Affected filesystem.
- Filesystem mount point.
- Total storage capacity.
- Used storage.
- Available storage.
- Filesystem utilization percentage.
- Inode utilization.
- Affected applications or services.
- Recent deployments or configuration changes.

## 7. Investigation Principle

Do not immediately delete large files when a disk full incident occurs.

First identify:

- Which filesystem is affected.
- Whether the problem is storage capacity or inode exhaustion.
- Which directories consume the most storage.
- Which files or processes are responsible.
- Whether the affected data is safe to remove or requires retention.

Identify the root cause before performing recovery operations.
