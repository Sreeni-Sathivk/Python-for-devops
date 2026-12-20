# Day 9 -- Python Loop Control Statements for DevOps Engineers

**Day 9 of 30**\
**Level:** Beginner

Today we will learn three important Python loop control statements:

1.  `break` -- Stop the loop immediately.
2.  `continue` -- Skip the current iteration and move to the next one.
3.  `pass` -- Do nothing; use it as a placeholder.

## Real-time DevOps applications

-   Stop server checks when a critical failure occurs.
-   Skip servers under maintenance.
-   Retry application deployments.
-   Process server inventories.
-   Identify failed services and generate alerts.

## 1. What are loop control statements?

In Day 8, you learned `for` and `while` loops.

Normally, a loop processes all its items or continues until its
condition becomes `False`.

Loop control statements allow us to change this normal execution.

  Statement    Purpose
  ------------ --------------------------------------
  `break`      Terminates the loop.
  `continue`   Skips the current iteration.
  `pass`       Does nothing; placeholder statement.

## 2. `break` statement

The `break` statement immediately terminates the nearest enclosing loop.

**Syntax:**

``` python
for variable in sequence:
    if condition:
        break
```

### Example 1 -- Basic `break`

``` python
for number in range(1, 11):
    if number == 5:
        break
    print(number)
```

**Output:**

``` text
1
2
3
4
```

**Line-by-line explanation:**

1.  `range(1, 11)` generates numbers from 1 to 10.
2.  Python checks each number.
3.  When `number` becomes 5, the condition is `True`.
4.  `break` terminates the loop.
5.  Numbers 5 to 10 are not printed.

### Example 2 -- `break` with a `while` loop

``` python
count = 1

while count <= 10:
    print(count)
    if count == 5:
        break
    count += 1
```

**Output:**

``` text
1
2
3
4
5
```

Notice that the loop stops when count reaches 5.

## 3. Real-time DevOps example -- Stop checking servers after critical failure

Imagine you have five servers. You want to check their status, but stop
the process when a critical server is down.

Create this program:

``` python
servers = {
    "web01": "running",
    "web02": "running",
    "db01": "stopped",
    "app01": "running",
    "app02": "running"
}

for server, status in servers.items():
    print("Checking:", server)

    if status == "stopped":
        print("CRITICAL: Server is down:", server)
        print("Stopping further checks")
        break

    print(server, "is healthy")
```

**Output:**

``` text
Checking: web01
web01 is healthy
Checking: web02
web02 is healthy
Checking: db01
CRITICAL: Server is down: db01
Stopping further checks
```

**DevOps concept:** `break` can stop a loop when a critical condition is
detected. In production, whether to stop all checks depends on the
monitoring and recovery requirements.

## 4. `continue` statement

The `continue` statement skips the remaining statements in the current
iteration and moves to the next iteration.

**Syntax:**

``` python
for variable in sequence:
    if condition:
        continue
    statement
```

### Example 1 -- Basic `continue`

``` python
for number in range(1, 6):
    if number == 3:
        continue
    print(number)
```

**Output:**

``` text
1
2
4
5
```

**Explanation:**

-   Python starts with 1 and prints it.
-   Python prints 2.
-   When number becomes 3, `continue` skips the print statement.
-   Python moves to 4 and then 5.

### Example 2 -- `continue` with a `while` loop

``` python
count = 0

while count < 5:
    count += 1

    if count == 3:
        continue

    print(count)
```

**Output:**

``` text
1
2
4
5
```

**Important:** In a `while` loop, update the counter before `continue`
when necessary. Otherwise, you may accidentally create an infinite loop.

## 5. Real-time DevOps example -- Skip servers under maintenance

Suppose you have five servers, but two servers are under maintenance.

You don't want to perform health checks on those servers.

``` python
servers = {
    "web01": "active",
    "web02": "maintenance",
    "db01": "active",
    "app01": "maintenance",
    "app02": "active"
}

for server, status in servers.items():
    if status == "maintenance":
        print("Skipping maintenance server:", server)
        continue

    print("Checking server:", server)
    print(server, "health check completed")
```

**Output:**

``` text
Checking server: web01
web01 health check completed
Skipping maintenance server: web02
Checking server: db01
db01 health check completed
Skipping maintenance server: app01
Checking server: app02
app02 health check completed
```

**DevOps concept:** Use `continue` to skip servers that should not be
checked during maintenance windows.

## 6. `pass` statement

