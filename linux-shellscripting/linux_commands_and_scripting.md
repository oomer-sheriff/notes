# Linux Commands & Shell Scripting Guide

This guide covers essential Linux commands for navigating and managing your system, followed by the basics of shell scripting to automate tasks.

## Part 1: Essential Linux Commands

### 1. File & Directory Management
Navigating and manipulating the file system.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `ls` | Lists files and directories. (Try `ls -la` for hidden files and details). | To see what's in the current directory. |
| `cd <path>` | Changes current directory. | To move around the filesystem. |
| `pwd` | Print Working Directory. | To know exactly where you are in the directory tree. |
| `mkdir <name>` | Creates a new directory. | To organize files into folders. |
| `rm <file>` | Removes a file. (Use `rm -r <dir>` for directories). | To delete unwanted files. **Be careful!** |
| `cp <src> <dest>` | Copies files or directories. | To duplicate data or make backups. |
| `mv <src> <dest>` | Moves or renames files. | To organize files or change their names. |
| `touch <file>` | Creates an empty file or updates timestamp. | To quickly create a placeholder file. |

### 2. Viewing & Editing Files
Reading and creating content.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `cat <file>` | Prints the whole file content to terminal. | To view short files quickly. |
| `less <file>` | detailed view of file content, allows scrolling. | To read large files without flooding the terminal. |
| `head <file>` / `tail <file>` | Shows the first/last 10 lines. | To check structure or see latest log entries. |
| `grep <pattern> <file>` | Searches for text within files. | To find specific keywords or errors in logs. |
| `nano <file>` | Opens a simple text editor. | To edit config files or scripts directly in terminal. |

### 3. Permissions & Ownership
Managing who can do what.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `chmod <perm> <file>` | Changes file permissions (e.g., `chmod +x script.sh`). | To make scripts executable or secure files. |
| `chown <user>:<group> <file>` | Changes file owner and group. | To fix permission denied errors. |
| `sudo <command>` | Runs command as superuser (admin). | To perform system-level tasks (installing apps, etc.). |

### 4. System Monitoring & Processes
Checking health and performance.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `top` or `htop` | Shows running processes and resource usage in real-time. | To identify what's slowing down your system. |
| `ps aux` | Lists all running processes. | To find a specific background job ID. |
| `kill <PID>` | Terminates a process by ID. | To stop a frozen or runaway program. |
| `df -h` | Shows disk space usage. | To check if your drive is full. |
| `free -h` | Shows memory (RAM) usage. | To check how much RAM is available. |

### 5. Networking
Connecting to the world.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `ping <host>` | Sends packets to check connectivity. | To verify if a server or website is reachable. |
| `curl <url>` | Transfers data from or to a server. | To test APIs or download files. |
| `wget <url>` | Downloads files from the internet. | To download installers or datasets. |
| `ssh <user>@<host>` | Secure Shell. Connects to a remote machine. | To manage a server remotely. |

---

## Part 2: Shell Scripting Basics

Shell scripting allows you to chain commands together to automate complex tasks.

### 1. The Shebang
Every script starts with a "shebang" line.
```bash
#!/bin/bash
```
**Why?** It tells the system which interpreter to use to run the script.

### 2. Variables
Store data for reuse.
```bash
name="Oomer"
echo "Hello, $name!"
```
**Why?** To avoid hardcoding values and make scripts dynamic.

### 3. Input & Output
Interacting with the user or files.
```bash
echo "What is your name?"
read user_name
echo "Nice to meet you, $user_name"
```
**Why?** To make interactive tools.

### 4. Conditionals (If/Else)
Making decisions based on content.
```bash
if [ -f "config.txt" ]; then
    echo "Config file exists."
else
    echo "Config file missing!"
fi
```
**Why?** To handle errors or checks (e.g., "only run if file exists").

### 5. Loops
Repeating actions.

**For Loop** (Iterate over a list):
```bash
for file in *.txt; do
    echo "Processing $file..."
    mv "$file" "$file.bak"
done
```
**Why?** To batch process files (e.g., rename 100 images).

**While Loop** (Run while a condition is true):
```bash
count=1
while [ $count -le 5 ]; do
    echo "Count: $count"
    ((count++))
done
```
**Why?** To run background monitors or retry operations.

### 6. Functions
Reusable blocks of code.
```bash
log_message() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

log_message "System started."
log_message "Error detected."
```
**Why?** To keep code clean and organized.

### 7. Exit Codes
Communicating success or failure.
- `exit 0` = Success
- `exit 1` (or non-zero) = Error

```bash
if [ -z "$1" ]; then
    echo "Error: No argument provided."
    exit 1
fi
```
**Why?** So other scripts or CI/CD pipelines know if your script failed.

### How to Run a Script
1. Create file: `nano myscript.sh`
2. Write code.
3. Make executable: `chmod +x myscript.sh`
4. Run it: `./myscript.sh`
