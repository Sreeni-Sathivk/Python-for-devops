# **Day 5 – Python Lists and List Methods**



30-Day Python for DevOps Engineer Course

Beginner level



Today we'll learn **Python Lists**, one of the most important data structures for DevOps automation.

In real DevOps work, you often need to manage:

- Multiple server names.
- AWS EC2 instance IDs.
- Docker containers.
- Kubernetes pods.
- Application log files.
- Deployment environments.
- Lists of failed and successful services.

Python lists help you store and manage these collections of information.

## **1. What is a list in Python?**

A list is a collection of multiple values stored in a single variable.

Example:

```python
server1 = "web01"
server2 = "web02"
server3 = "db01"
```

Instead of creating separate variables, use a list:

```python
servers = ["web01", "web02", "db01"]
print(servers)
```

Output:

```
['web01', 'web02', 'db01']
```

### **List characteristics**

1. Lists maintain insertion order.
2. Lists allow duplicate values.
3. Lists are mutable (you can change them).
4. Lists can contain different data types.
5. Lists support indexing and slicing.
6. Lists can contain other lists.

Example:

```python
details = ["web01", 22, 85.5, True]
print(details)
```

Output:

```
['web01', 22, 85.5, True]
```

Here, the list contains a string, integer, float, and Boolean.

## **2. Creating lists**

There are different ways to create lists.

### **Method 1: Using square brackets**

```python
servers = ["web01", "web02", "db01"]tools = ["Docker", "Jenkins", "Kubernetes"]
print(servers)
print(tools)
```

### **Method 2: Empty list**

```python
servers = []
print(servers)
```

Output:

```
[]
```

You can add values later.

### **Method 3: Using the list() constructor**

```python
tools = list(("Docker", "Jenkins", "Git"))
print(tools)
```

Output:

```
['Docker', 'Jenkins', 'Git']
```

### **Method 4: Creating a list from a string**

```python
name = "Python"letters = list(name)
print(letters)
```

Output:

```
['P', 'y', 't', 'h', 'o', 'n']
```

## **3. Accessing list elements using indexing**

Python list indexing starts from zero.

Consider:

```python
servers = ["web01", "web02", "db01", "app01"]
```

**List indexing**

**web01**

Index 0

**web02**

Index 1

**db01**

Index 2

**app01**

Index 3

Negative indexes: -4, -3, -2, -1 respectively.

Example:

```python
servers = ["web01", "web02", "db01", "app01"]
print(servers[0])
print(servers[1])
print(servers[2])
print(servers[3])
```

Output:

```
web01
web02
db01
app01
```

### **Negative indexing**

```python
servers = ["web01", "web02", "db01", "app01"]
print(servers[-1])
print(servers[-2])
```

Output:

```
app01
db01
```

**DevOps use case:** You may want to retrieve the latest server added to a server inventory using `servers[-1]`.

## **4. List slicing**

Slicing extracts a portion of a list.

Syntax:

```
list_name[start:end:step]
```

Example:

```python
servers = ["web01", "web02", "db01", "app01", "test01"]
print(servers[0:3])
print(servers[2:5])
print(servers[:3])
print(servers[2:])
print(servers[::-1])
```

Output:

```
['web01', 'web02', 'db01']
['db01', 'app01', 'test01']
['web01', 'web02', 'db01']
['db01', 'app01', 'test01']
['test01', 'app01', 'db01', 'web02', 'web01']
```

Remember: the ending index is excluded.

## **5. Updating list elements**

Lists are mutable, so you can change their values.

```python
servers = ["web01", "web02", "db01"]servers[1] = "app02"print(servers)
```

Output:

```
['web01', 'app02', 'db01']
```

Explanation:

- `servers[1]` accesses the second element.
- `=` replaces its old value.
- The original list is updated.

## **6. Adding elements to a list**

These are important list methods for DevOps automation.

### **A. append()**

Adds one element at the end of the list.

```python
servers = ["web01", "web02"]
servers.append("db01")
print(servers)
```

Output:

```
['web01', 'web02', 'db01']
```

### **B. insert()**

Adds an element at a specific position.

Syntax:

```
list.insert(index, value)
```

Example:

```python
servers = ["web01", "db01"]
servers.insert(1, "app01")
print(servers)
```

Output:

```
['web01', 'app01', 'db01']
```

### **C. extend()**

Adds multiple elements from another iterable to the end.

```python
servers = ["web01", "web02"]new_servers = ["db01", "app01"]
servers.extend(new_servers)
print(servers)
```

Output:

```
['web01', 'web02', 'db01', 'app01']
```

### **Difference between append() and extend()**

```python
servers = ["web01", "web02"]
servers.append(["db01", "app01"])
print(servers)
```

Output:

```
['web01', 'web02', ['db01', 'app01']]
```

Here, `append()` adds the entire list as one element.

Now try `extend()`:

```python
servers = ["web01", "web02"]
servers.extend(["db01", "app01"])
print(servers)
```

Output:

```
['web01', 'web02', 'db01', 'app01']
```

**Remember this difference**

**append()**

Adds one object

`["web01", ["db01", "app01"]]`

**extend()**

Adds individual elements

`["web01", "db01", "app01"]`

## **7. Removing elements from a list**

There are four important ways to remove elements.

### **A. remove()**

Removes a specific value.

```python
servers = ["web01", "web02", "db01"]
servers.remove("web02")
print(servers)
```

Output:

```
['web01', 'db01']
```

If the value doesn't exist, Python raises `ValueError`.

### **B. pop()**

Removes an element by index and returns the removed value.

```python
servers = ["web01", "web02", "db01"]removed_server = servers.pop(1)
print("Removed:", removed_server)
print("Remaining:", servers)
```

Output:

```
Removed: web02
Remaining: ['web01', 'db01']
```

If you don't provide an index, `pop()` removes the last element.

```python
servers = ["web01", "web02", "db01"]
servers.pop()
print(servers)
```

Output:

```
['web01', 'web02']
```

### **C. clear()**

Removes all elements from the list.

```python
servers = ["web01", "web02", "db01"]
servers.clear()
print(servers)
```

Output:

```
[]
```

### **D. del keyword**

Deletes an element or a range of elements.

```python
servers = ["web01", "web02", "db01", "app01"]
del servers[1]
print(servers)
```

Output:

```
['web01', 'db01', 'app01']
```

Delete a range:

```python
servers = ["web01", "web02", "db01", "app01"]
del servers[1:3]
print(servers)
```

Output:

```
['web01', 'app01']
```

### **Difference between remove(), pop(), clear(), and del**

| Operation         | What it does                               |
| ----------------- | ------------------------------------------ |
| `remove("web02")` | Removes a matching value                   |
| `pop(1)`          | Removes an element by index and returns it |
| `pop()`           | Removes the last element                   |
| `clear()`         | Empties the entire list                    |
| `del servers[1]`  | Deletes an element by index                |

## **8. Sorting list elements**

Sorting means arranging elements in order.

### **A. sort()**

Sorts the original list in ascending order by default.

```python
servers = ["web03", "web01", "web02"]
servers.sort()
print(servers)
```

Output:

```
['web01', 'web02', 'web03']
```

Descending order:

```python
servers = ["web03", "web01", "web02"]
servers.sort(reverse=True)
print(servers)
```

Output:

```
['web03', 'web02', 'web01']
```

### **B. sorted()**

`sorted()` returns a new sorted list without modifying the original.

```python
servers = ["web03", "web01", "web02"]new_servers = sorted(servers)
print("Original:", servers)
print("Sorted:", new_servers)
```

Output:

```
Original: ['web03', 'web01', 'web02']
Sorted: ['web01', 'web02', 'web03']
```

### **C. reverse()**

Reverses the current order of the list.

```python
servers = ["web01", "web02", "db01"]
servers.reverse()
print(servers)
```

Output:

```
['db01', 'web02', 'web01']
```

Important: `reverse()` does not sort. It simply reverses the existing order.

## **9. Searching and counting list elements**

### **A. index()**

Returns the position of a value.

```python
servers = ["web01", "web02", "db01"]
print(servers.index("db01"))
```

Output:

```
2
```

### **B. count()**

Counts how many times a value occurs.

```python
servers = ["web01", "web02", "web01", "db01"]
print(servers.count("web01"))
```

