# Python for DevOps Engineers – Day 3 of 30

## Day 3: Python Operators

**Platform:** Ubuntu 24.04  
**Level:** Beginner  
**Training:** Theory + Practical

---

## 1. Today's Learning Objectives

Today we will learn how to perform calculations, compare values, and make decisions using Python operators.

1. What are operators?
2. Arithmetic operators
3. Comparison operators
4. Assignment operators
5. Logical operators
6. Identity operators
7. Membership operators
8. Bitwise operators
9. Operator precedence
10. Real-time DevOps examples
11. Ubuntu practical exercises

These concepts are important for DevOps automation. Operators help check CPU, memory, and disk utilization, validate deployment conditions, and check server or application status.

## 2. What Are Operators in Python?

An **operator** is a symbol or keyword that performs an operation on values or variables.

### Example

```python
a = 10
b = 20

result = a + b

print(result)
```

**Output:**

```text
30
```

**Explanation:**

- `a` contains `10`.
- `b` contains `20`.
- `+` is an arithmetic operator.
- `result` stores the addition result.
- `print()` displays the result.

### Why Are Operators Important for DevOps?

Imagine you are monitoring a Linux server. You may need to check:

- Is CPU usage greater than 80%?
- Is disk utilization greater than 90%?
- Is memory usage below 70%?
- Are all servers healthy?
- Does an application use port 8080?

Python operators help automate these checks.

---

# Part 1 – Arithmetic Operators

## 3. What Are Arithmetic Operators?

Arithmetic operators perform mathematical calculations.

Python has seven commonly used arithmetic operators:

| Operator | Name | Example | Result |
|---|---|---:|---:|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2.0` |
| `%` | Modulus | `10 % 3` | `1` |
| `//` | Floor division | `10 // 3` | `3` |
| `**` | Exponentiation | `2 ** 3` | `8` |

### 3.1 Addition (`+`)

Used to add two values.

```python
a = 100
b = 200

result = a + b

print(result)
```

**Output:**

```text
300
```

**DevOps example: Calculate total storage.**

```python
disk1 = 100
disk2 = 200

total_storage = disk1 + disk2

print("Total Storage:", total_storage, "GB")
```

**Output:**

```text
Total Storage: 300 GB
```

### 3.2 Subtraction (`-`)

Used to subtract one value from another.

```python
total_memory = 16
used_memory = 10

free_memory = total_memory - used_memory

print("Free Memory:", free_memory, "GB")
```

**Output:**

```text
Free Memory: 6 GB
```

### 3.3 Multiplication (`*`)

Used to multiply values.

```python
server_count = 5
storage_per_server = 100

total_storage = server_count * storage_per_server

print("Total Storage:", total_storage, "GB")
```

**Output:**

```text
Total Storage: 500 GB
```

### 3.4 Division (`/`)

Used to divide values.

```python
total_storage = 100
server_count = 5

storage_per_server = total_storage / server_count

print(storage_per_server)
```

**Output:**

```text
20.0
```

> **Important:** `/` returns a float, even when the result is a whole number.

### 3.5 Modulus (`%`)

Returns the remainder after division.

```python
a = 10
b = 3

print(a % b)
```

**Output:**

```text
1
```

**DevOps example: Check whether a server ID is even or odd.**

```python
server_id = 4

print(server_id % 2)
```

**Output:**

```text
0
```

If the remainder is zero, the number is even.

### 3.6 Floor Division (`//`)

Returns the quotient rounded down to the nearest integer.

```python
a = 10
b = 3

print(a // b)
```

**Output:**

```text
3
```

### 3.7 Exponentiation (`**`)

Used to calculate powers.

```python
number = 2

result = number ** 3

print(result)
```

**Output:**

```text
8
```

For example, `2 ** 3` means `2 × 2 × 2`.

---

# Part 2 – Comparison Operators

## 4. What Are Comparison Operators?

Comparison operators compare two values. The result is a Boolean value: `True` or `False`.

These operators are important in server monitoring and deployment automation.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `10 == 10` |
| `!=` | Not equal to | `10 != 20` |
| `>` | Greater than | `20 > 10` |
| `<` | Less than | `10 < 20` |
| `>=` | Greater than or equal to | `20 >= 20` |
| `<=` | Less than or equal to | `10 <= 20` |

### Examples

**Equal to (`==`):**

```python
a = 10
b = 10

print(a == b)
```

Output:

```text
True
```

**Not equal to (`!=`):**

```python
a = 10
b = 20

print(a != b)
```

