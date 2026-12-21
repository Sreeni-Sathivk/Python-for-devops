# Day 26 – SSH Automation Using Python Paramiko

**Day:** 26 of 30  
**Level:** Beginner / Hands-on DevOps training  
**Environment:** Ubuntu 24.04  
**Workspace:** `~/python-devops/day26`

## 1. Today's learning objectives

By the end of this lesson, you will be able to:

1. Understand SSH and how remote server connections work.
2. Install and configure Paramiko on Ubuntu 24.04.
3. Connect to a remote Ubuntu server using Python.
4. Execute Linux commands on a remote server.
5. Capture standard output, errors and exit codes.
6. Upload and download files using SFTP.
7. Monitor multiple Linux servers using Python.
8. Use SSH automation safely in DevOps environments.

**Real-time DevOps scenario:** Your Python script runs on one Ubuntu machine and connects to your separate Ubuntu Tomcat 10.1 server to collect hostname, uptime, memory and disk information.

## 2. What is SSH?

SSH stands for **Secure Shell**. It is a network protocol used to securely connect to and manage remote Linux servers.

For example, suppose you have:

- Local machine: Ubuntu 24.04
- Remote machine: Ubuntu server running Tomcat 10.1
- SSH port: 22

From your local terminal, connect using:

```bash
ssh username@REMOTE_SERVER_IP
```

Example using a placeholder:

```bash
ssh ubuntu@TOMCAT_SERVER_IP
```

Replace `TOMCAT_SERVER_IP` with your actual server IP address.

### How SSH works

1. SSH client sends a connection request.
2. SSH server listens on port 22 by default.
3. Server presents its host identity.
4. Client verifies the server's host key.
5. User authenticates using a password or SSH key.
6. Secure encrypted communication is established.
7. User can execute remote commands.

### Important SSH components

| Component | Purpose |
|---|---|
| SSH client | Connects to remote server |
| SSH server | Accepts SSH connections |
| Port 22 | Default SSH port |
| Public key | Installed on remote server |
| Private key | Kept securely on client |
| `known_hosts` | Stores trusted server host keys |

## 3. What is Paramiko?

**Paramiko** is a Python library that implements the SSHv2 protocol.

It allows Python programs to connect to remote Linux servers, execute commands and transfer files.

Without Paramiko, you might manually connect:

```bash
ssh ubuntu@TOMCAT_SERVER_IP
```

With Paramiko, Python can automate the connection:

```python
import paramiko

client = paramiko.SSHClient()
```

### Paramiko use cases in DevOps

- Remote Linux server monitoring.
- Restarting authorized application services.
- Collecting server information.
- Checking disk and memory usage.
- Uploading deployment packages.
- Downloading application logs.
- Managing multiple servers.

## 4. Prepare Ubuntu 24.04 environment

Create the Day 26 workspace:

```bash
mkdir -p ~/python-devops/day26
cd ~/python-devops/day26
```

Check Python:

