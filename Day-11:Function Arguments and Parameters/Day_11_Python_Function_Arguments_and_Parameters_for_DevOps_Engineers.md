# Python for DevOps Engineers -- Day 11 of 30

**Topic:** Function Arguments and Parameters -- Positional, Keyword,
Default, `*args`, `**kwargs` and Argument Unpacking

**Environment:** Ubuntu 24.04\
**Level:** Beginner\
**Workspace:** `~/python-devops/day11`

## Day 11 learning objectives

By the end of this lesson, you will understand how to:

1.  Pass values to Python functions.
2.  Use positional and keyword arguments.
3.  Define default parameter values.
4.  Accept multiple arguments using `*args`.
5.  Accept multiple keyword arguments using `**kwargs`.
6.  Unpack lists, tuples and dictionaries into functions.
7.  Build a practical DevOps server automation program.

## 1. Parameters vs arguments

A **parameter** is a variable written inside the function definition. An
**argument** is the actual value passed when calling a function.

``` python
def greet(name):  # name is a parameter
    print("Hello", name)

greet("DevOps")  # "DevOps" is an argument
```

Output:

``` text
Hello DevOps
```

Explanation:

-   `def` defines a function.
-   `name` is the parameter.
-   `"DevOps"` is the argument.
-   `greet("DevOps")` calls the function.

## 2. Positional arguments

Positional arguments are assigned based on their position in the
function call.

``` python
def server_details(name, ip, os):
    print("Server Name:", name)
    print("IP Address:", ip)
    print("Operating System:", os)

server_details("web01", "192.168.1.10", "Ubuntu")
```

Output:

``` text
Server Name: web01
IP Address: 192.168.1.10
Operating System: Ubuntu
```

The first argument goes to `name`, the second to `ip`, and the third to
`os`.

**Important:** The order matters.

``` python
server_details("192.168.1.10", "web01", "Ubuntu")
```

This runs, but assigns the values incorrectly because the positions are
wrong.

## 3. Keyword arguments

Keyword arguments identify the parameter by name. Their order does not
matter.

``` python
def server_details(name, ip, os):
    print("Server:", name)
    print("IP:", ip)
    print("OS:", os)

server_details(
    os="Ubuntu",
    name="web01",
    ip="192.168.1.10"
)
```

Output:

``` text
Server: web01
IP: 192.168.1.10
OS: Ubuntu
```

**Positional vs keyword arguments**

  Positional             Keyword
  ---------------------- --------------------------------
  Uses argument order    Uses parameter names
  Order matters          Order can vary
  `check("web01", 80)`   `check(port=80, name="web01")`

You can use positional arguments before keyword arguments:

``` python
def deploy_app(app, environment, version):
    print(app, environment, version)

deploy_app("department-app", version="1.0", environment="production")
```

Do not place a positional argument after a keyword argument in a
function call.

## 4. Default arguments

A default parameter has a value that Python uses when the caller does
not provide one.

``` python
def deploy_app(app, environment="development"):
    print("Application:", app)
    print("Environment:", environment)

deploy_app("department-app")
deploy_app("department-app", "production")
```

Output:

``` text
Application: department-app
Environment: development
Application: department-app
Environment: production
```

Explanation:

-   First call uses the default `development`.
-   Second call overrides it with `production`.

**Important rule:** Parameters with defaults must come after parameters
without defaults.

Correct:

``` python
def server_info(name, port=8080):
    print(name, port)
```

Incorrect:

``` python
# SyntaxError
def server_info(port=8080, name):
    print(name, port)
```

## 5. Variable-length positional arguments -- `*args`

Sometimes you don't know how many values the user will pass. Use
`*args`.

Python collects the extra positional arguments into a tuple.

``` python
def check_servers(*servers):
    print(servers)

check_servers("web01", "web02", "db01")
```

Output:

``` text
('web01', 'web02', 'db01')
```