Output:

```text
True
```

**Greater than (`>`):**

```python
cpu_usage = 90

print(cpu_usage > 80)
```

Output:

```text
True
```

**Greater than or equal to (`>=`):**

```python
disk_usage = 90

print(disk_usage >= 90)
```

Output:

```text
True
```

**Less than (`<`):**

```python
memory_usage = 60

print(memory_usage < 80)
```

Output:

```text
True
```

**Less than or equal to (`<=`):**

```python
memory_usage = 80

print(memory_usage <= 80)
```

Output:

```text
True
```

### DevOps Example: CPU Threshold Check

```python
cpu_usage = 85

if cpu_usage > 80:
    print("WARNING: High CPU Usage")
else:
    print("CPU Usage Normal")
```

**Output:**

```text
WARNING: High CPU Usage
```

**Explanation:**

1. `cpu_usage = 85` stores the CPU percentage.
2. `cpu_usage > 80` checks whether it exceeds the threshold.
3. The comparison returns `True`.
4. The warning message is displayed.

We will study `if` and `else` statements in depth on Day 7.

---

# Part 3 – Assignment Operators

## 5. What Are Assignment Operators?

Assignment operators assign values to variables or update existing values.

| Operator | Example | Equivalent operation |
|---|---|---|
| `=` | `x = 10` | Assign 10 |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 5` | `x = x - 5` |
| `*=` | `x *= 2` | `x = x * 2` |
| `/=` | `x /= 2` | `x = x / 2` |
| `//=` | `x //= 2` | `x = x // 2` |
| `%=` | `x %= 3` | `x = x % 3` |
| `**=` | `x **= 2` | `x = x ** 2` |

### Example 1: Assignment

```python
server_count = 10

print(server_count)
```

Output:

```text
10
```

### Example 2: Addition Assignment

```python
server_count = 10

server_count += 5

print(server_count)
```

Output:

```text
15
```

`server_count += 5` is equivalent to:

```python
server_count = server_count + 5
```

### Example 3: Subtraction Assignment

```python
disk_space = 100

disk_space -= 20

print(disk_space)
```

Output:

```text
80
```

### Example 4: Multiplication Assignment

```python
storage = 100

storage *= 2

print(storage)
```

Output:

```text
200
```

### DevOps Use Case: Count Successful Deployments

```python
successful_deployments = 0

successful_deployments += 1
successful_deployments += 1
successful_deployments += 1

print("Successful Deployments:", successful_deployments)
```

Output:

```text
Successful Deployments: 3
```

---

# Part 4 – Logical Operators

## 6. What Are Logical Operators?

Logical operators combine multiple conditions.

Python has three logical operators:

| Operator | Meaning |
|---|---|
| `and` | Both conditions must be `True` |
| `or` | At least one condition must be `True` |
| `not` | Reverses the Boolean result |

### 6.1 AND Operator

Both conditions must be true.

```python
cpu_usage = 70
memory_usage = 60

print(cpu_usage < 80 and memory_usage < 80)
```

Output:

```text
True
```

**Explanation:**

- CPU usage is below 80: `True`.
- Memory usage is below 80: `True`.
- Both are true, so the result is `True`.

If either condition is `False`, the result is `False`.

### 6.2 OR Operator

At least one condition must be true.

```python
cpu_usage = 90
memory_usage = 60

print(cpu_usage > 80 or memory_usage > 80)
```

Output:

```text
True
```

**Explanation:**

- CPU usage exceeds 80: `True`.
- Memory usage exceeds 80: `False`.
- At least one condition is true.
- Therefore, the result is `True`.

### 6.3 NOT Operator

Reverses the Boolean result.

```python
server_running = True

print(not server_running)
```

Output:

```text
False
```

### Logical Operators Truth Table

| A | B | `A and B` | `A or B` |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

**NOT truth table:**

| A | `not A` |
|---|---|
| True | False |
| False | True |

### 6.4 Real-Time DevOps Example: Server Health Check

**Scenario:** A server is healthy when:

- CPU usage is below 80%.
- Memory usage is below 80%.
- Disk usage is below 90%.

```python
cpu_usage = 70
memory_usage = 60
disk_usage = 75

server_healthy = (
    cpu_usage < 80
    and memory_usage < 80
    and disk_usage < 90
)

print("Server Healthy:", server_healthy)
```

Output:

```text
Server Healthy: True
```

**Explanation:**

Python checks all three conditions. Since all are true, the server health result is `True`.

