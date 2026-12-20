# Python for DevOps Engineers – Day 13 of 30

**Topic:** Python Modules, Packages, Imports, pip and Virtual Environments  
**Environment:** Ubuntu 24.04  
**Level:** Beginner  
**Workspace:** `~/python-devops/day13`

## Day 13 learning objectives

By the end of this lesson, you will understand:

1. What Python modules are.
2. Built-in modules and user-defined modules.
3. How `import` works.
4. How to use `from ... import`.
5. How to use aliases with `as`.
6. How to create your own Python modules.
7. What Python packages are.
8. How to install libraries using `pip`.
9. How to create and activate virtual environments.
10. How to organize a real-time DevOps automation project.

# 1. What is a Python module?

A Python module is simply a Python file (`.py`) containing reusable code such as:

- Functions
- Variables
- Classes
- Statements

Instead of writing all your code in one large Python file, you can split it into smaller files called modules.

### Example without modules

Imagine you have one Python program that performs:

- Server monitoring
- CPU monitoring
- Memory monitoring
- Disk monitoring
- Email notifications
- Deployment automation

Putting everything in one file makes the code difficult to maintain.

### Example with modules

You can organize the same project like this:

```text
devops_project/
├── main.py          # Main program
├── server.py        # Server functions
├── monitor.py       # Resource monitoring
├── deployment.py    # Deployment functions
└── config.py        # Configuration values
```

Each `.py` file is a separate module.

**Real-time DevOps benefit:** You can reuse server monitoring functions in different automation projects without rewriting the same code.

# 2. Types of Python modules

There are three common categories:

| Type | Description | Example |
|---|---|---|
| Built-in / standard library | Modules provided with Python | `os`, `sys`, `json` |
| User-defined | Modules you create | `server.py` |
| Third-party | Libraries installed separately | `requests`, `boto3` |

Let's understand each one.

## 2.1 Built-in and standard-library modules

Python provides many modules for everyday programming.

Common modules for DevOps engineers:

| Module | Purpose |
|---|---|
| `os` | Operating system operations |
| `sys` | Python interpreter information and arguments |
| `platform` | Operating system and platform information |
| `datetime` | Date and time |
| `time` | Time-related operations |
| `json` | JSON processing |
| `subprocess` | Run external commands |
| `pathlib` | File and directory paths |
| `logging` | Application logging |
| `re` | Regular expressions |
| `shutil` | File and directory operations |

These are part of Python's standard library, so you normally do not need to install them separately.

## 2.2 User-defined modules

A module that you create yourself.

For example:

```python
# calculator.py

def add(a, b):
    return a + b


def subtract(a, b):
    return a - b
```

You can import this module into another Python file.

## 2.3 Third-party modules

These are created by external developers and communities.

Examples:

- `requests` – HTTP requests and API communication.
- `boto3` – AWS automation.
- `paramiko` – SSH communication.
- `PyYAML` – YAML processing.
- `kubernetes` – Kubernetes API client.

You generally install these using `pip`.

# 3. How to import a Python module

Python uses the `import` statement to load modules.

### Method 1 – Import the complete module

```python
import math

result = math.sqrt(25)
print(result)
```

Output:

```text
5.0
```

Explanation:

- `import math` imports the module.
- `math.sqrt()` calls the square-root function.
- `25` is passed as an argument.

### Method 2 – Import a specific function

```python
from math import sqrt

result = sqrt(36)
print(result)
```

Output:

```text
6.0
```

Here, you don't need to write `math.sqrt()`.

### Method 3 – Import multiple functions

```python
from math import sqrt, ceil, floor

print(sqrt(49))
print(ceil(10.2))
print(floor(10.8))
```

Output:

```text
7.0
11
10
```

### Method 4 – Import using an alias

You can give a module a shorter name using `as`.

```python
import math as m

print(m.sqrt(64))
```

Output:

```text
8.0
```

This is especially common with libraries such as:

```python
import pandas as pd
```

### Method 5 – Import everything

```python
from math import *
```

