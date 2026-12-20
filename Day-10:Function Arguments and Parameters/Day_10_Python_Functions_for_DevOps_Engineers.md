# Day 10 -- Python Functions for DevOps Engineers

**Day 10 of 30**\
**Level:** Beginner

Today we will learn one of the most important Python concepts:
**Functions**.

Functions are extremely useful in DevOps automation because they allow
us to write code once and reuse it whenever required.

## Real-time DevOps applications

-   Check server health.
-   Monitor CPU, memory and disk usage.
-   Restart application services.
-   Validate deployment status.
-   Automate repetitive Linux administration tasks.
-   Create reusable Jenkins automation scripts.

## 1. What is a function in Python?

A function is a reusable block of code that performs a particular task.

Imagine you want to check server status 10 times.

Without functions, you might write the same code repeatedly. With
functions, you write the code once and call it whenever needed.

### Without a function

``` python
print("Checking server status")
print("Server is running")

print("Checking server status")
print("Server is running")

print("Checking server status")
print("Server is running")
```

### With a function

``` python
def check_server():
    print("Checking server status")
    print("Server is running")


check_server()
check_server()
check_server()
```

**Output:**

``` text
Checking server status
Server is running
Checking server status
Server is running
Checking server status
Server is running
```

**Benefits of functions:**

1.  Code reusability.
2.  Less code duplication.
3.  Easy maintenance.
4.  Better readability.
5.  Easier testing and debugging.
6.  Useful for building automation frameworks.

## 2. Function syntax

Understand the basic syntax carefully.

``` python
def function_name():
    statements
```

Example:

``` python
def welcome():
    print("Welcome to Python for DevOps")


welcome()
```

**Output:**

``` text
Welcome to Python for DevOps
```

**Explanation:**

  Code          Meaning
  ------------- ------------------------------------
  `def`         Keyword used to define a function.
  `welcome`     Function name.
  `()`          Parentheses for parameters.
  `:`           Starts the function body.
  Indentation   Defines the function body.
  `welcome()`   Calls the function.

**Important:** Defining a function does not execute its body. You must
call it.

## 3. Function without parameters

A function does not always need parameters.

Example:

``` python
def server_status():
    print("Server is running")


server_status()
```

**Output:**

``` text
Server is running
```

Another DevOps example:

``` python
def deployment_status():
    print("Deployment started")
    print("Deployment completed")


deployment_status()
```

**Output:**

``` text
Deployment started
Deployment completed
```

## 4. Function with parameters

Parameters allow us to pass information into a function.

**Syntax:**

``` python
def function_name(parameter):
    statements
```

Example:

``` python
def welcome(name):
    print("Welcome", name)


welcome("DevOps Engineer")
```

**Output:**

``` text
Welcome DevOps Engineer
```

**Explanation:**

-   `name` is a parameter.
-   `"DevOps Engineer"` is an argument.
-   The argument is passed when the function is called.

### Multiple parameters

``` python
def server_info(server_name, environment):
    print("Server:", server_name)
    print("Environment:", environment)


server_info("web01", "Production")
server_info("db01", "Development")
```

**Output:**

``` text
Server: web01
Environment: Production
Server: db01
Environment: Development
```

This allows one function to work with different servers.

## 5. Difference between parameters and arguments

  -----------------------------------------------------------------------
  Parameters                          Arguments
  ----------------------------------- -----------------------------------
  Variables defined in function       Actual values passed during
  definition.                         function call.

  Receive input.                      Supply input.

  Example: `name`                     Example: `"web01"`
  -----------------------------------------------------------------------

Example:

``` python
def check_server(server_name):
    print(server_name)


check_server("web01")
```

Here:

-   `server_name` = Parameter.
-   `"web01"` = Argument.

## 6. `return` statement

The `return` statement sends a result from a function back to the
caller.

Example:

``` python
def add(a, b):
    result = a + b
    return result


total = add(10, 20)
print(total)
```

