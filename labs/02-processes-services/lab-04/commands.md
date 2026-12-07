# Lab 04 — Services & systemd Commands

## 1. systemd Information

### Inspect PID 1

```bash
ps -p 1 -f
```

### Check systemd version

```bash
systemctl --version
```

### List service units

```bash
systemctl list-units --type=service
```

### List running services

```bash
systemctl list-units --type=service --state=running
```

---

## 2. Service Status

### Check service status

```bash
systemctl status sshd
```

### Check whether service is active

```bash
systemctl is-active sshd
```

### Check whether service is enabled

```bash
systemctl is-enabled sshd
```

---

## 3. Service Lifecycle

### Start a service

```bash
sudo systemctl start <service>
```

### Stop a service

```bash
sudo systemctl stop <service>
```

### Restart a service

```bash
sudo systemctl restart <service>
```

### Reload service configuration

```bash
sudo systemctl reload <service>
```

### Enable service at boot

```bash
sudo systemctl enable <service>
```

### Disable service at boot

```bash
sudo systemctl disable <service>
```

### Enable and start immediately

```bash
sudo systemctl enable --now <service>
```

---

## 4. journalctl

### View recent system logs

```bash
journalctl -n 20
```

### View service logs

```bash
sudo journalctl -u sshd
```

### View recent service logs

```bash
sudo journalctl -u sshd -n 20
```

### Follow service logs in real time

```bash
sudo journalctl -u sshd -f
```

Exit:

```text
Ctrl + C
```

### View service logs from current boot

```bash
sudo journalctl -u sshd -b
```

---

## 5. Inspect Service Configuration

### Display systemd unit configuration

```bash
systemctl cat sshd
```

---

## 6. Create Custom Service Application

### Create application directory

```bash
sudo mkdir -p /opt/linux-lab
```

### Create application script

```bash
sudo nano /opt/linux-lab/app.sh
```

Script:

```bash
#!/bin/bash

while true
do
    echo "Linux Lab service is running: $(date)" >> /opt/linux-lab/service.log
    sleep 10
done
```

### Make script executable

```bash
sudo chmod +x /opt/linux-lab/app.sh
```

### Verify permissions

```bash
ls -l /opt/linux-lab/app.sh
```

---

## 7. Create systemd Unit

### Create service unit

```bash
sudo nano /etc/systemd/system/linux-lab.service
```

Unit configuration:

```ini
[Unit]
Description=Linux Operations Lab Service
After=network.target

[Service]
Type=simple
ExecStart=/opt/linux-lab/app.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

---

## 8. Load and Start Custom Service

### Reload systemd configuration

```bash
sudo systemctl daemon-reload
```

### Start custom service

```bash
sudo systemctl start linux-lab
```

### Check service status

```bash
systemctl status linux-lab
```

### Check active state

```bash
systemctl is-active linux-lab
```

---

## 9. Application Log

### Display application log

```bash
sudo tail /opt/linux-lab/service.log
```

### Follow application log

```bash
sudo tail -f /opt/linux-lab/service.log
```

Exit:

```text
Ctrl + C
```

---

## 10. Custom Service Logs

### View recent service logs

```bash
sudo journalctl -u linux-lab -n 30
```

### Follow service logs

```bash
sudo journalctl -u linux-lab -f
```

---

## 11. Service Failure Simulation

### Remove execute permission

```bash
sudo chmod -x /opt/linux-lab/app.sh
```

### Restart service

```bash
sudo systemctl restart linux-lab
```

### Check failed service

```bash
systemctl status linux-lab
```

### Inspect failure logs

```bash
sudo journalctl -u linux-lab -n 30
```

---

## 12. Service Recovery

### Restore execute permission

```bash
sudo chmod +x /opt/linux-lab/app.sh
```

### Restart service

```bash
sudo systemctl restart linux-lab
```

### Verify service

```bash
systemctl status linux-lab
```

### Verify application log

```bash
sudo tail /opt/linux-lab/service.log
```

---

## 13. Enable Custom Service

### Enable service at boot

```bash
sudo systemctl enable linux-lab
```

### Verify enabled state

```bash
systemctl is-enabled linux-lab
```

### Verify active state

```bash
systemctl is-active linux-lab
```

---

## 14. Final Verification

### Check service status

```bash
systemctl status linux-lab
```

### View recent service logs

```bash
sudo journalctl -u linux-lab -n 10
```

### Check application log

```bash
sudo tail /opt/linux-lab/service.log
```

### Inspect final unit configuration

```bash
systemctl cat linux-lab
```

---

# Command Summary

| Command                   | Purpose                          |
| ------------------------- | -------------------------------- |
| `systemctl status`        | Inspect service status           |
| `systemctl start`         | Start a service                  |
| `systemctl stop`          | Stop a service                   |
| `systemctl restart`       | Restart a service                |
| `systemctl reload`        | Reload service configuration     |
| `systemctl enable`        | Enable service at boot           |
| `systemctl disable`       | Disable service at boot          |
| `systemctl is-active`     | Check current active state       |
| `systemctl is-enabled`    | Check boot-time enablement       |
| `systemctl daemon-reload` | Reload systemd unit definitions  |
| `systemctl cat`           | Display unit configuration       |
| `journalctl`              | View system journal              |
| `journalctl -u`           | View logs for a specific service |

---

# Troubleshooting Pattern

```mermaid
flowchart TD
    A["Service Problem"] --> B["systemctl status (service)"]
    B --> C["journalctl -u (service)"]
    C --> D["Inspect configuration"]
    D --> E["Identify root cause"]
    E --> F["Fix"]
    F --> G["restart / reload"]
    G --> H["Verify"]
```
