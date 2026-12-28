# Linux Lab 05 — Networking Command Reference

## Host Information

### Show hostname

```bash
hostname
```

### Show assigned IP addresses

```bash
hostname -I
```

## Network Interfaces

### Display all network interfaces

```bash
ip link show
```

### Display IP addresses

```bash
ip addr show
```

### Display a specific interface

```bash
ip addr show ens33
```

### Inspect loopback interface

```bash
ip addr show lo
```

### Show interface statistics

```bash
ip -s link
```

## NetworkManager

### Show network device status

```bash
nmcli device status
```

### List all network connections

```bash
nmcli connection show
```

### List active connections

```bash
nmcli connection show --active
```

### Show device details

```bash
nmcli device show
```

### Show details of a specific connection

```bash
nmcli connection show "connection-name"
```

## Routing

### Display routing table

```bash
ip route
```

### Display routing information

```bash
ip route show
```

### Identify route to a destination

```bash
ip route get 8.8.8.8
```

## DNS Resolution

### Inspect resolver configuration

```bash
cat /etc/resolv.conf
```

### Resolve a hostname

```bash
getent hosts google.com
```

### Perform DNS lookup

```bash
nslookup google.com
```

### Query DNS records

```bash
dig google.com
```

### Display only the resolved IP address

```bash
dig +short google.com
```

## Network Connectivity

### Test loopback connectivity

```bash
ping -c 4 127.0.0.1
```

### Test external IP connectivity

```bash
ping -c 4 8.8.8.8
```

### Test domain connectivity

```bash
ping -c 4 google.com
```

### Trace network path

```bash
tracepath google.com
```

## Ports and Network Connections

### Display listening TCP and UDP ports

```bash
ss -tuln
```

### Display listening ports with process information

```bash
sudo ss -tulpn
```

### Display all TCP connections

```bash
ss -tan
```

### Display listening TCP ports

```bash
ss -ltn
```

### Display established TCP connections

```bash
ss -tn state established
```

## Firewall Management

### Check firewalld status

```bash
sudo firewall-cmd --state
```

### Display active firewall zones

```bash
sudo firewall-cmd --get-active-zones
```

### Display firewall configuration

```bash
sudo firewall-cmd --list-all
```

### Display allowed services

```bash
sudo firewall-cmd --list-services
```

### Display allowed ports

```bash
sudo firewall-cmd --list-ports
```

### Display available firewall zones

```bash
sudo firewall-cmd --get-zones
```

## Practical Troubleshooting

### Step 1 — Inspect network interfaces

```bash
ip link show
ip addr show
```

### Step 2 — Check IP configuration

```bash
hostname -I
nmcli device status
```

### Step 3 — Inspect routing

```bash
ip route
ip route get 8.8.8.8
```

### Step 4 — Test connectivity

```bash
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
```

### Step 5 — Check DNS resolution

```bash
getent hosts google.com
nslookup google.com
```

### Step 6 — Inspect listening ports

```bash
sudo ss -tulpn
```

### Step 7 — Inspect firewall configuration

```bash
sudo firewall-cmd --list-all
```

## Basic Network Troubleshooting Workflow

```mermaid
flowchart TD
    A[Network Issue] --> B[Inspect Interface]
    B --> C[Check IP Address]
    C --> D[Check Default Gateway]
    D --> E[Test IP Connectivity]
    E --> F[Check DNS]
    F --> G[Inspect Ports]
    G --> H[Inspect Firewall]
    H --> I[Identify and Fix]
    I --> J[Verify]
```

## Important Notes

- `ip` is used to inspect network interfaces, addresses and routes.
- `nmcli` is used to inspect and manage NetworkManager connections.
- `ping` tests network reachability using ICMP.
- `getent`, `nslookup` and `dig` help investigate DNS resolution.
- `ss` displays socket and network connection information.
- `firewall-cmd` manages firewalld configuration.

Avoid modifying network interfaces, default routes or firewall rules on a remote server without an alternative access method.