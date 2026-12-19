

# Day 7 – Python Conditional Statements for DevOps Engineers

**Day:** 7 of 30  
**Level:** Beginner  
**Topic:** Python Conditional Statements

Today we will learn how to make Python take decisions using conditions.

## Real-time DevOps Examples

- Check whether a server is running or stopped.
- Identify high CPU utilization.
- Check disk usage and generate warnings.
- Decide whether an application deployment should proceed.
- Generate alerts when a server is unhealthy.

---

## 1. What Are Conditional Statements?

Conditional statements allow Python to make decisions based on whether a condition is `True` or `False`.

**Real-time scenario:**

Suppose you are monitoring a server.

- If CPU usage is below 80%, the server is healthy.
- If CPU usage is above 80%, generate a warning.

Python can perform this decision automatically.

**Syntax:**

```python
if condition:
    statement
```

**Example:**

```python
cpu_usage = 90

if cpu_usage > 80:
    print("WARNING: High CPU usage")
```

**Output:**

```text
WARNING: High CPU usage
```

**Explanation:**

1. `cpu_usage = 90` – Stores CPU usage.
2. `if cpu_usage > 80:` – Checks whether CPU is greater than 80.
3. `print()` – Executes because the condition is True.

**Important:** Python uses indentation (usually four spaces) to identify which statements belong to an `if` block.

---

## 2. if Statement

The `if` statement executes code only when the condition is True.

**Example:**

```python
server_status = "running"

if server_status == "running":
    print("Server is running")
```

**Output:**

```text
Server is running
```

Change the value:

```python
server_status = "stopped"

if server_status == "running":
    print("Server is running")
```

**Output:** Nothing is displayed because the condition is False.

---

## 3. if-else Statement

Use `else` when you want Python to perform an alternative action if the condition is False.

**Syntax:**

```python
if condition:
    statement
else:
    statement
```

**Example:**

```python
server_status = "stopped"

if server_status == "running":
    print("Server is healthy")
else:
    print("Server is down")
```

**Output:**

```text
Server is down
```

**DevOps use case:** Checking whether a server is available.

---

## 4. if-elif-else Statement

Use `elif` when you have multiple conditions to check.

**Example: CPU Monitoring**

```python
cpu_usage = 85

if cpu_usage >= 90:
    print("CRITICAL: CPU usage is very high")

elif cpu_usage >= 80:
    print("WARNING: High CPU usage")

elif cpu_usage >= 60:
    print("NOTICE: CPU usage is increasing")

else:
    print("CPU usage is normal")
```

**Output:**

```text
WARNING: High CPU usage
```

**How Python evaluates it:**

1. Is CPU greater than or equal to 90? No.
2. Is CPU greater than or equal to 80? Yes.
3. Execute the warning message.
4. Skip the remaining conditions.

**CPU monitoring decision flow:**

```text
       Read CPU usage
              |
              v
         CPU >= 90?
          /     \
        Yes      No
         |        |
         v        v
      CRITICAL  CPU >= 80?
                 /     \
               Yes      No
                |        |
                v        v
             WARNING   Check next
                       condition
```

Python checks conditions from top to bottom and executes the first matching branch.

---

## 5. Nested if Statements

An `if` statement inside another `if` statement is called a nested `if`.

**Example: Check server status and CPU usage.**

```python
server_status = "running"
cpu_usage = 95

if server_status == "running":

    print("Server is running")

    if cpu_usage > 80:
        print("WARNING: High CPU usage")

    else:
        print("CPU usage is normal")

else:
    print("Server is stopped")
```

**Output:**

```text
Server is running
WARNING: High CPU usage
```

**Explanation:**

- First, Python checks whether the server is running.
- Only if it is running does Python check CPU usage.
- If the server is stopped, it prints the stopped message instead.

---

## 6. Comparison Operators Used in Conditions

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |
| `>` | Greater than | `a > b` |
| `<` | Less than | `a < b` |
| `>=` | Greater than or equal | `a >= b` |
| `<=` | Less than or equal | `a <= b` |

**Example:**

```python
disk_usage = 90

if disk_usage >= 90:
    print("Disk space critical")
```

**Output:**

```text
Disk space critical
```

**Remember:**

- `=` assigns a value.
- `==` compares two values.

---

## 7. Logical Operators in Conditions

Logical operators allow you to combine multiple conditions.

### A. and

Both conditions must be True.

```python
server_status = "running"
cpu_usage = 90

if server_status == "running" and cpu_usage > 80:
    print("Server is running with high CPU")
```

### B. or

At least one condition must be True.

```python
cpu_usage = 90
memory_usage = 50

if cpu_usage > 80 or memory_usage > 80:
    print("Resource warning")
```

### C. not

Reverses the result of a condition.

```python
server_status = "stopped"

if not server_status == "running":
    print("Server is not running")
```

**Output:**

```text
Server is not running
```

---

## 8. Real-time DevOps Practicals on Ubuntu 24.04

Let's create your Day 7 workspace.

### Step 1: Create a Directory

Open Ubuntu terminal:

```bash
mkdir -p ~/python-devops/day7
cd ~/python-devops/day7
```

### Step 2: Create Your First Program

```bash
nano server_check.py
```

Paste this code:

