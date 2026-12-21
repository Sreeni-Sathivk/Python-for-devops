# Day 22 – Python Subprocess Module and Linux Command Execution

**Day:** 22 of 30  
**Level:** Beginner-friendly  
**Course:** Python for DevOps Engineers  
**Environment:** Ubuntu 24.04  
**Workspace:** `~/python-devops/day22`

## 1. Learning objectives

Today you will learn:

1. What is the Python `subprocess` module?
2. Why DevOps engineers use subprocess.
3. How to execute Linux commands using Python.
4. `subprocess.run()`.
5. `subprocess.Popen()`.
6. `stdout` and `stderr`.
7. `returncode`.
8. `capture_output=True`.
9. `text=True`.
10. `check=True`.
11. Command execution with arguments.
12. Error handling and command timeouts.
13. Build a Linux server health-check automation project.

## 2. What is the subprocess module?

In Python, the `subprocess` module allows you to execute external programs and Linux commands from a Python script.

Normally, you execute Linux commands manually in the Ubuntu terminal.

For example:

```bash
uptime
free -h
df -h
hostname
```

Instead of executing these commands manually, Python can execute them automatically.

For example:

```python
import subprocess

subprocess.run(["hostname"])
```

Python starts the Linux `hostname` command and displays its output.

### Why is subprocess important for DevOps?

DevOps engineers automate repetitive tasks.

Examples:

- Check server uptime.
- Monitor CPU and memory.
- Check disk utilization.
- Restart services.
- Execute Docker commands.
- Execute Kubernetes commands.
- Run Git commands.
- Execute Terraform commands.
- Run deployment scripts.
- Integrate Linux automation with Jenkins.

### How Python executes Linux commands

```text
Python script
    |
    | server_monitor.py
    v
subprocess.run()
    |
    v
Linux operating system
    |
    | Executes external command
    v
stdout                 stderr
Normal command output  Error output
```

## 3. Create Day 22 workspace

Open Ubuntu terminal:

```bash
mkdir -p ~/python-devops/day22
cd ~/python-devops/day22
```

Verify:

```bash
pwd
```

Expected output:

```text
/home/your-user/python-devops/day22
```

## 4. Import subprocess module

Create a Python file:

```bash
nano subprocess_basic.py
```

Add:

```python
import subprocess

subprocess.run(["hostname"])
```

Run:

```bash
python3 subprocess_basic.py
```

Expected output: your Ubuntu machine's hostname.

### Explanation

- `import subprocess`: imports the module.
- `subprocess.run()`: executes an external command.
- `["hostname"]`: command and its arguments supplied as a list.

**Important:** Prefer passing commands as a list rather than building a shell command string.

## 5. Execute different Linux commands using Python

Let's execute common Linux commands.

Create:

```bash
nano linux_commands.py
```

Add:

```python
import subprocess

print("Server hostname:")
subprocess.run(["hostname"])

print("\nCurrent date:")
subprocess.run(["date"])

print("\nSystem uptime:")
subprocess.run(["uptime"])

print("\nMemory usage:")
subprocess.run(["free", "-h"])

print("\nDisk usage:")
subprocess.run(["df", "-h"])
```

Run:

```bash
python3 linux_commands.py
```

You will see your actual Ubuntu system information.

### Important command explanations

| Linux command | Purpose |
|---|---|
| `hostname` | Display hostname |
| `date` | Display current date and time |
| `uptime` | Display system uptime and load averages |
| `free -h` | Display memory usage |
| `df -h` | Display filesystem disk usage |
| `whoami` | Display current user |
| `uname -a` | Display kernel/system information |
| `ps aux` | Display running processes |
| `ls -l` | List files with details |
| `ip addr` | Display network interfaces |

## 6. Understanding subprocess.run()

`subprocess.run()` is the most commonly used function for running a command and waiting for it to finish.

Syntax:

```python
subprocess.run(
    ["command", "argument"],
    capture_output=True,
    text=True
)
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `args` | Command and arguments |
| `capture_output=True` | Capture stdout and stderr |
| `text=True` | Return output as strings |
| `check=True` | Raise exception if command fails |
| `timeout=10` | Stop waiting after 10 seconds |
| `cwd` | Set command working directory |
| `env` | Set environment variables |

## 7. stdout – Standard output

`stdout` means normal output produced by a command.

For example:

```bash
hostname
```

The hostname is normal output.

Let's capture it using Python.

Create:

```bash
nano stdout_example.py
```

Add:

```python
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

