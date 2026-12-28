
# Incident Overview - Application Unreachable

## 1. Incident Description

Application Unreachable is an availability incident where users or external systems cannot establish successful communication with an application.

The application may be completely unavailable or partially accessible.

## 2. Common Symptoms

- Browser displays connection refused.
- Browser displays connection timed out.
- HTTP 502 Bad Gateway.
- HTTP 503 Service Unavailable.
- HTTP 504 Gateway Timeout.
- DNS resolution failures.
- Application health endpoint does not respond.
- Requests fail intermittently.

## 3. Potential Causes

### DNS Issues
- Incorrect DNS records.
- DNS resolution failures.
- Incorrect hostname configuration.

### Network Issues
- Server network interface unavailable.
- Routing problems.
- Network connectivity failures.

### Firewall Issues
- Required port blocked.
- Incorrect firewall rules.
- Cloud security rules blocking traffic.

### Application Issues
- Application process stopped.
- Application crashed.
- Application listening on an incorrect port.
- Application bound to localhost instead of the expected network interface.

### Dependency Issues
- Database unavailable.
- External API unavailable.
- Redis or message broker unavailable.
- Connection pool exhaustion.

## 4. Incident Impact

Possible business impacts:

- Users cannot access the application.
- API consumers receive failed requests.
- Background operations stop.
- Business transactions are interrupted.
- Dependent services become unavailable.

## 5. Incident Severity

| Severity | Description |
|---|---|
| Critical | Entire production application unavailable |
| High | Major application functionality unavailable |
| Medium | Partial functionality affected |
| Low | Limited users or non-critical functionality affected |

## 6. Initial Information Collection

Record the following information:

- Incident detection time.
- Application hostname or IP.
- Application URL.
- Expected application port.
- Affected users or systems.
- Error message.
- Recent deployments or configuration changes.
- Recent infrastructure changes.

## 7. Investigation Principle

Follow a layer-by-layer troubleshooting approach.

Do not assume that an application process failure is the root cause until network, port, service, and dependency evidence has been examined.