```bash
python3 --version
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install Paramiko:

```bash
python -m pip install paramiko
```

Verify installation:

```bash
python -c "import paramiko; print(paramiko.__version__)"
```

**Expected output:** a Paramiko version number.

## 5. Prepare your remote Ubuntu server

These commands must be executed on the **remote Ubuntu server**, not necessarily on your local machine.

Install the SSH server:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Start SSH:

```bash
sudo systemctl enable --now ssh
```

Check SSH status:

```bash
sudo systemctl status ssh
```

Check whether port 22 is listening:

```bash
sudo ss -tlnp | grep ':22'
```

**Expected output:** an SSH process listening on port 22.

If UFW is enabled, allow SSH:

```bash
sudo ufw allow OpenSSH
sudo ufw status
```

Your network or cloud firewall must also allow TCP port 22 from your authorized client.

## 6. Configure SSH key authentication

SSH key authentication is recommended for automation.

### Step 1: Generate an SSH key on your client

Run this on your local Ubuntu machine:

```bash
ssh-keygen -t ed25519 -C "python-devops-day26"
```

Press Enter to accept the default key location, and optionally set a passphrase.

You should get:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

- `id_ed25519` – private key. Never share it.
- `id_ed25519.pub` – public key. This can be installed on your remote server.

### Step 2: Copy the public key to the remote server

```bash
ssh-copy-id ubuntu@TOMCAT_SERVER_IP
```

Use your actual remote username and IP.

### Step 3: Test SSH connection

```bash
ssh ubuntu@TOMCAT_SERVER_IP
```

If the key is configured correctly, you should be able to authenticate without entering the account password (unless your key has a passphrase that needs unlocking).

### Step 4: Understand host-key verification

SSH must verify that the server is the intended server, not an impostor.

First connect using the normal SSH client and verify the host fingerprint with your server administrator or through another trusted channel.

You can inspect the fingerprint on the remote server with:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

You may collect the host key from your client:

```bash
ssh-keyscan -H TOMCAT_SERVER_IP
```

**Important:** `ssh-keyscan` does not verify the identity of the server. Compare its fingerprint with the independently verified fingerprint before trusting it or adding it to `~/.ssh/known_hosts`.

Paramiko will use trusted system host keys and reject unknown host keys in our examples.

## 7. Paramiko important classes and methods

| Class / Method | Purpose |
|---|---|
| `paramiko.SSHClient()` | Creates SSH client |
| `load_system_host_keys()` | Loads trusted host keys |
| `RejectPolicy()` | Rejects unknown host keys |
| `connect()` | Connects to remote server |
| `exec_command()` | Executes remote command |
| `open_sftp()` | Opens SFTP session |
| `close()` | Closes connection |
| `stdin` | Input stream to remote command |
| `stdout` | Normal command output |
| `stderr` | Error output |
| `recv_exit_status()` | Retrieves command exit status |

## 8. Practical 1 – Connect to remote server using Python

Create a file:

```bash
nano ssh_connect.py
```

Add the following code:

```python
import paramiko

HOST = "TOMCAT_SERVER_IP"
USERNAME = "ubuntu"
KEY_FILE = "/home/ubuntu/.ssh/id_ed25519"

client = paramiko.SSHClient()

# Load trusted SSH host keys
client.load_system_host_keys()

# Reject unknown host keys
client.set_missing_host_key_policy(paramiko.RejectPolicy())

try:
    client.connect(
        hostname=HOST,
        username=USERNAME,
        key_filename=KEY_FILE,
        timeout=10,
        banner_timeout=10,
        auth_timeout=10,
        look_for_keys=False,
        allow_agent=False
    )

    print("SSH connection successful")

    stdin, stdout, stderr = client.exec_command("hostname")

    output = stdout.read().decode(
        "utf-8",
        errors="replace"
    )
    error = stderr.read().decode(
        "utf-8",
        errors="replace"
    )
    exit_code = stdout.channel.recv_exit_status()

    print("Hostname:", output.strip())

    if error:
        print("Error:", error.strip())

    print("Exit code:", exit_code)

except paramiko.AuthenticationException:
    print("Authentication failed. Check username and SSH key.")
except paramiko.SSHException as exc:
    print(f"SSH error: {exc}")
except OSError as exc:
    print(f"Connection or file error: {exc}")
finally:
    client.close()
```

**Important:** Replace the host, username and key path with your actual values. The example key path is illustrative; your Linux username and home directory may differ.

Run:

```bash
python ssh_connect.py
```

**Expected output (example):**

```text
SSH connection successful
Hostname: tomcat-server
Exit code: 0
```

### Line-by-line explanation

- `import paramiko`: imports the SSH library.
- `SSHClient()`: creates an SSH client object.
- `load_system_host_keys()`: loads trusted host identities.
- `RejectPolicy()`: prevents connecting to an unknown host.
- `connect()`: establishes the SSH connection.
- `exec_command()`: executes a command remotely.
- `stdout.read()`: reads normal command output.
- `stderr.read()`: reads error output.
- `recv_exit_status()`: retrieves the command exit code.
- `close()`: releases the SSH connection.

For these small commands, reading the output streams before retrieving the exit code is suitable. For large or unlimited output, stream data in chunks to avoid filling SSH channel buffers.

## 9. Practical 2 – Execute multiple Linux commands remotely

Now we will execute five commands on the remote server.

Create:

```bash
nano remote_commands.py
```

Code:

```python
import paramiko

HOST = "TOMCAT_SERVER_IP"
USERNAME = "ubuntu"
KEY_FILE = "/home/ubuntu/.ssh/id_ed25519"

commands = [
    "hostname",
    "uptime",
    "free -h",
    "df -h /",
    "whoami"
]

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.RejectPolicy())

