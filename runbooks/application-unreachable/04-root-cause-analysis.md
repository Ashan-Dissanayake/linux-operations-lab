
# Root Cause Analysis

## 1. Objective

Identify the actual cause of the application-unreachable incident using diagnostic evidence.

## 2. Root Cause Categories

### Case 01 - DNS Resolution Failure

Symptoms:

- Domain cannot be resolved.
- DNS lookup returns incorrect IP.
- Application URL cannot establish a connection.

Investigation:

```bash
dig example.com
```

```bash
getent hosts example.com
```

Possible root causes:

- Incorrect DNS record.
- DNS server unavailable.
- Incorrect resolver configuration.

### Case 02 - Network Connectivity Failure

Symptoms:

- Server cannot be reached.
- TCP connection times out.
- Network route is unavailable.

Investigation:

```bash
ip route
```

```bash
ip addr
```

```bash
ping -c 4 SERVER_IP
```

Possible root causes:

- Network interface failure.
- Incorrect routing.
- Network ACL restrictions.
- Infrastructure connectivity problems.

### Case 03 - Firewall Blocking Traffic

Symptoms:

- Application port is not reachable externally.
- Local application requests succeed.
- Remote TCP connections fail.

Investigation:

```bash
sudo firewall-cmd --list-all
```

Or:

```bash
sudo ufw status verbose
```

Possible root causes:

- Missing inbound firewall rule.
- Incorrect firewall zone.
- Cloud security group restriction.

### Case 04 - Application Not Listening

Symptoms:

- Connection refused.
- Application port does not appear in listening sockets.

Investigation:

```bash
sudo ss -tulnp
```

Possible root causes:

- Application not started.
- Incorrect port configuration.
- Application startup failure.
- Incorrect network binding.

### Case 05 - Application Service Failure

Symptoms:

- systemd reports failed or inactive.
- Application process terminates unexpectedly.

Investigation:

```bash
sudo systemctl status application.service
```

```bash
sudo journalctl -u application.service -n 100 --no-pager
```

Possible root causes:

- Invalid configuration.
- Missing environment variables.
- Permission errors.
- Application exceptions.
- Insufficient resources.

### Case 06 - Dependency Failure

Symptoms:

- Application process is running.
- Health endpoint reports DOWN.
- Requests fail while accessing dependencies.

Investigation:

```bash
sudo journalctl -u application.service -n 200 --no-pager
```

Check dependency connectivity separately.

Possible root causes:

- Database unavailable.
- Redis unavailable.
- External API failure.
- Database authentication failure.
- Connection pool exhaustion.

## 3. Root Cause Mapping

| Observation | Potential Root Cause |
|---|---|
| DNS lookup fails | DNS configuration |
| TCP connection times out | Network or firewall |
| TCP connection refused | No listener or active rejection |
| Local request succeeds, remote fails | Binding or network filtering |
| Service inactive | Process or service failure |
| HTTP 502 | Reverse proxy cannot communicate successfully with upstream |
| HTTP 503 | Service unavailable or overloaded |
| HTTP 504 | Upstream timeout |
| Health endpoint DOWN | Application or dependency failure |

Note: HTTP status codes indicate symptoms, not necessarily the underlying root cause.

## 4. Root Cause Documentation

Record the following:

- Incident description.
- Observed symptoms.
- Diagnostic evidence.
- Identified root cause.
- Contributing factors.
- Corrective action.
- Recovery result.

## 5. Root Cause Analysis Principle

Do not classify an issue based only on its error message.

Correlate logs, network observations, service status, and configuration evidence before identifying the root cause.
