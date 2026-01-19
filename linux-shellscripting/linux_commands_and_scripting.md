# Linux Commands & Shell Scripting Guide (Deep Dive)

This guide covers everything from basic navigation to advanced system administration and robust shell scripting.

## Part 1: Essential Linux Commands

### 1. File & Directory Management

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `ls` | `ls -lah` | List all files, human-readable size. | Quick directory scan. |
| `cd` | `cd -` | Switch to *previous* directory. | Fast toggling between two folders. |
| `find` | `find . -name "*.log" -mtime +7` | Find files older than 7 days. | Powerful search based on metadata. |
| `ln` | `ln -s /path/to/file linkname` | Create a symbolic link. | File aliasing without copying data. |
| `tar` | `tar -czvf archive.tar.gz folder/` | Compress folder (Create, Gzip, Verbose, File). | Backups and archiving. |
| `rsync` | `rsync -avz src/ dest/` | Sync files efficiently. | robust copying over network/ssh. Resume capability. |

### 2. Text Processing (The Power Tools)

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `grep` | `grep -r "error" /var/log` | Recursive search for text. | Debugging logs across many files. |
| `awk` | `awk '{print $2}' file.txt` | Column extraction tool. | Parsing structured data (like CSV or logs). |
| `sed` | `sed -i 's/foo/bar/g' file.txt` | Stream Editor. Replace text in-place. | Automated config updates. |
| `cut` | `cut -d',' -f1 file.csv` | Extract selections from each line. | Simple processing of delimited files. |
| `sort` | `sort -n | uniq -c` | Sort and count unique lines. | Frequency analysis of logs. |
| `xargs` | `find . -name "*.py" | xargs rm` | Pass output as arguments to next command. | Batch operations on search results. |

### 3. Permissions & User Management

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `chmod` | `chmod 755 script.sh` | Read(4)+Write(2)+Exec(1). Owner=7, Group=5, Others=5. | Securing executable scripts. |
| `chown` | `chown user:group file` | Change ownership. | Fixing "Permission Denied" errors. |
| `umask` | `umask 022` | Set default permissions for new files. | Security baseline. |
| `sudo` | `sudo !!` | Run the *last* command with sudo. | Fixing "I forgot sudo". |

### 4. System Monitoring & Processes

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `top` / `htop`| `htop` | Interactive process viewer. | visual CPU/RAM usage. |
| `ps` | `ps aux | grep python` | Snapshot of current processes. | Finding PID of a specific script. |
| `kill` | `kill -9 <PID>` | Force kill (SIGKILL). | Stopping frozen applications. |
| `lsof` | `lsof -i :8000` | List Open Files (and ports). | "What is using port 8000?" |
| `nice` | `nice -n 10 ./backup.sh` | Run with lower priority. | Don't slow down the main server for backups. |
| `free` | `free -h` | RAM usage. | Checking OOM status. |
| `df` | `df -h` | Disk Free space. | verifying disk capacity. |
| `du` | `du -sh folder/` | Disk Usage of a folder. | "Why is my disk full? Which folder is big?" |

### 5. Networking

| Command | Usage | Description | Why use it? |
| :--- | :--- | :--- | :--- |
| `curl` | `curl -I https://google.com` | Fetch headers only. | Debugging API status/cache headers. |
| `wget` | `wget -c <url>` | Download file with resume support. | Downloading large datasets. |
| `netstat` | `netstat -tulpn` | Show listening ports/sockets. | Debugging connection issues. |
| `ss` | `ss -ltnp` | Modern replacement for netstat. | Faster socket statistics. |
| `dig` | `dig google.com` | DNS lookup. | Debugging DNS propagation. |
| `nc` | `nc -l 8080` | Netcat (Swiss army knife). | Quick TCP server/client testing. |
| `scp` | `scp file user@host:/path` | Secure Copy (over SSH). | Transferring files between servers. |

---

## Part 2: Advanced Shell Scripting (Bash)

### 1. The Header (Shebang & Safe Mode)
Always start your production scripts like this:

```bash
#!/bin/bash
set -euo pipefail
# -e: Exit immediately if a command fails.
# -u: Treat unset variables as an error.
# -o pipefail: Pipeline fails if ANY command fails (not just the last one).
```

### 2. Variables & Expansion

```bash
name="Oomer"
echo "${name}'s Project"  # Proper variable expansion
default=${1:-"default_value"}  # Use argument $1, or "default_value" if empty
```

### 3. Arrays

```bash
servers=("web01" "web02" "db01")

for server in "${servers[@]}"; do
    echo "Pinging $server..."
done
```

### 4. Input & Logic

```bash
read -p "Continue? (y/n) " choice
if [[ "$choice" == "y" || "$choice" == "Y" ]]; then
    echo "Proceeding..."
elif [ -f "/tmp/lockfile" ]; then
    echo "Lockfile exists!"
else
    echo "Aborted."
fi
```
*Note: Use `[[ double brackets ]]` for more powerful comparisons.*

### 5. Functions & Error Handling

```bash
log() {
    local level=$1
    shift
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] [$level] $*"
}

cleanup() {
    echo "Cleaning up temp files..."
    rm -f /tmp/myscript.tmp
}

# Trap signal: Run cleanup function if script exits or is killed
trap cleanup EXIT

log "INFO" "Starting backup..."
```

### 6. Process Substitution & Redirection

```bash
# Redirect functionality
./script.sh > output.log 2>&1  # stdout and stderr to file
./script.sh &                  # Run in background

# Process Substitution (Treat command output as a file)
diff <(ls dir1) <(ls dir2)
```

### 7. Debugging
*   Run with `bash -x script.sh` to print every command before executing it.
