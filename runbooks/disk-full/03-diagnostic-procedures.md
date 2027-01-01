
# Diagnostic Procedures

## 1. Objective

Identify the source of excessive disk consumption and determine why the affected filesystem has exhausted its available storage.

## 2. Filesystem Diagnostics

### Display filesystem utilization

```bash
df -hT
```

### Display inode utilization

```bash
df -i
```

### Identify filesystem mount points

```bash
findmnt
```

Compare filesystem utilization and inode utilization to determine the type of storage exhaustion.

## 3. Directory Size Analysis

### Inspect root directory usage

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

The -x option prevents traversal into other mounted filesystems.

### Inspect /var directory

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

### Inspect /home directory

```bash
sudo du -xhd1 /home 2>/dev/null | sort -h
```

### Inspect /tmp directory

```bash
sudo du -xhd1 /tmp 2>/dev/null | sort -h
```

Identify directories consuming unusually large amounts of storage.

## 4. Large File Investigation

### Identify large files

```bash
sudo find /var -xdev -type f -size +100M -ls 2>/dev/null
```

### Identify the largest files

```bash
sudo find /var -xdev -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -20
```

### Inspect file sizes

```bash
sudo ls -lh /path/to/file
```

Investigate whether large files belong to:

- Application logs.
- Database storage.
- Backup archives.
- Uploaded content.
- Temporary files.
- Package caches.

## 5. Log File Diagnostics

### Inspect system log directory

```bash
sudo du -sh /var/log
```

### Identify large log files

```bash
sudo find /var/log -type f -size +50M -ls 2>/dev/null
```

### Inspect system journal size

```bash
sudo journalctl --disk-usage
```

### Inspect recent system logs

```bash
sudo journalctl -n 100 --no-pager
```

Investigate:

- Repeated application errors.
- Excessive debug logging.
- Repeated service failures.
- Unusual log generation patterns.

## 6. Temporary File Diagnostics

### Inspect temporary directories

```bash
sudo du -sh /tmp /var/tmp
```

### Identify old temporary files

```bash
sudo find /tmp -xdev -type f -mtime +7 -ls 2>/dev/null
```

### Inspect temporary file ownership

```bash
sudo find /tmp -xdev -type f -printf '%u %g %s %p\n' 2>/dev/null | head -50
```

Do not assume every old temporary file is safe to delete.

## 7. Package Cache Diagnostics

### Rocky Linux

```bash
sudo du -sh /var/cache/dnf
```

### Ubuntu

```bash
sudo du -sh /var/cache/apt
```

Inspect package cache consumption before performing cleanup.

## 8. Deleted Files Held Open by Processes

A deleted file may continue consuming disk space while a running process still holds its file descriptor open.

### Identify deleted open files

```bash
sudo lsof +L1
```

Inspect:

- Process name.
- Process ID.
- File descriptor.
- File size.
- Deleted file path.

A large deleted file held open by an application may explain why disk usage remains high even after the file has been removed.

## 9. Inode Diagnostics

### Check inode availability

```bash
df -i
```

### Identify directories containing large numbers of files

```bash
sudo find /var -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -nr | head -20
```

This helps identify directories with unusually high file counts.

Investigate application caches, session files, mail queues, and temporary directories.

## 10. Storage and Kernel Diagnostics

### Inspect block devices

```bash
lsblk -f
```

### Inspect kernel storage messages

```bash
sudo dmesg -T | grep -iE 'I/O error|filesystem|ext4|xfs|nvme|ata'
```

Check for:

- I/O errors.
- Filesystem errors.
- Storage device problems.
- Filesystem read-only conditions.

## 11. Diagnostic Evidence

Record:

- Filesystem utilization.
- Inode utilization.
- Largest directories.
- Largest files.
- Log directory consumption.
- Temporary directory consumption.
- Package cache consumption.
- Deleted open files.
- Filesystem and kernel errors.