```python
server_name = "web01"
server_status = "running"

if server_status == "running":
    print(server_name, "is healthy")

else:
    print(server_name, "is down")
```

Save using `CTRL + O`, press Enter, and exit using `CTRL + X`.

**Run:**

```bash
python3 server_check.py
```

**Output:**

```text
web01 is healthy
```

### Step 3: CPU Monitoring Program

Create:

```bash
nano cpu_monitor.py
```

**Code:**

```python
cpu_usage = 95

if cpu_usage >= 90:
    print("CRITICAL ALERT: CPU usage is", cpu_usage)

elif cpu_usage >= 80:
    print("WARNING: CPU usage is", cpu_usage)

else:
    print("CPU usage is normal")
```

**Run:**

```bash
python3 cpu_monitor.py
```

**Output:**

```text
CRITICAL ALERT: CPU usage is 95
```

This uses sample CPU data. It does not yet read actual CPU usage from Ubuntu.

### Step 4: Disk Monitoring Program

Create:

```bash
nano disk_monitor.py
```

**Code:**

```python
disk_usage = 92

if disk_usage >= 90:
    print("CRITICAL: Disk usage is high")

elif disk_usage >= 80:
    print("WARNING: Disk usage is increasing")

else:
    print("Disk usage is normal")
```

**Run:**

```bash
python3 disk_monitor.py
```

**Output:**

```text
CRITICAL: Disk usage is high
```

### Step 5: Deployment Decision Program

This is a useful DevOps example.

Create:

```bash
nano deployment_check.py
```

**Code:**

```python
tests_passed = True
server_status = "running"
disk_usage = 60

if tests_passed and server_status == "running" and disk_usage < 80:

    print("All checks passed")
    print("Deployment can proceed")

else:

    print("Deployment blocked")
    print("Please check server or application")
```

**Run:**

```bash
python3 deployment_check.py
```

**Output:**

```text
All checks passed
Deployment can proceed
```

Try changing:

```python
tests_passed = False
```

Now the output will be:

```text
Deployment blocked
Please check server or application
```

This is a simplified deployment decision example, not a complete production deployment pipeline.

---

## 9. Complete Day 7 Mini-Project – Server Health Checker

Now combine multiple concepts into one program.

Create:

```bash
nano health_checker.py
```

**Python code:**

```python
server_name = "web01"

server_status = "running"

cpu_usage = 85
memory_usage = 70
disk_usage = 90

print("Server Health Report")
print("--------------------")

print("Server:", server_name)

if server_status == "running":
    print("Status: RUNNING")
else:
    print("Status: STOPPED")

if cpu_usage >= 90:
    print("CPU: CRITICAL")

elif cpu_usage >= 80:
    print("CPU: WARNING")

else:
    print("CPU: NORMAL")

if memory_usage >= 90:
    print("Memory: CRITICAL")

elif memory_usage >= 80:
    print("Memory: WARNING")

else:
    print("Memory: NORMAL")

if disk_usage >= 90:
    print("Disk: CRITICAL")

elif disk_usage >= 80:
    print("Disk: WARNING")

else:
    print("Disk: NORMAL")
```

**Run:**

```bash
python3 health_checker.py
```

**Expected output:**

```text
Server Health Report
--------------------
Server: web01
Status: RUNNING
CPU: WARNING
Memory: NORMAL
Disk: CRITICAL
```

<badge color="success">Practical project completed</badge>

This project uses sample values. Later, we will learn to collect actual system metrics using Python modules.

---

## 10. Important Differences to Remember

| Statement | Purpose |
|---|---|
| `if` | Checks one condition |
| `if-else` | Chooses between two paths |
| `if-elif-else` | Checks multiple alternatives |
| Nested `if` | Checks a condition inside another condition |
| `and` | Both conditions must be True |
| `or` | At least one condition must be True |
| `not` | Reverses True/False |

---

## 11. Day 7 Exercises

Try these yourself before looking at the answers.

### Exercise 1 – Server Status

Write a program to check whether a server is running or stopped.

### Exercise 2 – CPU Monitoring

Write a program to check CPU usage.

If it is above 80%, print a warning.

### Exercise 3 – Disk Monitoring

Write a program to check disk usage:

- 90 or above: Critical
- 80–89: Warning
- Below 80: Normal

### Exercise 4 – Deployment Validation

Write a program to check whether deployment is allowed when:

- Tests pass.
- The server is running.

### Exercise 5 – CPU and Memory Monitoring

Write a program to check CPU and memory using `and` and `or`.

---

## 12. Day 7 Completion Checklist

- [ ] Understand conditional statements.
- [ ] Practice if statements.
- [ ] Practice if-else statements.
- [ ] Understand if-elif-else.
- [ ] Practice nested if statements.
- [ ] Understand comparison operators.
- [ ] Practice logical operators: and, or, not.
- [ ] Complete server_check.py.
- [ ] Complete cpu_monitor.py.
- [ ] Complete disk_monitor.py.
- [ ] Complete deployment_check.py.
- [ ] Complete health_checker.py.
- [ ] Complete all five exercises.
- [ ] Practice Day 7 interview questions.

**Day 7 Goal:** Learn Python decision-making and apply conditional statements to practical DevOps automation.

