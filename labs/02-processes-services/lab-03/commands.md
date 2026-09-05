# Lab 03 — Commands Reference

## 1. Basic Process Information

### Show current processes

```bash
ps
```

### Show full information for current processes

```bash
ps -f
```

### Display current Bash shell PID

```bash
echo $$
```

### Display system processes

```bash
ps -ef | head
```

---

## 2. Inspect a Specific Process

### Inspect a process using its PID

```bash
ps -p <PID> -f
```

### Find processes by name

```bash
pgrep bash
```

### Find processes and display their commands

```bash
pgrep -a bash
```

---

## 3. Foreground & Background Processes

### Run a foreground process

```bash
sleep 30
```

### Run a background process

```bash
sleep 300 &
```

### Display background jobs

```bash
jobs
```

### Bring Job 1 to the foreground

```bash
fg %1
```

### Stop a foreground process

```text
Ctrl + C
```

---

## 4. Signals & Process Termination

### Send the default termination signal

```bash
kill <PID>
```

### Send SIGTERM explicitly

```bash
kill -TERM <PID>
```

### Send SIGTERM using its number

```bash
kill -15 <PID>
```

### Forcefully terminate a process

```bash
kill -9 <PID>
```

### Verify whether a process still exists

```bash
ps -p <PID>
```

---

## 5. Process Monitoring

### Start real-time process monitoring

```bash
top
```

### Sort `top` by CPU usage

```text
P
```

### Sort `top` by memory usage

```text
M
```

### Exit `top`

```text
q
```

---

## 6. Process Priority

### Inspect PID, nice value and command

```bash
ps -o pid,ni,cmd -p <PID>
```

### Start a process with a nice value

```bash
nice -n 10 sleep 300 &
```

### Change the nice value of a running process

```bash
renice 15 -p <PID>
```

### Inspect process priority

```bash
ps -o pid,ni,cmd -p <PID>
```

---

## 7. Process State Inspection

### Display PID, PPID, state, nice value and command

```bash
ps -o pid,ppid,stat,ni,cmd -p <PID>
```

Important fields:

```text
PID  → Process ID
PPID → Parent Process ID
STAT → Process state / attributes
NI   → Nice value
CMD  → Command
```

---

## 8. Process Troubleshooting Workflow

### Create a test process

```bash
sleep 600 &
```

### Find the process

```bash
pgrep -a sleep
```

### Inspect the process

```bash
ps -p <PID> -f
```

### Check process state and priority

```bash
ps -o pid,ppid,stat,ni,cmd -p <PID>
```

### Terminate the process

```bash
kill <PID>
```

### Verify termination

```bash
ps -p <PID>
```

---

## 9. Cleanup & Verification

### Check for remaining test processes

```bash
pgrep -a sleep
```

### Check background jobs

```bash
jobs
```

### Check current processes

```bash
ps -f
```

### Final monitoring check

```bash
top
```

Exit:

```text
q
```

---

# Command Summary

| Command  | Purpose                                     |
| -------- | ------------------------------------------- |
| `ps`     | Display processes                           |
| `pgrep`  | Find processes by name                      |
| `jobs`   | Display shell background jobs               |
| `fg`     | Bring a background job to foreground        |
| `kill`   | Send a signal to a process                  |
| `top`    | Monitor processes in real time              |
| `nice`   | Start a process with a specified nice value |
| `renice` | Change the nice value of a running process  |

---

# Important Concepts

```text
PID
Process ID

PPID
Parent Process ID

SIGTERM
Graceful termination request

SIGKILL
Forceful termination

Nice Value
Process scheduling priority adjustment

Foreground
Process currently controlled by the terminal

Background
Process running without blocking the terminal
```
