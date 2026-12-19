# Day 4 – Python Strings and String Methods

**30-Day Python for DevOps Engineer Course**  
**Level:** Beginner

## Today's lesson

Today, you'll learn how to work with text in Python and use it in real DevOps automation tasks, especially Linux log analysis, error detection, server log filtering, and configuration processing.

### Day 4 learning objectives

By the end of this lesson, you should be able to:

- Understand strings and how Python stores text.
- Access characters using indexing.
- Extract text using slicing.
- Combine strings using concatenation.
- Format output using f-strings.
- Use important built-in string methods.
- Read and filter application/server logs.
- Build a small log-analysis automation project.

## 1. What is a string in Python?

A string is a sequence of characters enclosed in quotes.

Strings can contain:

- Letters: `Python`
- Numbers: `12345`
- Special characters: `@#$%`
- Spaces: `Hello World`
- Log messages: `ERROR: Application failed`

Python supports three common ways to define strings:

```python
name = 'Python'
tool = "Jenkins"
message = """This is a
multi-line
string"""
```

**Explanation:**

- Single quotes: `'Python'`
- Double quotes: `"Jenkins"`
- Triple quotes: useful for multi-line text.
- Both single and double quotes work the same for ordinary strings.

### DevOps example

```python
server_name = "web-server-01"
status = "RUNNING"
log_message = "ERROR: Jenkins deployment failed"

print(server_name)
print(status)
print(log_message)
```

**Output:**

```text
web-server-01
RUNNING
ERROR: Jenkins deployment failed
```

Here, we store server names, application statuses, and log messages as strings.

## 2. String indexing

Indexing means accessing an individual character from a string.

Python indexing starts at `0`, not `1`.

Consider:

```python
tool = "Jenkins"
```

| Character | J | e | n | k | i | n | s |
|---|---:|---:|---:|---:|---:|---:|---:|
| Positive index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |

```python
tool = "Jenkins"

print(tool[0])
print(tool[1])
print(tool[2])
print(tool[6])
```

**Output:**

```text
J
e
n
s
```

### Negative indexing

Negative indexing accesses characters from the end.

```python
tool = "Jenkins"

print(tool[-1])
print(tool[-2])
print(tool[-3])
```

**Output:**

```text
s
n
i
```

- `-1` = last character.
- `-2` = second-last character.
- `-3` = third-last character.

**DevOps use case:** Extracting parts of a server identifier or checking the end of a filename.

```python
filename = "application.log"
print(filename[-3:])
```

**Output:**

```text
log
```

## 3. String slicing

Slicing means extracting a portion of a string.

**Syntax:**

```python
string[start:end:step]
```

| Parameter | Meaning |
|---|---|
| `start` | Starting index, included |
| `end` | Ending index, excluded |
| `step` | How many positions to move |

### Example

```python
tool = "Kubernetes"

print(tool[0:4])
print(tool[0:6])
print(tool[4:10])
```

**Output:**

```text
Kube
Kubern
rnetes
```

### More slicing examples

```python
name = "DevOpsEngineer"

print(name[:6])    # Beginning to index 5
print(name[6:])    # Index 6 to the end
print(name[::2])   # Every second character
print(name[::-1])  # Reverse the string
```

**Output:**

```text
DevOps
Engineer
DvpEgie
reenignEsOpveD
```

### Real-time DevOps example: Extract filename extension

```python
filename = "jenkins.log"
extension = filename[-3:]

print("File extension:", extension)
```

**Output:**

```text
File extension: log
```

> **Note:** For real file handling, Python's `pathlib` is safer than relying on a fixed number of characters. We'll cover it later.

## 4. String concatenation

Concatenation means joining two or more strings.

We use the `+` operator.

```python
first_name = "DevOps"
last_name = "Engineer"

full_name = first_name + " " + last_name
print(full_name)
```

**Output:**

```text
DevOps Engineer
```

### Important: String and number concatenation