print("Server hostname:", result.stdout)
```

Run:

```bash
python3 stdout_example.py
```

Expected output:

```text
Server hostname: ubuntu-server
```

The actual hostname depends on your Ubuntu system.

### Explanation

- `capture_output=True` captures command output.
- `text=True` converts output into a string.
- `result.stdout` contains normal command output.

Remove the trailing newline if needed:

```python
print(result.stdout.strip())
```

## 8. stderr – Standard error

`stderr` contains error output produced by a command.

For example:

```bash
ls /wrong-directory
```

This command produces an error because the directory does not exist.

Create:

```bash
nano stderr_example.py
```

Add:

```python
import subprocess

result = subprocess.run(
    ["ls", "/wrong-directory"],
    capture_output=True,
    text=True
)

print("Return code:", result.returncode)
print("Standard output:", result.stdout)
print("Standard error:", result.stderr)
```

Run:

```bash
python3 stderr_example.py
```

Expected output will be similar to:

```text
Return code: 2
Standard output:

Standard error: ls: cannot access '/wrong-directory': No such file or directory
```

The exact error message can vary.

### stdout vs stderr

| stdout | stderr |
|---|---|
| Normal output | Error output |
| Successful command information | Error or diagnostic information |
| `result.stdout` | `result.stderr` |

A command can write diagnostic messages to stderr even if it succeeds, so always consider its return code too.

## 9. returncode – Understand command success and failure

`returncode` tells us whether the command completed successfully.

Common convention:

- `0` = success.
- Non-zero = failure or another status.

Example:

Create:

```bash
nano returncode_example.py
```

Add:

```python
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print("Command executed successfully")
    print("Hostname:", result.stdout.strip())
else:
    print("Command failed")
    print(result.stderr)
```

Run:

```bash
python3 returncode_example.py
```

Expected output:

```text
Command executed successfully
Hostname: ubuntu-server
```

## 10. check=True – Automatically handle failures

Without `check=True`, Python normally returns a completed process object even if the command exits with a non-zero status.

With `check=True`, Python raises `subprocess.CalledProcessError` when the command exits unsuccessfully.

Create:

```bash
nano check_true.py
```

Add:

```python
import subprocess

try:
    result = subprocess.run(
        ["ls", "/wrong-directory"],
        capture_output=True,
        text=True,
        check=True
    )
    print(result.stdout)

except subprocess.CalledProcessError as error:
    print("Command failed")
    print("Return code:", error.returncode)
    print("Error:", error.stderr)
```

Run:

```bash
python3 check_true.py
```

Expected output:

```text
Command failed
Return code: 2
Error: ls: cannot access '/wrong-directory': No such file or directory
```

### Difference between check=True and check=False

| `check=True` | `check=False` |
|---|---|
| Raises exception on non-zero exit | Does not raise for non-zero exit |
| Useful when failure should stop normal flow | Useful when you want to inspect return code |
| Must handle `CalledProcessError` when appropriate | Check `returncode` yourself |

`check=False` is the default.

## 11. text=True – Understand text output

Without `text=True`, captured output is returned as bytes.

Example:

```python
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True
)

print(type(result.stdout))
```

Expected output:

```text
<class 'bytes'>
```

With `text=True`:

```python
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

print(type(result.stdout))
```

Expected output:

```text
<class 'str'>
```

For beginner-level command automation, `text=True` is generally easier.

## 12. Execute commands with arguments

Many Linux commands need arguments.

For example:

```bash
df -h
free -m
ls -l /var/log
```

In Python:

```python
import subprocess

subprocess.run(["df", "-h"])
subprocess.run(["free", "-m"])
subprocess.run(["ls", "-l", "/var/log"])
```

Each item in the list is a separate argument.

**Avoid this:**

```python
subprocess.run("df -h", shell=True)
```

It is unnecessary for this simple command.

## 13. Execute commands in a specific directory using cwd

Suppose you want to execute `ls -l` inside `/var/log`.

Create:

```bash
nano cwd_example.py
```

Add:

```python
import subprocess

result = subprocess.run(
    ["ls", "-l"],
    cwd="/var/log",
    capture_output=True,
    text=True
)

print(result.stdout)
```

Run:

```bash
python3 cwd_example.py
```

Here:

```python
cwd="/var/log"
```

tells Python to run the command with `/var/log` as its working directory.

This does not change the working directory of your parent terminal.

## 14. Execute commands with timeout

Sometimes a command takes too long or becomes stuck.

The `timeout` parameter limits how long Python waits for the command.

Create:

```bash
nano timeout_example.py
```

Add:

```python
import subprocess