The `pass` statement does nothing when executed.

It is used as a placeholder when Python syntax requires a statement but
you haven't implemented the logic yet.

Example:

``` python
for number in range(1, 6):
    if number == 3:
        pass

    print(number)
```

**Output:**

``` text
1
2
3
4
5
```

Unlike `continue`, `pass` does not skip the current iteration.

### DevOps example -- Future monitoring function

``` python
def check_cpu():
    pass


def check_memory():
    pass


def check_disk():
    pass


print("Monitoring functions created")
```

**Output:**

``` text
Monitoring functions created
```

Here, the functions are created but their monitoring logic has not yet
been implemented.

## 7. Difference between `break`, `continue` and `pass`

  Feature                              `break`         `continue`   `pass`
  ------------------------------------ --------------- ------------ --------
  Stops entire nearest loop            Yes             No           No
  Skips current iteration              Ends the loop   Yes          No
  Executes remaining loop iterations   No              Yes          Yes
  Used as placeholder                  No              No           Yes

**Understand the difference visually:**

### `break`

-   1 -- Run
-   2 -- Run
-   3 -- Stop
-   4 -- Not run
-   5 -- Not run

### `continue`

-   1 -- Run
-   2 -- Run
-   3 -- Skip
-   4 -- Run
-   5 -- Run

### `pass`

-   1 -- Run
-   2 -- Run
-   3 -- Run
-   4 -- Run
-   5 -- Run

Illustrative execution of a loop over numbers 1--5.

## 8. Nested loops with `break`

When you use nested loops, `break` terminates only the nearest enclosing
loop.

Example:

``` python
for environment in ["Dev", "Test", "Prod"]:
    print("Environment:", environment)

    for server in ["web01", "web02"]:
        if server == "web02":
            break

        print("Checking:", server)
```

**Output:**

``` text
Environment: Dev
Checking: web01
Environment: Test
Checking: web01
Environment: Prod
Checking: web01
```

The inner loop stops at `web02`, but the outer loop continues.

## 9. Combining `break` and `continue`

You can use both statements in the same program.

Example:

``` python
servers = {
    "web01": "running",
    "web02": "maintenance",
    "db01": "running",
    "app01": "stopped",
    "app02": "running"
}

for server, status in servers.items():
    if status == "maintenance":
        print("Skipping:", server)
        continue

    if status == "stopped":
        print("Critical failure:", server)
        break

    print(server, "is healthy")
```

**Output:**

``` text
web01 is healthy
Skipping: web02
db01 is healthy
Critical failure: app01
```

## 10. `for-else` and `while-else`

Python also supports `else` with loops.

The loop's `else` block runs when the loop finishes normally, without
executing `break`.

Example:

``` python
for number in range(1, 4):
    print(number)
else:
    print("Loop completed successfully")
```

**Output:**

``` text
1
2
3
Loop completed successfully
```

Now add `break`:

``` python
for number in range(1, 4):
    if number == 2:
        break

    print(number)
else:
    print("Loop completed successfully")
```

**Output:**

``` text
1
```

The `else` block does not execute because the loop ended with `break`.

## 11. Ubuntu 24.04 hands-on practicals

Let's create your Day 9 workspace.

``` bash
mkdir -p ~/python-devops/day9
cd ~/python-devops/day9
```

### Practical 1 -- `break` example

Create a file:

``` bash
nano break_example.py
```

Code:

``` python
for attempt in range(1, 6):
    print("Checking deployment attempt:", attempt)

    if attempt == 3:
        print("Critical error detected")
        break

    print("Attempt completed")
```

Run:

``` bash
python3 break_example.py
```

### Practical 2 -- `continue` example

Create:

``` bash
nano continue_example.py
```

Code:

``` python
servers = ["web01", "web02", "db01", "app01"]
maintenance_servers = ["web02"]

for server in servers:
    if server in maintenance_servers:
        print("Skipping maintenance:", server)
        continue

    print("Checking server:", server)
```

Run:

``` bash
python3 continue_example.py
```

### Practical 3 -- `pass` example

Create:

``` bash
nano pass_example.py
```

Code:

``` python
def check_cpu():
    pass


def check_memory():
    pass


def check_disk():
    pass


print("Monitoring framework initialized")
```

Run:

``` bash
python3 pass_example.py
```

## 12. Complete DevOps mini-project -- Server monitoring controller

Let's build a small server monitoring controller using all three
concepts.

Create:

``` bash
nano server_monitor.py
```

Code:

``` python
servers = {
    "web01": "running",
    "web02": "maintenance",
    "db01": "running",
    "app01": "stopped",
    "app02": "running"
}

print("SERVER MONITORING REPORT")
print("------------------------")

for server, status in servers.items():
    if status == "maintenance":
        print("SKIPPED:", server, "- Under maintenance")
        continue

    if status == "stopped":
        print("CRITICAL:", server, "- Server is down")
        print("Stopping monitoring process")
        break

    print("HEALTHY:", server)

print("------------------------")
print("Monitoring process completed")
```

Run:

``` bash
python3 server_monitor.py
```

**Expected output:**

``` text
SERVER MONITORING REPORT
------------------------
HEALTHY: web01
SKIPPED: web02 - Under maintenance
HEALTHY: db01
CRITICAL: app01 - Server is down
Stopping monitoring process
------------------------
Monitoring process completed
```

**What did we implement?**

-   `for` -- Process multiple servers.
-   `continue` -- Skip servers under maintenance.
-   `break` -- Stop when a stopped server is detected.
-   `if` -- Evaluate each server's status.

This project uses simulated server information, not actual server
connections.

## 13. Day 9 exercises

Try these programs yourself.

1.  Print numbers from 1 to 10, but stop when the number reaches 7 using
    `break`.
2.  Print numbers from 1 to 10, but skip number 5 using `continue`.
3.  Create a list of 5 servers and skip servers under maintenance.
4.  Create a deployment retry program that stops after a successful
    attempt.
5.  Create a server checker that stops when a critical server failure is
    detected.
6.  Write a function using `pass` as a placeholder for future monitoring
    logic.

## 14. Python interview questions -- Day 9

**Q1. What is `break` in Python?**

It immediately terminates the nearest enclosing loop.

**Q2. What is `continue`?**

It skips the remaining statements in the current iteration and moves to
the next iteration.

**Q3. What is `pass`?**

It is a placeholder statement that performs no operation.

**Q4. What is the difference between `break` and `continue`?**

`break` stops the loop; `continue` skips only the current iteration.

**Q5. Can we use `break` inside a `while` loop?**

Yes.

**Q6. Can we use `continue` inside a `for` loop?**

Yes.

**Q7. What happens when `break` is used in nested loops?**

It terminates only the nearest enclosing loop.

**Q8. What is a loop `else` block?**

It executes when a loop finishes normally without encountering `break`.

**Q9. Can `pass` be used inside a function?**

Yes. It can temporarily represent an unimplemented function body.

**Q10. Give a DevOps use case for `continue`.**

Skipping servers under maintenance while checking the remaining servers.

## 15. Interactive quiz

**Knowledge check -- 6 questions**

Choose the correct answer for each question.

### 1. Which statement immediately stops a loop?

-   A. `pass`
-   B. `continue`
-   C. `break`
-   D. `else`

### 2. Which statement skips the current iteration?

-   A. `break`
-   B. `continue`
-   C. `pass`
-   D. `return`

### 3. Which statement does nothing?

-   A. `pass`
-   B. `break`
-   C. `continue`
-   D. `if`

### 4. What happens when `break` executes in a nested loop?

-   A. All loops stop.
-   B. Only the nearest loop stops.
-   C. Python restarts.
-   D. Nothing happens.

### 5. When does a loop's `else` block execute?

-   A. Always.
-   B. Only when `break` executes.
-   C. When the loop finishes normally without `break`.
-   D. When an error occurs.

### 6. Which statement is useful to skip maintenance servers?

-   A. `break`
-   B. `continue`
-   C. `pass`
-   D. `import`

## 16. Day 9 completion checklist

Mark each task when completed:

-   [ ] Understand `break`.
-   [ ] Understand `continue`.
-   [ ] Understand `pass`.
-   [ ] Practice nested loops.
-   [ ] Understand `for-else`.
-   [ ] Complete `break_example.py`.
-   [ ] Complete `continue_example.py`.
-   [ ] Complete `pass_example.py`.
-   [ ] Complete `server_monitor.py`.
-   [ ] Complete all exercises.

## Day 10 -- Python Functions

Next we will learn:

1.  What are functions?
2.  Built-in vs user-defined functions.
3.  Function syntax and calling functions.
4.  Parameters and arguments.
5.  Return statement.
6.  Local and global variables.
7.  Real-time DevOps automation using functions.
