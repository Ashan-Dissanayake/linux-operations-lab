# Linux Lab 02 — Users, Groups & Permissions

## Objective

This lab provides hands-on practice with Linux user management, groups, file ownership, permissions, `sudo`, and access control.

The lab simulates a simple application environment where different users require different levels of access to application resources.

## Environment

* OS: Rocky Linux 10
* Environment: VMware Virtual Machine
* Shell: Bash
* Access: CLI

## Skills Practiced

* Linux user management
* Linux group management
* User-to-group membership
* File and directory ownership
* Symbolic and numeric permissions
* Shared group directories
* SGID directories
* `sudo` and privileged operations
* Least privilege
* Access-control troubleshooting

## Lab Scenario

A fictional application environment called **RouteNetLK** was used to simulate a Linux server.

### Users

| User        | Role                      |
| ----------- | ------------------------- |
| `appadmin`  | Application administrator |
| `developer` | Development user          |
| `support`   | Support user              |

### Groups

| Group        | Purpose                               |
| ------------ | ------------------------------------- |
| `developers` | Shared application development access |
| `support`    | Support-related access                |

Users were assigned to groups according to their required access.

## Lab Sections

1. Users & Groups
2. Ownership & Basic Permissions
3. Numeric Permissions & SGID
4. `sudo`, Privileged Operations & Least Privilege
5. Access-Control Scenario
6. Final Verification & Cleanup

---

## Part 1 — Users & Groups

Created application users:

```bash
sudo useradd -m appadmin
sudo useradd -m developer
sudo useradd -m support
```

Created groups:

```bash
sudo groupadd developers
sudo groupadd support
```

Users were assigned to the appropriate groups using:

```bash
sudo usermod -aG developers developer
sudo usermod -aG developers appadmin
sudo usermod -aG support support
```

User and group memberships were verified using:

```bash
id developer
id appadmin
id support
```

User sessions were tested with:

```bash
su - developer
```

---

## Part 2 — Ownership & Basic Permissions

Created an application directory structure:

```text
/opt/routenetlk/
├── app/
├── config/
└── logs/
```

Ownership was configured as:

```text
Owner → appadmin
Group → developers
```

using:

```bash
sudo chown -R appadmin:developers /opt/routenetlk
```

The main application directory was restricted using:

```bash
sudo chmod 770 /opt/routenetlk
```

Resulting access model:

```text
Owner      → rwx
Group      → rwx
Others     → ---
```

This allowed the application administrator and developers group to access the directory while preventing access from unauthorized users.

---

## Part 3 — Numeric Permissions & SGID

Practiced common numeric permission modes:

```text
644 → rw-r--r--
755 → rwxr-xr-x
750 → rwxr-x---
770 → rwxrwx---
```

A shared application directory was created:

```bash
sudo mkdir -p /opt/routenetlk/shared
```

Ownership:

```bash
sudo chown appadmin:developers /opt/routenetlk/shared
```

Permissions:

```bash
sudo chmod 770 /opt/routenetlk/shared
```

SGID was then applied:

```bash
sudo chmod 2770 /opt/routenetlk/shared
```

The SGID bit ensures that files created within the shared directory inherit the directory's group ownership.

The resulting permission format was:

```text
drwxrws---
```

---

## Part 4 — `sudo`, Privileged Operations & Least Privilege

Practiced the difference between normal and privileged operations.

For example:

```bash
mkdir /opt/test-directory
```

may fail for a normal user because `/opt` requires elevated privileges.

The same operation can be performed with:

```bash
sudo mkdir /opt/test-directory
```

The lab also demonstrated the difference between:

```text
sudo → execute a specific command with elevated privileges

su   → switch to another user
```

The principle of **least privilege** was introduced:

> Users should receive only the permissions required to perform their responsibilities.

This reduces the risk of accidental or unauthorized system changes.

---

## Part 5 — Access-Control Scenario

A shared project directory was created:

```bash
sudo mkdir -p /opt/routenetlk/project
sudo chown appadmin:developers /opt/routenetlk/project
sudo chmod 2770 /opt/routenetlk/project
```

The `developer` user was able to create files within the directory because the user belongs to the `developers` group.

A test user was then created:

```bash
sudo useradd -m tester
```

The user was not a member of the `developers` group.

When `tester` attempted to access the project directory:

```bash
cd /opt/routenetlk/project
```

access was denied.

This demonstrated the relationship between:

```text
User
  ↓
Group membership
  ↓
Directory ownership
  ↓
Permission bits
  ↓
Access granted / denied
```

The temporary test user was removed after the exercise:

```bash
sudo userdel -r tester
```

---

## Part 6 — Final Verification & Cleanup

Users were verified using:

```bash
getent passwd appadmin
getent passwd developer
getent passwd support
```

Groups were verified using:

```bash
getent group developers
getent group support
```

Memberships were verified using:

```bash
id appadmin
id developer
id support
```

Application directories were inspected using:

```bash
sudo find /opt/routenetlk -maxdepth 2 -print
```

Permissions and ownership were verified using:

```bash
sudo ls -ld /opt/routenetlk
sudo ls -ld /opt/routenetlk/shared
sudo ls -ld /opt/routenetlk/project
```

A final access test was performed using the `developer` user.

---

## Access-Control Model

The final lab demonstrated the following Linux access-control model:

```text
                    Linux Server
                         │
                  /opt/routenetlk
                         │
             ┌───────────┴───────────┐
             │                       │
         appadmin                developers
           owner                    group
             │                       │
             └───────────┬───────────┘
                         ↓
                  Shared Resources
                         │
             ┌───────────┼───────────┐
             ↓           ↓           ↓
         appadmin     developer    support
          allowed       allowed    allowed*
             
                      tester
                        ↓
                      denied
```

`support` received access where applicable through group membership configured during the lab.

## Key Concepts

### Ownership

Every file and directory has:

* An owner
* A group

### Permissions

Linux permissions are divided into:

```text
Owner | Group | Others
```

with:

```text
r = read
w = write
x = execute
```

### SGID

SGID on a shared directory allows newly created files and directories to inherit the directory's group ownership.

### `sudo`

Allows authorized users to perform specific administrative operations without continuously operating as `root`.

### Least Privilege

Users should have only the access necessary for their responsibilities.

## Troubleshooting Workflow

The lab followed a basic access-control troubleshooting workflow:

```text
Access Problem
      ↓
Check User
      ↓
Check Group Membership
      ↓
Check Ownership
      ↓
Check Permissions
      ↓
Identify Cause
      ↓
Apply Fix
      ↓
Verify Access
```

## Outcome

After completing this lab, I can:

* Create and manage Linux users
* Create and manage groups
* Assign users to groups
* Inspect user and group membership
* Configure file and directory ownership
* Configure symbolic and numeric permissions
* Create shared group directories
* Use SGID for group inheritance
* Perform privileged operations using `sudo`
* Apply the principle of least privilege
* Diagnose basic Linux permission-denied issues

## Next Lab

**Linux Lab 03 — Processes & Process Management**

Planned topics:

* Processes
* PID and PPID
* Foreground and background processes
* `ps`
* `top`
* `kill`
* Signals
* Process priority
* `nice` and `renice`
* Process troubleshooting
