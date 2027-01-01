# Linux Lab 06 — Storage & Disk Management

## Objective

This lab focuses on understanding Linux storage management and performing practical disk inspection, filesystem identification, mounting and storage troubleshooting using the command line.

The lab uses a Rocky Linux virtual machine to explore block devices, partitions, filesystems, disk utilization and persistent mount configurations.

## Environment

- OS: Rocky Linux 10
- Environment: VMware Virtual Machine
- Shell: Bash
- Access: CLI

## Skills Practiced

- Inspecting block devices and disks
- Identifying disk partitions
- Understanding filesystem types
- Monitoring disk space utilization
- Inspecting directory-level disk usage
- Mounting and unmounting filesystems
- Understanding partition management
- Creating filesystems
- Configuring persistent mounts
- Troubleshooting storage-related issues

## Lab Structure

The lab is divided into the following practical sections:

1. Disk and block device inspection
2. Disk space inspection
3. Filesystem identification
4. Mounting and unmounting filesystems
5. Partition management
6. Filesystem creation
7. Persistent mounts using `/etc/fstab`
8. Practical storage troubleshooting
9. Final verification and cleanup

## 1. Disk and Block Device Inspection

### Objective

Identify available storage devices, partitions and block devices.

Commands practiced:

```bash
lsblk
lsblk -f
sudo blkid
sudo fdisk -l
findmnt
```

Key concepts:

- Block devices
- Disk devices
- Disk partitions
- Filesystem identification
- UUID
- Mount points

## 2. Disk Space Inspection

### Objective

Inspect available disk space and identify storage utilization.

Commands practiced:

```bash
df -h
df -Th
du -sh .
du -h --max-depth=1
```

Key concepts:

- Total disk capacity
- Used space
- Available space
- Filesystem utilization
- Directory-level disk usage

## 3. Filesystem Identification

### Objective

Identify mounted filesystems and understand their types.

Commands practiced:

```bash
lsblk -f
df -T
findmnt
findmnt /
```

Key concepts:

- XFS
- ext4
- Filesystem types
- Mount points
- Filesystem hierarchy

## 4. Mounting and Unmounting

### Objective

Understand how storage devices are attached to the Linux directory hierarchy.

Commands practiced:

```bash
mount
findmnt
sudo mount /dev/device /mnt/lab
sudo umount /mnt/lab
```

Key concepts:

- Mounting
- Unmounting
- Mount points
- Device paths
- Mounted filesystems

Note: Mounting exercises require a suitable test filesystem or virtual disk. Do not mount or unmount production system partitions.

## 5. Partition Management

### Objective

Understand disk partition tables and partition management tools.

Commands practiced:

```bash
sudo fdisk -l
sudo fdisk /dev/device
```

Key concepts:

- Disk partition tables
- MBR
- GPT
- Primary partitions
- Partition boundaries

Note: Partition creation and modification should only be performed on a dedicated test disk.

## 6. Filesystem Creation

### Objective

Understand how filesystems are created on disk partitions.

Commands practiced:

```bash
sudo mkfs.xfs /dev/device
sudo mkfs.ext4 /dev/device
```

Key concepts:

- Filesystem formatting
- XFS
- ext4
- Filesystem metadata

Warning: `mkfs` formats the selected device and destroys existing filesystem data. Never execute these commands against an existing system disk or partition.

## 7. Persistent Mounts

### Objective

Understand how filesystems can be mounted automatically during system startup.

Configuration file:

```text
/etc/fstab
```

Commands practiced:

```bash
cat /etc/fstab
sudo blkid
findmnt --verify
```

Key concepts:

- Persistent mounts
- UUID-based mounting
- `/etc/fstab`
- Boot-time filesystem mounting

## 8. Practical Storage Troubleshooting

### Objective

Apply a structured approach to identifying and troubleshooting storage-related problems.

Troubleshooting workflow:

```mermaid
flowchart TD
    A[Storage Problem] --> B[Inspect Block Devices]
    B --> C[Check Disk Capacity]
    C --> D[Inspect Filesystem]
    D --> E[Check Mount Points]
    E --> F[Identify Root Cause]
    F --> G[Apply Corrective Action]
    G --> H[Verify Storage Status]
```

Example inspection commands:

```bash
lsblk -f
df -h
df -Th
du -sh /var/log
findmnt
sudo blkid
```

Common storage problems:

- Disk space exhaustion
- Filesystem not mounted
- Incorrect mount configuration
- Insufficient available storage
- Incorrect filesystem identification

## 9. Final Verification and Cleanup

Verify block devices:

```bash
lsblk
lsblk -f
```

Verify disk utilization:

```bash
df -h
```

Verify filesystem types:

```bash
df -Th
```

Verify mount points:

```bash
findmnt
```

Verify mount configuration:

```bash
findmnt --verify
```

## Key Commands Covered

| Category | Commands |
|---|---|
| Block Devices | `lsblk`, `blkid` |
| Disk Information | `fdisk` |
| Disk Usage | `df`, `du` |
| Filesystems | `df -T`, `lsblk -f` |
| Mount Management | `mount`, `umount`, `findmnt` |
| Filesystem Creation | `mkfs.xfs`, `mkfs.ext4` |
| Persistent Mounts | `/etc/fstab` |

## Storage Management Workflow

```mermaid
flowchart TD
    A[Storage Device] --> B[Partition]
    B --> C[Create Filesystem]
    C --> D[Create Mount Point]
    D --> E[Mount Filesystem]
    E --> F[Verify Accessibility]
    F --> G[Configure Persistent Mount]
```

## Outcome

After completing this lab, I will be able to inspect Linux storage devices, understand filesystem structures, monitor disk utilization and perform basic storage management operations.

These fundamentals provide a foundation for Linux server administration, cloud infrastructure and storage troubleshooting.

## Next Lab

**Linux Lab 07 — Package Management**

Planned topics:

- RPM package management
- DNF package manager
- Installing packages
- Updating packages
- Removing packages
- Repository management
- Package troubleshooting