try:
    client.connect(
        hostname=HOST,
        username=USERNAME,
        key_filename=KEY_FILE,
        timeout=10,
        look_for_keys=False,
        allow_agent=False
    )

    for command in commands:
        print("\nExecuting:", command)

        stdin, stdout, stderr = client.exec_command(
            command,
            timeout=15
        )

        output = stdout.read().decode(
            "utf-8",
            errors="replace"
        )
        error = stderr.read().decode(
            "utf-8",
            errors="replace"
        )
        exit_code = stdout.channel.recv_exit_status()

        print("Output:")
        print(output.strip() or "(no output)")

        if error:
            print("Error:")
            print(error.strip())

        print("Exit code:", exit_code)

except paramiko.AuthenticationException:
    print("Authentication failed.")
except (paramiko.SSHException, OSError) as exc:
    print(f"SSH or connection error: {exc}")
finally:
    client.close()
```

Run:

```bash
python remote_commands.py
```

### Understand each Linux command

| Command | Information |
|---|---|
| `hostname` | Server hostname |
| `uptime` | Uptime and load average |
| `free -h` | Memory usage |
| `df -h /` | Root disk usage |
| `whoami` | Connected username |

**Real-time DevOps scenario:** A NOC engineer can use this script to collect basic server health information without manually logging into every server.

## 10. Practical 3 – Create a reusable remote command function

In real automation projects, avoid repeating SSH connection logic for every command.

Create:

```bash
nano remote_server_info.py
```

Code:

```python
import paramiko


def connect_server(host, username, key_file):
    client = paramiko.SSHClient()
    client.load_system_host_keys()
    client.set_missing_host_key_policy(
        paramiko.RejectPolicy()
    )

    client.connect(
        hostname=host,
        username=username,
        key_filename=key_file,
        timeout=10,
        look_for_keys=False,
        allow_agent=False
    )

    return client


def execute_command(client, command):
    stdin, stdout, stderr = client.exec_command(
        command,
        timeout=15
    )

    output = stdout.read().decode(
        "utf-8",
        errors="replace"
    )
    error = stderr.read().decode(
        "utf-8",
        errors="replace"
    )
    exit_code = stdout.channel.recv_exit_status()

    return {
        "command": command,
        "output": output.strip(),
        "error": error.strip(),
        "exit_code": exit_code
    }


if __name__ == "__main__":
    HOST = "TOMCAT_SERVER_IP"
    USERNAME = "ubuntu"
    KEY_FILE = "/home/ubuntu/.ssh/id_ed25519"

    client = None

    try:
        client = connect_server(HOST, USERNAME, KEY_FILE)

        for command in ["hostname", "uptime", "free -h", "df -h /"]:
            result = execute_command(client, command)
            print(f"\nCommand: {result['command']}")
            print(f"Output: {result['output']}")
            print(f"Error: {result['error']}")
            print(f"Exit code: {result['exit_code']}")

    except (paramiko.SSHException, OSError) as exc:
        print(f"Unable to connect or execute command: {exc}")
    finally:
        if client is not None:
            client.close()
```

Run:

```bash
python remote_server_info.py
```

### Why create functions?

Functions make the code:

- Reusable.
- Easier to maintain.
- Easier to troubleshoot.
- Easier to extend for multiple servers.

## 11. Practical 4 – SFTP file upload and download

**SFTP** means **SSH File Transfer Protocol**.

It allows secure file transfers through SSH.

### Important SFTP methods

| Method | Purpose |
|---|---|
| `open_sftp()` | Opens SFTP session |
| `put()` | Uploads local file |
| `get()` | Downloads remote file |
| `listdir()` | Lists remote directory |
| `stat()` | Gets remote file information |
| `close()` | Closes SFTP session |

### Step 1: Create a local file

```bash
echo "Python DevOps Day 26 SFTP test" > deployment.txt
```

### Step 2: Create the Python script

```bash
nano sftp_transfer.py
```

Code:

```python
import paramiko

HOST = "TOMCAT_SERVER_IP"
USERNAME = "ubuntu"
KEY_FILE = "/home/ubuntu/.ssh/id_ed25519"

LOCAL_FILE = "deployment.txt"
REMOTE_FILE = "/tmp/deployment.txt"
DOWNLOAD_FILE = "downloaded_deployment.txt"

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.RejectPolicy())