**Best practice:** Avoid `from module import *` in professional projects. It can create naming conflicts and makes code harder to understand.

# 4. Practical: Explore Python modules in Ubuntu 24.04

Let's create today's workspace.

### Step 1 – Create project directory

```bash
mkdir -p ~/python-devops/day13
cd ~/python-devops/day13
```

### Step 2 – Check Python installation

```bash
python3 --version
which python3
```

### Step 3 – Explore the `os` module

Create a file:

```bash
nano os_example.py
```

Add:

```python
import os

print("Current Directory:", os.getcwd())
print("Operating System:", os.name)
print("User Home:", os.path.expanduser("~"))

print("Files and Directories:")
for item in os.listdir("."):
    print(item)
```

Run:

```bash
python3 os_example.py
```

Example output:

```text
Current Directory: /home/user/python-devops/day13
Operating System: posix
User Home: /home/user
Files and Directories:
os_example.py
```

Explanation:

| Function | Purpose |
|---|---|
| `os.getcwd()` | Gets current working directory |
| `os.name` | Shows OS interface name |
| `os.path.expanduser("~")` | Gets home directory |
| `os.listdir()` | Lists directory contents |

### Step 4 – Explore the `platform` module

Create:

```bash
nano platform_example.py
```

Code:

```python
import platform

print("System:", platform.system())
print("Node Name:", platform.node())
print("Release:", platform.release())
print("Version:", platform.version())
print("Machine:", platform.machine())
print("Python Version:", platform.python_version())
```

Run:

```bash
python3 platform_example.py
```

Example output:

```text
System: Linux
Node Name: ubuntu
Release: 6.x.x
Version: Linux version ...
Machine: x86_64
Python Version: 3.12.x
```

The exact kernel and machine information depends on your Ubuntu system.

### Step 5 – Explore the `datetime` module

Create:

```bash
nano datetime_example.py
```

Code:

```python
from datetime import datetime

current_time = datetime.now()

print("Current Date:", current_time.date())
print("Current Time:", current_time.time())
print("Formatted Date:", current_time.strftime("%d-%m-%Y"))
print("Formatted Time:", current_time.strftime("%H:%M:%S"))
```

Run:

```bash
python3 datetime_example.py
```

Example output (your system clock will determine the actual time):

```text
Current Date: 2026-12-20
Current Time: 18:30:00
Formatted Date: 20-12-2026
Formatted Time: 18:30:00
```

# 5. Creating your own Python module

This is one of the most important practical topics.

Let's create two Python files:

- `server.py` – contains reusable server functions.
- `main.py` – imports and executes those functions.

### Step 1 – Create server.py

```bash
nano server.py
```

Add:

```python
def server_info(name, ip):
    print("Server Name:", name)
    print("IP Address:", ip)


def server_status(name, status):
    print(f"{name} Status: {status}")


def check_cpu(cpu):
    if cpu > 80:
        return "HIGH CPU"
    else:
        return "NORMAL CPU"
```

Save the file.

### Step 2 – Create main.py

```bash
nano main.py
```

Add:

```python
import server

server.server_info("web01", "192.168.1.10")
server.server_status("web01", "RUNNING")

result = server.check_cpu(90)
print(result)
```

### Step 3 – Run the main program

```bash
python3 main.py
```

Output:

```text
Server Name: web01
IP Address: 192.168.1.10
web01 Status: RUNNING
HIGH CPU
```

### Understand the flow

```text
main.py
   |
   | import server
   v
server.py
   |
   ├── server_info()
   ├── server_status()
   └── check_cpu()
   |
   v
Output in terminal
```

### Step 4 – Import individual functions

Instead of importing the complete module, you can import specific functions.

Create another file:

```bash
nano main2.py
```

Code:

```python
from server import server_info, check_cpu

server_info("app01", "192.168.1.20")
print(check_cpu(65))
```

Run:

```bash
python3 main2.py
```

Output:

```text
Server Name: app01
IP Address: 192.168.1.20
NORMAL CPU
```

### Step 5 – Import with an alias

```python
import server as srv

srv.server_info("db01", "192.168.1.30")
```

