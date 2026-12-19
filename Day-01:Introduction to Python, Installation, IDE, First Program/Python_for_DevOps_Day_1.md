# Python for DevOps Engineers – Day 1 of 30

**Level:** Beginner  
**Platform:** Ubuntu 24.04

## Introduction to Python Programming

Today's goal is to understand Python from zero and write your first Python programs on Ubuntu 24.04.

## Day 1 – Learning objectives

By the end of today's class, you should understand:

1. What is Python?
2. Why Python is important for DevOps Engineers.
3. Python vs Shell Scripting.
4. How Python works.
5. Python installation on Ubuntu 24.04.
6. Python interpreter and terminal.
7. How to create Python files.
8. `print()` function.
9. Comments in Python.
10. Your first DevOps automation program.

## 1. What is Python?

Python is a high-level, interpreted, general-purpose programming language.

In simple words, **Python is a programming language used to give instructions to a computer to perform tasks automatically.**

For example, imagine you are a DevOps Engineer managing 100 Linux servers. You need to:

- Check whether servers are running.
- Check CPU utilization.
- Check memory utilization.
- Check disk space.
- Monitor application status.
- Restart services when required.
- Automate deployments.

Instead of checking every server manually, you can write Python programs to automate these tasks.

### Real-time example

**Without Python:** You manually log in to each Linux server and check its status.

**With Python:** You write one Python script that checks multiple servers automatically.

## 2. Why do DevOps Engineers need Python?

Python is widely used in DevOps automation.

| DevOps activity | Python usage |
|---|---|
| Linux administration | Execute Linux commands |
| Server monitoring | Check CPU, RAM and disk |
| AWS | Automate EC2 and S3 using Boto3 |
| Docker | Automate container operations |
| Kubernetes | Work with Kubernetes APIs |
| Jenkins | Trigger and monitor builds |
| CI/CD | Automate deployment tasks |
| Monitoring | Process monitoring data |
| Log management | Read and analyze log files |
| API integration | Communicate with REST APIs |

### Example

Suppose you have three servers:

```python
servers = ["Web-server", "App-server", "DB-server"]
for server in servers:
    print(server)
```

Output:

```text
Web-server
App-server
DB-server
```

We will learn `for` loops in detail on Day 8.

## 3. Python vs Shell Scripting

Both Python and Shell scripting are important for DevOps Engineers.

| Feature | Python | Shell scripting |
|---|---|---|
| Purpose | General programming and automation | Linux command automation |
| Syntax | Beginner-friendly | Depends on shell |
| Data handling | Powerful | More limited |
| API automation | Excellent | Possible but less convenient |
| AWS automation | Boto3 | AWS CLI |
| File handling | Excellent | Good |
| Complex automation | Excellent | Can become difficult |

**Example:**

Shell command:

```bash
df -h
```

Python can execute the same Linux command using its `subprocess` module. We will cover this on Day 22.

**Recommendation:** Learn both Python and Bash. They complement each other in DevOps.

## 4. How does Python work?

When you write Python code, the Python implementation processes it and executes the instructions.

Example:

```python
print("Hello DevOps Engineer")
```

Execution flow:

1. Python source code — `hello.py`
2. Python interpreter
3. Program execution
4. Output — `Hello DevOps Engineer`

Python is commonly described as an interpreted language. Its standard implementation, CPython, compiles source code to bytecode and executes it using the Python virtual machine.

## 5. Install Python on Ubuntu 24.04

Open your Ubuntu terminal.

### Step 1: Update Ubuntu packages

```bash
sudo apt update
```

Explanation:

- `sudo` – Run a command with administrator privileges.
- `apt` – Ubuntu package management tool.
- `update` – Refresh package information.

### Step 2: Check Python installation

```bash
python3 --version
```

Expected output (version may vary):

```text
Python 3.12.x
```

Ubuntu 24.04 normally provides Python 3.12.

### Step 3: Install Python if required

```bash
sudo apt install python3 -y
```

### Step 4: Check pip

```bash
python3 -m pip --version
```

If pip is missing:

```bash
sudo apt install python3-pip -y
```

### Step 5: Check Python location

```bash
which python3
```

Example output:

```text
/usr/bin/python3
```

### Step 6: Open Python interpreter

```bash
python3
```

You should see something similar to:

```text
Python 3.12.x
>>>
```

The `>>>` symbol means Python is ready to accept instructions.

Try:

```python
print("Welcome to Python")
```

Output:

```text
Welcome to Python
```

To exit:

```python
exit()
```

**Practical checkpoint:** Python is installed and the interpreter is working.

## 6. Understanding Python interpreter and Python files

There are two common ways to execute Python code.

### Method 1: Interactive mode

Open terminal:

```bash
python3
```

Enter these lines one at a time:

```python
print("Hello")
print("Welcome to DevOps")
print(10 + 20)
```

Output:

```text
Hello
Welcome to DevOps
30
```

Here you execute Python instructions directly in the terminal.

### Method 2: Script mode

This is the method you will use most often for DevOps automation.

**Step 1: Create a project directory**

```bash
mkdir python-devops
```

**Step 2: Enter the directory**

```bash
cd python-devops
```

**Step 3: Create your first Python file**

```bash
nano hello.py
```

**Step 4: Enter this code**

```python
print("Hello DevOps Engineer")
print("Learning Python Programming")
print("Python Automation Started")
```

**Step 5: Save the file**

In Nano:

- Press `CTRL + O` to save.
- Press `Enter`.
- Press `CTRL + X` to exit.

**Step 6: Execute the Python file**

```bash
python3 hello.py
```

Output:

