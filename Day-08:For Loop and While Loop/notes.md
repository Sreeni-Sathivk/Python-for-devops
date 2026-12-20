# Day 8 -- Python Loops (`for` Loop and `while` Loop) for DevOps Engineers

**Day 8 of 30**\
**Level:** Beginner

Today we will learn how to execute the same task repeatedly using Python
loops.

## Real-time DevOps examples

-   Check the status of 10 servers automatically.
-   Monitor multiple application services.
-   Process multiple log files.
-   Check CPU and memory usage for multiple servers.
-   Automate repetitive Linux administration tasks.

## 1. What is a loop in Python?

A loop is used to execute a block of code repeatedly.

Imagine you have 5 servers:

``` python
server1 = "web01"
server2 = "web02"
server3 = "web03"
server4 = "web04"
server5 = "web05"
```

If you want to print all server names individually, you need multiple
`print()` statements. Instead, Python loops allow you to perform the
same operation repeatedly.

There are two important types of loops:

1.  `for` loop
2.  `while` loop

## 2. Python `for` loop

A `for` loop is used to iterate over a sequence, such as a list, tuple,
string, dictionary, or range.

**Syntax:**

``` python
for variable in sequence:
    statement
```

Example:

``` python
servers = ["web01", "web02", "web03"]

for server in servers:
    print(server)
```

**Output:**

``` text
web01
web02
web03
```

**Line-by-line explanation:**

-   `servers` -- Contains three server names.
-   `for server in servers:` -- Takes one server name at a time.
-   `print(server)` -- Displays the current server name.
-   Python repeats until all servers are processed.

**How the `for` loop works:**

1.  Process `web01`.
2.  Process `web02`.
3.  Process `web03`.
4.  Loop completed.

## 3. Loop through a list of servers

This is one of the most useful Python concepts for DevOps automation.

``` python
servers = ["web01", "web02", "db01", "app01"]

for server in servers:
    print("Checking server:", server)
```

**Output:**

``` text
Checking server: web01
Checking server: web02
Checking server: db01
Checking server: app01
```

Notice that we wrote the `print()` statement only once, but Python
executed it four times.

## 4. `for` loop with an `if` condition

We can combine Day 7 conditional statements with today's loops.

Example: Check multiple server statuses.

``` python
servers = {
    "web01": "running",
    "web02": "stopped",
    "db01": "running",
    "app01": "stopped"
}

for server, status in servers.items():
    if status == "running":
        print(server, "is healthy")
    else:
        print(server, "is down")
```

**Output:**

``` text
web01 is healthy
web02 is down
db01 is healthy
app01 is down
```

**Important:** `servers.items()` returns dictionary key-value pairs.

-   `server` receives the key.
-   `status` receives the value.

## 5. `range()` function

The `range()` function generates a sequence of numbers. It is commonly
used with `for` loops.

### Example 1: `range(5)`

``` python
for i in range(5):
    print(i)
```

**Output:**

``` text
0
1
2
3
4
```

Remember: `range(5)` starts from 0 and stops before 5.

### Example 2: `range(start, stop)`

``` python
for i in range(1, 6):
    print(i)
```

**Output:**

``` text
1
2
3
4
5
```

### Example 3: `range(start, stop, step)`

``` python
for i in range(2, 11, 2):
    print(i)
```

**Output:**

``` text
2
4
6
8
10
```

Here:

-   `2` = Starting value.
-   `11` = Stopping value (excluded).
-   `2` = Increment by 2.

### DevOps example: Check five servers

``` python
for i in range(1, 6):
    print("Checking server", i)
```

**Output:**

``` text
Checking server 1
Checking server 2
Checking server 3
Checking server 4
Checking server 5
```

## 6. `while` loop

A `while` loop executes repeatedly as long as a condition is `True`.

**Syntax:**

``` python
while condition:
    statement
```

Example:

``` python
count = 1

while count <= 5:
    print(count)
    count = count + 1
```

**Output:**

``` text
1
2
3
4
5
```

**Line-by-line explanation:**

1.  `count = 1` -- Initial value is 1.
2.  `while count <= 5:` -- Checks whether count is less than or equal to
    5.
3.  `print(count)` -- Displays the current number.
4.  `count = count + 1` -- Increases count by one.
5.  Python checks the condition again.
6.  When count becomes 6, the condition becomes `False` and the loop
    stops.

**While-loop execution:**

1.  `count = 1` → condition `True` → print 1.
2.  `count = 2` → condition `True` → print 2.
3.  `count = 3` → condition `True` → print 3.
4.  `count = 4` → condition `True` → print 4.
5.  `count = 5` → condition `True` → print 5.
6.  `count = 6` → condition `False` → stop.