This causes an error:

```python
server_id = 101
print("Server ID: " + server_id)
```

**Why?** Python cannot directly concatenate a string and an integer.

**Correct approach:**

```python
server_id = 101
print("Server ID: " + str(server_id))
```

**Output:**

```text
Server ID: 101
```

## 5. f-strings – the most useful formatting technique

An f-string allows you to insert variables directly inside a string.

**Syntax:**

```python
f"Text {variable}"
```

### Example

```python
server = "web-server-01"
cpu_usage = 85
status = "WARNING"

print(f"Server: {server}")
print(f"CPU Usage: {cpu_usage}%")
print(f"Status: {status}")
```

**Output:**

```text
Server: web-server-01
CPU Usage: 85%
Status: WARNING
```

### Why f-strings are useful in DevOps

You frequently need to create readable monitoring reports and alerts.

```python
server = "app-server-01"
cpu = 92
memory = 78
disk = 65

print(f"Server: {server}")
print(f"CPU: {cpu}% | Memory: {memory}% | Disk: {disk}%")
```

**Output:**

```text
Server: app-server-01
CPU: 92% | Memory: 78% | Disk: 65%
```

You can also format numbers:

```python
cpu = 92.4567
print(f"CPU Usage: {cpu:.2f}%")
```

**Output:**

```text
CPU Usage: 92.46%
```

## 6. Important Python string methods

String methods are built-in operations that help you modify, search, inspect, and split text.

### A. Case conversion methods

| Method | Purpose | Example |
|---|---|---|
| `upper()` | Convert to uppercase | `"error".upper()` |
| `lower()` | Convert to lowercase | `"ERROR".lower()` |
| `title()` | Capitalize each word | `"hello world".title()` |
| `capitalize()` | Capitalize first character | `"python".capitalize()` |
| `swapcase()` | Reverse letter case | `"PyThOn".swapcase()` |

**Example:**

```python
message = "jenkins deployment failed"

print(message.upper())
print(message.title())
print(message.capitalize())
```

**Output:**

```text
JENKINS DEPLOYMENT FAILED
Jenkins Deployment Failed
Jenkins deployment failed
```

**DevOps use case:** Log messages may contain `error`, `ERROR`, or `Error`. Convert them to lowercase before checking.

```python
log = "ERROR: Docker container stopped"

if "error" in log.lower():
    print("Error detected")
```

### B. Removing spaces and characters

| Method | Purpose |
|---|---|
| `strip()` | Remove leading and trailing whitespace |
| `lstrip()` | Remove whitespace from the left |
| `rstrip()` | Remove whitespace from the right |

**Example:**

```python
server = "   web-server-01   "

print(server.strip())
print(server.lstrip())
print(server.rstrip())
```

**Output:**

```text
web-server-01
web-server-01   
   web-server-01
```

You can also remove specified characters from the ends:

```python
text = "###ERROR###"
print(text.strip("#"))
```

**Output:**

```text
ERROR
```

> **Important:** `strip()` removes matching characters from the ends, not an exact substring.

### C. Searching methods

| Method | Purpose |
|---|---|
| `find()` | Return first matching position, or `-1` |
| `index()` | Return first matching position, or raise `ValueError` |
| `count()` | Count occurrences |
| `startswith()` | Check beginning of string |
| `endswith()` | Check ending of string |

**Example:**

```python
log = "ERROR: Jenkins deployment failed"

print(log.find("Jenkins"))
print(log.count("e"))
print(log.startswith("ERROR"))
print(log.endswith("failed"))
```

**Output:**

```text
7
3
True
True
```

#### `find()` vs `index()`

```python
message = "Docker container started"

print(message.find("Kubernetes"))   # -1
print(message.index("Kubernetes"))  # ValueError
```

Use `find()` when you want to handle a missing match without an exception.

### D. Replacing text

`replace()` replaces one part of a string with another.

**Syntax:**

