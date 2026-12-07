# Linux Lab 01 — Command Reference

## Navigation

### Show current directory

```bash
pwd
```

### List directory contents

```bash
ls
ls -l
ls -la
```

### Change directory

```bash
cd /path
cd ..
cd ~
```

## Directory Management

### Create a directory

```bash
mkdir directory-name
```

### Create nested directories

```bash
mkdir -p parent/child/grandchild
```

## File Management

### Create a file

```bash
touch file.txt
```

### Copy a file

```bash
cp source.txt destination/
```

### Move a file

```bash
mv file.txt directory/
```

### Rename a file

```bash
mv old-name.txt new-name.txt
```

### Remove a file

```bash
rm file.txt
```

## Reading Files

### Display complete file

```bash
cat file.txt
```

### Open a file interactively

```bash
less file.txt
```

### Show first lines

```bash
head file.txt
```

### Show last lines

```bash
tail file.txt
```

### Show last N lines

```bash
tail -n 10 file.txt
```

### Follow a changing log

```bash
tail -f application.log
```

Exit with:

```text
Ctrl + C
```

## Searching

### Find a file

```bash
find . -name "error.log"
```

### Find files by type

```bash
find . -type f -name "*.log"
```

### Find directories

```bash
find . -type d -name "backup"
```

### Search text

```bash
grep "ERROR" error.log
```

### Case-insensitive search

```bash
grep -i "error" error.log
```

### Show line numbers

```bash
grep -n "ERROR" error.log
```

## Counting

### Count lines

```bash
wc -l file.txt
```

### Count words

```bash
wc -w file.txt
```

### Count characters

```bash
wc -c file.txt
```

## Pipes

Pass the output of one command to another:

```bash
cat error.log | grep "ERROR"
```

Count matching lines:

```bash
grep "ERROR" error.log | wc -l
```

## Redirection

### Overwrite/create a file

```bash
echo "Application started" > application.log
```

### Append to a file

```bash
echo "Database connected" >> application.log
```

Difference:

```text
>   overwrite
>>  append
```

## Command Chaining

Run the second command only if the first succeeds:

```bash
mkdir test && cd test
```

Run commands sequentially regardless of success:

```bash
command1 ; command2
```

## Command Substitution

Store command output in a variable:

```bash
ERRORS=$(grep -R "ERROR" logs/ | wc -l)
```

Display the value:

```bash
echo "$ERRORS"
```

## Permissions

### Inspect permissions

```bash
ls -l
```

Permission characters:

```text
r = read
w = write
x = execute
```

### Add execute permission

```bash
chmod +x deploy.sh
```

### Remove execute permission

```bash
chmod -x deploy.sh
```

### Numeric permissions

```bash
chmod 644 file.txt
chmod 755 script.sh
```

## Ownership

### Inspect owner and group

```bash
ls -l
```

### Change ownership

```bash
chown user:group file
```

Example:

```bash
chown adissanayake:adissanayake deploy.sh
```

## Practical Troubleshooting Pattern

A basic Linux troubleshooting workflow practiced in this lab:

```mermaid
flowchart TD
    A["Problem"] --> B["Inspect"]
    B --> C["Identify"]
    C --> D["Fix"]
    D --> E["Verify"]
```

Example:

```bash
ls -l deploy.sh
chmod +x deploy.sh
./deploy.sh
```

## Useful Combination

Find errors across log files:

```bash
find . -type f -name "*.log" -exec grep -H "ERROR" {} \;
```

Count errors:

```bash
grep -R "ERROR" logs/ | wc -l
```