## 7. Difference between `for` and `while` loops

  -----------------------------------------------------------------------
  `for` loop                          `while` loop
  ----------------------------------- -----------------------------------
  Iterates over a sequence or         Runs while a condition is `True`.
  iterable.                           

  Useful when processing a            Useful when repetition depends on a
  collection.                         condition.

  Often used for lists and            Often used for retry and waiting
  dictionaries.                       logic.

  Usually straightforward to control. Must ensure the condition
                                      eventually becomes `False`.
  -----------------------------------------------------------------------

**DevOps examples:**

-   `for`: Check all servers in an inventory.
-   `while`: Retry a service health check until it becomes available or
    a retry limit is reached.

## 8. Infinite `while` loop

An infinite loop happens when the condition never becomes `False`.

Example:

``` python
count = 1

while count <= 5:
    print(count)
```

This keeps printing `1` because we never increase `count`.

To stop a running terminal program, press:

``` text
CTRL + C
```

**Correct version:**

``` python
count = 1

while count <= 5:
    print(count)
    count += 1
```

Always make sure your `while` loop has a valid stopping condition.

## 9. Nested loops

A loop inside another loop is called a nested loop.

Example:

``` python
environments = ["Dev", "Test", "Prod"]
servers = ["web01", "web02"]

for environment in environments:
    print("Environment:", environment)
    for server in servers:
        print(server)
```

**Output:**

``` text
Environment: Dev
web01
web02
Environment: Test
web01
web02
Environment: Prod
web01
web02
```

The inner loop runs completely for every iteration of the outer loop.

## 10. Loop through strings

A string is also iterable.

``` python
name = "PYTHON"

for letter in name:
    print(letter)
```

**Output:**

``` text
P
Y
T
H
O
N
```

This can be useful when processing text character by character.

## 11. Loop through dictionaries

Example:

``` python
server_info = {
    "name": "web01",
    "environment": "production",
    "status": "running"
}

for key, value in server_info.items():
    print(key, ":", value)
```

**Output:**

``` text
name : web01
environment : production
status : running
```

Remember these dictionary methods:

``` python
server_info.keys()
server_info.values()
server_info.items()
```

## 12. Ubuntu 24.04 practical exercises

Let's create today's workspace.

### Step 1: Create directory

Open your Ubuntu terminal:

``` bash
mkdir -p ~/python-devops/day8
cd ~/python-devops/day8
```

### Step 2: Create a `for` loop program

``` bash
nano for_loop.py
```

Paste:

``` python
servers = ["web01", "web02", "db01", "app01"]

for server in servers:
    print("Checking server:", server)

print("All servers checked")
```

Run:

``` bash
python3 for_loop.py
```

**Expected output:**

``` text
Checking server: web01
Checking server: web02
Checking server: db01
Checking server: app01
All servers checked
```

### Step 3: Create a `while` loop program

``` bash
nano while_loop.py
```

Paste:

``` python
count = 1

while count <= 5:
    print("Deployment attempt:", count)
    count += 1

print("Deployment attempts completed")
```

Run:

``` bash
python3 while_loop.py
```

**Expected output:**

``` text
Deployment attempt: 1
Deployment attempt: 2
Deployment attempt: 3
Deployment attempt: 4
Deployment attempt: 5
Deployment attempts completed
```

### Step 4: Server status checker

Create:

``` bash
nano server_status.py
```

Paste:

``` python
servers = {
    "web01": "running",
    "web02": "stopped",
    "db01": "running",
    "app01": "running",
    "app02": "stopped"
}

for server, status in servers.items():
    if status == "running":
        print(server, "is healthy")
    else:
        print(server, "is down")
```

Run:

``` bash
python3 server_status.py
```

**Output:**

``` text
web01 is healthy
web02 is down
db01 is healthy
app01 is healthy
app02 is down
```

### Step 5: Count healthy and unhealthy servers

Create:

``` bash
nano server_counter.py
```

Paste:

``` python
servers = {
    "web01": "running",
    "web02": "stopped",
    "db01": "running",
    "app01": "running",
    "app02": "stopped"
}

healthy = 0
unhealthy = 0

for server, status in servers.items():
    if status == "running":
        healthy += 1
    else:
        unhealthy += 1

print("Healthy servers:", healthy)
print("Unhealthy servers:", unhealthy)
```

**Output:**

``` text
Healthy servers: 3
Unhealthy servers: 2
```