```python
string.replace(old, new)
```

**Example:**

```python
log = "ERROR: Application failed"
new_log = log.replace("ERROR", "WARNING")

print(new_log)
```

**Output:**

```text
WARNING: Application failed
```

Replace only the first two occurrences:

```python
text = "error error error"
print(text.replace("error", "warning", 2))
```

**Output:**

```text
warning warning error
```

### E. Splitting strings

`split()` divides a string into a list.

**Example:**

```python
servers = "web01,web02,web03"
server_list = servers.split(",")

print(server_list)
```

**Output:**

```text
['web01', 'web02', 'web03']
```

You can split on spaces:

```python
message = "Jenkins deployment failed"
words = message.split()

print(words)
```

**Output:**

```text
['Jenkins', 'deployment', 'failed']
```

### F. Joining strings

`join()` combines a list of strings into one string.

```python
servers = ["web01", "web02", "web03"]
result = ",".join(servers)

print(result)
```

**Output:**

```text
web01,web02,web03
```

Remember:

- `split()` = string to list.
- `join()` = list of strings to string.

### G. Checking string content

| Method | Purpose |
|---|---|
| `isalpha()` | Only alphabetic characters |
| `isdigit()` | Only digit characters |
| `isalnum()` | Only letters and digits |
| `isspace()` | Only whitespace |
| `islower()` | All cased letters lowercase |
| `isupper()` | All cased letters uppercase |
| `istitle()` | Title-case check |

**Example:**

```python
print("Python".isalpha())
print("12345".isdigit())
print("Python123".isalnum())
print("HELLO".isupper())
print("hello".islower())
```

**Output:**

```text
True
True
True
True
True
```

> **Note:** `isdigit()` is not the same as validating every possible numeric format. For example, `-10` and `10.5` are not digit-only strings.

### H. Other useful string methods

| Method | Purpose |
|---|---|
| `len(text)` | Get string length (built-in function) |
| `removeprefix()` | Remove a matching prefix |
| `removesuffix()` | Remove a matching suffix |
| `partition()` | Split into three parts around first separator |
| `rfind()` | Find last occurrence |
| `rindex()` | Find last occurrence or raise error |
| `center()` | Center text in a specified width |
| `ljust()` | Left-align text |
| `rjust()` | Right-align text |
| `zfill()` | Pad numeric-looking text with zeros |

**Examples:**

```python
filename = "application.log"

print(len(filename))
print(filename.removesuffix(".log"))

text = "ERROR: Database unavailable"
print(text.partition(":"))
```

**Output:**

```text
15
application
('ERROR', ':', ' Database unavailable')
```

`len()` is a built-in function, not a string method.

## 7. Important concept: Strings are immutable

Immutable means you cannot change individual characters of an existing string.

**Incorrect:**

```python
name = "Python"
name[0] = "J"
```

This raises a `TypeError`.

**Correct:**

```python
name = "Python"
name = "J" + name[1:]

print(name)
```

**Output:**

```text
Jython
```

Here, Python creates a new string and assigns it to `name`.

## 8. Ubuntu 24.04 practical – Create your Day 4 workspace

Open your Ubuntu terminal.

### Step 1: Create a project directory

```bash
mkdir -p ~/python-devops/day4
cd ~/python-devops/day4
```

**Explanation:**

- `mkdir` creates a directory.
- `-p` creates parent directories if necessary.
- `cd` changes your current directory.

### Step 2: Create your first Python string program

```bash
nano strings.py
```

Add this code:

```python
server_name = "web-server-01"
environment = "production"
status = "RUNNING"

print("Server Information")
print("------------------")
print(f"Server Name: {server_name}")
print(f"Environment: {environment}")
print(f"Status: {status}")
print(f"Server name length: {len(server_name)}")
print(f"Status in lowercase: {status.lower()}")
```

Save with `Ctrl + O`, press `Enter`, and exit with `Ctrl + X`.

### Step 3: Execute the program