Here, `srv` is an alias for the `server` module.

# 6. Understanding `__name__` and `__main__`

This is an important Python interview topic.

Every Python module has a special variable called `__name__`.

When you execute a Python file directly, Python sets:

```python
__name__ == "__main__"
```

When you import that file from another module, its `__name__` is normally the module name.

### Example

Open `server.py`:

```bash
nano server.py
```

Replace its content with:

```python
def server_info(name):
    print("Server:", name)


print("Module name:", __name__)

if __name__ == "__main__":
    print("Server module executed directly")
    server_info("web01")
```

Run directly:

```bash
python3 server.py
```

Output:

```text
Module name: __main__
Server module executed directly
Server: web01
```

Now create:

```bash
nano main.py
```

Code:

```python
import server

print("Main program running")
server.server_info("app01")
```

Run:

```bash
python3 main.py
```

Output:

```text
Module name: server
Main program running
Server: app01
```

Notice that the message inside the `if __name__ == "__main__":` block does not execute when the module is imported.

**Why is this useful in DevOps?**

You can keep reusable functions in a module and prevent test or demonstration code from running every time another program imports it.

# 7. What is a Python package?

A Python package is a way to organize related modules inside directories.

For example, suppose you are developing a server automation application. You can organize it like this:

```text
devops_project/
├── monitoring/
│   ├── __init__.py
│   ├── cpu.py
│   ├── memory.py
│   └── disk.py
├── deployment/
│   ├── __init__.py
│   ├── jenkins.py
│   └── tomcat.py
└── main.py
```

Here:

- `monitoring` is a package.
- `deployment` is a package.
- `cpu.py`, `memory.py`, and `disk.py` are modules.
- `__init__.py` marks a regular package and can contain package initialization code.

Modern Python also supports namespace packages without `__init__.py`, but we will use `__init__.py` in our beginner practicals.

## 7.1 Create your first package

Go to your Day 13 directory:

```bash
cd ~/python-devops/day13
```

Create directories:

```bash
mkdir monitoring
```

Create the package initializer:

```bash
touch monitoring/__init__.py
```

Create the CPU module:

```bash
nano monitoring/cpu.py
```

Code:

```python
def check_cpu(cpu):
    if cpu > 80:
        return "CRITICAL"
    else:
        return "NORMAL"
```

Create the memory module:

```bash
nano monitoring/memory.py
```

Code:

```python
def check_memory(memory):
    if memory > 85:
        return "HIGH MEMORY"
    else:
        return "NORMAL MEMORY"
```

Create the main file:

```bash
nano package_demo.py
```

Code:

```python
from monitoring.cpu import check_cpu
from monitoring.memory import check_memory

print(check_cpu(90))
print(check_memory(95))
```

Run:

```bash
python3 package_demo.py
```

Output:

```text
CRITICAL
HIGH MEMORY
```

You have successfully created and imported your own Python package.

# 8. What is pip?

`pip` is Python's package installer.

It is used to install third-party Python libraries.

For example:

- `requests`
- `boto3`
- `paramiko`
- `PyYAML`
- `kubernetes`

### Check pip

```bash
python3 -m pip --version
```

Using `python3 -m pip` ensures that pip runs under the Python interpreter you selected.

### Why do we need pip?

Imagine you want to automate AWS resources.

Python's standard library does not provide the complete AWS service client functionality. You can install the AWS SDK for Python called Boto3.

```bash
python3 -m pip install boto3
```

For a project, we will generally install it inside a virtual environment rather than into the system Python.

## 8.1 Common pip commands

| Command | Purpose |
|---|---|
| `python3 -m pip --version` | Check pip version |
| `python3 -m pip install requests` | Install a package |
| `python3 -m pip uninstall requests` | Uninstall a package |
| `python3 -m pip list` | List installed packages |
| `python3 -m pip show requests` | Show package information |
| `python3 -m pip freeze` | List installed packages with versions |
| `python3 -m pip install -r requirements.txt` | Install dependencies from a file |

