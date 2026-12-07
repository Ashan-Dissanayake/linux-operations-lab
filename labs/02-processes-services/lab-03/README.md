# Lab 03 — Processes & Process Management

## Overview

This lab focuses on understanding and managing processes in a Rocky Linux environment.

The objective is to develop practical Linux administration skills for identifying, inspecting, monitoring, controlling, and troubleshooting running processes.

---

## Learning Objectives

By completing this lab, the following concepts were practiced:

* Understanding Linux processes
* Identifying processes using PID and PPID
* Inspecting processes with `ps`
* Finding processes using `pgrep`
* Understanding foreground and background processes
* Managing background jobs with `jobs` and `fg`
* Sending signals using `kill`
* Understanding `SIGTERM` and `SIGKILL`
* Monitoring processes using `top`
* Understanding process priority with `nice` and `renice`
* Performing basic process troubleshooting
* Verifying and cleaning up test processes

---

## Environment

* OS: Rocky Linux
* Shell: Bash
* Environment: VMware Virtual Machine

---

# Part 1 — Processes, PID & PPID

A Linux process is a running instance of a program or command.

Each process has a unique Process ID (PID) and is normally associated with a parent process identified by a Parent Process ID (PPID).

### Commands Practiced

```bash
ps
ps -f
echo $$
ps -ef | head
```

A test process was also executed using:

```bash
sleep 100
```

The process was terminated using:

```text
Ctrl + C
```

### Key Concepts

```text
PID  → Process ID
PPID → Parent Process ID
```

Linux processes form parent-child relationships.

```mermaid
flowchart TD
    A["Parent Process"] --> B["Child Process"]
```

The Bash shell itself is also a process.

---

# Part 2 — Process Inspection

The `ps` command was used to inspect running processes.

### Commands Practiced

```bash
ps
ps -f
ps -ef | head
echo $$
ps -p <PID> -f
pgrep bash
pgrep -a bash
```

Important process information includes:

* PID
* PPID
* User
* TTY
* Start time
* CPU time
* Command

`pgrep` was used to locate processes based on their names.

---

# Part 3 — Foreground & Background Processes

Foreground and background execution was practiced using the `sleep` command.

### Foreground Process

```bash
sleep 30
```

The terminal waits until the process completes.

### Background Process

```bash
sleep 300 &
```

The `&` operator starts the process in the background and immediately returns control to the terminal.

Background jobs were inspected using:

```bash
jobs
```

A background job was brought to the foreground using:

```bash
fg %1
```

The foreground process was then stopped using:

```text
Ctrl + C
```

### Key Concept

```mermaid
flowchart TD
    FG["Foreground"] --> FGDesc["Terminal waits for the process"]
    BG["Background"] --> BGDesc["Process continues running while the terminal remains available"]
```

---

# Part 4 — Signals & Process Termination

Linux processes can receive signals for different control operations.

A test process was created:

```bash
sleep 300 &
```

The process was inspected using:

```bash
ps -p <PID> -f
```

Normal process termination was performed using:

```bash
kill <PID>
```

The default signal sent by `kill` is:

```text
SIGTERM (15)
```

The signal was also explicitly specified:

```bash
kill -TERM <PID>
kill -15 <PID>
```

Process termination was verified using:

```bash
ps -p <PID>
```

The concept of forceful termination using `SIGKILL` was also studied:

```bash
kill -9 <PID>
```

### Signal Escalation Concept

```mermaid
flowchart TD
    A["SIGTERM"] --> B["Allow graceful termination"]
    B --> C["Process does not terminate"]
    C --> D["Investigate"]
    D --> E["SIGKILL if necessary"]
```

---

# Part 5 — Process Monitoring with `top`

The `top` command was used for real-time process monitoring.

```bash
top
```

Important fields observed include:

* PID
* USER
* `%CPU`
* `%MEM`
* `TIME+`
* COMMAND

Process sorting was practiced using:

```text
P → Sort by CPU usage
M → Sort by memory usage
```

The `top` interface was exited using:

```text
q
```

### Practical Use

`top` can help identify processes that are consuming unusually high CPU or memory resources.

---

# Part 6 — Process Priority

Linux process priority was explored using the `nice` and `renice` commands.

A default-priority process was created:

```bash
sleep 300 &
```

Its nice value was inspected using:

```bash
ps -o pid,ni,cmd -p <PID>
```

A process was started with a lower scheduling priority:

```bash
nice -n 10 sleep 300 &
```

The priority was then verified:

```bash
ps -o pid,ni,cmd -p <PID>
```

A running process was assigned a new nice value using:

```bash
renice 15 -p <PID>
```

The result was verified again:

```bash
ps -o pid,ni,cmd -p <PID>
```

### Nice Value

```text
-20 → Higher priority
  0 → Default
+19 → Lower priority
```

Positive nice values were used in this lab.

---

# Part 7 — Practical Process Troubleshooting

A simulated troubleshooting scenario was performed using a long-running `sleep` process.

### Process Creation

```bash
sleep 600 &
```

### Process Identification

```bash
pgrep -a sleep
```

### Detailed Inspection

```bash
ps -p <PID> -f
```

### Process State & Priority

```bash
ps -o pid,ppid,stat,ni,cmd -p <PID>
```

### Process Termination

```bash
kill <PID>
```

### Verification

```bash
ps -p <PID>
```

This demonstrated a basic process troubleshooting workflow:

```mermaid
flowchart TD
    A["Problem"] --> B["Find Process"]
    B --> C["Identify PID"]
    C --> D["Inspect Process"]
    D --> E["Check State / Priority"]
    E --> F["Terminate if Required"]
    F --> G["Verify"]
```

---

# Part 8 — Final Verification & Cleanup

Test processes and background jobs were checked before completing the lab.

### Check `sleep` Processes

```bash
pgrep -a sleep
```

Any remaining test process was terminated using:

```bash
kill <PID>
```

### Check Background Jobs

```bash
jobs
```

### Check Current Processes

```bash
ps -f
```

### Final Process Monitoring Check

```bash
top
```

The monitoring interface was exited using:

```text
q
```

---

# Key Takeaways

This lab established a practical understanding of Linux process management.

The main workflow practiced was:

```mermaid
flowchart TD
    A["Identify"] --> B["Inspect"]
    B --> C["Monitor"]
    C --> D["Control"]
    D --> E["Terminate"]
    E --> F["Verify"]
```

The most important commands from this lab were:

```bash
ps
pgrep
jobs
fg
top
kill
nice
renice
```

These commands form a foundation for later Linux administration topics such as systemd services, resource troubleshooting, logging, and server operations.