```bash
python3 strings.py
```

**Expected output:**

```text
Server Information
------------------
Server Name: web-server-01
Environment: production
Status: RUNNING
Server name length: 13
Status in lowercase: running
```

### Step 4: Check your Python file

```bash
ls -l
cat strings.py
```

These commands show the files in your current directory and display the Python script.

## 9. Real-time DevOps project 1 – Jenkins log analyzer

This project reads a sample Jenkins log file and identifies successful builds, errors, warnings, and failures.

### Step 1: Create a sample log file

```bash
nano jenkins.log
```

Paste:

```text
2026-12-19 09:00:01 INFO Jenkins started
2026-12-19 09:02:15 INFO Build started
2026-12-19 09:03:20 WARNING High memory usage
2026-12-19 09:04:10 ERROR Maven build failed
2026-12-19 09:05:00 INFO Build restarted
2026-12-19 09:06:30 INFO Deployment successful
2026-12-19 09:07:00 ERROR Docker container stopped
```

Save and exit.

### Step 2: Create the analyzer

```bash
nano log_analyzer.py
```

Add:

```python
# Read the Jenkins log file
with open("jenkins.log", "r") as file:
    logs = file.readlines()

# Initialize counters
error_count = 0
warning_count = 0
success_count = 0

# Process every log line
for line in logs:
    # Convert the log to lowercase
    log = line.lower().strip()

    # Identify errors
    if "error" in log or "failed" in log:
        error_count += 1
        print(f"ERROR FOUND: {line.strip()}")

    # Identify warnings
    elif "warning" in log:
        warning_count += 1
        print(f"WARNING FOUND: {line.strip()}")

    # Identify successful operations
    elif "successful" in log:
        success_count += 1
        print(f"SUCCESS: {line.strip()}")

# Display the report
print("\nJENKINS LOG SUMMARY")
print("-------------------")
print(f"Total log lines: {len(logs)}")
print(f"Errors: {error_count}")
print(f"Warnings: {warning_count}")
print(f"Successful operations: {success_count}")
```

### Step 3: Run the analyzer

```bash
python3 log_analyzer.py
```

**Expected summary:**

```text
JENKINS LOG SUMMARY
-------------------
Total log lines: 7
Errors: 2
Warnings: 1
Successful operations: 1
```

### Step 4: Understand the code line by line

| Code | Explanation |
|---|---|
| `open("jenkins.log", "r")` | Opens the log file in read mode |
| `readlines()` | Reads all lines into a list |
| `error_count = 0` | Initializes the error counter |
| `for line in logs` | Processes each log line |
| `lower()` | Converts text to lowercase |
| `strip()` | Removes surrounding whitespace |
| `"error" in log` | Checks whether the log contains error text |
| `error_count += 1` | Increases the error counter |
| `print()` | Displays matching log messages |
| `len(logs)` | Counts the number of lines |

> **Important:** This project analyzes the sample file you created. It does not connect to Jenkins or automatically retrieve live Jenkins logs. Later, we'll learn how to automate real log collection.

## 10. Real-time DevOps project 2 – Apache/Nginx error log filter

Suppose you have a web server log and want to find HTTP errors.

### Step 1: Create a sample access log

```bash
nano access.log
```

Paste:

```text
192.168.1.10 GET /index.html 200
192.168.1.11 GET /login 200
192.168.1.12 GET /dashboard 500
192.168.1.13 GET /api/users 404
192.168.1.14 GET /payment 503
192.168.1.15 GET /home 200
```

### Step 2: Create the Python script

```bash
nano web_log_filter.py
```

Add:

```python
with open("access.log", "r") as file:
    logs = file.readlines()

print("HTTP ERROR LOG REPORT")
print("---------------------")

for line in logs:
    parts = line.split()
    ip_address = parts[0]
    request = parts[1] + " " + parts[2]
    status_code = parts[-1]

    if status_code.startswith("5"):
        print(f"SERVER ERROR: {ip_address} | {request} | {status_code}")

    elif status_code.startswith("4"):
        print(f"CLIENT ERROR: {ip_address} | {request} | {status_code}")
```