**Ubuntu 24.04 note:** Ubuntu may protect its system-managed Python environment under PEP 668. If you see an `externally-managed-environment` error, do not force installation into the system interpreter. Use a virtual environment.

# 9. What is a Python virtual environment?

A virtual environment is an isolated Python environment for a particular project.

It allows different projects to use different package versions without interfering with each other.

### Example without virtual environments

Imagine you have two projects:

| Project | Required requests version |
|---|---|
| Project A | 2.28 |
| Project B | 2.32 |

Installing packages globally can create dependency conflicts.

### With virtual environments

Each project gets its own isolated packages.

```text
Ubuntu Python installation
├── Project A
│   └── .venv
│       └── requests 2.28
└── Project B
    └── .venv
        └── requests 2.32
```

Each project manages its own dependencies.

## 9.1 Create a virtual environment

Go to your Day 13 directory:

```bash
cd ~/python-devops/day13
```

Install the Ubuntu virtual environment support if necessary:

```bash
sudo apt update
sudo apt install python3-venv -y
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

This creates a hidden directory named `.venv`.

## 9.2 Activate the virtual environment

```bash
source .venv/bin/activate
```

Your terminal prompt should now show something similar to:

```text
(.venv) user@ubuntu:~/python-devops/day13$
```

The `(.venv)` indicates that the virtual environment is active.

## 9.3 Check Python and pip

```bash
which python
```

Expected path:

```text
/home/user/python-devops/day13/.venv/bin/python
```

Check pip:

```bash
python -m pip --version
```

## 9.4 Upgrade pip inside the virtual environment

```bash
python -m pip install --upgrade pip
```

## 9.5 Install a third-party library

Let's install `requests`.

```bash
python -m pip install requests
```

Verify:

```bash
python -m pip show requests
```

Test the library:

```bash
python -c "import requests; print(requests.__version__)"
```

This verifies that the package can be imported.

## 9.6 Deactivate the virtual environment

When your work is complete:

```bash
deactivate
```

The `(.venv)` prefix will disappear.

**Important:** You need to activate the virtual environment again whenever you open a new terminal and want to work with that project's packages.

# 10. What is requirements.txt?

`requirements.txt` is a text file that records the Python dependencies required by a project.

It is very useful in DevOps projects because developers and CI/CD pipelines can install the same dependencies.

### Step 1 – Activate your environment

```bash
cd ~/python-devops/day13
source .venv/bin/activate
```

### Step 2 – Create requirements.txt

```bash
python -m pip freeze > requirements.txt
```

View the file:

```bash
cat requirements.txt
```

Example (exact versions depend on installed packages):

```text
certifi==...
charset-normalizer==...
idna==...
requests==...
urllib3==...
```

### Step 3 – Install dependencies from requirements.txt

You can recreate the project's dependencies in another virtual environment:

```bash
python -m pip install -r requirements.txt
```

### Real-time DevOps application

Imagine your Python automation code is stored in GitHub.

Your Jenkins pipeline can:

1. Check out the repository.
2. Create a Python virtual environment.
3. Install dependencies from `requirements.txt`.
4. Execute Python automation scripts.
5. Publish test results.

This is how Python dependencies become part of CI/CD automation.

# 11. Real-time DevOps project – Modular server monitoring application

Now let's create a proper Python project using modules and packages.

**Project name:** DevOps Server Monitoring

**Objective:** Separate server inventory, CPU monitoring, memory monitoring and reporting into reusable modules.

### Step 1 – Create project structure

```bash
cd ~/python-devops/day13

mkdir -p devops_monitor/monitoring
cd devops_monitor

touch monitoring/__init__.py
```

Your structure will look like this:

```text
devops_monitor/
├── main.py
├── config.py
├── requirements.txt
└── monitoring/
    ├── __init__.py
    ├── server.py
    ├── cpu.py
    ├── memory.py
    └── report.py