**Output:**

``` text
30
```

**Explanation:**

1.  `add(10, 20)` calls the function.
2.  `a` receives 10.
3.  `b` receives 20.
4.  `result` becomes 30.
5.  `return result` sends 30 back.
6.  `total` stores the returned value.

### `print()` vs `return`

This is an important interview question.

**Using `print()`:**

``` python
def add(a, b):
    print(a + b)


result = add(10, 20)
print("Result:", result)
```

**Output:**

``` text
30
Result: None
```

Why? Because the function prints the answer but does not return it.
Python returns `None` automatically.

**Using `return`:**

``` python
def add(a, b):
    return a + b


result = add(10, 20)
print("Result:", result)
```

**Output:**

``` text
Result: 30
```

  -----------------------------------------------------------------------
  `print()`                           `return`
  ----------------------------------- -----------------------------------
  Displays output.                    Sends a value back.

  Does not automatically provide a    Can be stored in a variable.
  result to the caller.               

  Mainly for displaying information.  Useful for calculations and
                                      reusable logic.
  -----------------------------------------------------------------------

## 7. Function with multiple parameters and return

Example: Calculate average CPU utilization.

``` python
def average_cpu(cpu1, cpu2, cpu3):
    average = (cpu1 + cpu2 + cpu3) / 3
    return average


result = average_cpu(70, 80, 90)
print("Average CPU:", result)
```

**Output:**

``` text
Average CPU: 80.0
```

This is useful when you need to calculate and reuse monitoring results.

## 8. Default parameters

A default parameter has a predefined value.

Example:

``` python
def welcome(name="DevOps Engineer"):
    print("Welcome", name)


welcome()
welcome("Python Student")
```

**Output:**

``` text
Welcome DevOps Engineer
Welcome Python Student
```

When no argument is supplied, Python uses the default value.

### DevOps example

``` python
def check_server(server_name, environment="Production"):
    print("Server:", server_name)
    print("Environment:", environment)


check_server("web01")
check_server("db01", "Development")
```

**Output:**

``` text
Server: web01
Environment: Production
Server: db01
Environment: Development
```

## 9. Keyword arguments

You can pass arguments by specifying parameter names.

Example:

``` python
def server_info(name, status):
    print("Server:", name)
    print("Status:", status)


server_info(status="running", name="web01")
```

**Output:**

``` text
Server: web01
Status: running
```

Notice that the order does not matter when you use keyword arguments.

## 10. Positional arguments

In positional arguments, values are assigned based on their position.

Example:

``` python
def server_info(name, status):
    print(name)
    print(status)


server_info("web01", "running")
```

**Output:**

``` text
web01
running
```

The first argument goes to `name`, and the second goes to `status`.

## 11. Local and global variables

### A. Local variable

A local variable is created inside a function and is normally accessible
only inside that function.

``` python
def check_server():
    server_name = "web01"
    print(server_name)


check_server()
```

**Output:**

``` text
web01
```

Trying to access `server_name` outside the function results in a
`NameError`.

### B. Global variable

A global variable is defined outside a function and can be read inside
the function.

``` python
server_name = "web01"


def check_server():
    print("Checking:", server_name)


check_server()
```

**Output:**

``` text
Checking: web01
```

### C. `global` keyword

Use `global` when you specifically need to assign to a global variable
from inside a function.

``` python
count = 0


def update_count():
    global count
    count += 1


update_count()
print(count)
```

**Output:**

``` text
1
```

In larger applications, passing values into functions and returning
results is generally easier to maintain than changing global variables.

## 12. Multiple return values

Python functions can return multiple values.

Example:

``` python
def server_metrics():
    cpu = 75
    memory = 60
    disk = 80
    return cpu, memory, disk


cpu_usage, memory_usage, disk_usage = server_metrics()

print("CPU:", cpu_usage)
print("Memory:", memory_usage)
print("Disk:", disk_usage)
```

