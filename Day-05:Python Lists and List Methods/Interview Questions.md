

# Day 5 – Python for DevOps: Practical Hands-on Training

## 14. Ubuntu Practical Setup – Python List Basics

### Step 1: Create the directory

Open your Ubuntu terminal.

```bash
mkdir -p ~/python-devops/day5
cd ~/python-devops/day5
```

### Step 2: Create a list program

```bash
nano list_basics.py
```

Paste the following code:

```python
# Create server list
servers = ["web01", "web02", "db01"]

# Display complete list
print("Server Inventory:", servers)

# Access individual elements
print("First server:", servers[0])
print("Last server:", servers[-1])

# Add a server
servers.append("app01")

# Display updated list
print("Updated Inventory:", servers)

# Count servers
print("Total Servers:", len(servers))
```

Save using `Ctrl + O`, Enter, and `Ctrl + X`.

### Step 3: Execute the program

```bash
python3 list_basics.py
```

**Expected output:**

```text
Server Inventory: ['web01', 'web02', 'db01']
First server: web01
Last server: db01
Updated Inventory: ['web01', 'web02', 'db01', 'app01']
Total Servers: 4
```

### Step 4: Check your workspace

```bash
pwd
ls -l
```

You should see your `list_basics.py` file inside the Day 5 directory.

---

## 15. Real-time DevOps Project 1 – Server Inventory Management

<text>**Scenario:**</text>

You are a DevOps engineer managing multiple Linux servers. You need a Python script to add, remove, search, and display servers.

### Step 1: Create the script

```bash
nano server_inventory.py
```

### Step 2: Python code

```python
# Initial server inventory
servers = ["web01", "web02", "db01", "app01"]

# Display inventory
print("INITIAL SERVER INVENTORY")
print(servers)

# Add a new server
servers.append("monitor01")

# Remove a server
servers.remove("web02")

# Check if a server exists
if "db01" in servers:
    print("Database server exists")

# Display final inventory
print("\nFINAL SERVER INVENTORY")

for server in servers:
    print(server)

# Display total servers
print("\nTotal servers:", len(servers))
```

### Step 3: Execute

```bash
python3 server_inventory.py
```

### Expected output

```text
INITIAL SERVER INVENTORY
['web01', 'web02', 'db01', 'app01']
Database server exists

FINAL SERVER INVENTORY
web01
db01
app01
monitor01

Total servers: 4
```

### Explanation

| Code | Purpose |
|---|---|
| `servers = [...]` | Creates the inventory |
| `append()` | Adds a new server |
| `remove()` | Removes a server |
| `in` | Checks whether a server exists |
| `for server in servers` | Iterates through the inventory |
| `len(servers)` | Counts servers |

**Note:** This is an in-memory inventory. It doesn't modify cloud infrastructure or connect to servers.

---

## 16. Real-time DevOps Project 2 – Server Status Checker

**Scenario:**

You maintain a list of servers and their current statuses. You need to identify which servers are running and which are stopped.

### Step 1: Create the file

```bash
nano server_status.py
```

### Step 2: Python code

```python
servers = ["web01", "db01", "app01", "monitor01"]

statuses = ["running", "stopped", "running", "stopped"]

running_servers = []
stopped_servers = []

for index in range(len(servers)):

    server = servers[index]
    status = statuses[index]

    if status == "running":
        running_servers.append(server)

    else:
        stopped_servers.append(server)

print("RUNNING SERVERS")
print(running_servers)

print("\nSTOPPED SERVERS")
print(stopped_servers)

print("\nSUMMARY")
print("Running:", len(running_servers))
print("Stopped:", len(stopped_servers))
```

### Step 3: Execute

```bash
python3 server_status.py
```

### Expected output

```text
RUNNING SERVERS
['web01', 'app01']

STOPPED SERVERS
['db01', 'monitor01']

SUMMARY
Running: 2
Stopped: 2
```

### Understand the logic

1. `servers` stores server names.
2. `statuses` stores their corresponding statuses.
3. Both lists use the same index to associate a server with its status.
4. The `for` loop processes each position.
5. `if` checks whether the status is running.
6. `append()` adds the server to the appropriate list.

**Important:** This is simulated status data, not live server monitoring. In a future lesson, we'll learn to collect actual system information.

---

## 17. Real-time DevOps Project 3 – High CPU Server Detector

**Scenario:**

