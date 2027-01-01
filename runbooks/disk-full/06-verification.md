
# Post-Recovery Verification

## 1. Objective

Confirm that filesystem capacity has been restored and critical system operations are functioning correctly.

## 2. Filesystem Utilization Verification

```bash
df -hT
```

Verify:

- Used storage.
- Available storage.
- Filesystem utilization.
- Affected mount point.

Expected result:

Filesystem utilization should return to an acceptable operational level.

## 3. Inode Verification

```bash
df -i
```

Verify:

- Available inodes.
- Inode utilization percentage.
- Ability to create new files.

## 4. Directory Usage Verification

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

Confirm that the identified storage-consuming directory has been reduced where appropriate.

## 5. Deleted Open File Verification

```bash
sudo lsof +L1
```

Confirm that unnecessary deleted files are no longer held open by running processes.

## 6. System Service Verification

```bash
sudo systemctl --failed
```

Check important services:

```bash
sudo systemctl status application.service
```

Verify that critical services are functioning correctly.

## 7. Application Verification

If an application is affected:

```bash
curl -I http://localhost:8080/
```

For Spring Boot applications:

```bash
curl -i http://localhost:8080/actuator/health
```

Verify that the application can:

- Start successfully.
- Write required files.
- Generate logs.
- Access database storage.
- Process normal requests.

## 8. System Log Verification

```bash
sudo journalctl -p warning --since "10 minutes ago" --no-pager
```

Check for:

- Disk write failures.
- No space left on device errors.
- Filesystem errors.
- Application failures.
- Database failures.

## 9. Functional Verification

Test important system operations:

- Create a test file in an appropriate writable location.
- Verify application file operations.
- Verify log generation.
- Verify database operations.
- Verify backup operations if applicable.

Example:

```bash
touch /tmp/disk-recovery-test
ls -l /tmp/disk-recovery-test
rm /tmp/disk-recovery-test
```

## 10. Verification Checklist

- [ ] Filesystem utilization is within acceptable limits.
- [ ] Sufficient disk space is available.
- [ ] Inode availability is sufficient.
- [ ] Critical services are functioning.
- [ ] Application operations work correctly.
- [ ] Deleted open files are investigated.
- [ ] No recurring disk write errors exist.
- [ ] Database operations are functioning.
- [ ] System logs are being generated.
- [ ] Storage utilization remains stable.

## 11. Incident Closure

Close the incident only after:

- Storage recovery is confirmed.
- Critical services are verified.
- Application functionality is confirmed.
- No recurring storage exhaustion is observed.
- Recovery actions are documented.
