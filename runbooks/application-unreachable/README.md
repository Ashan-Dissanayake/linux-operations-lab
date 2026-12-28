
# Application Unreachable - Troubleshooting Runbook

## Overview

This runbook provides a systematic troubleshooting procedure for diagnosing and resolving application-unreachable incidents on Linux servers.

The objective is to identify the root cause, restore application availability, and verify service recovery.

## Objectives

- Identify application availability failures.
- Diagnose network and connectivity issues.
- Inspect application processes and listening ports.
- Identify firewall and DNS-related problems.
- Investigate application dependency failures.
- Apply appropriate recovery procedures.
- Verify application availability after recovery.
- Document root causes and preventive actions.

## Scope

This runbook covers the following areas:

1. DNS resolution
2. Network connectivity
3. Firewall configuration
4. Application listening ports
5. Application process and service status
6. Application logs
7. Application dependencies
8. Recovery and verification

## Prerequisites

- Linux server access.
- SSH access (if troubleshooting remotely).
- Basic Linux command-line knowledge.
- Appropriate permissions to inspect services and network configurations.

## Troubleshooting Workflow

```mermaid
flowchart TD
    A[Application Unreachable] --> B[Initial Assessment]
    B --> C[DNS Resolution]
    C --> D[Network Connectivity]
    D --> E[Firewall Inspection]
    E --> F[Port Inspection]
    F --> G[Application Process]
    G --> H[Dependency Inspection]
    H --> I[Root Cause Identification]
    I --> J[Recovery Procedure]
    J --> K[Verification]
    K --> L[Service Restored]
```

## Runbook Sections

| File | Description |
|---|---|
| 01-incident-overview.md | Incident definition and impact |
| 02-initial-assessment.md | Initial investigation |
| 03-diagnostic-procedures.md | Detailed diagnostic commands |
| 04-root-cause-analysis.md | Root cause identification |
| 05-recovery-procedures.md | Recovery actions |
| 06-verification.md | Post-recovery validation |
| 07-prevention.md | Preventive measures |

## Important Notes

- Always collect diagnostic evidence before making changes.
- Avoid restarting services before inspecting their logs.
- Do not disable the firewall as a troubleshooting shortcut.
- Avoid modifying production configurations without authorization.
- Record all recovery actions.
- Verify service functionality after recovery.

## Environment

- Operating System: Rocky Linux / Ubuntu
- Shell: Bash
- Service Manager: systemd
- Network Utilities: ip, ping, ss, curl, dig
- Log Management: journalctl

## Success Criteria

The incident is considered resolved when:

- The application process is running.
- The expected port is listening.
- Network connectivity is established.
- Required dependencies are available.
- The application responds successfully.
- Application functionality is verified.