**Output:**

``` text
CPU: 75
Memory: 60
Disk: 80
```

Python packs the returned values into a tuple and allows you to unpack
them.

## 13. Built-in functions vs user-defined functions

Python provides many built-in functions.

Examples:

``` python
print("Hello")
len("Python")
type(100)
sum([10, 20, 30])
max([10, 20, 30])
min([10, 20, 30])
```

  Built-in function   Purpose
  ------------------- ----------------------
  `print()`           Display output.
  `len()`             Count elements.
  `type()`            Identify data type.
  `sum()`             Calculate total.
  `max()`             Find maximum.
  `min()`             Find minimum.
  `range()`           Generate a sequence.

User-defined functions are functions you create using `def`.

Example:

``` python
def check_disk():
    print("Checking disk usage")


check_disk()
```

## 14. Functions with loops and conditions

Now combine your Day 7 and Day 8 knowledge with functions.

Example: Check multiple server statuses.

``` python
def check_server(server_name, status):
    if status == "running":
        print(server_name, "is healthy")
    else:
        print(server_name, "is down")


servers = {
    "web01": "running",
    "web02": "stopped",
    "db01": "running"
}

for server, status in servers.items():
    check_server(server, status)
```

**Output:**

``` text
web01 is healthy
web02 is down
db01 is healthy
```

This is an important programming pattern:

-   Function handles the task.
-   Loop processes multiple servers.
-   Condition makes decisions.

## 15. Ubuntu 24.04 practicals

Let's create your Day 10 workspace.

### Step 1: Create directory

``` bash
mkdir -p ~/python-devops/day10
cd ~/python-devops/day10
```

### Step 2: Create your first function

``` bash
nano function_basic.py
```

Code:

``` python
def welcome():
    print("Welcome to DevOps Python Automation")


welcome()
```

Run:

``` bash
python3 function_basic.py
```

### Step 3: Function with parameters

Create:

``` bash
nano function_parameters.py
```

Code:

``` python
def check_server(server_name):
    print("Checking server:", server_name)


check_server("web01")
check_server("web02")
check_server("db01")
```

Run:

``` bash
python3 function_parameters.py
```

### Step 4: Function with return

Create:

``` bash
nano function_return.py
```

Code:

``` python
def calculate_disk_usage(total, used):
    percentage = (used / total) * 100
    return percentage


result = calculate_disk_usage(100, 80)
print("Disk usage:", result, "%")
```

**Output:**

``` text
Disk usage: 80.0 %
```

## 16. Complete DevOps mini-project -- Server health monitoring using functions

Now let's build a reusable server monitoring program.

**Project:** Server Health Monitoring

**Objective:** Check server status, CPU, memory and disk usage using
separate functions.

### Step 1: Create project file

``` bash
nano server_health.py
```

### Step 2: Add the code

``` python
def check_server_status(server_name, status):
    if status == "running":
        print(server_name, "is running")
    else:
        print(server_name, "is stopped")


def check_cpu(cpu_usage):
    if cpu_usage >= 90:
        print("CPU: CRITICAL")
    elif cpu_usage >= 80:
        print("CPU: WARNING")
    else:
        print("CPU: NORMAL")


def check_memory(memory_usage):
    if memory_usage >= 90:
        print("Memory: CRITICAL")
    elif memory_usage >= 80:
        print("Memory: WARNING")
    else:
        print("Memory: NORMAL")


def check_disk(disk_usage):
    if disk_usage >= 90:
        print("Disk: CRITICAL")
    elif disk_usage >= 80:
        print("Disk: WARNING")
    else:
        print("Disk: NORMAL")


def server_report():
    print("SERVER HEALTH REPORT")
    print("--------------------")

    check_server_status("web01", "running")
    check_cpu(85)
    check_memory(60)
    check_disk(95)


server_report()
```

