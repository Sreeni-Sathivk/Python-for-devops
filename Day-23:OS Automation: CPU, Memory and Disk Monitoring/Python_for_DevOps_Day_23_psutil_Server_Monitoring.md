# Day 23 – Python for DevOps Engineer

## CPU, Memory, Disk, Process and Network Monitoring using Python

**Day:** 23 of 30  
**Level:** Hands-on practical  
**Course:** Python for DevOps Engineers  
**Environment:** Ubuntu 24.04  
**Workspace:** `~/python-devops/day23`

Welcome to Day 23!

Today, you will learn how to use Python to monitor the health and performance of an Ubuntu 24.04 server using the `psutil` Python library.

In real-time DevOps environments, engineers monitor CPU, RAM, disk, network traffic and running processes to identify performance problems before they affect applications.

## 1. Today's learning objectives

By the end of this lesson, you will understand:

1. What is `psutil`?
2. How to monitor CPU utilization.
3. How to monitor RAM and swap memory.
4. How to monitor disk utilization.
5. How to monitor running processes.
6. How to monitor network traffic.
7. How to configure resource thresholds.
8. How to create a complete Python server-monitoring project.

## 2. What is psutil?

`psutil` stands for **Process and System Utilities**.

It is a Python third-party library used to retrieve system information and monitor processes.

Using psutil, we can monitor:

- CPU usage
- Memory usage
- Disk usage
- Disk read/write statistics
- Network upload/download statistics
- Running processes
- Process IDs
- System boot time

**Real-time DevOps example:**

Imagine you are working as a DevOps Engineer. Your production server is experiencing slow performance.

You can use Python to identify:

- Is CPU utilization above 90%?
- Is RAM almost full?
- Is disk utilization above 85%?
- Which process is consuming more memory?
- Is network traffic increasing?

## 3. Prepare Ubuntu 24.04 environment

Open your Ubuntu terminal.

### Step 1: Create Day 23 directory

```bash
mkdir -p ~/python-devops/day23
cd ~/python-devops/day23
```

### Step 2: Create a virtual environment

```bash
python3 -m venv .venv
```

If the venv module is missing:

```bash
sudo apt update
sudo apt install python3-venv -y
```

### Step 3: Activate virtual environment

```bash
source .venv/bin/activate
```

Your terminal should show something similar to:

```text
(.venv) user@ubuntu:~/python-devops/day23$
```

### Step 4: Install psutil

```bash
python -m pip install --upgrade pip
python -m pip install psutil
```

### Step 5: Verify installation

```bash
python -c "import psutil; print(psutil.__version__)"
```

Expected output: a psutil version number.

## 4. CPU monitoring using Python

CPU stands for Central Processing Unit.

CPU utilization tells us how much processing capacity is being used.

For example:

| CPU usage | Meaning |
|---|---|
| 10% | Low utilization |
| 40% | Moderate utilization |
| 75% | High utilization |
| 95% | Very high utilization |

These are illustrative monitoring thresholds, not universal performance standards.

### Important CPU functions

| Function | Purpose |
|---|---|
| `psutil.cpu_percent()` | CPU utilization percentage |
| `psutil.cpu_count()` | Number of logical CPUs |
| `psutil.cpu_freq()` | CPU frequency information |
| `psutil.getloadavg()` | System load averages on supported systems |

### Practical 1: Check CPU utilization

Create a file:

```bash
nano cpu_monitor.py
```

Enter this code:

```python
import psutil

cpu_usage = psutil.cpu_percent(interval=1)

print("CPU Usage:", cpu_usage, "%")

if cpu_usage >= 90:
    print("CRITICAL: CPU utilization is very high")
elif cpu_usage >= 75:
    print("WARNING: CPU utilization is high")
else:
    print("OK: CPU utilization is normal")
```

Save and execute:

```bash
python cpu_monitor.py
```

**Line-by-line explanation**

- `import psutil`: imports the monitoring library.
- `cpu_percent(interval=1)`: measures CPU utilization over one second.
- `if`: checks the critical threshold.
- `elif`: checks the warning threshold.
- `else`: displays the normal status.

### Practical 2: Check CPU count

Create:

```bash
nano cpu_count.py
```

```python
import psutil

cpu_count = psutil.cpu_count()

print("Total logical CPUs:", cpu_count)
```

Run:

```bash
python cpu_count.py
```

Possible output:

```text
Total logical CPUs: 4
```