```text
Hello DevOps Engineer
Learning Python Programming
Python Automation Started
```

Congratulations! You have created and executed your first Python script.

## 7. Understanding `print()` function

The `print()` function is used to display information on the screen.

Syntax:

```python
print(value)
```

### Example 1: Print text

```python
print("Hello Python")
```

Output:

```text
Hello Python
```

Explanation:

- `print` is a built-in Python function.
- Parentheses `()` contain the information to display.
- Text is written inside quotation marks.

### Example 2: Print numbers

```python
print(100)
print(500)
print(1000)
```

Output:

```text
100
500
1000
```

Notice that numbers do not need quotation marks.

### Example 3: Print multiple values

```python
print("Server", "Running")
```

Output:

```text
Server Running
```

Python automatically separates multiple values with a space by default.

### Example 4: Print DevOps information

```python
print("Application:", "Online")
print("Server:", "Web01")
print("Environment:", "Production")
```

Output:

```text
Application: Online
Server: Web01
Environment: Production
```

### Example 5: Using separator

```python
print("AWS", "Docker", "Jenkins", sep="-")
```

Output:

```text
AWS-Docker-Jenkins
```

Here, `sep` controls the separator between values.

### Example 6: Using `end`

```python
print("Hello", end=" ")
print("DevOps Engineer")
```

Output:

```text
Hello DevOps Engineer
```

Normally, `print()` moves to a new line. The `end` parameter changes what is printed at the end.

## 8. Comments in Python

Comments are explanations written inside Python programs. Python ignores comments during normal execution.

### Single-line comment

Use `#`.

```python
# This is a server monitoring program
print("Checking Server Status")
```

Output:

```text
Checking Server Status
```

### Multiple-line comments

Python does not have a separate multiline comment syntax. You can use multiple `#` lines.

```python
# Server monitoring program
# Created for DevOps automation
# Checks application availability
print("Monitoring Started")
```

Output:

```text
Monitoring Started
```

You may also see triple-quoted strings used as documentation strings (docstrings) inside functions and classes. They are not technically comments.

## 9. First real-time DevOps Python program

Now let's write a simple server monitoring program.

### Scenario

You are a DevOps Engineer managing three servers:

- Web Server
- Application Server
- Database Server

You want to print their status.

**Python program:**

```python
print("Server Monitoring Started")
print("Web Server: Running")
print("Application Server: Running")
print("Database Server: Stopped")
print("Monitoring Completed")
```

### Output

```text
Server Monitoring Started
Web Server: Running
Application Server: Running
Database Server: Stopped
Monitoring Completed
```

### Line-by-line explanation

| Code | Explanation |
|---|---|
| `print("Server Monitoring Started")` | Displays monitoring start |
| `print("Web Server: Running")` | Displays web server status |
| `print("Application Server: Running")` | Displays application status |
| `print("Database Server: Stopped")` | Displays database status |
| `print("Monitoring Completed")` | Displays completion message |

**Important:** This is a learning example using manually entered statuses. It does not yet connect to actual servers. We will build real monitoring automation in later lessons.

## 10. Understanding Python indentation

Indentation means spaces at the beginning of a line. Python uses indentation to define code blocks.

Example:

```python
if 10 > 5:
    print("Condition is True")
```

Output:

```text
Condition is True
```

Notice the four spaces before `print()`.

Incorrect example:

```python
if 10 > 5:
print("Condition is True")
```

This causes an `IndentationError`.

**Important rule:** Use four spaces for each indentation level.

We will study conditions and indentation in detail on Day 7.

## 11. Important Python commands for Ubuntu

Practice these commands regularly.

| Command | Purpose |
|---|---|
| `python3 --version` | Check Python version |
| `python3` | Open Python interpreter |
| `which python3` | Find Python executable |
| `python3 hello.py` | Execute Python file |
| `nano hello.py` | Create/edit Python file |
| `ls` | List files |
| `pwd` | Current directory |
| `mkdir python-devops` | Create directory |
| `cd python-devops` | Change directory |
| `cat hello.py` | Display file content |

## 12. Hands-on practical exercises

Now you should write these programs yourself.

### Exercise 1: Print your details

Create a file:

```bash
nano mydetails.py
```

Write:

```python
print("Name: Nagarjuna")
print("Role: DevOps Engineer")
print("Experience: 10 Years")
print("Skills: AWS, Linux, Docker")
print("Learning: Python")
```

Execute:

```bash
python3 mydetails.py
```

### Exercise 2: Server information

Create `server_info.py`.

```python
print("Server Name: Web01")
print("Operating System: Ubuntu 24.04")
print("IP Address: 192.168.1.10")
print("Application: Apache")
print("Status: Running")
```

### Exercise 3: Application deployment message

Create `deployment.py`.

```python
print("Starting Deployment")
print("Pulling Code from GitHub")
print("Building Application")
print("Deploying Application")
print("Deployment Successful")
```

Expected output:

```text
Starting Deployment
Pulling Code from GitHub
Building Application
Deploying Application
Deployment Successful
```

### Exercise 4: Create a DevOps project structure

Execute these commands:

```bash
mkdir -p devops-project/scripts
mkdir -p devops-project/logs
mkdir -p devops-project/config

cd devops-project

nano scripts/monitor.py
```

Add:

```python
print("DevOps Automation Project")
print("Server Monitoring Started")
```

Execute:

```bash
python3 scripts/monitor.py
```

Expected output:

```text
DevOps Automation Project
Server Monitoring Started
```

Your directory structure should look like this:

```text
devops-project/
│
├── scripts/
│   └── monitor.py
│
├── logs/
│
└── config/
```
