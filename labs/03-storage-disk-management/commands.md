# Linux Lab 06 — Storage & Disk Management Command Reference

## Disk and Block Device Inspection

### List block devices

```bash
lsblk
```

### Display filesystem information

```bash
lsblk -f
```

### Display device UUIDs and filesystem types

```bash
sudo blkid
```

### List disk partitions

```bash
sudo fdisk -l
```

### Display mounted filesystems

```bash
findmnt
```

## Disk Space Inspection

### Display filesystem disk usage

```bash
df -h
```

### Display filesystem types and disk usage

```bash
df -Th
```

### Display disk usage of current directory

```bash
du -sh .
```

### Display directory-level disk usage

```bash
du -h --max-depth=1
```

### Display disk usage of a specific directory

```bash
sudo du -sh /var/log
```

## Filesystem Identification

### Display filesystem types

```bash
lsblk -f
```

### Display filesystem information

```bash
df -T
```

### Display mounted filesystem hierarchy

```bash
findmnt
```

### Inspect root filesystem mount

```bash
findmnt /
```

## Mounting and Unmounting

### Display current mounts

```bash
mount
```

### Create a mount point

```bash
sudo mkdir -p /mnt/lab
```

### Mount a filesystem

```bash
sudo mount /dev/device /mnt/lab
```

### Verify mounted filesystem

```bash
findmnt /mnt/lab
```

### Unmount a filesystem

```bash
sudo umount /mnt/lab
```

Note: Replace `/dev/device` with the actual test partition. Do not use arbitrary device names.

## Partition Management

### List available disks and partitions

```bash
sudo fdisk -l
```

### Open a disk using fdisk

```bash
sudo fdisk /dev/device
```

### Display block device information

```bash
lsblk
```

Note: Partition modifications must only be performed on a dedicated test disk.

## Filesystem Creation

### Create an XFS filesystem

```bash
sudo mkfs.xfs /dev/device
```

### Create an ext4 filesystem

```bash
sudo mkfs.ext4 /dev/device
```

### Verify filesystem type

```bash
lsblk -f
```

Warning: Formatting a device destroys existing filesystem data. Verify the target device before executing `mkfs`.

## Persistent Mounts

### Inspect filesystem table

```bash
cat /etc/fstab
```

### Identify filesystem UUIDs

```bash
sudo blkid
```

### Verify fstab configuration

```bash
findmnt --verify
```

### Test mount configuration

```bash
sudo mount -a
```

Note: Always validate `/etc/fstab` entries before running `mount -a`. An incorrect entry can cause boot problems.

## Practical Storage Troubleshooting

### Step 1 — Inspect block devices

```bash
lsblk -f
```

### Step 2 — Check disk capacity

```bash
df -h
```

### Step 3 — Identify filesystem types

```bash
df -Th
```

### Step 4 — Inspect directory usage

```bash
sudo du -sh /var/log
```

### Step 5 — Inspect mount points

```bash
findmnt
```

### Step 6 — Identify filesystem UUIDs

```bash
sudo blkid
```

### Step 7 — Verify persistent mount configuration

```bash
findmnt --verify
```

## Storage Troubleshooting Workflow

```mermaid
flowchart TD
    A[Storage Issue] --> B[Inspect Disks]
    B --> C[Check Available Space]
    C --> D[Identify Filesystem]
    D --> E[Inspect Mount Status]
    E --> F[Check Configuration]
    F --> G[Identify Root Cause]
    G --> H[Apply Fix]
    H --> I[Verify]
```

## Important Notes

- `lsblk` displays block devices and their relationships.
- `blkid` identifies filesystem types and UUIDs.
- `df` displays filesystem capacity and utilization.
- `du` displays directory and file space usage.
- `findmnt` displays mounted filesystem information.
- `mount` attaches a filesystem to a directory.
- `umount` detaches a mounted filesystem.
- `fdisk` manages disk partition tables.
- `mkfs` creates a filesystem on a device.
- `/etc/fstab` defines persistent filesystem mount configurations.

Always verify the target disk and partition before performing destructive storage operations.