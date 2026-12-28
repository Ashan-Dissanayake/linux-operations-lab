
# Initial Assessment

## 1. Objective

Collect basic information and determine the scope of the application availability incident.

## 2. Confirm the Application URL

Identify the application hostname and URL.

```bash
echo $APP_URL
```

If the environment variable is unavailable, identify the URL from the application configuration.

## 3. Check DNS Resolution

```bash
getent hosts example.com
```

Alternative:

```bash
nslookup example.com
```

Expected result:

The hostname should resolve to the expected IP address.

Possible issues:

- Hostname cannot be resolved.
- Incorrect IP address returned.
- DNS lookup times out.

## 4. Check Server Reachability

```bash
ping -c 4 SERVER_IP
```

Note:

Ping failure does not necessarily mean the server is unreachable. ICMP traffic may be blocked.

## 5. Check HTTP Connectivity

```bash
curl -I --max-time 10 https://example.com
```

For detailed troubleshooting:

```bash
curl -v --max-time 10 https://example.com
```

Observe:

- DNS resolution.
- TCP connection.
- TLS handshake.
- HTTP response status.

## 6. Check Server Information

```bash
hostnamectl
```

```bash
uptime
```

```bash
ip addr
```

```bash
ip route
```

## 7. Check System Resource Availability

```bash
free -h
```

```bash
df -h
```

```bash
top
```

Check for:

- Memory exhaustion.
- Disk space exhaustion.
- High CPU utilization.
- System overload.

## 8. Initial Assessment Record

| Item | Observation |
|---|---|
| Application URL | |
| Server IP | |
| DNS resolution | |
| Network connectivity | |
| HTTP response | |
| CPU utilization | |
| Memory availability | |
| Disk availability | |
| Recent changes | |

## 9. Next Step

Proceed to detailed diagnostic procedures based on the collected evidence.