try:
    result = subprocess.run(
        ["sleep", "10"],
        capture_output=True,
        text=True,
        timeout=3
    )
    print("Command completed")

except subprocess.TimeoutExpired:
    print("Command took too long")
    print("Timeout occurred after 3 seconds")
```

Run:

```bash
python3 timeout_example.py
```

Expected output:

```text
Command took too long
Timeout occurred after 3 seconds
```

This is useful for automation tasks where a command must not wait indefinitely.

## 15. Execute commands using Popen()

`subprocess.Popen()` provides more control over a running process.

Difference:

- `subprocess.run()` normally waits for the command to complete.
- `subprocess.Popen()` starts a process and lets you interact with or monitor it while it runs.

Example:

Create:

```bash
nano popen_basic.py
```

Add:

```python
import subprocess

process = subprocess.Popen(["sleep", "3"])

print("Process started")
process.wait()

print("Process completed")
print("Return code:", process.returncode)
```

Run:

```bash
python3 popen_basic.py
```

Expected output:

```text
Process started
Process completed
Return code: 0
```

### Understanding wait()

```python
process.wait()
```

Waits until the process finishes and returns its exit status.

### Understanding poll()

```python
process.poll()
```

Checks whether the process has completed.

- Returns `None` if still running.
- Returns the exit status if completed.

Example:

```python
import subprocess
import time

process = subprocess.Popen(["sleep", "5"])

while process.poll() is None:
    print("Process is still running")
    time.sleep(1)

print("Process completed")
```

### Popen vs run

| Feature | `run()` | `Popen()` |
|---|---|---|
| Starts process | Yes | Yes |
| Waits by default | Yes | No |
| Returns | CompletedProcess | Popen object |
| Process monitoring | Limited | More control |
| Common use | Simple commands | Long-running processes |

## 16. Execute multiple commands safely

Suppose you want to execute:

1. `hostname`
2. `uptime`
3. `free -h`
4. `df -h`

Create:

```bash
nano multiple_commands.py
```

Add:

```python
import subprocess

commands = [
    ["hostname"],
    ["uptime"],
    ["free", "-h"],
    ["df", "-h"]
]

for command in commands:
    print("\nExecuting:", " ".join(command))

    result = subprocess.run(
        command,
        capture_output=True,
        text=True
    )

    if result.returncode == 0:
        print(result.stdout)
    else:
        print("Command failed:")
        print(result.stderr)
```

Run:

```bash
python3 multiple_commands.py
```

This is a simple command execution framework.

## 17. Practical DevOps project – Linux Server Information Collector

**Hands-on project**

Now let's create a real automation script that collects information from your Ubuntu server.

### Project requirements

Collect:

- Hostname.
- Current user.
- System uptime.
- Memory usage.
- Disk usage.
- Kernel information.

### Step 1 – Create project file

```bash
cd ~/python-devops/day22
nano server_info.py
```

### Step 2 – Add Python code

The supplied lesson contains only the beginning of this project implementation. The code below preserves the supplied portion; it is not a complete collector.

```python
import subprocess

def run_command(command):
    try:
        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=10
        )

        if result.returncode == 0:
            return result.stdout.strip()

        return f"Command failed: {result.stderr.strip()}"

    except FileNotFoundError:
        return f"Command not found: {command[0]}"

    except subprocess.TimeoutExpired:
        return f"Command timed out: {command[0]}"

    except OSError as error:
        return f"Operating system error: {error}"


def collect_server_information():
    print("\n========== SERVER INFORMATION ==========")

    print("\nHostname:")
    print(run_command(["hostname"]))

    print("\nCurrent user:")
    print(run_command(["whoami"]))
```

### Step 3 – Execute

```bash
python3 server_info.py
```

**Note:** As supplied, the script defines the functions but does not call `collect_server_information()`. It also does not yet collect uptime, memory, disk, or kernel information. Add those parts before treating it as the completed project.

### Line-by-line explanation

**Function 1:**

```python
def run_command(command):
```

Creates a reusable function to execute Linux commands.

**Function 2:**

```python
result = subprocess.run(
    command,
    capture_output=True,
    text=True,
    timeout=10
)
```

Executes the command, captures output, returns text and applies a timeout.

**Function 3:**

```python
if result.returncode == 0:
```

Checks whether the command succeeded.

**Function 4:**

```python
return result.stdout.strip()
```

Returns normal command output without surrounding whitespace.

**Function 5:**

```python
except FileNotFoundError:
```

Handles commands that cannot be found.

**Function 6:**

```python
except subprocess.TimeoutExpired:
```

Handles commands that exceed the allowed waiting time.

## 18. Practical project – Disk Usage Monitoring

A DevOps engineer regularly monitors disk usage.

Let's create a script that checks the root filesystem.

Create:

```bash
nano disk_monitor.py
```

The supplied code is incomplete: it ends at a `try:` statement without an associated block. The available portion is:

```python
import subprocess