```

### Step 2 – Create config.py

```bash
nano config.py
```

Code:

```python
CPU_THRESHOLD = 80
MEMORY_THRESHOLD = 85
ENVIRONMENT = "production"
```

Explanation:

- `CPU_THRESHOLD` stores the CPU alert limit.
- `MEMORY_THRESHOLD` stores the memory alert limit.
- `ENVIRONMENT` stores the deployment environment.

### Step 3 – Create server.py

```bash
nano monitoring/server.py
```

Code:

```python
def get_servers():
    servers = [
        {
            "name": "web01",
            "ip": "192.168.1.10",
            "cpu": 45,
            "memory": 60
        },
        {
            "name": "web02",
            "ip": "192.168.1.11",
            "cpu": 85,
            "memory": 75
        },
        {
            "name": "app01",
            "ip": "192.168.1.20",
            "cpu": 65,
            "memory": 90
        },
        {
            "name": "db01",
            "ip": "192.168.1.30",
            "cpu": 95,
            "memory": 92
        }
    ]

    return servers
```

This module provides the sample server inventory.

### Step 4 – Create cpu.py

```bash
nano monitoring/cpu.py
```

Code:

```python
from config import CPU_THRESHOLD


def check_cpu(cpu):
    if cpu > CPU_THRESHOLD:
        return "HIGH CPU"

    return "NORMAL CPU"
```

Explanation:

- Imports the CPU threshold from `config.py`.
- Checks the supplied CPU value.
- Returns a status message.

### Step 5 – Create memory.py

```bash
nano monitoring/memory.py
```

Code:

```python
from config import MEMORY_THRESHOLD


def check_memory(memory):
    if memory > MEMORY_THRESHOLD:
        return "HIGH MEMORY"

    return "NORMAL MEMORY"
```

### Step 6 – Create report.py

```bash
nano monitoring/report.py
```

Code:

```python
from monitoring.cpu import check_cpu
from monitoring.memory import check_memory


def generate_report(servers):
    print("\n========== SERVER MONITORING REPORT ==========")

    for server in servers:
        cpu_status = check_cpu(server["cpu"])
        memory_status = check_memory(server["memory"])

        print("\nServer:", server["name"])
        print("IP:", server["ip"])
        print("CPU:", server["cpu"], "%")
        print("CPU Status:", cpu_status)
        print("Memory:", server["memory"], "%")
        print("Memory Status:", memory_status)
        print("--------------------------------")
```

This module imports the CPU and memory functions and generates a report.

### Step 7 – Create main.py

```bash
nano main.py
```

Code:

```python
from monitoring.server import get_servers
from monitoring.report import generate_report


def main():
    servers = get_servers()
    generate_report(servers)


if __name__ == "__main__":
    main()
```

Explanation:

1. Imports server inventory functionality.
2. Imports reporting functionality.
3. Defines the main function.
4. Gets the server inventory.
5. Generates a monitoring report.
6. Runs `main()` only when this file is executed directly.

### Step 8 – Execute the project

Make sure you are in the project root:

```bash
cd ~/python-devops/day13/devops_monitor
```

Run:

```bash
python3 main.py
```

Expected output:

```text
========== SERVER MONITORING REPORT ==========

Server: web01
IP: 192.168.1.10
CPU: 45 %
CPU Status: NORMAL CPU
Memory: 60 %
Memory Status: NORMAL MEMORY
--------------------------------

Server: web02
IP: 192.168.1.11
CPU: 85 %
CPU Status: HIGH CPU
Memory: 75 %
Memory Status: NORMAL MEMORY
--------------------------------

Server: app01
IP: 192.168.1.20
CPU: 65 %
CPU Status: NORMAL CPU
Memory: 90 %
Memory Status: HIGH MEMORY
--------------------------------

