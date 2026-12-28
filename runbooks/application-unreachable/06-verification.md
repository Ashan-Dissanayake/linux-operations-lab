
# Post-Recovery Verification

## 1. Objective

Confirm that the application has recovered and is functioning correctly.

## 2. Application Service Verification

```bash
sudo systemctl is-active application.service
```

Expected result:

```text
active
```

Inspect detailed status:

```bash
sudo systemctl status application.service
```

## 3. Port Verification

```bash
sudo ss -tulnp | grep ':8080'
```

Expected result:

Application is listening on the expected port and interface.

## 4. Local Application Connectivity

```bash
curl -v --max-time 10 http://localhost:8080/
```

If a health endpoint exists:

```bash
curl -i http://localhost:8080/actuator/health
```

Expected result:

Successful HTTP response.

## 5. Remote Application Connectivity

From another machine:

```bash
curl -v --max-time 10 http://SERVER_IP:8080/
```

For domain-based access:

```bash
curl -v https://example.com
```

## 6. Dependency Verification

Confirm:

- Database connectivity.
- Cache connectivity.
- External API connectivity.
- Message broker availability, if applicable.

Check application health information.

## 7. Log Verification

```bash
sudo journalctl -u application.service --since "10 minutes ago" --no-pager
```

Check for:

- Repeated application exceptions.
- Connection failures.
- Authentication errors.
- Dependency failures.
- Unexpected restarts.

## 8. Functional Verification

Test important application operations:

- Application landing page.
- Authentication.
- API requests.
- Database-backed operations.
- Critical business functionality.

A successful HTTP response alone does not guarantee that all application functions work correctly.

## 9. Verification Checklist

- [ ] Application service is active.
- [ ] Application process is running.
- [ ] Expected port is listening.
- [ ] DNS resolution is correct.
- [ ] Local connectivity works.
- [ ] Remote connectivity works.
- [ ] Firewall configuration is correct.
- [ ] Dependencies are available.
- [ ] Health endpoint reports healthy.
- [ ] Critical application functions work.
- [ ] No recurring errors in application logs.

## 10. Incident Closure

Close the incident only after:

- Recovery is confirmed.
- Critical application functionality is verified.
- Monitoring indicates stable operation.
- Recovery actions are documented.