def check_disk_usage():
    result = subprocess.run(
        ["df", "-P", "/"],
        capture_output=True,
        text=True,
        check=True
    )

    lines = result.stdout.strip().splitlines()

    if len(lines) < 2:
        print("Unable to read disk usage")
        return

    columns = lines[1].split()
    usage = columns[4].rstrip("%")
    usage = int(usage)

    print("Root filesystem usage:", usage, "%")

    if usage >= 90:
        print("CRITICAL: Disk usage is very high")
    elif usage >= 80:
        print("WARNING: Disk usage is high")
    else:
        print("OK: Disk usage is normal")

try:
```

Run:

```bash
python3 disk_monitor.py
```

**Note:** This exact supplied code will produce a syntax error because the final `try:` has no `except` or `finally` block. The source does not provide the missing lines, so they have not been guessed here.

Expected output (once the missing code is completed) depends on your Ubuntu disk:

```text
Root filesystem usage: 45 %
OK: Disk usage is normal
```

This checks the actual root filesystem usage.

## 19. Practical project – Check whether a Linux service is active

In production, DevOps engineers check services such as:

- Jenkins.
- Docker.
- SSH.
- Nginx.
- Tomcat.

We can use `systemctl`.

Create:

```bash
nano service_check.py
```

Add:

```python
import subprocess

def check_service(service_name):
    result = subprocess.run(
        ["systemctl", "is-active", service_name],
        capture_output=True,
        text=True
    )

    status = result.stdout.strip()

    if result.returncode == 0 and status == "active":
        print(f"{service_name}: RUNNING")
    else:
        print(f"{service_name}: NOT ACTIVE")

        if result.stderr.strip():
            print("Details:", result.stderr.strip())


check_service("ssh")
```

Run:

```bash
python3 service_check.py
```

Depending on your Ubuntu setup, the SSH service may be called `ssh` and may not be installed.

Check installed services:

```bash
systemctl list-units --type=service --all
```

**Important:** This project only checks service status. It does not start, stop or restart services.

## 20. Security – Important subprocess best practices

When using subprocess in production, security is extremely important.

### Rule 1: Avoid unnecessary shell=True

Risky example:

```python
import subprocess

user_input = "some-value"

subprocess.run(
    f"echo {user_input}",
    shell=True
)
```

If untrusted input is inserted into a shell command, shell injection may occur.

Safer approach:

```python
import subprocess

user_input = "some-value"

subprocess.run(["echo", user_input], check=True)
```

### Rule 2: Use command lists

Recommended:

```python
subprocess.run(["df", "-h"])
```

### Rule 3: Avoid running commands as root unnecessarily

Use the minimum permissions required.

### Rule 4: Validate user input

Never directly allow untrusted input to become arbitrary executable commands.

### Rule 5: Use timeouts

```python
subprocess.run(["hostname"], timeout=5)
```

### Rule 6: Capture and inspect errors

```python
result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)
```

### Rule 7: Do not expose secrets

Avoid printing passwords, access tokens, or private keys in command output or logs.

## 21. How subprocess is used in real DevOps projects

| DevOps task | Linux command | Python use |
|---|---|---|
| Server monitoring | `uptime` | Collect uptime |
| Memory monitoring | `free -h` | Capture memory |
| Disk monitoring | `df -h` | Check disk usage |
| Docker monitoring | `docker ps` | List containers |
| Kubernetes monitoring | `kubectl get pods` | Check pod status |
| Git automation | `git status` | Check repository |
| Jenkins automation | `systemctl status jenkins` | Check Jenkins |
| Terraform automation | `terraform plan` | Execute infrastructure plan |

The commands above require the corresponding tools, permissions and environment to be available.

## 22. Exercises with solutions

### Exercise 1 – Display hostname using Python

**Solution:**

```python
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