### Step 3: Execute

``` bash
python3 server_health.py
```

**Expected output:**

``` text
SERVER HEALTH REPORT
--------------------
web01 is running
CPU: WARNING
Memory: NORMAL
Disk: CRITICAL
```

### Step 4: Understand the architecture

-   `server_report()` -- Main function.
-   `check_server_status()` -- Checks server state.
-   `check_cpu()` -- Checks CPU utilization.
-   `check_memory()` -- Checks memory utilization.
-   `check_disk()` -- Checks disk utilization.
-   Server health report -- Displays the combined results.

**Important:** This project uses simulated monitoring values. We will
learn how to collect actual CPU, memory and disk information from Ubuntu
in later lessons.

## 17. Exercises

Try to write these programs independently.

1.  Create a function called `welcome()` that prints a welcome message.
2.  Create a function called `add()` that accepts two numbers and
    returns their sum.
3.  Create a function called `check_server()` that accepts a server name
    and status.
4.  Create a function called `check_cpu()` that identifies normal,
    warning and critical CPU utilization.
5.  Create a function called `check_disk()` that calculates disk
    utilization percentage.
6.  Create a function that accepts three server names and prints them.
7.  Create a function that returns CPU, memory and disk usage.
8.  Create a server health monitoring program using at least four
    functions.

## 18. Python interview questions -- Day 10

**Q1. What is a function in Python?**

A reusable block of code that performs a specific task.

**Q2. Which keyword is used to define a function?**

`def`

**Q3. What is a function call?**

Executing a defined function by using its name and parentheses.

**Q4. What is a parameter?**

A variable defined in a function definition to receive an input.

**Q5. What is an argument?**

An actual value supplied during a function call.

**Q6. What is the difference between `print()` and `return`?**

`print()` displays information; `return` sends a value back to the
caller.

**Q7. What is a default parameter?**

A parameter with a predefined value.

**Q8. What is a local variable?**

A variable defined inside a function.

**Q9. What is a global variable?**

A variable defined outside a function that can be accessed inside
functions.

**Q10. Can a function return multiple values?**

Yes. Python can return multiple values, commonly packed into a tuple.

**Q11. What happens if a function does not have a return statement?**

It returns `None` automatically.

**Q12. Why are functions useful in DevOps?**

They help create reusable automation code for server monitoring,
deployments, service management and infrastructure tasks.

## 19. Interactive quiz -- Test your understanding

**Day 10 knowledge check -- 6 questions**

Choose the correct answer for each question.

### 1. Which keyword defines a function in Python?

-   A. `function`
-   B. `def`
-   C. `func`
-   D. `define`

### 2. What is the purpose of `return`?

-   A. Display output only.
-   B. Send a value back to the caller.
-   C. Create a loop.
-   D. Stop Python.

### 3. In `def check(name):`, what is `name`?

-   A. Argument.
-   B. Parameter.
-   C. Function call.
-   D. Return value.

### 4. What does a function return if no return statement is specified?

-   A. `0`
-   B. `False`
-   C. `None`
-   D. Empty string.

### 5. Which is a default parameter?

-   A. `def check(name="web01"):`
-   B. `def check(name):`
-   C. `check("web01")`
-   D. `return name`

### 6. Why do DevOps engineers use functions?

-   A. To duplicate code.
-   B. To make code reusable.
-   C. To stop the server.
-   D. To remove Python.

## 20. Day 10 completion checklist

Mark each task when completed:

-   [ ] Understand function definition and calling.
-   [ ] Understand parameters and arguments.
-   [ ] Practice functions without parameters.
-   [ ] Practice functions with parameters.
-   [ ] Understand the `return` statement.
-   [ ] Understand default arguments.
-   [ ] Practice keyword and positional arguments.
-   [ ] Understand local and global variables.
-   [ ] Complete `function_parameters.py`.
-   [ ] Complete the `server_health.py` mini-project.
