
# Root Cause Analysis

## 1. Objective

Identify the actual cause of disk space exhaustion using filesystem information, file analysis, process inspection, and system logs.

## 2. Root Cause Categories

### Case 01 - Application Log Growth

Symptoms:

- /var/log or application log directories consume excessive storage.
- One or more log files are unusually large.
- Application errors are repeatedly recorded.

Investigation:

```bash
sudo du -sh /var/log
```

```bash
sudo find /var/log -type f -size +50M -ls
```

```bash
sudo journalctl --disk-usage
```

Possible root causes:

- Missing log rotation.
- Excessive debug logging.
- Repeated application exceptions.
- Incorrect logging configuration.

### Case 02 - Application Data Accumulation

Symptoms:

- Application data directories consume excessive storage.
- Uploaded files or generated reports accumulate.
- Temporary application data is not removed.

Investigation:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

```bash
sudo find /var -xdev -type f -size +100M -ls 2>/dev/null
```

Possible root causes:

- Uncontrolled file uploads.
- Missing retention policies.
- Application cleanup jobs not executing.
- Unexpected application data growth.

### Case 03 - Temporary File Accumulation

Symptoms:

- /tmp or /var/tmp consumes excessive storage.
- Large numbers of old temporary files exist.

Investigation:

```bash
sudo du -sh /tmp /var/tmp
```

```bash
sudo find /tmp -xdev -type f -mtime +7 -ls 2>/dev/null
```

Possible root causes:

- Temporary files not cleaned.
- Failed application processes.
- Incomplete file processing operations.
- Incorrect cleanup configuration.

### Case 04 - Package Cache Consumption

Symptoms:

- Package manager cache directories consume excessive storage.
- Downloaded package files remain stored.

Investigation:

Rocky Linux:

```bash
sudo du -sh /var/cache/dnf
```

Ubuntu:

```bash
sudo du -sh /var/cache/apt
```

Possible root causes:

- Package caches not cleaned.
- Repeated package downloads.
- Accumulated package metadata.

### Case 05 - Deleted Files Held Open

Symptoms:

- Disk utilization remains high after deleting files.
- Filesystem usage reported by df is higher than expected from du.
- Large deleted files are associated with running processes.

Investigation:

```bash
sudo lsof +L1
```

Possible root causes:

- Application continues holding deleted log files.
- Log rotation does not trigger file reopening.
- Process has not released deleted file descriptors.

### Case 06 - Inode Exhaustion

Symptoms:

- System reports No space left on device.
- Filesystem still has available storage capacity.
- Inode utilization reaches 100%.

Investigation:

```bash
df -i
```

```bash
sudo find /var -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -nr | head -20
```

Possible root causes:

- Excessive small files.
- Application-generated session files.
- Cache files accumulating.
- Mail queue accumulation.

### Case 07 - Database Storage Growth

Symptoms:

- Database directories consume excessive storage.
- Database operations fail.
- Database logs or backups increase in size.

Investigation:

```bash
sudo du -xhd1 /var/lib 2>/dev/null | sort -h
```

Possible root causes:

- Database data growth.
- Uncontrolled backup retention.
- Transaction log accumulation.
- Database maintenance issues.

Important:

Database files and transaction logs must not be manually deleted. Use database-specific maintenance and recovery procedures.

### Case 08 - Filesystem or Storage Device Issues

Symptoms:

- Disk I/O errors.
- Filesystem becomes read-only.
- Storage device reports errors.

Investigation:

```bash
sudo dmesg -T | grep -iE 'I/O error|filesystem|ext4|xfs'
```

```bash
lsblk -f
```

Possible root causes:

- Storage device failure.
- Filesystem corruption.
- Underlying block device problems.

## 3. Root Cause Mapping

| Observation | Potential Root Cause |
|---|---|
| /var/log is unusually large | Log accumulation |
| /tmp consumes excessive space | Temporary file accumulation |
| /var/cache consumes excessive space | Package cache |
| df usage higher than du usage | Deleted open files or filesystem overhead |
| Inode usage reaches 100% | Excessive small files |
| /var/lib consumes excessive space | Database or application data growth |
| Disk I/O errors | Storage device or filesystem issues |
| Filesystem becomes read-only | Filesystem or storage failure |

Note: These observations indicate possible causes. Confirm the actual cause before performing recovery operations.

## 4. Root Cause Documentation

Record the following:

- Incident description.
- Affected filesystem.
- Observed symptoms.
- Diagnostic evidence.
- Identified root cause.
- Contributing factors.
- Corrective action.
- Recovery result.

## 5. Root Cause Analysis Principle

Do not assume that deleting large files will resolve every disk full incident.

Determine whether the problem is caused by:

- Block storage exhaustion.
- Inode exhaustion.
- Deleted files held open.
- Filesystem errors.
- Uncontrolled data growth.

The recovery procedure must match the identified root cause.