You can loop through the tuple:

``` python
def check_servers(*servers):
    for server in servers:
        print("Checking server:", server)

check_servers("web01", "web02", "db01")
```

Output:

``` text
Checking server: web01
Checking server: web02
Checking server: db01
```

Here, `servers` is a tuple containing all supplied positional arguments.

### DevOps example: checking multiple servers

``` python
def check_servers(*servers):
    for server in servers:
        print(f"Checking {server} ...")

check_servers(
    "web01",
    "web02",
    "app01",
    "db01"
)
```

Output:

``` text
Checking web01 ...
Checking web02 ...
Checking app01 ...
Checking db01 ...
```

## 6. Variable-length keyword arguments -- `**kwargs`

Use `**kwargs` when you want to accept multiple named arguments.

Python collects them into a dictionary.

``` python
def server_config(**config):
    print(config)

server_config(
    name="web01",
    ip="192.168.1.10",
    os="Ubuntu",
    environment="production"
)
```

Output:

``` text
{
    'name': 'web01',
    'ip': '192.168.1.10',
    'os': 'Ubuntu',
    'environment': 'production'
}
```

Loop through the dictionary:

``` python
def server_config(**config):
    for key, value in config.items():
        print(key, ":", value)

server_config(
    name="web01",
    ip="192.168.1.10",
    os="Ubuntu"
)
```

Output:

``` text
name : web01
ip : 192.168.1.10
os : Ubuntu
```

**Remember:**

-   `*args` collects extra positional arguments into a tuple.
-   `**kwargs` collects extra keyword arguments into a dictionary.

## 7. Combining normal parameters, `*args` and `**kwargs`

You can use all three in one function.

``` python
def deployment(app_name, *servers, **settings):
    print("Application:", app_name)
    print("Servers:")
    for server in servers:
        print("-", server)
    print("Settings:")
    for key, value in settings.items():
        print(key, ":", value)

deployment(
    "department-app",
    "web01",
    "web02",
    "app01",
    environment="production",
    version="1.0",
    port=8080
)
```

Output:

``` text
Application: department-app
Servers:
- web01
- web02
- app01
Settings:
environment : production
version : 1.0
port : 8080
```

The usual function definition order is:

``` python
def example(required, default="value", *args, **kwargs):
    pass
```

## 8. Argument unpacking

Argument unpacking means passing elements from a list, tuple or
dictionary into a function.

### 8.1 Unpacking a list using `*`

``` python
def server_details(name, ip, os):
    print("Server:", name)
    print("IP:", ip)
    print("OS:", os)

server = ["web01", "192.168.1.10", "Ubuntu"]
server_details(*server)
```

Output:

``` text
Server: web01
IP: 192.168.1.10
OS: Ubuntu
```

The `*` operator unpacks the list into separate positional arguments.

Without `*`, Python treats the entire list as one argument.

### 8.2 Unpacking a tuple using `*`

``` python
def add_numbers(a, b, c):
    print("Total:", a + b + c)

numbers = (10, 20, 30)
add_numbers(*numbers)
```

Output:

``` text
Total: 60
```

### 8.3 Unpacking a dictionary using `**`

``` python
def server_details(name, ip, os):
    print("Server:", name)
    print("IP:", ip)
    print("OS:", os)

server = {
    "name": "web01",
    "ip": "192.168.1.10",
    "os": "Ubuntu"
}
server_details(**server)
```

Output:

``` text
Server: web01
IP: 192.168.1.10
OS: Ubuntu
```

**Important:** Dictionary keys must match the function parameter names.

For example, if the dictionary contains `"server_name"` but the function
expects `name`, Python raises a `TypeError` unless you explicitly map
the value.

