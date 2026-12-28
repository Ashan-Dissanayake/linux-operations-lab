
# Diagnostic Procedures

## 1. Objective

Identify the technical layer responsible for the application availability failure.

## 2. DNS Diagnostics

### Check hostname resolution

```bash
getent ahosts example.com
```

### Inspect DNS configuration

```bash
cat /etc/resolv.conf
```

### Test DNS query

```bash
dig example.com
```

If dig is unavailable, install the appropriate DNS utilities package.

Expected result:

The hostname should resolve to the correct IP address.

## 3. Network Diagnostics

### Inspect network interfaces

```bash
ip link show
```

```bash
ip addr show
```

### Inspect routing table

```bash
ip route show
```

### Test connectivity

```bash
ping -c 4 SERVER_IP
```

### Inspect TCP connectivity

```bash
nc -vz SERVER_IP PORT
```

Expected result:

The TCP connection should succeed when the target service is reachable and accepting connections.

## 4. Firewall Diagnostics

### Rocky Linux - firewalld

```bash
sudo systemctl status firewalld
```

```bash
sudo firewall-cmd --list-all
```

### Ubuntu - UFW

```bash
sudo ufw status verbose
```

### Inspect packet filtering rules

```bash
sudo nft list ruleset
```

Check whether the application port is allowed.

## 5. Application Port Diagnostics

### Identify listening ports

```bash
sudo ss -tulnp
```

### Check a specific port

```bash
sudo ss -tulnp | grep ':8080'
```

### Inspect the process using a port

```bash
sudo lsof -i :8080
```

Expected result:

The application should listen on the expected port and network interface.

Important:

- 127.0.0.1 means localhost only.
- 0.0.0.0 means all IPv4 interfaces.
- A specific server IP means the application listens on that interface.

## 6. Application Process Diagnostics

### Check application service

```bash
sudo systemctl status application.service
```

### Inspect service configuration

```bash
sudo systemctl cat application.service
```

### Inspect running processes

```bash
ps aux | grep application
```

### Inspect recent service logs

```bash
sudo journalctl -u application.service -n 100 --no-pager
```

### Follow live logs

```bash
sudo journalctl -u application.service -f
```

## 7. Application Health Diagnostics

If a health endpoint exists:

```bash
curl -v http://localhost:8080/actuator/health
```

Check:

- HTTP response status.
- Response body.
- Application readiness.
- Dependency health indicators.

## 8. Dependency Diagnostics

### Database connectivity

For MySQL:

```bash
nc -vz DATABASE_HOST 3306
```

### Redis connectivity

```bash
nc -vz REDIS_HOST 6379
```

### External API connectivity

```bash
curl -v --max-time 10 https://api.example.com
```

Check application logs for:

- Connection refused.
- Connection timeout.
- Authentication failure.
- Connection pool exhaustion.
- DNS resolution errors.

## 9. Diagnostic Evidence

Record:

- DNS lookup results.
- Network test results.
- Firewall configuration.
- Listening port information.
- Application service status.
- Application logs.
- Dependency connectivity results.
