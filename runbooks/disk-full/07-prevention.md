
# Preventive Measures

## 1. Objective

Reduce the likelihood of future disk full incidents and maintain sufficient filesystem capacity for normal system and application operations.

## 2. Filesystem Monitoring

Monitor:

- Total filesystem capacity.
- Used storage.
- Available storage.
- Filesystem utilization percentage.
- Inode utilization.

Example:

```bash
df -h
```

```bash
df -i
```

Configure monitoring alerts based on operational requirements.

Example alert thresholds:

| Utilization | Suggested Action |
|---|---|
| 70% | Monitor storage growth |
| 80% | Investigate consumption |
| 90% | Initiate cleanup or capacity planning |
| 95% | High-priority operational response |

These are example thresholds, not universal production standards.

## 3. Log Management

Implement:

- Log rotation.
- Appropriate retention periods.
- Log size limits.
- Centralized log management where appropriate.
- Monitoring for excessive log generation.

Review:

```bash
sudo cat /etc/logrotate.conf
```

```bash
sudo ls /etc/logrotate.d/
```

## 4. Temporary File Management

- Implement appropriate temporary file cleanup.
- Review application temporary directories.
- Remove abandoned temporary files through approved procedures.
- Configure systemd-tmpfiles where appropriate.

Inspect configuration:

```bash
systemd-tmpfiles --cat-config
```

## 5. Package Cache Management

Periodically review package cache consumption.

Rocky Linux:

```bash
sudo dnf clean all
```

Ubuntu:

```bash
sudo apt clean
```

Include package cache management in routine maintenance procedures.

## 6. Application Storage Management

- Implement application file retention policies.
- Monitor uploaded file storage.
- Clean up expired application data.
- Monitor generated reports and exports.
- Implement storage quotas where appropriate.

## 7. Database Storage Management

- Monitor database storage growth.
- Implement backup retention policies.
- Monitor transaction log growth.
- Review database maintenance operations.
- Monitor database storage capacity separately.

Never use generic filesystem cleanup procedures on database internal files.

## 8. Inode Monitoring

Monitor inode utilization alongside disk capacity.

```bash
df -i
```

Investigate applications that generate large numbers of small files.

## 9. Backup Management

- Define backup retention periods.
- Monitor backup storage consumption.
- Remove expired backups through approved retention procedures.
- Store backups on appropriate storage systems.
- Verify backup restoration procedures periodically.

## 10. Capacity Planning

Review:

- Historical storage utilization.
- Application data growth.
- Database growth.
- Log generation patterns.
- Backup storage requirements.
- Expected workload growth.

Plan storage expansion before available capacity becomes critical.

## 11. Incident Documentation

For every disk full incident, record:

- Detection method.
- Affected filesystem.
- Root cause.
- Storage recovered.
- Recovery actions.
- Incident duration.
- Preventive actions.

## 12. Continuous Improvement

Review storage incidents periodically.

Identify recurring storage consumption patterns and improve:

- Monitoring coverage.
- Alert thresholds.
- Log retention policies.
- Application cleanup mechanisms.
- Backup retention policies.
- Storage capacity planning.

## 13. Final Prevention Checklist

- [ ] Filesystem monitoring configured.
- [ ] Inode monitoring configured.
- [ ] Storage alerts configured.
- [ ] Log rotation configured.
- [ ] Journal retention reviewed.
- [ ] Temporary file cleanup reviewed.
- [ ] Package cache management configured.
- [ ] Application retention policies implemented.
- [ ] Database storage monitored.
- [ ] Backup retention policies implemented.
- [ ] Storage capacity reviewed periodically.
- [ ] Incident history maintained.
