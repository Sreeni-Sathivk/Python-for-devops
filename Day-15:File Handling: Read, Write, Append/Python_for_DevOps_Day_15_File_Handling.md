# Python for DevOps Engineers – Day 15 of 30

**Level:** Beginner  
**Topic:** Python File Handling – Read, Write, Append, Create and Process Files  
**Environment:** Ubuntu 24.04  
**Course:** 30-Day Python for DevOps Engineers  
**Workspace:** `~/python-devops/day15`

## 1. What is file handling in Python?

File handling means using Python programs to create, read, write, update and delete files.

As a DevOps Engineer, you frequently work with files such as:

- Application logs
- Server configuration files
- Deployment reports
- Jenkins build logs
- Docker configuration files
- Kubernetes YAML files
- CSV server inventories
- Backup files

For example, suppose you have an application log file:

```text
INFO Application started
INFO Database connected
WARNING High memory usage
ERROR Database connection failed
INFO Application stopped
```

Python can read this file and identify errors automatically.

## 2. File handling workflow

1. **Python program** – starts the file operation.
2. **Open file** – opens a file in the required mode.
3. **Read, write or append** – performs the required operation.
4. **Process** – analyzes or transforms file content.
5. **Close file / release resources** – ensures resources are released.

## 3. Create your Day 15 workspace

Open Ubuntu terminal.

```bash
mkdir -p ~/python-devops/day15
cd ~/python-devops/day15
```

Check your directory:

```bash
pwd
```

Expected output:

```text
/home/your-username/python-devops/day15
```

## 4. Python `open()` function

Python uses the `open()` function to open files.

Syntax:

```python
file = open("filename.txt", "mode")
```

Parameters:

- `filename.txt`: Name or path of the file.
- `mode`: Specifies what operation you want to perform.

### Important file modes

| Mode | Meaning | Behaviour |
|---|---|---|
| `r` | Read | Reads an existing file |
| `w` | Write | Creates or overwrites a file |
| `a` | Append | Adds content at the end |
| `x` | Create | Creates a new file; fails if it exists |
| `r+` | Read and write | Requires an existing file |
| `w+` | Read and write | Creates or truncates a file |
| `a+` | Read and append | Creates if missing; writes at end |
| `rb` | Read binary | Reads binary data |
| `wb` | Write binary | Writes binary data |

**Important:** `w` deletes the existing file contents before writing. Be careful when using it on production files.

## 5. Write data into a file

Let's create a Python script.

```bash
nano write_file.py
```

Add:

```python
file = open("server.txt", "w")
file.write("Server Name: Web01\n")
file.write("IP Address: 192.168.1.10\n")
file.write("Status: Running\n")
file.close()

print("File created successfully")
```

Run:

```bash
python3 write_file.py
```

Expected output:

```text
File created successfully
```

Check the file:

```bash
cat server.txt
```

Expected output:

```text
Server Name: Web01
IP Address: 192.168.1.10
Status: Running
```

### Line-by-line explanation

```python
file = open("server.txt", "w")
```

Opens `server.txt` in write mode. If the file does not exist, Python creates it.

```python
file.write("Server Name: Web01\n")
```

Writes text into the file. `\n` moves to the next line.

```python
file.close()
```

Closes the file and releases its resources.

## 6. Read data from a file

Create:

```bash
nano read_file.py
```

Code:

```python
file = open("server.txt", "r")
data = file.read()
print(data)
file.close()
```

Run:

```bash
python3 read_file.py
```

Expected output:

```text
Server Name: Web01
IP Address: 192.168.1.10
Status: Running
```

### Understanding `read()`

The `read()` method reads the file contents and returns them as a string.

Example:

```python
file = open("server.txt", "r")
content = file.read()
print(type(content))
print(content)
file.close()
```

Expected output starts with:

```text
<class 'str'>
```

## 7. Read one line using `readline()`

The `readline()` method reads one line at a time.

Create:

```bash
nano read_line.py
```

Code:

```python
file = open("server.txt", "r")
line1 = file.readline()
line2 = file.readline()
print(line1)
print(line2)
file.close()
```

Run:

```bash
python3 read_line.py
```

Output:

```text
Server Name: Web01

IP Address: 192.168.1.10
```

Each call to `readline()` reads the next line.

## 8. Read all lines using `readlines()`

The `readlines()` method returns all lines as a list.

```python
file = open("server.txt", "r")
lines = file.readlines()
print(lines)
file.close()
```

Expected output:

```text
['Server Name: Web01\n', 'IP Address: 192.168.1.10\n', 'Status: Running\n']
```

Remember:

- `read()` returns a string.
- `readline()` returns one line.
- `readlines()` returns a list of lines.

## 9. Append data using `a` mode

Suppose you want to add another server status without deleting existing data.

Create:

```bash
nano append_file.py
```

Code:

```python
file = open("server.txt", "a")
file.write("Environment: Production\n")
file.close()

print("New information added")
```

Run:

```bash
python3 append_file.py
```

Verify:

```bash
cat server.txt
```

Expected output:

```text
Server Name: Web01
IP Address: 192.168.1.10
Status: Running
Environment: Production
```

**Important difference:**

- `w` overwrites existing contents.
- `a` preserves existing contents and adds new data at the end.

## 10. Create a file using `x` mode

The `x` mode creates a new file only if it doesn't already exist.

Create a script named `create_file.py`:

```python
file = open("deployment.txt", "x")
file.write("Deployment started\n")
file.close()

print("New file created")
```

Run once:

```bash
python3 create_file.py
```

If you run the same program again, Python raises:

```text
FileExistsError
```

This prevents accidentally overwriting an existing file.

## 11. The `with open()` statement – Best practice

In professional Python scripts, prefer `with open()`.

Why?

- Automatically closes the file.
- Reduces resource leaks.
- Cleaner code.
- Safer when an exception occurs.

Syntax:

```python
with open("filename.txt", "mode") as file:
    # Perform file operations
```

Example:

```bash
nano with_open.py
```

Code:

```python
with open("server.txt", "r") as file:
    data = file.read()

print(data)
```

Run:

```bash
python3 with_open.py
```

Notice that we don't need to call `file.close()` manually.

**Interview question:** Why is `with open()` preferred over normal `open()`?

**Answer:** It uses a context manager to automatically close the file when the block exits, including when an exception occurs.

## 12. `write()` vs `writelines()`

### Using `write()`

```python
with open("servers.txt", "w") as file:
    file.write("Web01\n")
    file.write("Web02\n")
    file.write("DB01\n")
```

### Using `writelines()`

```python
servers = [
    "Web01\n",
    "Web02\n",
    "DB01\n",
]

with open("servers.txt", "w") as file:
    file.writelines(servers)
```

**Important:** `writelines()` does not automatically insert newline characters. Include `\n` in each string when required.

## 13. Process a DevOps log file

Now let's perform a real-world-style DevOps exercise.

Imagine an application generates this log.

Create the file:

```bash
nano application.log
```

Add:

```text
INFO Application started
INFO Database connected
WARNING High memory usage
ERROR Database connection failed
INFO Restarting application
ERROR Application crashed
INFO Application stopped
```

### Count ERROR and WARNING messages

Create:

```bash
nano log_analyzer.py
```

Code:

```python
error_count = 0
warning_count = 0

with open("application.log", "r") as file:
    for line in file:
        if "ERROR" in line:
            error_count += 1
        elif "WARNING" in line:
            warning_count += 1

print("Log Analysis Report")
print("-------------------")
print(f"Total Errors: {error_count}")
print(f"Total Warnings: {warning_count}")
```

Run:

```bash
python3 log_analyzer.py
```

Expected output:

```text
Log Analysis Report
-------------------
Total Errors: 2
Total Warnings: 1
```

### Explanation

```python
error_count = 0
warning_count = 0
```

Initializes two counters.

```python
with open("application.log", "r") as file:
```

Opens the application log in read mode.

```python
for line in file:
```

Reads each line one at a time. This is memory-efficient for large log files.

```python
if "ERROR" in line:
```

Checks whether the line contains the word `ERROR`.

```python
error_count += 1
```

Increases the error counter by one.

```python
elif "WARNING" in line:
```

Checks for warning messages when the line does not contain `ERROR`.

## 14. Real-time style project: Server deployment report

Let's create a deployment report automatically.

Create:

```bash
nano deployment_report.py
```

Code:

```python
servers = [
    {"name": "Web01", "status": "SUCCESS"},
    {"name": "Web02", "status": "FAILED"},
    {"name": "DB01", "status": "SUCCESS"},
    {"name": "App01", "status": "FAILED"},
]

success_count = 0
failed_count = 0

with open("deployment_report.txt", "w") as file:
    file.write("DEPLOYMENT REPORT\n")
    file.write("=================\n")

    for server in servers:
        name = server["name"]
        status = server["status"]

        file.write(f"Server: {name} | Status: {status}\n")

        if status == "SUCCESS":
            success_count += 1
        else:
            failed_count += 1

    file.write("\nSUMMARY\n")
    file.write(f"Successful: {success_count}\n")
    file.write(f"Failed: {failed_count}\n")

print("Deployment report generated")
```

Run:

```bash
python3 deployment_report.py
```

Check:

```bash
cat deployment_report.txt
```

Expected output:

```text
DEPLOYMENT REPORT
=================
Server: Web01 | Status: SUCCESS
Server: Web02 | Status: FAILED
Server: DB01 | Status: SUCCESS
Server: App01 | Status: FAILED

SUMMARY
Successful: 2
Failed: 2
```

<badge color="success">Project completed</badge>