## 9. Real-time DevOps use cases

  Python feature         DevOps use case
  ---------------------- -------------------------------
  Positional arguments   Pass server name and IP
  Keyword arguments      Configure deployment settings
  Default arguments      Default application port
  `*args`                Check multiple servers
  `**kwargs`             Accept flexible configuration
  `*` unpacking          Pass server inventory list
  `**` unpacking         Pass configuration dictionary

## 10. Ubuntu 24.04 hands-on practical

Let's create today's project directory.

### Step 1: Create directory

``` bash
mkdir -p ~/python-devops/day11
cd ~/python-devops/day11
```

Check your location:

``` bash
pwd
```

Expected output:

``` text
/home/your-username/python-devops/day11
```

### Step 2: Check Python version

``` bash
python3 --version
```

Example:

``` text
Python 3.12.x
```

### Step 3: Create the first program

``` bash
nano arguments.py
```

Add this code:

``` python
def server_info(name, ip, environment="development"):
    print("Server Name:", name)
    print("IP Address:", ip)
    print("Environment:", environment)

server_info("web01", "192.168.1.10")

server_info(
    name="app01",
    ip="192.168.1.20",
    environment="production"
)
```

Save the file:

-   Press `Ctrl + O`
-   Press `Enter`
-   Press `Ctrl + X`

Run:

``` bash
python3 arguments.py
```

Expected output:

``` text
Server Name: web01
IP Address: 192.168.1.10
Environment: development

Server Name: app01
IP Address: 192.168.1.20
Environment: production
```

### Step 4: Practice `*args`

Create:

``` bash
nano multiple_servers.py
```

Code:

``` python
def check_servers(*servers):
    print("Total servers:", len(servers))
    for server in servers:
        print("Checking server:", server)

check_servers(
    "web01",
    "web02",
    "app01",
    "db01"
)
```

Run:

``` bash
python3 multiple_servers.py
```

Expected output:

``` text
Total servers: 4
Checking server: web01
Checking server: web02
Checking server: app01
Checking server: db01
```

### Step 5: Practice `**kwargs`

Create:

``` bash
nano server_config.py
```

Code:

``` python
def server_config(**config):
    print("Server Configuration")
    for key, value in config.items():
        print(f"{key}: {value}")

server_config(
    server_name="web01",
    ip_address="192.168.1.10",
    os="Ubuntu 24.04",
    environment="production",
    port=8080
)
```

Run:

``` bash
python3 server_config.py
```

Expected output:

``` text
Server Configuration
server_name: web01
ip_address: 192.168.1.10
os: Ubuntu 24.04
environment: production
port: 8080
```

## 11. Mini project: DevOps server automation

Now let's combine today's concepts in one practical program.

**Project objective:** Create a function that accepts multiple server
names and flexible deployment settings.

### Step 1: Create the Python file

``` bash
nano devops_automation.py
```

### Step 2: Add the following code

``` python
def server_check(server_name, ip_address, environment="development"):
    print("\nChecking server...")
    print("Server Name:", server_name)
    print("IP Address:", ip_address)
    print("Environment:", environment)


def deployment_report(application, *servers, **settings):
    print("\n========== DEPLOYMENT REPORT ==========")
    print("Application:", application)
    print("\nTarget Servers:")
    for server in servers:
        print("-", server)
    print("\nDeployment Settings:")
    for key, value in settings.items():
        print(f"{key}: {value}")


# Positional and default arguments
server_check("web01", "192.168.1.10")

# Keyword arguments
server_check(
    ip_address="192.168.1.20",
    server_name="app01",
    environment="production"
)

# *args and **kwargs
deployment_report(
    "department-app",
    "web01",
    "web02",
    "app01",
    environment="production",
    version="1.0",
    port=8080,
    deployment_tool="Jenkins"
)
```

### Step 3: Execute the program

``` bash
python3 devops_automation.py
```

Expected output:

``` text
Checking server...
Server Name: web01
IP Address: 192.168.1.10
Environment: development

Checking server...
Server Name: app01
IP Address: 192.168.1.20
Environment: production

========== DEPLOYMENT REPORT ==========
Application: department-app

Target Servers:
- web01
- web02
- app01

Deployment Settings:
environment: production
version: 1.0
port: 8080
deployment_tool: Jenkins
```

### Step 4: Understand the project

  Code                           Purpose
  ------------------------------ -------------------------------------------
  `server_name, ip_address`      Required parameters
  `environment="development"`    Default parameter
  `server_check("web01", ...)`   Positional arguments
  `server_name="app01"`          Keyword argument
  `*servers`                     Accepts multiple server names
  `**settings`                   Accepts flexible deployment configuration
  `for server in servers`        Iterates over server tuple
  `settings.items()`             Iterates over configuration dictionary

**Real-world note:** This project prints a deployment report using
sample server information. It does not connect to or monitor actual
servers yet. Later lessons will introduce real command execution, SSH
and automation integrations.

## 12. Common mistakes and troubleshooting

### Mistake 1: Missing required argument

``` python
def greet(name):
    print(name)

greet()
```

Error:

``` text
TypeError: greet() missing 1 required positional argument: 'name'
```

Correction:

``` python
greet("DevOps")
```

### Mistake 2: Incorrect argument order

``` python
def server_info(name, ip):
    print(name, ip)

server_info("192.168.1.10", "web01")
```

This executes but produces incorrect assignments. Use keyword arguments
when the order might be confusing.

### Mistake 3: Incorrect parameter order

``` python
# Incorrect
def deploy(environment="development", app):
    pass
```

Correct:

``` python
def deploy(app, environment="development"):
    pass
```

### Mistake 4: Confusing `*args` and `**kwargs`

``` python
def example(*args, **kwargs):
    print(args)
    print(kwargs)

example("web01", "web02", environment="production")
```

Output:

``` text
('web01', 'web02')
{'environment': 'production'}
```

### Mistake 5: Dictionary unpacking with incorrect keys

``` python
def greet(name):
    print(name)

details = {"username": "Nagarjuna"}

# This produces TypeError because username != name
# greet(**details)
```

Correction:

``` python
greet(name=details["username"])
```

## 13. Practice exercises

Try these exercises yourself before checking the solutions.

### Exercise 1 -- Positional arguments

Create a function called `employee_details()` that accepts:

-   Employee name
-   Employee ID
-   Department

Print all three values.

### Exercise 2 -- Default arguments

Create a function called `connect_server()`.

Requirements:

-   Server name is required.
-   Port should default to `22`.
-   Print server name and port.

### Exercise 3 -- `*args`

Create a function called `install_packages()` that accepts multiple
Linux package names and prints each package.

Example:

``` python
install_packages("nginx", "docker", "git", "python3")
```

### Exercise 4 -- `**kwargs`

Create a function called `cloud_config()` that accepts:

-   Region
-   Instance type
-   Environment
-   Project

Print all configuration details.

### Exercise 5 -- Argument unpacking

Create a list containing:

``` python
["web01", "192.168.1.10", "Ubuntu"]
```

Pass the list into a function using `*`.

### Exercise 6 -- Mini challenge

Create a function named `deployment()` that accepts:

-   Application name as a required parameter.
-   Multiple server names using `*args`.
-   Deployment settings using `**kwargs`.

Print a complete deployment report.

## 14. Exercise solutions

### Solution 1 -- Employee details

``` python
def employee_details(name, emp_id, department):
    print("Name:", name)
    print("Employee ID:", emp_id)
    print("Department:", department)

employee_details("Ravi", 101, "DevOps")
```

### Solution 2 -- Default arguments

``` python
def connect_server(server_name, port=22):
    print(f"Connecting to {server_name} on port {port}")

connect_server("web01")
connect_server("web02", 2222)
```

### Solution 3 -- Multiple packages

``` python
def install_packages(*packages):
    for package in packages:
        print("Installing:", package)

install_packages("nginx", "docker", "git", "python3")
```