Server: db01
IP: 192.168.1.30
CPU: 95 %
CPU Status: HIGH CPU
Memory: 92 %
Memory Status: HIGH MEMORY
--------------------------------
```

**Project completed!**

You have now built a modular Python application with multiple modules and a package.

**Important:** The project uses simulated server metrics. It does not collect live CPU or memory readings from your Ubuntu server yet.

# 12. Python modules in real DevOps tools

Let's connect today's concepts with tools you will use in DevOps.

| DevOps task | Python module/package |
|---|---|
| Run Linux commands | `subprocess` |
| Check server operating system | `platform` |
| Read environment variables | `os` |
| Process JSON API responses | `json` |
| Work with dates | `datetime` |
| AWS automation | `boto3` |
| SSH automation | `paramiko` |
| Kubernetes automation | `kubernetes` |
| HTTP requests | `requests` |
| YAML configuration | `PyYAML` |

For example, in a later AWS automation lesson, you will use:

```python
import boto3
```

In an SSH automation lesson:

```python
import paramiko
```

In API automation:

```python
import requests
```

These are third-party packages that you install into your project environment.

# 13. Common errors and troubleshooting

### Error 1 – ModuleNotFoundError

Example:

```text
ModuleNotFoundError: No module named 'requests'
```

Reason: The package is not installed in the Python environment currently running your program.

Solution:

```bash
source .venv/bin/activate
python -m pip install requests
```

### Error 2 – ImportError

Example:

```text
ImportError: cannot import name 'check_cpu' from 'server'
```

Possible reasons:

- Function name is incorrect.
- The function does not exist.
- Python is importing a different module with the same name.

Check your module and function names.

### Error 3 – Wrong working directory

If Python cannot find your local module, check:

```bash
pwd
ls -R
```

For this lesson's package project, execute from:

```bash
cd ~/python-devops/day13/devops_monitor
python3 main.py
```

### Error 4 – Virtual environment not activated

Check:

```bash
which python
```

If it points to `/usr/bin/python` or another system interpreter instead of your `.venv`, activate the environment:

```bash
source .venv/bin/activate
```

### Error 5 – Circular imports

Circular imports occur when module A imports module B and module B also imports module A.

For example:

```text
server.py → monitor.py
monitor.py → server.py
```

This can cause import errors or partially initialized modules.

**Best practice:** Keep shared configuration and common functions in separate modules. Avoid modules importing each other unnecessarily.

# 14. Day 13 practical exercises

Try these exercises in your Ubuntu environment.

### Exercise 1 – Create a module

Create `calculator.py` containing:

- `add()`
- `subtract()`
- `multiply()`

Import it into `main.py`.

### Exercise 2 – Use built-in modules

Use `os` and `platform` to display:

- Current directory.
- Home directory.
- Operating system.
- Python version.

### Exercise 3 – Create a package

Create a package called `server_monitoring` containing:

- `cpu.py`
- `memory.py`
- `disk.py`
- `__init__.py`

### Exercise 4 – Use pip

Create a virtual environment and install the `requests` package.

### Exercise 5 – Requirements file

Generate `requirements.txt` and verify its contents.

### Exercise 6 – Project challenge

Build a modular server monitoring project with:

- `config.py`
- `server.py`
- `cpu.py`
- `memory.py`
- `main.py`

### Exercise 7 – Import practice

Demonstrate all three:

```python
import module
```

```python
from module import function
```

```python
import module as alias
```

# 15. Exercise solutions

### Solution 1 – Calculator module

`calculator.py`

```python
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def multiply(a, b):
    return a * b
```

`main.py`

```python
import calculator

print(calculator.add(10, 20))
print(calculator.subtract(20, 10))
print(calculator.multiply(10, 5))
```

Output:

```text
30
10
50
```

### Solution 2 – Operating system information

```python
import os
import platform

print("Current Directory:", os.getcwd())
print("Home Directory:", os.path.expanduser("~"))
print("Operating System:", platform.system())
print("Python Version:", platform.python_version())
```

### Solution 3 – Package import

```python
from server_monitoring.cpu import check_cpu
from server_monitoring.memory import check_memory
from server_monitoring.disk import check_disk
```

These imports work after creating the corresponding modules and functions.

### Solution 4 – Install requests

```bash
python3 -m venv .venv

source .venv/bin/activate

python -m pip install requests

python -c "import requests; print(requests.__version__)"
```

### Solution 5 – Generate requirements.txt

```bash
python -m pip freeze > requirements.txt