Output:

```
2
```

### **C. in and not in**

Checks whether an element exists in a list.

```python
servers = ["web01", "web02", "db01"]
print("web01" in servers)
print("app01" in servers)
print("app01" not in servers)
```

Output:

```
True
False
True
```

**DevOps example:** Before restarting a server, check whether its name exists in your inventory.

## **10. Copying lists**

Python provides two common ways to copy a list.

### **A. copy()**

```python
servers = ["web01", "web02", "db01"]backup_servers = servers.copy()
print(servers)
print(backup_servers)
```

### **B. Using list slicing**

```python
servers = ["web01", "web02", "db01"]backup_servers = servers[:]
print(backup_servers)
```

### **Important: Assignment is not the same as copying**

Consider:

```python
servers = ["web01", "web02"]backup_servers = servers
backup_servers.append("db01")
print(servers)
print(backup_servers)
```

Output:

```
['web01', 'web02', 'db01']
['web01', 'web02', 'db01']
```

Why? Both variables refer to the same list.

Correct approach:

```python
servers = ["web01", "web02"]backup_servers = servers.copy()
backup_servers.append("db01")
print("Original:", servers)
print("Copy:", backup_servers)
```

Output:

```
Original: ['web01', 'web02']
Copy: ['web01', 'web02', 'db01']
```

Note: `copy()` creates a shallow copy. If your list contains nested lists or dictionaries, changes to those inner objects can still be shared. We'll learn more about this later.

## **11. Other useful list operations**

| Operation      | Purpose                              |
| -------------- | ------------------------------------ |
| `len(servers)` | Number of elements                   |
| `min(numbers)` | Smallest value                       |
| `max(numbers)` | Largest value                        |
| `sum(numbers)` | Sum of numeric values                |
| `any(values)`  | True if at least one value is truthy |
| `all(values)`  | True if all values are truthy        |

Example:

```python
cpu_usage = [45, 70, 85, 92, 60]
print("Total servers:", len(cpu_usage))
print("Highest CPU:", max(cpu_usage))
print("Lowest CPU:", min(cpu_usage))
print("Average CPU:", sum(cpu_usage) / len(cpu_usage))
```

Output:

```
Total servers: 5
Highest CPU: 92
Lowest CPU: 45
Average CPU: 70.4
```

This is useful when analyzing monitoring data.

## **12. Iterating through a list using a for loop**

Iteration means accessing list elements one by one.

Example:

```python
servers = ["web01", "web02", "db01", "app01"]
for server in servers:
    print(server)
```

Output:

```
web01
web02
db01
app01
```

Explanation:

1. `servers` contains four server names.
2. `for server in servers` takes each element one by one.
3. `print(server)` displays the current element.

### **DevOps example: Print server inventory**

```python
servers = ["web01", "web02", "db01", "app01"]
for server in servers:
    print(f"Checking server: {server}")
```

Output:

```
Checking server: web01
Checking server: web02
Checking server: db01
Checking server: app01
```

This example prints the inventory. It does not actually connect to or check those servers.

### **Iterating with enumerate()**

`enumerate()` gives you both the index and the value.

```python
servers = ["web01", "web02", "db01"]
for index, server in enumerate(servers):
    print(f"{index}: {server}")
```

Output:

```
0: web01
1: web02
2: db01
```

To start numbering at 1:

```python
for index, server in enumerate(servers, start=1):
    print(f"{index}. {server}")
```

Output:

```
1. web01
2. web02
3. db01
```

## **13. Nested lists**

A nested list means a list inside another list.

Example:

```python
servers = [    ["web01", "production", "running"],    ["db01", "production", "stopped"],    ["app01", "testing", "running"]]
print(servers[0])
print(servers[0][0])
print(servers[1][2])
```

Output:

```
['web01', 'production', 'running']
web01
stopped
```

Explanation:

- `servers[0]` accesses the first inner list.
- `servers[0][0]` accesses the first value in that inner list.
- `servers[1][2]` accesses the status of the second server.

Nested lists are useful for learning structured data, although dictionaries are usually clearer for named fields. We'll study dictionaries on Day 6.

## **14. Ubuntu 24.04 practical – Create your Day 5 workspace**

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