sftp = None

try:
    client.connect(
        hostname=HOST,
        username=USERNAME,
        key_filename=KEY_FILE,
        timeout=10,
        look_for_keys=False,
        allow_agent=False
    )

    sftp = client.open_sftp()

    # Upload file
    sftp.put(LOCAL_FILE, REMOTE_FILE)
    print("File uploaded successfully")

    # Download file
    sftp.get(REMOTE_FILE, DOWNLOAD_FILE)
    print("File downloaded successfully")

except (paramiko.SSHException, OSError) as exc:
    print(f"SFTP or connection error: {exc}")
finally:
    if sftp is not None:
        sftp.close()
    client.close()
```

Run:

```bash
python sftp_transfer.py
```

Verify local files:

```bash
ls -l
cat downloaded_deployment.txt
```

Verify the remote file:

```bash
ssh ubuntu@TOMCAT_SERVER_IP "ls -l /tmp/deployment.txt"
```

**Note:** This example transfers a harmless test file into `/tmp` on a server you administer. For production deployments, use an approved deployment directory and appropriate permissions.

## 12. Practical 5 – Password authentication (alternative)

SSH key authentication is preferred. If your remote server explicitly permits password authentication, Paramiko can use a password too.

Do not hardcode passwords in Python scripts or Git repositories.

Create:

```bash
nano ssh_password.py
```

Code:

```python
import paramiko
from getpass import getpass

HOST = "TOMCAT_SERVER_IP"
USERNAME = "ubuntu"

password = getpass("Enter SSH password: ")

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.RejectPolicy())

try:
    client.connect(
        hostname=HOST,
        username=USERNAME,
        password=password,
        timeout=10,
        banner_timeout=10,
        auth_timeout=10,
        look_for_keys=False,
        allow_agent=False
    )

    stdin, stdout, stderr = client.exec_command("hostname")

    output = stdout.read().decode(
        "utf-8",
        errors="replace"
    )
    error = stderr.read().decode(
        "utf-8",
        errors="replace"
    )
    exit_code = stdout.channel.recv_exit_status()

    print("Hostname:", output.strip())

    if error:
        print("Error:", error.strip())

    print("Exit code:", exit_code)

except paramiko.AuthenticationException:
    print("Authentication failed.")
except (paramiko.SSHException, OSError) as exc:
    print(f"SSH or connection error: {exc}")
finally:
    client.close()
```

Run:

```bash
python ssh_password.py
```

`getpass()` hides password input while typing. The server must permit password-based SSH authentication for this method to work.

## 13. Practical 6 – Monitor multiple Linux servers

This is an important DevOps automation use case.

Imagine you have three servers:

| Server | Role |
|---|---|
| Server 1 | Application |
| Server 2 | Database |
| Server 3 | Jenkins |

Create:

```bash
nano multi_server_monitor.py
```

Code:

```python
import paramiko

servers = [
    {
        "name": "Application",
        "host": "APP_SERVER_IP",
        "username": "ubuntu",
        "key": "/home/ubuntu/.ssh/id_ed25519"
    },
    {
        "name": "Database",
        "host": "DB_SERVER_IP",
        "username": "ubuntu",
        "key": "/home/ubuntu/.ssh/id_ed25519"
    },
    {
        "name": "Jenkins",
        "host": "JENKINS_SERVER_IP",
        "username": "ubuntu",
        "key": "/home/ubuntu/.ssh/id_ed25519"
    }
]


def check_server(server):
    client = paramiko.SSHClient()
    client.load_system_host_keys()
    client.set_missing_host_key_policy(
        paramiko.RejectPolicy()
    )

    try:
        client.connect(
            hostname=server["host"],
            username=server["username"],
            key_filename=server["key"],
            timeout=10,
            banner_timeout=10,
            auth_timeout=10,
            look_for_keys=False,
            allow_agent=False
        )

        commands = {
            "Hostname": "hostname",
            "Uptime": "uptime",
            "Memory": "free -h",
            "Disk": "df -h /"
        }

        print(f"\n===== {server['name']} =====")

        for label, command in commands.items():
            stdin, stdout, stderr = client.exec_command(
                command,
                timeout=15
            )

            output = stdout.read().decode(
                "utf-8",
                errors="replace"
            )
            error = stderr.read().decode(
                "utf-8",
                errors="replace"
            )
            exit_code = stdout.channel.recv_exit_status()

            print(f"\n{label}:")
            print(output.strip() or "(no output)")

            if error:
                print("Error:", error.strip())

            print("Exit code:", exit_code)

    except paramiko.AuthenticationException:
        print(f"{server['name']}: authentication failed")
    except (paramiko.SSHException, OSError) as exc:
        print(f"{server['name']}: SSH/connection error: {exc}")
    finally:
        client.close()