> This is a simulated health check, not a live server monitoring script.

---

# Part 5 – Identity Operators

## 7. What Are Identity Operators?

Identity operators check whether two variables refer to the same object in memory.

Python has two identity operators:

- `is`
- `is not`

### Example 1: `is` Operator

```python
a = None
b = None

print(a is b)
```

Output:

```text
True
```

Both variables refer to the same `None` singleton object.

### Example 2: `is not` Operator

```python
server_ip = None

print(server_ip is not None)
```

Output:

```text
False
```

This checks whether the server IP has been assigned a value.

### DevOps Use Case

```python
deployment_result = None

if deployment_result is None:
    print("Deployment Not Started")
```

Output:

```text
Deployment Not Started
```

**Important interview point:**

- `==` checks whether values are equal.
- `is` checks whether two references point to the same object.
- Use `is None` when checking for `None`, rather than `== None`.

---

# Part 6 – Membership Operators

## 8. What Are Membership Operators?

Membership operators check whether a value exists inside a collection.

Two membership operators are:

- `in`
- `not in`

### Example 1: `in` Operator

```python
servers = ["Web01", "App01", "DB01"]

print("Web01" in servers)
```

Output:

```text
True
```

Because `Web01` exists in the list.

### Example 2: `not in` Operator

```python
servers = ["Web01", "App01", "DB01"]

print("Test01" not in servers)
```

Output:

```text
True
```

Because `Test01` does not exist in the list.

### DevOps Use Case: Check Application Availability

```python
applications = ["Apache", "Nginx", "Tomcat"]

application = "Tomcat"

print(application in applications)
```

Output:

```text
True
```

### Another Example: Check an Environment

```python
environment = ["Development", "Testing", "Production"]

if "Production" in environment:
    print("Production environment exists")
```

Output:

```text
Production environment exists
```

---

# Part 7 – Bitwise Operators

## 9. What Are Bitwise Operators?

Bitwise operators perform operations on the binary representation of integers.

They are less frequently used in everyday DevOps scripts, but are useful in networking, permissions, flags, and low-level programming.

| Operator | Name |
|---|---|
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT |
| `<<` | Left shift |
| `>>` | Right shift |

### Example 1: Bitwise AND

```python
a = 5
b = 3

print(a & b)
```

Binary calculation:

```text
5 = 0101
3 = 0011
    ----
    0001
```

Output:

```text
1
```

### Example 2: Bitwise OR

```python
a = 5
b = 3

print(a | b)
```

Output:

```text
7
```

### Example 3: Left Shift

```python
a = 5

print(a << 1)
```

Output:

```text
10
```

For now, understand what these operators do. We will focus more on the commonly used DevOps operators.

---

# Part 8 – Operator Precedence

## 10. What Is Operator Precedence?

Operator precedence determines the order in which Python evaluates an expression.

### Example

```python
result = 10 + 5 * 2

print(result)
```

Output:

```text
20
```

**Why?**

Multiplication happens before addition.

Calculation:

```text
5 * 2 = 10
10 + 10 = 20
```

### Example with Parentheses

```python
result = (10 + 5) * 2

print(result)
```

Output:

```text
30
```

Parentheses change the evaluation order.

### Common Precedence Order

| Priority | Operators |
|---|---|
| Highest | `()` |
| | `**` |
| | `*`, `/`, `//`, `%` |
| | `+`, `-` |
| | Comparison operators |
| | `not` |
| | `and` |
| Lowest | `or` |

> **Interview tip:** When in doubt, use parentheses to make your expressions clear.

---

# Part 9 – Real-Time DevOps Automation Projects

## 11. Project 1: CPU and Memory Threshold Checker

**Scenario:** You are a DevOps Engineer. You need to check CPU and memory utilization and display warning messages when they cross defined thresholds.

### Step 1: Create the Project Directory

```bash
cd ~/python-devops/day2
mkdir -p ../day3
cd ../day3
```

### Step 2: Create the Python File

```bash
nano resource_monitor.py
```

### Step 3: Enter the Python Program

```python
# Server Resource Monitoring

server_name = "Web01"

cpu_usage = 85
memory_usage = 65
disk_usage = 92

print("Server:", server_name)

print("CPU Usage:", cpu_usage, "%")
print("Memory Usage:", memory_usage, "%")
print("Disk Usage:", disk_usage, "%")

if cpu_usage > 80:
    print("WARNING: High CPU Usage")

if memory_usage > 80:
    print("WARNING: High Memory Usage")

if disk_usage > 90:
    print("WARNING: High Disk Usage")
```

