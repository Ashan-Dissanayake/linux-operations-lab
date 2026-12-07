# Linux Lab 02 — Command Reference

## User Management

### Create a user with a home directory

```bash
sudo useradd -m username
```

Example:

```bash
sudo useradd -m developer
```

### Set user password

```bash
sudo passwd username
```

### Switch to another user

```bash
su - username
```

### Display current user

```bash
whoami
```

### Display user identity and group membership

```bash
id
```

```bash
id username
```

---

## Group Management

### Create a group

```bash
sudo groupadd groupname
```

Example:

```bash
sudo groupadd developers
```

### Add user to a supplementary group

```bash
sudo usermod -aG groupname username
```

Example:

```bash
sudo usermod -aG developers developer
```

Important:

```text
-a → append
-G → supplementary groups
```

Using `-aG` prevents existing supplementary group memberships from being unintentionally replaced.

### Check group information

```bash
getent group developers
```

---

## Ownership

### Display ownership

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 appadmin developers ...
```

The ownership fields represent:

```text
Owner   → appadmin
Group   → developers
```

### Change owner and group

```bash
sudo chown user:group file
```

Example:

```bash
sudo chown appadmin:developers file.txt
```

### Change ownership recursively

```bash
sudo chown -R appadmin:developers /opt/routenetlk
```

---

## Permissions

### Inspect permissions

```bash
ls -l
```

For directories:

```bash
ls -ld directory
```

Permission structure:

```mermaid
flowchart TD
    Perm["-rwxr-x---"] --> Owner["rwx: Owner"]
    Perm --> Group["r-x: Group"]
    Perm --> Others["---: Others"]
```

Permission characters:

```text
r = read
w = write
x = execute
```

---

## Symbolic Permissions

### Add execute permission

```bash
chmod +x file
```

### Remove execute permission

```bash
chmod -x file
```

### Add permission for a specific class

```bash
chmod u+x script.sh
```

```text
u → user/owner
g → group
o → others
```

---

## Numeric Permissions

### 644

```bash
chmod 644 file.txt
```

Result:

```text
rw-r--r--
```

Meaning:

```text
Owner  → rw-
Group  → r--
Others → r--
```

### 755

```bash
chmod 755 script.sh
```

Result:

```text
rwxr-xr-x
```

Meaning:

```text
Owner  → rwx
Group  → r-x
Others → r-x
```

### 750

```bash
chmod 750 script.sh
```

Result:

```text
rwxr-x---
```

Meaning:

```text
Owner  → rwx
Group  → r-x
Others → ---
```

### 770

```bash
chmod 770 directory
```

Result:

```text
rwxrwx---
```

Meaning:

```text
Owner  → rwx
Group  → rwx
Others → ---
```

---

## SGID

### Set SGID on a directory

```bash
sudo chmod 2770 directory
```

Example:

```bash
sudo chmod 2770 /opt/routenetlk/shared
```

Result:

```text
drwxrws---
```

The `s` indicates the SGID bit.

Purpose:

```mermaid
flowchart TD
    A["Shared directory"] --> B["Group = developers"]
    B --> C["New files inherit developers group"]
```

---

## Privileged Operations

### Execute a command with elevated privileges

```bash
sudo command
```

Example:

```bash
sudo mkdir /opt/test-directory
```

### Check sudo permissions

```bash
sudo -l
```

### Start a root shell

```bash
sudo -i
```

Use root shells carefully. Prefer `sudo` for individual administrative commands when possible.

---

## `sudo` vs `su`

### `sudo`

Run a specific command with elevated privileges:

```bash
sudo mkdir /opt/app
```

### `su`

Switch to another user:

```bash
su - developer
```

---

## Access-Control Verification

### Check user

```bash
whoami
```

### Check identity and groups

```bash
id
```

### Check a specific user's groups

```bash
id developer
```

### Check directory ownership and permissions

```bash
ls -ld /opt/routenetlk
```

### Check directory contents

```bash
ls -l /opt/routenetlk/project
```

---

## Practical Access-Control Setup

Create application directory:

```bash
sudo mkdir -p /opt/routenetlk/project
```

Set ownership:

```bash
sudo chown appadmin:developers /opt/routenetlk/project
```

Set SGID and permissions:

```bash
sudo chmod 2770 /opt/routenetlk/project
```

Verify:

```bash
sudo ls -ld /opt/routenetlk/project
```

---

## Access-Control Troubleshooting

When a user receives:

```text
Permission denied
```

check in this order:

### 1. Current user

```bash
whoami
```

### 2. Group membership

```bash
id
```

### 3. Directory ownership

```bash
ls -ld /path/to/directory
```

### 4. File permissions

```bash
ls -l /path/to/file
```

### 5. Apply the required change

Examples:

```bash
sudo usermod -aG developers username
```

```bash
sudo chown user:group file
```

```bash
sudo chmod 770 directory
```

### 6. Verify

Start a new user session if group membership was changed:

```bash
su - username
```

Then:

```bash
id
```

and retry the operation.

---

## Useful Cleanup Commands

Remove a temporary user and its home directory:

```bash
sudo userdel -r tester
```

Remove an empty directory:

```bash
sudo rmdir /opt/test-directory
```

---

## Core Command Summary

| Command    | Purpose                       |
| ---------- | ----------------------------- |
| `useradd`  | Create user                   |
| `passwd`   | Set password                  |
| `usermod`  | Modify user                   |
| `groupadd` | Create group                  |
| `su`       | Switch user                   |
| `whoami`   | Show current user             |
| `id`       | Show UID/GID/groups           |
| `getent`   | Query system databases        |
| `chown`    | Change ownership              |
| `chmod`    | Change permissions            |
| `ls -l`    | Inspect permissions/ownership |
| `sudo`     | Execute privileged command    |

## Core Security Model

```mermaid
flowchart TD
    A["User"] --> B["Group Membership"]
    B --> C["Ownership"]
    C --> D["Permission Bits"]
    D --> E["Access Decision"]
```

For administrative operations:

```mermaid
flowchart TD
    A["Normal User"] --> B["sudo"]
    B --> C["Privileged Operation"]
```

Security principle:

```mermaid
flowchart TD
    A["Least Privilege"] --> B["Minimum required access"]
    B --> C["Reduced accidental / unauthorized changes"]
```