You have created a deployment report using Python file handling.

**Note:** This project uses sample server statuses, not live server checks.

## 15. Handle file errors

What happens if a file does not exist?

Example:

```python
try:
    with open("missing.txt", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("File does not exist")
```

Output:

```text
File does not exist
```

Other useful exceptions:

| Exception | Meaning |
|---|---|
| `FileNotFoundError` | File does not exist |
| `PermissionError` | Insufficient file permissions |
| `IsADirectoryError` | Tried to open a directory as a file |
| `UnicodeDecodeError` | File cannot be decoded using the selected encoding |
| `OSError` | General operating system file error |

For text files, specify encoding when appropriate:

```python
with open("application.log", "r", encoding="utf-8") as file:
    content = file.read()
```

This connects directly to Day 14 exception handling.

## 16. Practical Ubuntu file commands

| Command | Purpose |
|---|---|
| `touch file.txt` | Create empty file |
| `cat file.txt` | Display contents |
| `less file.txt` | View file page by page |
| `head file.txt` | Display first 10 lines |
| `tail file.txt` | Display last 10 lines |
| `tail -f file.txt` | Follow a growing log |
| `wc -l file.txt` | Count lines |
| `grep ERROR file.txt` | Find error lines |
| `ls -l file.txt` | View file permissions |
| `chmod 644 file.txt` | Change permissions |

Try:

```bash
grep ERROR application.log
```

Expected output:

```text
ERROR Database connection failed
ERROR Application crashed
```

## 17. Complete Day 15 practice

Run the following commands to review your workspace:

```bash
cd ~/python-devops/day15

ls -l
```

Your workspace should contain files similar to:

```text
day15/
├── server.txt
├── servers.txt
├── application.log
├── deployment_report.txt
├── write_file.py
├── read_file.py
├── read_line.py
├── append_file.py
├── with_open.py
├── log_analyzer.py
└── deployment_report.py
```

## 18. Exercises with solutions

**Exercise 1:** Create a file named `employee.txt` and write your name, department and experience into it.

Solution:

```python
with open("employee.txt", "w") as file:
    file.write("Name: DevOps Engineer\n")
    file.write("Department: IT\n")
    file.write("Experience: 5 Years\n")
```

**Exercise 2:** Read the contents of `employee.txt`.

Solution:

```python
with open("employee.txt", "r") as file:
    print(file.read())
```

**Exercise 3:** Append a new line to the employee file.

Solution:

```python
with open("employee.txt", "a") as file:
    file.write("Skills: Linux, Python, Jenkins\n")
```

**Exercise 4:** Count the number of lines in `application.log`.

Solution:

```python
with open("application.log", "r") as file:
    lines = file.readlines()

print("Total lines:", len(lines))
```

**Exercise 5:** Print only ERROR messages from the log.

Solution:

```python
with open("application.log", "r") as file:
    for line in file:
        if "ERROR" in line:
            print(line.strip())
```

## 19. 20 Python file handling interview questions

1. What is file handling in Python?
2. What is the purpose of `open()`?
3. What are the different file modes?
4. What is the difference between `r` and `w`?
5. What is the difference between `w` and `a`?
6. What does `x` mode do?
7. What is the purpose of `close()`?
8. Why is `with open()` preferred?
9. What does `read()` return?
10. What is the difference between `read()` and `readline()`?
11. What is the difference between `readline()` and `readlines()`?
12. What is the purpose of `write()`?
13. What is the purpose of `writelines()`?
14. Does `writelines()` automatically add newlines?
15. How do you handle a missing file?
16. What is `FileNotFoundError`?
17. How do you read a large log file efficiently?
18. How do you count ERROR messages in a log?
19. What is the purpose of the `encoding` parameter?
20. How can Python file handling help automate DevOps tasks?

## 20. Interactive knowledge check

**Day 15 Quiz**

Select one answer for each question.

1. Which mode overwrites existing file contents?
   - `r`
   - `w`
   - `a`
   - `x`

2. Which method reads the entire file as a string?
   - `read()`
   - `readline()`
   - `readlines()`
   - `write()`

3. Which mode adds data at the end of a file?
   - `r`
   - `w`
   - `a`
   - `x`

4. What is the recommended way to open files?
   - `open()` without closing
   - `with open()`
   - `print()`
   - `input()`

5. Does `writelines()` automatically add newline characters?
   - Yes
   - No

## 21. Day 15 completion checklist

- [ ] Understand Python file handling.
- [ ] Understand `r`, `w`, `a` and `x` modes.
- [ ] Create and write files.
- [ ] Read files using `read()`, `readline()` and `readlines()`.
- [ ] Append data to existing files.
- [ ] Use `with open()` context manager.
- [ ] Understand `write()` and `writelines()`.
- [ ] Analyze application log files.
- [ ] Generate deployment reports.
- [ ] Handle file-related exceptions.
