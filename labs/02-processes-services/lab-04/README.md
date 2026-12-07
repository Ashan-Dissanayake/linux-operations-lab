# Lab 04 — Services & systemd

## Overview

This lab focuses on managing Linux services using `systemd` on Rocky Linux.

The objective is to understand how services are inspected, started, stopped, restarted, enabled, monitored through logs, and troubleshot using `systemctl` and `journalctl`.

A custom `linux-lab` systemd service was also created to practice service lifecycle management and failure recovery.

---

## Learning Objectives

By completing this lab, the following concepts were practiced:

* Understanding `systemd`
* Understanding Linux services and systemd units
* Inspecting service status
* Starting and stopping services
* Understanding restart and reload operations
* Enabling and disabling services
* Understanding active vs enabled states
* Viewing service logs with `journalctl`
* Following service logs in real time
* Creating a custom systemd service
* Configuring automatic service restart
* Diagnosing a service failure
* Recovering a failed service
* Verifying service health

---

## Environment

* OS: Rocky Linux
* Shell: Bash
* Environment: VMware Virtual Machine
* Service manager: systemd

---

# Part 1 — systemd & Services

The system's PID 1 process was inspected:

```bash
ps -p 1 -f
```

The installed systemd version was checked:

```bash
systemctl --version
```

All service units were listed:

```bash
systemctl list-units --type=service
```

Running services were listed:

```bash
systemctl list-units --type=service --state=running
```

### Key Concept

`systemd` is responsible for managing system services and other units.

```mermaid
flowchart TD
    S["systemd"] --> A["Service A"]
    S --> B["Service B"]
    S --> C["Service C"]
    S --> D["Service D"]
```

A process is a running instance of a program, while a service is a managed system component whose lifecycle can be controlled by a service manager such as systemd.

---

# Part 2 — Service Status, Start & Stop

The `sshd` service was used to practice service inspection.

### Check service status

```bash
systemctl status sshd
```

### Check whether a service is active

```bash
systemctl is-active sshd
```

### Check whether a service is enabled

```bash
systemctl is-enabled sshd
```

The distinction between `active` and `enabled` was practiced:

```mermaid
flowchart TD
    A["active"] --> ADesc["Is the service currently running?"]
    E["enabled"] --> EDesc["Is the service configured to start during boot?"]
```

The `sshd` service was inspected without intentionally stopping it.

---

# Part 3 — Service Lifecycle Management

The main service lifecycle commands were studied.

### Restart

```bash
sudo systemctl restart <service>
```

### Reload configuration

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

### Important Concept

`restart` and `reload` are different operations.

```mermaid
flowchart TD
    R["restart"] --> R1["Stop service"] --> R2["Start service again"]
    L["reload"] --> L1["Keep service running"] --> L2["Reload configuration"]
```

Not every service supports configuration reload.

---

# Part 4 — Service Logs with journalctl

The system journal was inspected using `journalctl`.

### View recent system logs

```bash
journalctl -n 20
```

### View logs for a specific service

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

The live log view was exited using:

```text
Ctrl + C
```

### View logs from the current boot

```bash
sudo journalctl -u sshd -b
```

### Troubleshooting Concept

```mermaid
flowchart TD
    A["Service Problem"] --> B["systemctl status"]
    B --> C["journalctl -u service"]
    C --> D["Find error or warning"]
    D --> E["Investigate"]
```

---

# Part 5 — Service Troubleshooting

A basic service troubleshooting workflow was practiced using `sshd`.

### Check status

```bash
systemctl status sshd
```

### Check recent logs

```bash
sudo journalctl -u sshd -n 20
```

### Inspect the service unit

```bash
systemctl cat sshd
```

### Verify active state

```bash
systemctl is-active sshd
```

### Verify enabled state

```bash
systemctl is-enabled sshd
```

### Troubleshooting Workflow

```mermaid
flowchart TD
    A["Service Problem"] --> B["Check status"]
    B --> C["Check logs"]
    C --> D["Inspect configuration"]
    D --> E["Identify root cause"]
    E --> F["Fix the cause"]
    F --> G["Restart / reload if required"]
    G --> H["Verify"]
```

