# Linux Lab 05 — Networking Fundamentals & Troubleshooting

## Objective

This lab focuses on understanding Linux networking fundamentals and performing practical network inspection and troubleshooting using the command line.

The lab uses a Rocky Linux virtual machine to explore network interfaces, IP addressing, routing, DNS resolution, connectivity, listening ports and firewall configuration.

## Environment

- OS: Rocky Linux 10
- Environment: VMware Virtual Machine
- Shell: Bash
- Access: CLI

## Skills Practiced

- Inspecting network interfaces
- Understanding IPv4 and IPv6 addresses
- Identifying network interface states
- Inspecting network configuration
- Understanding routing tables and default gateways
- Performing DNS lookups
- Testing network connectivity
- Inspecting listening ports and connections
- Understanding Linux firewall management
- Performing basic network troubleshooting

## Lab Structure

The lab is divided into the following practical sections:

1. Network interfaces and IP addresses
2. Network configuration inspection
3. Routing and default gateway
4. DNS resolution
5. Network connectivity testing
6. Ports and listening services
7. Firewall fundamentals
8. Practical network troubleshooting
9. Final verification and cleanup

## 1. Network Interfaces and IP Addresses

### Objective

Identify available network interfaces and inspect their assigned IP addresses.

Commands practiced:

```bash
hostname
ip link show
ip addr show
hostname -I
ip addr show lo
```

Key concepts:

- Network interfaces
- Interface states (`UP` and `DOWN`)
- IPv4 and IPv6
- Loopback interface
- Network interface naming

## 2. Network Configuration Inspection

### Objective

Inspect network configuration and understand how Rocky Linux manages network connections.

Commands practiced:

```bash
nmcli device status
nmcli connection show
nmcli connection show --active
ip addr show
```

Key concepts:

- NetworkManager
- Network devices
- Network connections
- Active network connections

## 3. Routing and Default Gateway

### Objective

Inspect the routing table and identify how network traffic is forwarded.

Commands practiced:

```bash
ip route
ip route show
ip route get 8.8.8.8
```

Key concepts:

- Routing table
- Default gateway
- Destination networks
- Route selection

## 4. DNS Resolution

### Objective

Understand how domain names are resolved into IP addresses.

Commands practiced:

```bash
cat /etc/resolv.conf
getent hosts google.com
nslookup google.com
dig google.com
```

Key concepts:

- Domain Name System (DNS)
- DNS resolver
- DNS server
- Domain-to-IP resolution

Note: `nslookup` and `dig` may require additional DNS utilities to be installed.

## 5. Network Connectivity Testing

### Objective

Test network connectivity and identify basic connectivity problems.

Commands practiced:

```bash
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Additional commands:

```bash
tracepath google.com
```

Key concepts:

- ICMP
- Network reachability
- Packet loss
- Latency
- Network path

Note: Some networks block ICMP traffic. A failed ping does not always mean the destination service is unavailable.

## 6. Ports and Listening Services

### Objective

Inspect listening ports and active network connections.

Commands practiced:

```bash
ss -tuln
ss -tulpn
ss -tan
ss -ltn
```

Key concepts:

- TCP
- UDP
- Listening ports
- Established connections
- Local and remote addresses
- Port numbers

## 7. Firewall Fundamentals

### Objective

Inspect the Linux firewall configuration and understand how firewall rules affect network traffic.

Commands practiced:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports
```

Key concepts:

- firewalld
- Firewall zones
- Allowed services
- Allowed ports
- Runtime configuration

Firewall rules should only be modified during controlled practical exercises.

## 8. Practical Network Troubleshooting

### Objective

Apply a structured approach to identifying and troubleshooting basic network problems.

Troubleshooting workflow:

```mermaid
flowchart TD
    A[Network Problem] --> B[Inspect Network Interface]
    B --> C[Check IP Address]
    C --> D[Inspect Routing Table]
    D --> E[Test Connectivity]
    E --> F[Check DNS Resolution]
    F --> G[Inspect Listening Ports]
    G --> H[Check Firewall Rules]
    H --> I[Identify Root Cause]
    I --> J[Apply Fix]
    J --> K[Verify Connectivity]
```

Example inspection commands:

```bash
ip addr show
ip route
ping -c 4 8.8.8.8
getent hosts google.com
ss -tuln
sudo firewall-cmd --list-all
```

## 9. Final Verification and Cleanup

Verify network interfaces:

```bash
ip link show
```

Verify IP addresses:

```bash
ip addr show
```

Verify routing:

```bash
ip route
```

Verify connectivity:

```bash
ping -c 4 127.0.0.1
```

Verify listening ports:

```bash
ss -tuln
```

## Key Commands Covered

| Category | Commands |
|---|---|
| Host Information | `hostname`, `hostname -I` |
| Interfaces | `ip link`, `ip addr` |
| NetworkManager | `nmcli` |
| Routing | `ip route` |
| DNS | `getent`, `nslookup`, `dig` |
| Connectivity | `ping`, `tracepath` |
| Ports | `ss` |
| Firewall | `firewall-cmd` |

## Outcome

After completing this lab, I will be able to inspect Linux network configurations, understand basic network communication and perform initial troubleshooting using command-line tools.

These fundamentals provide a foundation for managing Linux servers, cloud infrastructure and application networking.

## Next Lab

**Linux Lab 06 — Storage and Disk Management**

Planned topics:

- Disk and partition inspection
- Filesystems
- Mounting and unmounting
- Persistent mounts
- Disk usage
- Storage troubleshooting