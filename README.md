# Linux Operations Lab

![Linux](https://img.shields.io/badge/Linux-Operations-FCC624?style=flat-square&logo=linux&logoColor=black)
![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-9-10B981?style=flat-square&logo=rockylinux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Troubleshooting-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square)

A hands-on Linux operations and troubleshooting lab focused on the practical skills required to operate, troubleshoot, and maintain Linux-based application environments.

This repository is built around **incident-based learning** rather than command memorization. The goal is to develop a systematic approach to diagnosing Linux and application-level failures using evidence, hypothesis-driven troubleshooting, remediation, and verification.

---

## Objectives

This lab focuses on developing practical skills in:

* Linux filesystem management
* File and directory permissions
* Users and groups
* Process management
* systemd and service management
* `systemctl`
* `journalctl` and Linux logging
* SSH
* Linux networking basics
* Environment variables and application configuration
* Package management
* Cron jobs
* Bash scripting
* Disk and resource troubleshooting
* Incident investigation and root-cause analysis
* Operational documentation and runbooks

---

## Troubleshooting Methodology

All incidents in this lab follow a common troubleshooting workflow:

```text
Define
  ↓
Observe
  ↓
Localize
  ↓
Hypothesize
  ↓
Test
  ↓
Fix
  ↓
Verify
  ↓
Prevent
```

The purpose of this approach is to avoid trial-and-error troubleshooting and instead use system evidence to progressively narrow down the root cause.

---

## Lab Structure

### 01 — Filesystem & Permissions

Covers:

* Linux filesystem hierarchy
* Absolute and relative paths
* File and directory operations
* File ownership
* Permissions
* `chmod`
* `chown`
* `sudo`
* `find`
* Disk usage basics

Practical scenarios include permission failures and locating application files and logs.

---

### 02 — Processes & Services

Covers:

* Processes and PIDs
* Process inspection
* CPU and memory usage
* Background processes
* Signals
* `ps`
* `top`
* `kill`
* systemd
* Services
* `systemctl`

Practical scenarios include failed services, stopped processes, and port conflicts.

---

### 03 — Logs & Troubleshooting

Covers:

* Linux logs
* systemd journal
* `journalctl`
* Application logs
* `grep`
* `tail`
* `less`
* Log investigation

The main focus is learning how to use logs as evidence during incident investigation.

---

### 04 — SSH & Networking

Covers:

* SSH
* SSH keys
* Remote server access
* `scp`
* IP addresses
* Ports
* DNS basics
* `curl`
* `ping`
* `ss`
* Localhost and network interfaces

Practical scenarios include SSH failures and applications that are accessible locally but unreachable remotely.

---

### 05 — Environment & Configuration

Covers:

* Environment variables
* `PATH`
* `HOME`
* `JAVA_HOME`
* Application configuration
* `export`
* `env`
* `printenv`
* Shell environment vs service environment

Practical scenarios include applications that work manually but fail when executed as a systemd service because of missing configuration.

---

### 06 — Package Management & Cron

Covers:

* Linux package management
* APT
* Package repositories
* Package installation and removal
* Cron
* Crontab
* Scheduled tasks
* Script execution
* Cron troubleshooting

Practical scenarios include missing dependencies and scheduled jobs that fail to execute.

---

### 07 — Full Incident Simulations

The final lab combines the concepts from the previous labs into realistic troubleshooting scenarios.

Example incidents:

* Linux service fails to start
* Permission denied
* Port already in use
* Missing environment variable
* Application cannot connect to a dependency
* Disk usage becomes critical
* Application works locally but is unreachable remotely
* Scheduled backup fails
* Application logs contain unexpected errors

Each incident is investigated without initially revealing the root cause.

---

# Runbooks

The `runbooks/` directory contains reusable operational procedures for common Linux incidents.

Available runbooks include:

* Service failure
* Port conflict
* Permission denied
* Disk full
* Application unreachable

Each runbook follows a consistent structure:

```text
Symptoms
    ↓
Initial checks
    ↓
Evidence collection
    ↓
Diagnostic decision tree
    ↓
Possible causes
    ↓
Remediation
    ↓
Verification
    ↓
Prevention
```

---

# Automation Scripts

The `scripts/` directory contains small Bash utilities created to automate repetitive operational checks.

Examples:

* `health-check.sh` — basic application/server health checks
* `log-check.sh` — searches application logs for relevant errors
* `disk-check.sh` — checks filesystem usage and reports potential disk issues

The scripts are intentionally kept small and focused on common operational tasks.

---

# Evidence

The `evidence/` directory contains selected screenshots and supporting evidence from the lab environment.

Evidence is used to demonstrate:

* Service failures
* Log investigation
* Permission problems
* Process inspection
* Network troubleshooting
* Successful remediation

Screenshots are supplementary; the primary evidence is the documented troubleshooting process and reproducible lab scenarios.

---

# Core Troubleshooting Principles

### 1. Observe before changing

Do not immediately restart services, modify configuration, or change permissions.

First collect evidence.

### 2. Isolate the failure

Determine which layer is responsible for the failure.

```text
Client
  ↓
Network
  ↓
Host
  ↓
Process
  ↓
Service
  ↓
Application
  ↓
Dependency
```

### 3. Use hypotheses

Instead of trying random fixes, identify plausible causes and test them individually.

### 4. Make the smallest necessary change

Avoid broad or destructive changes when a targeted remediation is possible.

### 5. Verify the original failure condition

A successful command does not necessarily mean the incident is resolved. Verify that the original functionality has been restored.

### 6. Prevent recurrence

Where possible, convert repeated manual troubleshooting into:

* Automation
* Monitoring
* Configuration management
* Documentation
* Runbooks
* Alerts

---

# Environment

The labs are designed to run in a Linux virtual machine.

Primary environment:

* Linux VM
* Bash
* systemd
* OpenSSH
* Git

The lab can be extended to include a Spring Boot application as the workload for more realistic application-operation scenarios.

---

# Learning Progression

```text
Linux Fundamentals
       ↓
Command-line Operations
       ↓
System Administration Basics
       ↓
Troubleshooting Methodology
       ↓
Incident Simulation
       ↓
Bash Automation
       ↓
Application Operations
       ↓
Cloud Operations
```

---

# Future Extensions

The lab can be extended into a broader Cloud/DevOps operations project by introducing:

* Spring Boot application deployment
* Nginx reverse proxy
* MySQL
* Docker
* Docker Compose
* AWS EC2
* Infrastructure as Code with Terraform
* CI/CD with GitHub Actions
* Application monitoring
* Centralized logging
* Health checks
* Deployment automation

---

## Goal

The primary goal of this repository is not to demonstrate knowledge of individual Linux commands.

It is to demonstrate the ability to:

> **Operate a Linux environment, investigate failures systematically, identify root causes, apply targeted remediation, verify recovery, and document repeatable operational procedures.**
