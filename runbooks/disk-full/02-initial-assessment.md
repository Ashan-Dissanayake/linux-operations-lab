
# Initial Assessment

## 1. Objective

Collect basic storage information and determine the scope of the disk full incident.

## 2. Check Filesystem Utilization

```bash
df -h
```

This command displays:

- Filesystem capacity.
- Used storage.
- Available storage.
- Filesystem utilization percentage.
- Mount point.

Expected observation:

Identify filesystems approaching or reaching 100% utilization.

## 3. Check Filesystem Types

```bash
df -Th
```

This displays filesystem types alongside capacity information.

## 4. Check Inode Utilization

```bash
df -i
```

Observe:

- Total inodes.
- Used inodes.
- Available inodes.
- Inode utilization percentage.

A filesystem may report sufficient free disk space while being unable to create additional files because all inodes are consumed.

## 5. Inspect Block Devices

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Identify:

- Available disks.
- Partitions.
- Filesystem types.
- Mount points.
- Unmounted storage devices.

## 6. Check Mount Information

```bash
findmnt
```

Inspect a specific mount point:

```bash
findmnt /
```

Identify whether the affected filesystem is mounted as expected.

## 7. Check System Information

```bash
hostnamectl
```

```bash
uptime
```

```bash
free -h
```

## 8. Identify Recent System Activity

Inspect recent system logs:

```bash
sudo journalctl -p warning --since "1 hour ago"
```

Inspect recent service failures:

```bash
sudo systemctl --failed
```

Check whether recent deployments, backups, or application operations may have increased storage consumption.

## 9. Initial Assessment Record

| Item | Observation |
|---|---|
| Hostname | |
| Affected filesystem | |
| Mount point | |
| Total capacity | |
| Used storage | |
| Available storage | |
| Disk utilization | |
| Inode utilization | |
| Filesystem type | |
| Affected applications | |
| Recent changes | |

## 10. Next Step

Proceed to detailed diagnostic procedures to identify the files, directories, processes, or storage conditions responsible for the incident.