print(result.stdout.strip())
```

### Exercise 2 – Display current username

**Solution:**

```python
import subprocess

result = subprocess.run(
    ["whoami"],
    capture_output=True,
    text=True
)

print("Current user:", result.stdout.strip())
```

### Exercise 3 – Display memory information

**Solution:**

```python
import subprocess

result = subprocess.run(
    ["free", "-h"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

### Exercise 4 – Check command return code

**Solution:**

```python
import subprocess

result = subprocess.run(["hostname"])

print("Return code:", result.returncode)
```

### Exercise 5 – Handle a missing command

**Solution:**

```python
import subprocess

try:
    subprocess.run(
        ["unknown_command_123"],
        check=True
    )

except FileNotFoundError:
    print("Command does not exist")
```

### Exercise 6 – Run a command with a timeout

**Solution:**

```python
import subprocess

try:
    subprocess.run(["sleep", "20"], timeout=5)

except subprocess.TimeoutExpired:
    print("Command timed out")
```

### Exercise 7 – Run Git status using Python

Run this script inside a Git repository.

**Solution:**

```python
import subprocess

result = subprocess.run(
    ["git", "status", "--short"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print(result.stdout)
else:
    print(result.stderr)
```

## 23. Interview questions and answers

**1. What is subprocess in Python?**

The subprocess module allows Python programs to execute external commands and interact with their processes.

**2. Why do DevOps engineers use subprocess?**

To automate Linux commands, monitoring, deployment, Docker, Kubernetes and other operational tasks.

**3. What is `subprocess.run()`?**

It executes a command and normally waits for completion.

**4. What is `subprocess.Popen()`?**

It starts an external process and gives more control over process interaction and monitoring.

**5. What is stdout?**

Standard output is the normal output produced by a command.

**6. What is stderr?**

Standard error is the stream used for error and diagnostic messages.

**7. What is returncode?**

It is the command's exit status. Zero conventionally means success.

**8. What is capture_output=True?**

It captures standard output and standard error.

**9. What is text=True?**

It requests text-mode output instead of bytes.

**10. What is check=True?**

It raises `CalledProcessError` when a command exits with a non-zero status.

**11. What is timeout?**

It limits how long Python waits for a command to finish.

**12. What is cwd?**

It specifies the working directory for the executed command.

**13. What is the difference between run and Popen?**

`run()` is convenient for commands you want to execute and wait for. `Popen()` provides more process control.

**14. What is poll()?**

It checks whether a process has completed without waiting for it.

**15. What is wait()?**

It waits for the process to finish and returns its exit status.

**16. Why should shell=True be avoided when possible?**

It can introduce shell injection risks when commands include untrusted input.

**17. How can you handle a missing executable?**

Catch `FileNotFoundError`.

**18. How can you handle a command that takes too long?**

Use `timeout` and catch `subprocess.TimeoutExpired`.

**19. Can Python execute Docker commands using subprocess?**

Yes, if Docker CLI is installed and the executing user has appropriate permissions.

**20. Can Python execute kubectl commands using subprocess?**

Yes, if kubectl is installed and the Kubernetes configuration and permissions are set up.

## 24. Knowledge check

**Day 22 quiz – 0/5 answered**

**1. Which module executes Linux commands from Python?**

- `os.path`
- `subprocess`
- `datetime`

**2. What does stdout represent?**

- Normal command output
- Error output
- Exit status

**3. What does returncode 0 normally mean?**

- Command failed
- Command succeeded
- Command timed out

**4. Which parameter captures stdout and stderr?**

- `text=True`
- `capture_output=True`
- `cwd=True`

**5. Which function gives more control over a running process?**

- `Popen()`
- `print()`
- `json.load()`

## 25. Day 22 completion checklist

- [ ] Understand subprocess module
- [ ] Execute Linux commands using run()
- [ ] Understand stdout and stderr
- [ ] Understand returncode
- [ ] Use capture_output=True
- [ ] Use text=True
- [ ] Use check=True
- [ ] Use timeout
- [ ] Understand Popen(), poll() and wait()
- [ ] Complete server information project
- [ ] Complete disk monitoring project
- [ ] Understand subprocess security

## 26. Day 23 preview

**Python CPU, Memory and Disk Monitoring Automation**

Tomorrow we will learn:

- `psutil` Python package.
- CPU monitoring.
- Memory monitoring.
- Disk monitoring.
- Process monitoring.
- Network monitoring.
- Server resource thresholds.
- Build a complete Python server monitoring script.