### Step 3: Execute

```bash
python3 web_log_filter.py
```

**Expected output:**

```text
HTTP ERROR LOG REPORT
---------------------
SERVER ERROR: 192.168.1.12 | GET /dashboard | 500
CLIENT ERROR: 192.168.1.13 | GET /api/users | 404
SERVER ERROR: 192.168.1.14 | GET /payment | 503
```

### What did we learn?

- `split()` separates each log line into fields.
- `parts[0]` extracts the IP address.
- `parts[1]` and `parts[2]` extract the HTTP method and URL.
- `parts[-1]` extracts the final field, the HTTP status code.
- `startswith("5")` identifies 5xx server errors.
- `startswith("4")` identifies 4xx client errors.

> This is a simplified access-log format for learning. Real Nginx and Apache logs can contain quoted requests, timestamps, and additional fields, so production parsing should use the actual configured log format.

## 11. Real-time DevOps project 3 – Server inventory formatter

You may receive server details as comma-separated text. Let's convert them into a readable report.

Create:

```bash
nano server_inventory.py
```

**Code:**

```python
server_data = "web01,production,running;db01,production,stopped;app01,testing,running"

servers = server_data.split(";")

print("SERVER INVENTORY")
print("----------------")

for server in servers:
    details = server.split(",")

    name = details[0].strip()
    environment = details[1].strip()
    status = details[2].strip().upper()

    print(f"Server: {name}")
    print(f"Environment: {environment}")
    print(f"Status: {status}")
    print("----------------")
```

Run:

```bash
python3 server_inventory.py
```

This demonstrates how Python string methods can process simple server inventory data.

## 12. Common mistakes to avoid

| Mistake | Correct approach |
|---|---|
| `name[10]` when the string has only 5 characters | Check string length and index range |
| Joining strings with an integer using `+` | Convert the integer using `str()` or use an f-string |
| Expecting `replace()` to modify the original string | Assign its returned value |
| Using `index()` when a match may not exist | Use `find()` or an explicit membership check |
| Forgetting that slicing excludes the end index | Remember start is included and end is excluded |
| Expecting `strip()` to remove text from the middle | It removes matching characters at the ends |

One more important point: most string methods return a new string. They do not modify the original string because strings are immutable.

## 13. Day 4 exercises

Try these without looking at the solutions first.

### Exercise 1 – Basic strings

Create variables for:

- Server name
- Environment
- Operating system
- Status

Print them using f-strings.

### Exercise 2 – Indexing

Given:

```python
tool = "Kubernetes"
```

Print:

1. First character.
2. Last character.
3. Third character.
4. Second-last character.

### Exercise 3 – Slicing

Given:

```python
name = "DevOpsEngineer"
```

Extract:

1. `DevOps`
2. `Engineer`
3. Every second character.
4. Reversed string.

### Exercise 4 – String methods

Given:

```python
log = "  ERROR: Jenkins Deployment FAILED  "
```

Perform:

1. Remove surrounding spaces.
2. Convert to lowercase.
3. Replace error with warning.
4. Count how many times `e` appears in the cleaned string.
5. Check whether it starts with `ERROR` before converting it to lowercase.

### Exercise 5 – DevOps log processing

Create a file containing 10 log lines with:

- 4 INFO messages.
- 3 ERROR messages.
- 2 WARNING messages.
- 1 SUCCESS message.

Write a Python program to count each category and print a summary.

---

## Next lesson

**Day 5 – Next topic:** Continue your 30-day Python for DevOps Engineer course with the next lesson in your course plan.

**Practice advice:** Practise the CPU threshold checker and deployment validation programs until you can write them without referring to the notes. These are foundational patterns you will reuse when building real automation scripts.