The principle practiced was:

**Observe → Diagnose → Fix → Restart/Reload → Verify**

---

# Part 6 — Creating a Custom systemd Service

A custom service called `linux-lab` was created.

## Application Directory

```bash
sudo mkdir -p /opt/linux-lab
```

## Application Script

The following script was created at:

```text
/opt/linux-lab/app.sh
```

The script continuously writes timestamps to a service log:

```bash
#!/bin/bash

while true
do
    echo "Linux Lab service is running: $(date)" >> /opt/linux-lab/service.log
    sleep 10
done
```

The script was made executable:

```bash
sudo chmod +x /opt/linux-lab/app.sh
```

---

## systemd Unit

The service unit was created at:

```text
/etc/systemd/system/linux-lab.service
```

Configuration:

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

### Important Configuration

```mermaid
flowchart TD
    E["ExecStart"] --> ED["Defines the application that systemd starts"]
    R["Restart=on-failure"] --> RD["Allows systemd to restart the service after failure"]
    W["WantedBy=multi-user.target"] --> WD["Integrates the service with the normal multi-user boot target"]
```

---

## Load and Start the Service

After creating the unit file, systemd configuration was reloaded:

```bash
sudo systemctl daemon-reload
```

The service was started:

```bash
sudo systemctl start linux-lab
```

The service status was checked:

```bash
systemctl status linux-lab
```

The generated application log was inspected:

```bash
sudo tail /opt/linux-lab/service.log
```

Real-time log output was also tested:

```bash
sudo tail -f /opt/linux-lab/service.log
```

The live output was exited using:

```text
Ctrl + C
```

---

# Part 7 — Service Failure & Recovery

A controlled service failure was simulated by removing the executable permission from the application script.

### Remove Execute Permission

```bash
sudo chmod -x /opt/linux-lab/app.sh
```

The service was then restarted:

```bash
sudo systemctl restart linux-lab
```

The failed service was inspected:

```bash
systemctl status linux-lab
```

Recent service logs were examined:

```bash
sudo journalctl -u linux-lab -n 30
```

The logs were used to identify the cause of the service failure.

---

## Recovery

The execute permission was restored:

```bash
sudo chmod +x /opt/linux-lab/app.sh
```

The service was restarted:

```bash
sudo systemctl restart linux-lab
```

The service state was verified:

```bash
systemctl status linux-lab
```

The application log was checked:

```bash
sudo tail /opt/linux-lab/service.log
```

### Failure Recovery Workflow

```mermaid
flowchart TD
    A["Service Failure"] --> B["systemctl status"]
    B --> C["journalctl"]
    C --> D["Identify root cause"]
    D --> E["Fix configuration / permission"]
    E --> F["Restart service"]
    F --> G["Verify recovery"]
```

---

# Part 8 — Final Verification

The final service state was checked:

```bash
systemctl is-active linux-lab
```

The service was configured to start automatically during boot:

```bash
sudo systemctl enable linux-lab
```

The enabled state was verified:

```bash
systemctl is-enabled linux-lab
```

The final service status was checked:

```bash
systemctl status linux-lab
```

Recent service logs were inspected:

```bash
sudo journalctl -u linux-lab -n 10
```

The application log was verified:

```bash
sudo tail /opt/linux-lab/service.log
```

The final unit configuration was inspected:

```bash
systemctl cat linux-lab
```

---

# Key Takeaways

This lab established a practical understanding of Linux service management using systemd.

The main operational workflow practiced was:

```mermaid
flowchart TD
    A["Identify"] --> B["Inspect"]
    B --> C["Monitor"]
    C --> D["Diagnose"]
    D --> E["Fix"]
    E --> F["Restart / Reload"]
    F --> G["Verify"]
```

The main commands practiced were:

```bash
systemctl
journalctl
```

with important operations including:

```text
status
start
stop
restart
reload
enable
disable
is-active
is-enabled
daemon-reload
```

A custom systemd service was also created and intentionally failed to practice real service recovery and troubleshooting.