cat requirements.txt
```

### Solution 6 – Modular project

Use the complete `devops_monitor` project from Section 11. Change the CPU and memory values in `server.py` and execute it again.

### Solution 7 – Import styles

```python
import math

print(math.sqrt(25))
```

```python
from math import sqrt

print(sqrt(25))
```

```python
import math as m

print(m.sqrt(25))
```

All three produce:

```text
5.0
```

# 16. Important Python interview questions and answers

### 1. What is a Python module?

A module is a Python file containing reusable code such as functions, variables and classes.

### 2. What is a Python package?

A package organizes related Python modules into a directory structure.

### 3. What is the difference between a module and a package?

A module is generally a `.py` file, while a package is a directory organizing modules and subpackages.

### 4. What is the purpose of the import statement?

It makes code from another module available in the current program.

### 5. What is the difference between `import math` and `from math import sqrt`?

The first imports the module and uses `math.sqrt()`. The second imports the specific function and uses `sqrt()`.

### 6. What is an alias in Python?

An alternate name given to a module or imported object using `as`.

### 7. What is `__init__.py`?

It is a package initialization file commonly used to mark a regular Python package.

### 8. What is `__name__`?

It is a special variable containing the module's name.

### 9. What is `__main__`?

It is the value of `__name__` when a Python file is executed directly.

### 10. What is pip?

It is Python's package installer used to install and manage third-party packages.

### 11. What is a virtual environment?

An isolated Python environment that maintains project-specific dependencies.

### 12. Why should we use virtual environments?

To prevent dependency conflicts between different projects and avoid modifying system-managed Python packages.

### 13. What is requirements.txt?

A file listing Python project dependencies, often including their versions.

### 14. What is the difference between standard-library and third-party modules?

Standard-library modules are provided with Python; third-party packages are installed separately.

### 15. What is a circular import?

It occurs when two or more modules depend on each other through imports.

### 16. How can you check installed Python packages?

```bash
python -m pip list
```

### 17. How can you uninstall a Python package?

```bash
python -m pip uninstall requests
```

### 18. How do you create a virtual environment?

```bash
python3 -m venv .venv
```

### 19. How do you activate a virtual environment in Ubuntu?

```bash
source .venv/bin/activate
```

### 20. Why are modules useful in DevOps automation?

They allow server monitoring, deployment, configuration and reporting functions to be separated and reused across projects.

# 17. Day 13 interactive quiz

Test your understanding. Select one answer for each question.

### 1. What is a Python module?

- A. A Python file containing reusable code
- B. A Linux server
- C. A database
- D. A Docker image

### 2. Which keyword imports a module?

- A. `include`
- B. `load`
- C. `import`
- D. `module`

### 3. Which file is commonly used to initialize a regular package?

- A. `main.py`
- B. `__init__.py`
- C. `requirements.txt`
- D. `config.yaml`

### 4. Which command creates a virtual environment?

- A. `python3 -m venv .venv`
- B. `pip create venv`
- C. `python3 install venv`
- D. `mkdir venv`

### 5. Which command installs a package?

- A. `python -m pip install requests`
- B. `python requests install`
- C. `import requests install`
- D. `pip create requests`

### 6. What does `__name__` equal when a file runs directly?

- A. `server`
- B. `python`
- C. `__main__`
- D. `module`

### 7. What is requirements.txt used for?

- A. Linux passwords
- B. Python dependencies
- C. Server IP addresses
- D. CPU information

# 18. Day 13 completion checklist

Track your Day 13 progress:

- [ ] I understand Python modules.
- [ ] I understand built-in and third-party modules.
- [ ] I can import complete modules.
- [ ] I can import individual functions.
- [ ] I can use aliases with `as`.
- [ ] I understand `__name__` and `__main__`.
- [ ] I created my own Python module.
- [ ] I created a Python package.
- [ ] I understand pip.
- [ ] I created and activated a virtual environment.
- [ ] I installed requests.
- [ ] I generated requirements.txt.
- [ ] I completed the modular DevOps project.

---

**End of Day 13 – Python for DevOps Engineers**
