# Linux Lab 01 — Bash & Filesystem Fundamentals

## Objective

This lab provides hands-on practice with basic Linux command-line operations and filesystem management using a Rocky Linux virtual machine.

The focus is on performing common Linux administration tasks entirely through the Bash command line.

## Environment

* OS: Rocky Linux 10
* Environment: VMware Virtual Machine
* Shell: Bash
* Access: CLI

## Skills Practiced

* Navigating the Linux filesystem
* Creating and managing directories
* Creating and manipulating files
* Reading configuration and log files
* Searching for files and text
* Using pipes and command chaining
* Basic Bash output redirection
* Linux file permissions
* File ownership
* Basic troubleshooting

## Lab Structure

The lab was completed in several practical sections:

1. Filesystem navigation
2. Directory and file creation
3. Copy, move and rename operations
4. Reading configuration and log files
5. Finding files and searching logs
6. Pipes, counting and command chaining
7. File permissions and ownership
8. Final verification and cleanup

## Application Workspace

A sample application workspace was created under the user's home directory:

```text
linux-lab/
└── app/
    ├── bin/
    ├── config/
    │   └── application.conf
    ├── logs/
    │   ├── application.log
    │   └── error.log
    ├── backup/
    │   └── application.log
    └── deploy.sh
```

This structure was used to simulate a simple Linux application deployment environment.

## Practical Tasks

### 1. Filesystem Navigation

Practiced:

```bash
pwd
ls
cd
```

Used absolute and relative paths to navigate through the Linux filesystem.

### 2. Directory and File Management

Created directories using:

```bash
mkdir
mkdir -p
```

Created files using:

```bash
touch
```

### 3. Copy, Move and Rename

Practiced:

```bash
cp
mv
rm
```

Examples included copying application logs to a backup directory and moving/renaming log files.

### 4. Reading Files

Practiced:

```bash
cat
less
head
tail
```

Used these commands to inspect configuration files and application logs.

### 5. Log Inspection

Created sample application and error logs and searched for errors using:

```bash
grep "ERROR" logs/error.log
grep -n "ERROR" logs/error.log
```

Used:

```bash
tail -n 2 logs/error.log
```

to inspect recent log entries.

### 6. Finding Files

Practiced:

```bash
find .
find . -name "error.log"
find . -type f -name "*.log"
find . -type d -name "backup"
```

### 7. Pipes and Command Chaining

Practiced Bash pipelines:

```bash
grep "ERROR" logs/error.log | wc -l
```

This was used to count the number of error entries.

Also practiced:

```bash
command1 && command2
```

and output redirection:

```bash
>
>>
```

### 8. Permissions

Inspected permissions using:

```bash
ls -l
```

Practiced adding and removing execute permissions:

```bash
chmod +x deploy.sh
chmod -x deploy.sh
```

Also practiced numeric permissions:

```bash
chmod 644 test.sh
chmod 755 test.sh
```

### 9. Ownership

Inspected file ownership using:

```bash
ls -l
```

Practiced the `chown` command:

```bash
chown adissanayake:adissanayake test.sh
```

## Troubleshooting Scenario

A deployment script was intentionally created without execute permission.

The problem was identified using:

```bash
ls -l deploy.sh
```

The execute permission was then added:

```bash
chmod +x deploy.sh
```

The script was verified by executing:

```bash
./deploy.sh
```

Expected output:

```text
Deployment started
```

This followed a basic Linux troubleshooting workflow:

```text
Problem
   ↓
Inspect
   ↓
Identify
   ↓
Fix
   ↓
Verify
```

## Key Commands Covered

| Category        | Commands                      |                           |
| --------------- | ----------------------------- | ------------------------- |
| Navigation      | `pwd`, `ls`, `cd`             |                           |
| Filesystem      | `mkdir`, `touch`, `find`      |                           |
| File Operations | `cp`, `mv`, `rm`              |                           |
| File Reading    | `cat`, `less`, `head`, `tail` |                           |
| Searching       | `find`, `grep`                |                           |
| Counting        | `wc`                          |                           |
| Bash            | `                             | `, `&&`, `>`, `>>`, `$()` |
| Permissions     | `chmod`                       |                           |
| Ownership       | `chown`                       |                           |

## Outcome

After completing this lab, I can perform basic Linux filesystem and command-line operations without relying on a graphical interface.

The lab also introduced practical log inspection and troubleshooting workflows that will be expanded in later Linux administration labs.

## Next Lab

**Linux Lab 02 — Users, Groups & Permissions**

Planned topics:

* Linux users
* Groups
* `useradd`
* `passwd`
* `usermod`
* `su`
* `sudo`
* Ownership
* Permission models
* Shared directories
* User-based access control