### Solution 4 -- Cloud configuration

``` python
def cloud_config(**config):
    for key, value in config.items():
        print(f"{key}: {value}")

cloud_config(
    region="ap-south-1",
    instance_type="t3.micro",
    environment="production",
    project="department-app"
)
```

### Solution 5 -- List unpacking

``` python
def server_details(name, ip, os):
    print(name, ip, os)

server = ["web01", "192.168.1.10", "Ubuntu"]
server_details(*server)
```

### Solution 6 -- Deployment

``` python
def deployment(app, *servers, **settings):
    print("Application:", app)
    for server in servers:
        print("Deploying to:", server)
    print("Settings:")
    for key, value in settings.items():
        print(key, ":", value)

deployment(
    "department-app",
    "web01",
    "web02",
    environment="production",
    version="1.0"
)
```

## 15. Important Python interview questions and answers

**1. What is a parameter?**

A parameter is a variable declared in a function definition.

**2. What is an argument?**

An argument is the actual value passed to a function during its call.

**3. What are positional arguments?**

Arguments assigned to parameters based on their position.

**4. What are keyword arguments?**

Arguments passed by explicitly specifying parameter names.

**5. What is a default argument?**

A parameter that has a predefined value if the caller does not provide
one.

**6. What is `*args`?**

It collects extra positional arguments into a tuple.

**7. What is `**kwargs`?**

It collects extra keyword arguments into a dictionary.

**8. Can we use `*args` and `**kwargs` together?**

Yes. They can be used in the same function.

**9. What is argument unpacking?**

It passes elements of a collection as individual arguments using `*` or
`**`.

**10. What is the difference between `*args` and `**kwargs`?**

`*args` handles extra positional arguments; `**kwargs` handles extra
keyword arguments.

**11. Can we pass a list to a function using `*`?**

Yes. It unpacks the list into positional arguments.

**12. Can we pass a dictionary using `**`?**

Yes. Its keys are matched with function parameter names.

**13. Can a function have default and required parameters?**

Yes. Required parameters should appear before default parameters.

**14. What happens if a required argument is missing?**

Python raises a `TypeError`.

**15. Why are `*args` and `**kwargs` useful in DevOps?**

They help build flexible automation functions that accept multiple
servers and different configuration settings.

## 16. Day 11 quick revision

  Syntax                 Meaning
  ---------------------- -------------------------------
  `def test(name):`      Define a parameter
  `test("web01")`        Pass an argument
  `test("web01", 22)`    Positional arguments
  `test(name="web01")`   Keyword argument
  `port=22`              Default parameter
  `*args`                Multiple positional arguments
  `**kwargs`             Multiple keyword arguments
  `function(*list)`      Unpack a list
  `function(**dict)`     Unpack a dictionary

## 17. Interactive knowledge test

**Day 11 quiz**

**1. What does `*args` collect?**

-   Dictionary
-   Tuple
-   List
-   String

**2. What does `**kwargs` collect?**

-   Tuple
-   Set
-   Dictionary
-   List

**3. Which argument type uses parameter names?**

-   Positional
-   Keyword
-   Default
-   Return

**4. What is the default port for SSH?**

-   80
-   443
-   22
-   8080

**5. Which operator unpacks a dictionary into keyword arguments?**

-   `*`
-   `**`
-   `//`
-   `%`

## 18. Day 11 completion checklist

-   [ ] I understand parameters and arguments.
-   [ ] I can use positional arguments.
-   [ ] I can use keyword arguments.
-   [ ] I understand default parameters.
-   [ ] I can use `*args`.
-   [ ] I can use `**kwargs`.
-   [ ] I can unpack lists and tuples using `*`.
-   [ ] I can unpack dictionaries using `**`.
-   [ ] I completed the DevOps automation mini project.
-   [ ] I completed the interview questions.