if __name__ == "__main__":
    for server in servers:
        check_server(server)
```

Run:

```bash
python multi_server_monitor.py
```

Replace each placeholder with the correct IP address.

### What does this project do?

1. Stores server connection information in a Python list.
2. Loops through each server.
3. Connects using SSH.
4. Executes Linux monitoring commands.
5. Collects output.
6. Reports connection or command errors.
7. Closes the connection before moving on.

**Production improvement:** Store server inventories in JSON or YAML, use a secrets manager or SSH agent, set per-server timeouts, and produce structured JSON monitoring reports. Never assume a failed SSH connection proves that the server itself is down; it may be a network, firewall or authentication issue.

## 14. Real-time DevOps project – Check Tomcat server remotely

Let's apply today's learning to your separate Tomcat 10.1 server.

Create:

```bash
nano tomcat_remote_check.py
```

Code:

```python
import paramiko

HOST = "TOMCAT_SERVER_IP"
USERNAME = "ubuntu"
KEY_FILE = "/home/ubuntu/.ssh/id_ed25519"

commands = {
    "Server Hostname": "hostname",
    "Tomcat Service": "systemctl is-active tomcat",
    "Server Uptime": "uptime",
    "Memory Usage": "free -h",
    "Disk Usage": "df -h /"
}

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.RejectPolicy())

try:
    client.connect(
        hostname=HOST,
        username=USERNAME,
        key_filename=KEY_FILE,
        timeout=10,
        look_for_keys=False,
        allow_agent=False
    )

    for label, command in commands.items():
        stdin, stdout, stderr = client.exec_command(
            command,
            timeout=15
        )

        output = stdout.read().decode(
            "utf-8",
            errors="replace"
        )
        error = stderr.read().decode(
            "utf-8",
            errors="replace"
        )
        exit_code = stdout.channel.recv_exit_status()

        print(f"\n{label}:")
        print(output.strip() or "(no output)")

        if error:
            print("Error:", error.strip())

        print("Exit code:", exit_code)

except paramiko.AuthenticationException:
    print("SSH authentication failed.")
except (paramiko.SSHException, OSError) as exc:
    print(f"SSH or connection error: {exc}")
finally:
    client.close()