### Step 4: Execute the Program

```bash
python3 resource_monitor.py
```

**Expected output:**

```text
Server: Web01
CPU Usage: 85 %
Memory Usage: 65 %
Disk Usage: 92 %
WARNING: High CPU Usage
WARNING: High Disk Usage
```

### Explanation

| Code | Purpose |
|---|---|
| `cpu_usage = 85` | Store CPU utilization |
| `memory_usage = 65` | Store memory utilization |
| `disk_usage = 92` | Store disk utilization |
| `cpu_usage > 80` | Compare CPU threshold |
| `memory_usage > 80` | Compare memory threshold |
| `disk_usage > 90` | Compare disk threshold |

This program uses comparison logic to identify high resource utilization.

## 12. Project 2: Application Deployment Validation

**Scenario:** Before deploying an application, you want to check whether the required conditions are satisfied.

**Conditions:**

- Application must be available.
- Server must be running.
- Environment must be Production.

### Step 1: Create the File

```bash
nano deployment_check.py
```

### Step 2: Enter the Code

```python
application_available = True
server_running = True
environment = "Production"

deployment_ready = (
    application_available
    and server_running
    and environment == "Production"
)

print("Deployment Ready:", deployment_ready)
```

### Step 3: Execute

```bash
python3 deployment_check.py
```

**Output:**

```text
Deployment Ready: True
```

### Test a Failed Condition

Change:

```python
server_running = False
```

**Output:**

```text
Deployment Ready: False
```

This is a basic deployment validation example. Real deployment systems must also verify connectivity, permissions, health checks, and other conditions.

## 13. Project 3: Check Server Existence

**Scenario:** You manage multiple servers and need to check whether a particular server exists in your inventory.

### Step 1: Create the File

```bash
nano server_check.py
```

### Step 2: Enter the Code

```python
servers = ["Web01", "App01", "DB01", "Test01"]

server_name = "Web01"

server_exists = server_name in servers

print("Server Exists:", server_exists)
```

### Step 3: Execute

```bash
python3 server_check.py
```

**Output:**

```text
Server Exists: True
```

### Test Another Server

Change:

```python
server_name = "Backup01"
```

**Output:**

```text
Server Exists: False
```

Here you learned the membership operator `in`.

---

# Part 10 – Complete Day 3 Ubuntu Practical

## 14. Verify the Project Files

Execute:

```bash
cd ~/python-devops/day3

ls -l
```

Your directory should contain:

```text
day3/
├── resource_monitor.py
├── deployment_check.py
└── server_check.py
```

## 15. Execute All Programs

```bash
python3 resource_monitor.py

python3 deployment_check.py

python3 server_check.py
```

You have now practised:

- Arithmetic operators
- Comparison operators
- Assignment operators
- Logical operators
- Identity operators
- Membership operators
- Bitwise operators
- Operator precedence

---

## Day 3 – Quick Revision

| Operator category | Main purpose | DevOps example |
|---|---|---|
| Arithmetic | Mathematical calculations | Calculate total storage |
| Comparison | Compare values | Check CPU threshold |
| Assignment | Assign or update values | Count deployments |
| Logical | Combine conditions | Validate server health |
| Identity | Check object identity | Check whether a value is `None` |
| Membership | Check collection membership | Check server inventory |
| Bitwise | Operate on binary values | Work with flags and permissions |
| Precedence | Determine evaluation order | Evaluate threshold expressions |

## Practice Exercises

1. Create two variables and calculate their sum, subtraction, multiplication, and division.
2. Write a program to check whether CPU usage is greater than 80%.
3. Write a program to check whether disk usage is greater than or equal to 90%.
4. Use `and` to check whether CPU and memory usage are both below 80%.
5. Use `or` to check whether CPU or memory usage exceeds 80%.
6. Create a list of server names and check whether `Web01` exists.
7. Create a deployment validation program using application status, server status, and environment.
8. Change the values in `resource_monitor.py` and observe the output.

## Day 3 Completion Checklist

- [ ] Understand what Python operators are.
- [ ] Practise all seven arithmetic operators.
- [ ] Understand comparison operators.
- [ ] Practise assignment operators.
- [ ] Understand `and`, `or`, and `not`.
- [ ] Understand `is` and `is not`.
- [ ] Practise `in` and `not in`.
- [ ] Understand basic bitwise operations.
- [ ] Understand operator precedence.
- [ ] Execute all three DevOps practical projects on Ubuntu 24.04.