The result depends on your Ubuntu machine or VM configuration.

### Practical 3: Continuous CPU monitoring

Create:

```bash
nano continuous_cpu.py
```

```python
import psutil
import time

while True:
    cpu = psutil.cpu_percent(interval=1)

    print(f"Current CPU Usage: {cpu}%")

    if cpu >= 90:
        print("CRITICAL: High CPU")
    elif cpu >= 75:
        print("WARNING: CPU is high")
    else:
        print("CPU is normal")

    print("-------------------------")
    time.sleep(2)
```

Run:

```bash
python continuous_cpu.py
```

Stop the monitoring with `CTRL + C`.

## 5. Memory monitoring using Python

Memory is also called RAM (Random Access Memory).

Memory utilization tells us how much RAM is currently being used.

For example:

- Total RAM: 16 GB
- Used RAM: 12 GB
- Available RAM: 4 GB

### Important memory functions

| Function | Purpose |
|---|---|
| `psutil.virtual_memory()` | RAM information |
| `psutil.swap_memory()` | Swap memory information |

### Practical 4: Check RAM utilization

Create:

```bash
nano memory_monitor.py
```

```python
import psutil

memory = psutil.virtual_memory()

print("Total RAM:", round(memory.total / (1024 ** 3), 2), "GB")
print("Used RAM:", round(memory.used / (1024 ** 3), 2), "GB")
print("Available RAM:", round(memory.available / (1024 ** 3), 2), "GB")
print("Memory Usage:", memory.percent, "%")
```

Run:

```bash
python memory_monitor.py
```

Possible output:

```text
Total RAM: 7.65 GB
Used RAM: 3.25 GB
Available RAM: 4.10 GB
Memory Usage: 42.5 %
```

Your actual values will be different.

**Important concepts**

- `memory.total`: total physical RAM.
- `memory.used`: memory currently used, according to the operating system's accounting.
- `memory.available`: estimated memory available without swapping.
- `memory.percent`: memory utilization percentage.

### Practical 5: Memory alert system

Create:

```bash
nano memory_alert.py
```

```python
import psutil

memory = psutil.virtual_memory()
usage = memory.percent

print("Memory Usage:", usage, "%")

if usage >= 90:
    print("CRITICAL: RAM usage is very high")
elif usage >= 80:
    print("WARNING: RAM usage is high")
else:
    print("OK: RAM usage is normal")
```

Run:

```bash
python memory_alert.py
```

### Practical 6: Check swap memory

Create:

```bash
nano swap_monitor.py
```

```python
import psutil

swap = psutil.swap_memory()

print("Total Swap:", round(swap.total / (1024 ** 3), 2), "GB")
print("Used Swap:", round(swap.used / (1024 ** 3), 2), "GB")
print("Free Swap:", round(swap.free / (1024 ** 3), 2), "GB")
print("Swap Usage:", swap.percent, "%")
```

Run:

```bash
python swap_monitor.py
```

Swap memory uses disk space to support memory management when RAM is under pressure. High swap usage can indicate memory pressure, but should be investigated alongside RAM and application performance.

## 6. Disk monitoring using Python

Disk monitoring is important because applications may fail when a filesystem runs out of space.

For example:

| Disk usage | Status |
|---|---|
| 40% | Normal |
| 70% | Normal |
| 85% | Warning |
| 95% | Critical |

These are sample thresholds.

### Important disk functions

| Function | Purpose |
|---|---|
| `psutil.disk_usage("/")` | Root filesystem usage |
| `psutil.disk_partitions()` | Lists mounted partitions |
| `psutil.disk_io_counters()` | Disk read/write statistics |

### Practical 7: Check disk utilization

Create:

```bash
nano disk_monitor.py
```

```python
import psutil

disk = psutil.disk_usage("/")

print("Total Disk:", round(disk.total / (1024 ** 3), 2), "GB")
print("Used Disk:", round(disk.used / (1024 ** 3), 2), "GB")
print("Free Disk:", round(disk.free / (1024 ** 3), 2), "GB")
print("Disk Usage:", disk.percent, "%")

if disk.percent >= 90:
    print("CRITICAL: Disk usage is high")
elif disk.percent >= 80:
    print("WARNING: Disk usage is high")
else:
    print("OK: Disk usage is normal")
```

Run:

```bash
python disk_monitor.py
```

### Practical 8: Check mounted partitions

Create:

```bash
nano disk_partitions.py
```

```python
import psutil

partitions = psutil.disk_partitions()

for partition in partitions:
    print("Device:", partition.device)
    print("Mount Point:", partition.mountpoint)
    print("Filesystem:", partition.fstype)
    print("----------------------")
```

Run:

```bash
python disk_partitions.py
```

### Practical 9: Check disk read/write statistics

Create:

```bash
nano disk_io.py
```

```python
import psutil

disk_io = psutil.disk_io_counters()

if disk_io is not None:
    print("Total Read:", disk_io.read_bytes, "bytes")
    print("Total Write:", disk_io.write_bytes, "bytes")
else:
    print("Disk I/O statistics unavailable")
```

Run:

```bash
python disk_io.py
```

These are cumulative counters since boot, not instantaneous disk throughput.

## 7. Process monitoring using Python

A process is a running instance of a program.

Examples:

- Python
- Java
- Jenkins
- Docker
- Nginx
- Apache Tomcat
- MySQL

In DevOps, we often need to identify which process is consuming CPU or memory.

### Important process functions

| Function | Purpose |
|---|---|
| `psutil.pids()` | List process IDs |
| `psutil.process_iter()` | Iterate over running processes |
| `psutil.Process(pid)` | Access a specific process |
| `process.name()` | Get process name |
| `process.cpu_percent()` | Get process CPU percentage |
| `process.memory_percent()` | Get process memory percentage |
| `process.status()` | Get process status |

### Practical 10: List running processes

Create:

```bash
nano process_monitor.py
```

```python
import psutil

for process in psutil.process_iter(
    ["pid", "name", "username", "status"]
):
    try:
        print("PID:", process.info["pid"])
        print("Name:", process.info["name"])
        print("User:", process.info["username"])
        print("Status:", process.info["status"])
        print("----------------------")

    except (psutil.NoSuchProcess, psutil.AccessDenied):
        continue
```

Run:

```bash
python process_monitor.py
```

Some processes may not expose all information to your current user.

### Practical 11: Find high-memory processes

Create:

```bash
nano high_memory_process.py
```

```python
import psutil

for process in psutil.process_iter(
    ["pid", "name", "memory_percent"]
):
    try:
        memory_usage = process.info["memory_percent"]

        if memory_usage is not None and memory_usage >= 5:
            print("PID:", process.info["pid"])
            print("Process:", process.info["name"])
            print("Memory Usage:", round(memory_usage, 2), "%")
            print("----------------------")

    except (
        psutil.NoSuchProcess,
        psutil.AccessDenied,
        psutil.ZombieProcess
    ):
        continue
```

Run:

```bash
python high_memory_process.py
```

This is a read-only process monitoring example. It does not terminate or modify processes.

## 8. Network monitoring using Python

Network monitoring helps us understand incoming and outgoing traffic.

Examples:

- Data received from the network.
- Data transmitted to the network.
- Network interface information.
- Network connection information.

### Important network functions

| Function | Purpose |
|---|---|
| `psutil.net_io_counters()` | Network traffic counters |
| `psutil.net_if_addrs()` | Network interface addresses |
| `psutil.net_connections()` | Active network connections |

### Practical 12: Check network traffic

Create:

```bash
nano network_monitor.py
```

```python
import psutil

network = psutil.net_io_counters()

print("Bytes Sent:", network.bytes_sent)
print("Bytes Received:", network.bytes_recv)
print("Packets Sent:", network.packets_sent)
print("Packets Received:", network.packets_recv)
```

Run:

```bash
python network_monitor.py
```

These counters are cumulative since boot.

### Practical 13: Check network interfaces

Create:

```bash
nano network_interfaces.py
```

```python
import psutil

interfaces = psutil.net_if_addrs()

for interface, addresses in interfaces.items():
    print("Interface:", interface)

    for address in addresses:
        print("Address:", address.address)
        print("Family:", address.family)

    print("----------------------")
```

Run:

```bash
python network_interfaces.py
```

### Practical 14: Calculate network traffic per second

Create:

```bash
nano network_speed.py
```

```python
import psutil
import time

previous = psutil.net_io_counters()

print("Monitoring network traffic...")
time.sleep(2)

current = psutil.net_io_counters()

sent = current.bytes_sent - previous.bytes_sent
received = current.bytes_recv - previous.bytes_recv

print("Upload:", round(sent / 2 / 1024, 2), "KB/s")
print("Download:", round(received / 2 / 1024, 2), "KB/s")
```