This is a basic inventory-processing automation example using sample
server data.

## 13. Real-time DevOps mini-project -- Deployment retry simulation

In real DevOps environments, an application may not become available
immediately after deployment.

We can simulate retrying a health check a limited number of times.

Create:

``` bash
nano deployment_retry.py
```

Code:

``` python
attempt = 1
max_attempts = 5
service_status = "starting"

while attempt <= max_attempts:
    print("Checking application... Attempt", attempt)

    if attempt == 3:
        service_status = "running"

    if service_status == "running":
        print("Application is healthy")
        print("Deployment successful")
        break

    attempt += 1
else:
    print("Application did not start")
    print("Deployment failed")
```

Run:

``` bash
python3 deployment_retry.py
```

**Expected output:**

``` text
Checking application... Attempt 1
Checking application... Attempt 2
Checking application... Attempt 3
Application is healthy
Deployment successful
```

**New concepts introduced:**

-   `break` -- Stops the loop immediately.
-   `while` -- Repeats the health check.
-   `else` after a loop -- Runs if the loop finishes normally without a
    `break`.
-   `attempt += 1` -- Increases the retry count.

The application becoming healthy on attempt 3 is simulated. We will
study `break`, `continue`, and `pass` in detail on Day 9.

## 14. Useful Linux commands for Day 8

  Command                 Purpose
  ----------------------- --------------------------------
  `mkdir`                 Create a directory.
  `cd`                    Change directory.
  `nano`                  Create or edit Python files.
  `ls`                    List files.
  `cat`                   Display file content.
  `python3 filename.py`   Execute a Python script.
  `pwd`                   Display the current directory.

## 15. Day 8 exercises

Try writing these programs yourself.

### Exercise 1 -- Print numbers

Use a `for` loop to print numbers from 1 to 10.

### Exercise 2 -- Server inventory

Create a list of five server names and print each server using a `for`
loop.

### Exercise 3 -- Even numbers

Use `range()` to print even numbers between 1 and 20.

### Exercise 4 -- Server status

Create a dictionary of five servers with their statuses. Print whether
each server is running or stopped.

### Exercise 5 -- Retry logic

Use a `while` loop to simulate five deployment attempts.

### Exercise 6 -- Count servers

Count the number of running and stopped servers using a loop.

## 16. Python interview questions -- Day 8

1.  What is a loop in Python?
2.  What are the two main types of loops?
3.  What is the difference between `for` and `while`?
4.  What is the use of `range()`?
5.  What is `range(1, 10)`?
6.  What is an infinite loop?
7.  What is a nested loop?
8.  How do you iterate through a dictionary?
9.  How can you check multiple servers using a loop?
10. What happens if you forget to increment a counter in a `while` loop?
11. Can we use `if` statements inside loops?
12. Can we use `break` inside a loop?

## 17. Interactive quiz -- Test your understanding

**Day 8 knowledge check -- 6 questions**

Choose the correct answer for each question.

### 1. Which loop is commonly used to iterate through a list?

-   A. `if`
-   B. `for`
-   C. `class`
-   D. `try`

### 2. What is the output of `range(5)`?

-   A. 1, 2, 3, 4, 5
-   B. 0, 1, 2, 3, 4
-   C. 0, 1, 2, 3, 4, 5
-   D. 5

### 3. Which loop runs while its condition is `True`?

-   A. `for`
-   B. `while`
-   C. `if`
-   D. `elif`

### 4. What happens if a `while` loop condition never becomes `False`?

-   A. It stops automatically.
-   B. It runs once.
-   C. It may run infinitely.
-   D. It creates a list.

### 5. Which method returns dictionary key-value pairs?

-   A. `keys()`
-   B. `values()`
-   C. `items()`
-   D. `get()`

### 6. What does `count += 1` mean?

-   A. Decrease count.
-   B. Increase count by one.
-   C. Reset count.
-   D. Compare count.

## 18. Day 8 completion checklist

Mark each task when completed:

-   [ ] Understand `for` loops.
-   [ ] Understand `while` loops.
-   [ ] Practice `range()`.
-   [ ] Loop through lists.
-   [ ] Loop through dictionaries.
-   [ ] Practice nested loops.
-   [ ] Complete `for_loop.py`.
-   [ ] Complete `while_loop.py`.
-   [ ] Complete `server_status.py`.
-   [ ] Complete `deployment_retry.py`.

**Day 8 goal:** Understand Python loops and use them to automate
repetitive DevOps tasks such as server inventory checks, status checks,
and deployment retry simulations.