You have CPU usage readings from five servers. You want to identify servers with CPU usage above 80%.

### Step 1: Create the script

```bash
nano cpu_monitor.py
```

### Step 2: Python code

```python
servers = ["web01", "web02", "db01", "app01", "monitor01"]

cpu_usage = [45, 92, 75, 88, 60]

high_cpu_servers = []

for index in range(len(servers)):

    server = servers[index]
    cpu = cpu_usage[index]

    print(f"{server}: CPU {cpu}%")

    if cpu > 80:
        high_cpu_servers.append(server)

print("\nHIGH CPU ALERT")

for server in high_cpu_servers:
    print(f"WARNING: {server} has high CPU usage")

print("\nTotal high CPU servers:", len(high_cpu_servers))
```

### Step 3: Execute

```bash
python3 cpu_monitor.py
```

### Expected output

```text
web01: CPU 45%
web02: CPU 92%
db01: CPU 75%
app01: CPU 88%
monitor01: CPU 60%

HIGH CPU ALERT
WARNING: web02 has high CPU usage
WARNING: app01 has high CPU usage

Total high CPU servers: 2
```

**Note:** This is a simulation using sample readings. Later, we'll use actual Linux system metrics to build a real monitoring script.

---

## 18. Important Python List Methods – Quick Revision

| Method / Function | Example | Purpose |
|---|---|---|
| `append()` | `servers.append("web03")` | Add one element |
| `insert()` | `servers.insert(1, "db01")` | Add at a position |
| `extend()` | `servers.extend(new_servers)` | Add multiple elements |
| `remove()` | `servers.remove("web01")` | Remove a value |
| `pop()` | `servers.pop()` | Remove and return an element |
| `clear()` | `servers.clear()` | Empty the list |
| `index()` | `servers.index("db01")` | Find position |
| `count()` | `servers.count("web01")` | Count occurrences |
| `sort()` | `servers.sort()` | Sort original list |
| `reverse()` | `servers.reverse()` | Reverse original list |
| `copy()` | `servers.copy()` | Create shallow copy |
| `len()` | `len(servers)` | Count elements |

---

## 19. Day 5 – Practical Exercises

Try these exercises on your Ubuntu machine.

### Exercise 1 – Create a DevOps Tools List

Create a list containing:

```python
tools = ["Linux", "Git", "Docker", "Jenkins", "Kubernetes"]
```

**Tasks:**

1. Print the complete list.
2. Print the first tool.
3. Print the last tool.
4. Add `Terraform`.
5. Remove `Git`.
6. Print the total number of tools.

### Exercise 2 – Server Inventory

Create:

```python
servers = ["web01", "web02", "db01", "app01"]
```

**Tasks:**

1. Add `monitor01`.
2. Insert `backup01` at index 2.
3. Remove `web02`.
4. Sort the list.
5. Print each server using a `for` loop.

### Exercise 3 – CPU Monitoring

Create:

```python
cpu_usage = [45, 90, 65, 85, 30, 95]
```

**Tasks:**

1. Find the highest CPU usage.
2. Find the lowest CPU usage.
3. Calculate the average.
4. Find all CPU values greater than 80.
5. Count how many servers have high CPU usage.

### Exercise 4 – Running and Stopped Services

Create:

```python
services = ["nginx", "docker", "jenkins", "mysql"]

statuses = ["running", "stopped", "running", "stopped"]
```

**Tasks:**

1. Print running services.
2. Print stopped services.
3. Count the running services.
4. Display a final service report.

### Exercise 5 – List Copy

Create:

```python
servers = ["web01", "web02", "db01"]
```

**Tasks:**

1. Create a copy using `copy()`.
2. Add `app01` to the copied list.
3. Print both lists.
4. Explain why the original list did not change.

---

## 20. Day 5 – Completion Checklist

- [ ] Understand Python list creation.
- [ ] Practice positive and negative indexing.
- [ ] Understand list modification.
- [ ] Practice append(), insert() and extend().
- [ ] Practice remove(), pop() and clear().
- [ ] Understand loops and conditional statements.
- [ ] Complete server inventory management.
- [ ] Complete server status checker.
- [ ] Complete CPU monitoring project.
- [ ] Complete all five exercises.
- [ ] Practice Python list interview questions.

**Day 5 Goal:** Become comfortable with Python lists and use them in practical DevOps automation scenarios.