Run:

```bash
python network_speed.py
```

This calculates approximate total host network throughput over the two-second interval. It is not a per-interface measurement.

## 9. Complete real-time DevOps project – Server Monitoring System

**Main practical project**

Now let's combine the concepts.

We will create a Python program that monitors:

- CPU utilization
- RAM utilization
- Root disk utilization
- Network upload/download counters
- Running process count
- Resource alerts

This project monitors your **local Ubuntu 24.04 machine**. It does not monitor remote production servers.

### Step 1: Create project directory

```bash
mkdir -p ~/python-devops/day23/server_monitor
cd ~/python-devops/day23/server_monitor
```

### Step 2: Create Python script

```bash
nano server_monitor.py
```

Enter the supplied code:

```python
import psutil
import time
from datetime import datetime

CPU_WARNING = 75
CPU_CRITICAL = 90

MEMORY_WARNING = 80
MEMORY_CRITICAL = 90

DISK_WARNING = 80
DISK_CRITICAL = 90


def check_cpu():
    cpu = psutil.cpu_percent(interval=1)

    print(f"CPU Usage: {cpu}%")

    if cpu >= CPU_CRITICAL:
        print("CRITICAL: CPU usage is very high")
    elif cpu >= CPU_WARNING:
        print("WARNING: CPU usage is high")
    else:
        print("OK: CPU usage is normal")


def check_memory():
```

**Source limitation:** The supplied lesson ends immediately after `def check_memory():`. The remaining project implementation is not included, so the complete server-monitoring script cannot be reconstructed from the supplied source alone.

### Step 3: Execute the project

The source provides this command:

```bash
python server_monitor.py
```

However, the supplied code is incomplete and does not yet contain the full monitoring implementation or a call to run the monitoring functions. It will not produce the complete sample report until those missing parts are added.

Possible output shown in the lesson:

```text
================================
UBUNTU SERVER HEALTH REPORT
Time: 2026-12-21 15:10:00
================================
CPU Usage: 12.5%
OK: CPU usage is normal

Memory Usage: 45.2%
OK: Memory usage is normal

Disk Usage: 38.4%
OK: Disk usage is normal

Network Sent: 1523456 bytes
Network Received: 7654321 bytes

Running Processes: 185
================================
```

Your values will vary.

Stop the project with `CTRL + C`.

### Step 4: Understand the project architecture

```text
Ubuntu 24.04 Server
(Local machine being monitored)
          |
          v
     Python + psutil
          |
          v
  Collects system performance
        information
          |
   +------+------+------+
   |      |      |      |
  CPU  Memory   Disk  Network
          |
          v
 Health Report and Alerts
     OK / WARNING / CRITICAL
```

## 10. Important troubleshooting concepts

| Error | Reason | Solution |
|---|---|---|
| `ModuleNotFoundError: No module named 'psutil'` | Package not installed in active environment | `python -m pip install psutil` |
| `AccessDenied` | Insufficient process permissions | Run with appropriate permissions only if necessary |
| `NoSuchProcess` | Process exited during inspection | Catch exception and continue |
| `ZombieProcess` | Process is in zombie state | Handle or skip the process |
| `PermissionError` | Insufficient file or system permissions | Check access permissions |

**Important CPU concept:** The first call to `psutil.cpu_percent(interval=None)` can return `0.0` because there is no previous sample to compare against. For beginner monitoring, use `psutil.cpu_percent(interval=1)`.

**Security note:** Avoid running the entire monitoring script with `sudo` unless required. Use the minimum privileges necessary.

## 11. DevOps real-time use cases

| Scenario | Python monitoring solution |
|---|---|
| CPU high on Ubuntu | `psutil.cpu_percent()` |
| RAM almost full | `psutil.virtual_memory()` |
| Disk full | `psutil.disk_usage("/")` |
| Java process consuming RAM | `psutil.process_iter()` |
| Jenkins process monitoring | Process inspection |
| Network traffic analysis | `psutil.net_io_counters()` |
| Server health report | Combine all monitoring functions |

## 12. Hands-on exercises

Try these exercises on Ubuntu.

### Exercise questions

1. Create a Python script to display CPU utilization.
2. Display total and available RAM in GB.
3. Display root filesystem utilization.
4. Display the total number of running process IDs.
5. Display network bytes sent and received.