```

**Important Tomcat note:** The service name may not be `tomcat`. It depends on how Tomcat was installed and configured. Check the actual service name on your remote server:

```bash
systemctl list-units --type=service | grep -i tomcat
```

Replace `tomcat` in the Python command with the correct service name.

This script only checks the service. It does not restart or modify Tomcat.

## 15. SSH automation security best practices

These are important for real DevOps environments.

1. Prefer SSH keys over passwords.
2. Never share or commit private keys.
3. Verify server host keys; do not blindly trust unknown hosts.
4. Avoid `AutoAddPolicy()` in production because it automatically trusts unknown host keys and can expose you to man-in-the-middle attacks.
5. Use a dedicated account with minimum required permissions.
6. Never hardcode passwords or tokens.
7. Set connection and command timeouts.
8. Handle authentication and network errors.
9. Close SSH and SFTP connections.
10. Run remote commands only on systems you own or are authorized to administer.

## 16. Common troubleshooting

| Error | Possible reason | What to check |
|---|---|---|
| `NoValidConnectionsError` | Port unreachable | SSH service, firewall, IP |
| `AuthenticationException` | Invalid credentials | Username, key, permissions |
| `BadHostKeyException` | Host key mismatch | Verify server identity |
| `SSHException` | SSH protocol issue | Server SSH logs/configuration |
| `TimeoutError` | Connection or command timeout | Network and server load |
| `FileNotFoundError` | Key file missing | Check key path |
| `Permission denied` | Account lacks permission | SSH key and remote file permissions |
| `Channel closed` | Remote command/session ended | Command and SSH server logs |

Useful Linux troubleshooting commands:

```bash
sudo systemctl status ssh
```

```bash
sudo journalctl -u ssh -n 50
```

```bash
sudo ss -tlnp | grep ':22'
```

```bash
ssh -v ubuntu@TOMCAT_SERVER_IP
```

## 17. Exercises with solutions

### Exercise 1

Write a Python program to connect to a remote server and execute:

```bash
hostname
```

**Solution:** Use `SSHClient()`, load trusted host keys, call `connect()`, then `exec_command("hostname")`.

### Exercise 2

Execute the following commands remotely:

```bash
uptime
free -h
df -h /
```

**Solution:** Store commands in a list and iterate through the list using a `for` loop.

### Exercise 3

Upload a file named `app.log` to `/tmp/app.log` on your remote server.

**Solution:**

```python
sftp = client.open_sftp()
sftp.put("app.log", "/tmp/app.log")
sftp.close()
```

### Exercise 4

What is the difference between `stdout` and `stderr`?

**Answer:**

- `stdout`: normal program output.
- `stderr`: diagnostic or error output.

### Exercise 5

Why should you use SSH key authentication?

**Answer:** It supports secure, non-interactive automation and avoids storing account passwords in scripts.

## 18. Interview questions and answers

**1. What is SSH?**  
SSH is a secure protocol used to connect to and manage remote systems.

**2. What is the default SSH port?**  
Port 22.

**3. What is Paramiko?**  
A Python library that implements SSHv2 functionality.

**4. How do you install Paramiko?**

```bash
python -m pip install paramiko
```

**5. How do you create an SSH client?**

```python
client = paramiko.SSHClient()
```

**6. What does `connect()` do?**  
It establishes an SSH connection to a remote server.

**7. What is `exec_command()`?**  
It executes a command on a connected remote server.

**8. What is SFTP?**  
A secure file-transfer protocol operating over SSH.

**9. How do you upload a file?**

```python
sftp.put("local.txt", "/tmp/remote.txt")
```

**10. How do you download a file?**

```python
sftp.get("/tmp/remote.txt", "local.txt")
```

**11. What is `stdout`?**  
The normal output stream of a remote command.

**12. What is `stderr`?**  
The error or diagnostic output stream.

**13. What is `recv_exit_status()`?**  
It retrieves the command's exit status.

**14. What does exit code 0 generally indicate?**  
Successful execution.

**15. What is `known_hosts`?**  
A file containing trusted SSH server host keys.

**16. Why should we verify host keys?**  
To ensure we connect to the intended server and reduce man-in-the-middle risk.

**17. What is the difference between public and private keys?**  
The public key is installed on the remote server; the private key stays securely on the client.

**18. Can Paramiko connect to multiple servers?**  
Yes. We can loop through a server inventory and create separate SSH connections.

**19. Why should we use a timeout?**  
To prevent automation from waiting indefinitely when a connection or command hangs.

**20. How is Paramiko useful in DevOps?**  
It automates remote server administration, monitoring, command execution and file transfers.

## 19. Knowledge check

### Day 26 quiz

**1. Which port does SSH use by default?**

- [ ] 21
- [ ] 22
- [ ] 80
- [ ] 443

**2. Which Python library is used for SSH automation?**

- [ ] Flask
- [ ] Paramiko
- [ ] Pandas
- [ ] NumPy

**3. Which method executes a remote Linux command?**

- [ ] `connect()`
- [ ] `open_sftp()`
- [ ] `exec_command()`
- [ ] `listdir()`

**4. Which SFTP method uploads a file?**

- [ ] `get()`
- [ ] `put()`
- [ ] `read()`
- [ ] `send()`

**5. What does `RejectPolicy` do?**

- [ ] Accepts every host key
- [ ] Rejects unknown host keys
- [ ] Disables SSH
- [ ] Changes the SSH port

## 20. Day 26 completion checklist

**Your practical progress: 0/10**

- [ ] Understand SSH architecture and port 22
- [ ] Install Paramiko in a virtual environment
- [ ] Prepare remote Ubuntu SSH server
- [ ] Configure and verify SSH key authentication
- [ ] Connect using Paramiko
- [ ] Execute remote Linux commands
- [ ] Capture stdout, stderr and exit status
- [ ] Upload and download files using SFTP
- [ ] Monitor multiple servers
- [ ] Understand SSH security and troubleshooting
