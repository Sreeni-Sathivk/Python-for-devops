

# Day 7 – Python Interview Questions for DevOps

## 12. Python Interview Questions – Day 7

### Q1. What are conditional statements in Python?
Conditional statements execute different blocks of code depending on whether a condition is True or False.

### Q2. What is the difference between `if` and `if-else`?
- `if`: Executes code when a condition is True.
- `if-else`: Executes one block when True and another when False.

### Q3. What is the purpose of `elif`?
`elif` means else if. It checks another condition when the previous condition is False.

### Q4. Can we use multiple `elif` statements?
Yes. We can use multiple `elif` statements to check multiple conditions.

### Q5. What is a nested `if` statement?
An if statement inside another if statement is called a nested if statement.

### Q6. What is the difference between `=` and `==`?
- `=` is an assignment operator.
- `==` is a comparison operator used to check equality.

### Q7. What is the difference between `and` and `or`?
- `and`: Both conditions must be True.
- `or`: At least one condition must be True.

### Q8. What does the `not` operator do?
The `not` operator reverses a Boolean value.

Example:

```python
status = True
print(not status)
```

Output:

```text
False
```

### Q9. Why is indentation important in Python?
Indentation defines code blocks and determines which statements belong together.

### Q10. How would you use conditional statements in DevOps automation?
Conditional statements help automate tasks such as:

- Checking server health.
- Monitoring CPU and memory usage.
- Checking service status.
- Validating deployment status.
- Generating alerts when thresholds are exceeded.

---

## 13. Practical Python Examples – Day 7

### Example 1: If Statement

```python
cpu = 85

if cpu > 80:
    print("WARNING: High CPU usage")
```

Output:

```text
WARNING: High CPU usage
```

### Example 2: If-Else Statement

```python
service_status = "running"

if service_status == "running":
    print("Service is healthy")
else:
    print("Service is down")
```

### Example 3: If-Elif-Else

```python
cpu = 95

if cpu >= 90:
    print("CRITICAL: CPU usage is high")
elif cpu >= 80:
    print("WARNING: CPU usage is high")
else:
    print("CPU usage is normal")
```

Output:

```text
CRITICAL: CPU usage is high
```

### Example 4: Nested If Statement

```python
server_status = "running"
cpu = 85

if server_status == "running":
    print("Server is running")

    if cpu > 80:
        print("WARNING: High CPU usage")
else:
    print("Server is stopped")
```

### Example 5: Logical Operators

```python
cpu = 85
memory = 75

if cpu > 80 and memory > 70:
    print("WARNING: High resource utilization")
else:
    print("Server resources are normal")
```

---

## 14. Interactive Quiz – Test Your Understanding

**Day 7 Knowledge Check**

### Question 1. Which statement is used to check a condition?

- [ ] for
- [ ] if
- [ ] print
- [ ] import

### Question 2. Which operator checks equality?

- [ ] `=`
- [ ] `==`
- [ ] `!=`
- [ ] `<=`

### Question 3. What does `and` require?

- [ ] Both conditions True
- [ ] One condition True
- [ ] Both conditions False
- [ ] No conditions

### Question 4. What is the purpose of `elif`?

- [ ] Create a loop
- [ ] Define a function
- [ ] Check another condition
- [ ] Stop Python

### Question 5. CPU usage is 95. What does this condition print?

```python
if cpu >= 90:
    print("CRITICAL")
```

- [ ] NORMAL
- [ ] WARNING
- [ ] CRITICAL
- [ ] Nothing

### Question 6. Which operator reverses True to False?

- [ ] and
- [ ] or
- [ ] not
- [ ] in

---

## 15. Day 7 – Practical DevOps Projects

Complete these four hands-on projects.

### Project 1: Server Check

File: `server_check.py`

Requirements:
- Check whether the server is running.
- Display server health.
- Print an alert if the server is stopped.

### Project 2: CPU Monitor

File: `cpu_monitor.py`

Requirements:
- Check CPU usage.
- If CPU is above or equal to 90%, display CRITICAL.
- If CPU is above or equal to 80%, display WARNING.
- Otherwise display NORMAL.

### Project 3: Deployment Check

File: `deployment_check.py`

Requirements:
- Check deployment status.
- Display SUCCESS if deployment is successful.
- Display FAILED if deployment fails.
- Display IN PROGRESS for ongoing deployments.

### Project 4: Health Checker

File: `health_checker.py`

Requirements:
- Check server status.
- Check CPU usage.
- Check memory usage.
- Display the overall server health.
- Generate warnings when resource thresholds are exceeded.

---

## 16. Day 7 – Completion Checklist

- [ ] Understand if statements.
- [ ] Understand if-else statements.
- [ ] Understand if-elif-else.
- [ ] Understand nested if statements.
- [ ] Practice comparison operators.
- [ ] Practice and, or, not.
- [ ] Complete server_check.py.
- [ ] Complete cpu_monitor.py.
- [ ] Complete deployment_check.py.
- [ ] Complete health_checker.py.

**Day 7 Goal:** Understand Python conditional statements and apply them to real-time DevOps automation.

