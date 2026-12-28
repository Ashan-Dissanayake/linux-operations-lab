
# Recovery Procedures

## 1. Objective

Restore application availability after identifying the root cause.

## 2. Recovery Safety

Before making changes:

- Confirm the identified root cause.
- Record current service status.
- Collect relevant logs.
- Check configuration backups.
- Confirm authorization.
- Understand the impact of the proposed change.

Avoid restarting services or changing firewall rules without supporting evidence.

## 3. DNS Recovery

If incorrect DNS records are identified:

1. Verify the expected IP address.
2. Correct the DNS record through the authorized DNS management system.
3. Allow for DNS propagation and caching.
4. Test resolution again.

Verification:

```bash
dig example.com
```

```bash
getent hosts example.com
```

## 4. Network Recovery

If a network interface is unavailable:

Inspect:

```bash
ip link show
```

Inspect NetworkManager:

```bash
sudo systemctl status NetworkManager
```

Use the authorized network configuration procedure to restore the interface or routing.

Do not restart network services remotely without considering SSH disconnection risks.

## 5. Firewall Recovery

If an authorized application port is blocked:

### Rocky Linux

Example: Allow TCP port 8080.

```bash
sudo firewall-cmd --add-port=8080/tcp --permanent
```

```bash
sudo firewall-cmd --reload
```

### Ubuntu

```bash
sudo ufw allow 8080/tcp
```

Important:

Only allow the required port from appropriate trusted sources. Do not expose internal application ports publicly when a reverse proxy or load balancer is intended to handle external traffic.

## 6. Application Service Recovery

If the application service has stopped:

Inspect logs first:

```bash
sudo journalctl -u application.service -n 100 --no-pager
```

Check configuration:

```bash
sudo systemctl cat application.service
```

After addressing the identified cause:

```bash
sudo systemctl restart application.service
```

Check status:

```bash
sudo systemctl status application.service
```

## 7. Application Port Recovery

If the application listens on the wrong port:

1. Inspect application configuration.
2. Identify the expected port.
3. Correct the configuration.
4. Restart the application if required.
5. Confirm the listening socket.

```bash
sudo ss -tulnp | grep ':8080'
```

## 8. Dependency Recovery

If a database or another dependency is unavailable:

1. Confirm dependency availability.
2. Inspect dependency logs and service status.
3. Verify network connectivity.
4. Verify credentials and configuration.
5. Restore the dependency using its own authorized recovery procedure.
6. Recheck application health.

Do not restart databases or modify credentials without confirming the cause.

## 9. Recovery Documentation

Record:

- Recovery action performed.
- Commands executed.
- Configuration changes.
- Services restarted.
- Recovery timestamp.
- Verification results.
- Remaining issues.

## 10. Rollback

If a recovery action causes additional problems:

1. Stop further changes.
2. Restore the previous known-good configuration.
3. Restart affected services if required.
4. Verify the previous working state.
5. Escalate if rollback is unsuccessful.
