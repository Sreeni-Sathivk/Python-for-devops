# Python for DevOps Engineers – Day 19 of 30

**Topic: Python Standard Library – os, sys, time and datetime**

**Day 19 Beginner level**

**Environment: Ubuntu 24.04**
**Workspace:** `~/python-devops/day19`

## 1. Learning objectives

By the end of Day 19, you will understand how to:

Use the os module to interact with the operating system.

Use the sys module to access Python runtime information and command-line arguments.

Use the time module for delays and execution timing.

Use the datetime module to work with dates and timestamps.

Create practical DevOps scripts for server information, log timestamps and deployment execution timing.

These modules are part of Python's standard library, so you do not need to install them with pip.

## 2. Create your Day 19 workspace

Open your Ubuntu terminal:

```bash
mkdir -p ~/python-devops/day19
cd ~/python-devops/day19
pwd

```

**Expected output:**

/home/yourusername/python-devops/day19
Create your first Python file:

```bash
nano os_module.py

```

## 3. Python os module

**What is the os module?**
**The os module allows Python programs to interact with operating-system features.**

DevOps engineers use it for:

- Reading environment variables.

- Checking directories and files.

- Creating directories.

- Reading the current working directory.

- Managing file paths.

- Running OS-dependent automation.

**Import syntax:**

```python
import os

```

### 3.1 Get the current working directory

```python
import os

current_directory = os.getcwd()

print("Current directory:", current_directory)

```

**Explanation:**

```python
import os imports the module.

```
os.getcwd() returns the current working directory.

The returned directory is stored in current_directory.

```python
print() displays it.

```

**Run:**

```bash
python3 os_module.py

```

### 3.2 List files and directories

```python
import os

files = os.listdir(".")

print("Files and directories:")

for item in files:
    print(item)

```
os.listdir(".") lists the contents of the current directory.

**To list another directory:**

```python
import os

files = os.listdir("/etc")

for item in files:
    print(item)

```

### 3.3 Create a directory

```python
import os

directory = "deployment_logs"

if not os.path.exists(directory):
```
    os.mkdir(directory)
```python
    print("Directory created")
else:
    print("Directory already exists")

```

**Important methods:**

| Method | Purpose |
|---|---|
| `os.mkdir()` | Creates one directory |
| `os.makedirs()` | Creates nested directories |
| `os.listdir()` | Lists directory contents |
| `os.getcwd()` | Gets the current directory |
| `os.chdir()` | Changes the Python process directory |
| `os.remove()` | Removes a file |
| `os.rmdir()` | Removes an empty directory |
| `os.rename()` | Renames a file or directory |
| `os.path.exists()` | Checks whether a path exists |
| `os.path.isfile()` | Checks whether a path is a file |
| `os.path.isdir()` | Checks whether a path is a directory |

### 3.4 Read environment variables

Environment variables are important in DevOps because applications often use them for configuration.

Examples include:

- Application environment.

- Database host.

- Port number.

- Deployment environment.

- Cloud region.

```python
import os

username = os.getenv("USER")
home = os.getenv("HOME")

print("Username:", username)
print("Home directory:", home)

```
Expected output will depend on your Ubuntu account.

**Difference between os.getenv() and os.environ[]:**

```python
import os

print(os.getenv("APP_ENV", "development"))

```
If APP_ENV is not defined, this returns development.

```python
import os

print(os.environ["APP_ENV"])

```
If APP_ENV does not exist, this raises KeyError.

**Set an environment variable in Ubuntu:**

```bash
export APP_ENV=production
python3 os_module.py

```
The variable is available to programs started from that terminal session.

### 3.5 Check whether a file or directory exists

```python
import os

path = "/etc/hosts"

if os.path.exists(path):
    print("Path exists")

    if os.path.isfile(path):
        print("It is a file")

    elif os.path.isdir(path):
        print("It is a directory")
else:
    print("Path does not exist")

```
This is useful when writing deployment scripts that must verify configuration files before proceeding.

## 4. Python sys module

**What is the sys module?**
**The sys module provides access to Python interpreter and runtime information.**

DevOps use cases include:

Checking Python version.

Reading command-line arguments.

Exiting scripts with success or failure codes.

Accessing interpreter paths.

Passing parameters to automation scripts.

**Import:**

```python
import sys

```

### 4.1 Check Python version

Create sys_module.py:

```python
import sys

print("Python version:")
print(sys.version)

print("Python version information:")
print(sys.version_info)

```

**Run:**

```bash
python3 sys_module.py

```

### 4.2 Read command-line arguments

Command-line arguments allow users to pass values when running Python scripts.

Create arguments.py:

```python
import sys

print("Script name:", sys.argv[0])

print("All arguments:", sys.argv)

if len(sys.argv) > 1:
    server_name = sys.argv[1]
    print("Server name:", server_name)
else:
    print("Please provide a server name")

```

**Run:**

```bash
python3 arguments.py web-server-01

```

**Example output:**

Script name: arguments.py
All arguments: ['arguments.py', 'web-server-01']
Server name: web-server-01

**Explanation:**

sys.argv contains the command-line arguments.

sys.argv[0] is the script name.

sys.argv[1] is the first argument supplied by the user.

len(sys.argv) tells us how many arguments are present.

Try another example:

```bash
python3 arguments.py database-server

```

### 4.3 Exit a Python script

Python scripts can return exit codes to the operating system.

Conventionally:

0 means success.

A non-zero value means failure.

Create exit_example.py:

```python
import sys

deployment_status = "failed"

if deployment_status == "success":
    print("Deployment completed")
```
    sys.exit(0)
```python
else:
    print("Deployment failed")
```
    sys.exit(1)

**Run:**

```bash
python3 exit_example.py
echo $?

```

**Expected output:**

Deployment failed
```python
1
echo $? displays the exit status of the previous command.

```
DevOps connection: Jenkins and other CI/CD systems can use a script's exit status to decide whether a pipeline stage should succeed or fail.

## 5. Python time module

**What is the time module?**
**The time module provides functions for working with time, including:**

Pausing program execution.

Measuring execution duration.

Getting the current Unix timestamp.

Formatting time values.

**Import:**

```python
import time

```

### 5.1 Use time.sleep()

time.sleep() pauses the program for a specified number of seconds.

```python
import time

print("Deployment starting")

```
time.sleep(3)

```python
print("Deployment completed")

```

**Expected output:**

Deployment starting
Deployment completed
There will be a three-second pause between the messages.

DevOps use case: Waiting between health-check retries.

```python
import time

for attempt in range(1, 4):
    print("Checking application health:", attempt)
```
    time.sleep(2)

```python
print("Health-check attempts completed")

```
This example performs three simulated checks, with a two-second pause between checks.

### 5.2 Get the current timestamp

A Unix timestamp represents the number of seconds elapsed since 1 January 1970 UTC.

```python
import time

timestamp = time.time()

print("Unix timestamp:", timestamp)

```
The exact value changes whenever you run the program.

### 5.3 Measure script execution time

Use time.time() to calculate elapsed time.

```python
import time

start_time = time.time()

print("Starting deployment task")

```
time.sleep(3)

```python
print("Deployment task completed")

end_time = time.time()

execution_time = end_time - start_time

print("Execution time:", execution_time, "seconds")

```
Expected execution time is approximately three seconds.

For measuring elapsed durations in production scripts, time.perf_counter() is generally a better choice because it is designed for performance measurement.

```python
import time

start = time.perf_counter()

```
time.sleep(2)

```python
end = time.perf_counter()

print("Task duration:", round(end - start, 2), "seconds")

```

### 5.4 Format the current time

```python
import time

current_time = time.localtime()

formatted_time = time.strftime(
```
    "%Y-%m-%d %H:%M:%S",
    current_time
)

```python
print("Current time:", formatted_time)

```

**Common format codes:**

Code

Meaning

Example

%Y

Four-digit year

2026

%m

Month

12

%d

Day

21

%H

Hour (24-hour)

18

%M

Minute

30

%S

Second

45

%A

Weekday name

Monday

%B

Month name

December

## 6. Python datetime module

**What is the datetime module?**
**The datetime module provides classes for handling dates and times.**

DevOps engineers use it for:

Creating timestamped log files.

Recording deployment start and end times.

Checking certificate expiration dates.

Calculating backup ages.

Generating date-based reports.

**Import:**

```python
import datetime

```

### 6.1 Get the current date

```python
from datetime import date

today = date.today()

print("Today's date:", today)

```

### 6.2 Get the current date and time

```python
from datetime import datetime

current_datetime = datetime.now()

print("Current date and time:", current_datetime)

```
datetime.now() uses the machine's local timezone setting.

### 6.3 Format date and time with strftime()

```python
from datetime import datetime

now = datetime.now()

formatted = now.strftime("%d-%m-%Y %H:%M:%S")

print("Formatted date:", formatted)

```

**Example output:**

Formatted date: 21-12-2026 18:30:45
The displayed time depends on when you run the script.

### 6.4 Convert a string into a date using strptime()

Sometimes dates arrive as strings from configuration files, APIs or user input.

```python
from datetime import datetime

date_string = "2026-12-21"

converted_date = datetime.strptime(
```
    date_string,
    "%Y-%m-%d"
)

```python
print("Converted date:", converted_date)
print("Year:", converted_date.year)
print("Month:", converted_date.month)
print("Day:", converted_date.day)

```
Important difference:

strftime() converts a date/time object into a formatted string.

strptime() parses a string into a date/time object.

### 6.5 Add days using timedelta

timedelta represents a duration.

```python
from datetime import datetime, timedelta

today = datetime.now()

backup_date = today + timedelta(days=7)

print("Today:", today)
print("Backup reminder date:", backup_date)

```
You can also subtract days:

```python
from datetime import datetime, timedelta

today = datetime.now()

previous_date = today - timedelta(days=7)

print("Seven days ago:", previous_date)

```

### 6.6 Calculate the difference between two dates

```python
from datetime import date

deployment_date = date(2026, 12, 15)
today = date.today()

difference = today - deployment_date

print("Days since deployment:", difference.days)

```
The result depends on the actual date when you run the script.

### 6.7 Timezone-aware date and time

For cloud and distributed systems, timezone-aware timestamps are important.

Use timezone.utc when you need UTC:

```python
from datetime import datetime, timezone

utc_time = datetime.now(timezone.utc)

print("UTC time:", utc_time)

```
For a named timezone such as Asia/Kolkata, Python provides zoneinfo:

```python
from datetime import datetime
from zoneinfo import ZoneInfo

india_time = datetime.now(ZoneInfo("Asia/Kolkata"))

print("India time:", india_time)

```
This is preferable to manually adding a fixed number of hours when working with named timezones.

## 7. Practical project 1 – Server information script

Objective: Collect basic operating-system and Python environment information.

**Create:**

```bash
nano server_info.py

```

**Code:**

```python
import os
import sys
import platform
from datetime import datetime

print("===== SERVER INFORMATION =====")

print("Hostname:", platform.node())

print("Operating System:", platform.system())

print("OS Release:", platform.release())

print("Python Version:", sys.version.split()[0])

print("Current User:", os.getenv("USER", "Unknown"))

print("Home Directory:", os.path.expanduser("~"))

print("Current Directory:", os.getcwd())

print("Report Generated:", datetime.now().strftime(
```
    "%Y-%m-%d %H:%M:%S"
))

```python
print("==============================")

```

**Run:**

```bash
python3 server_info.py

```

**Explanation:**

platform.node() returns the hostname.

platform.system() returns the operating-system name.

platform.release() returns the OS release.

sys.version provides Python version information.

os.getenv() reads an environment variable.

os.path.expanduser("~") expands the home directory.

os.getcwd() returns the current working directory.

datetime.now() gets the local date and time.

This reports information about the machine running the script. It does not connect to or inspect remote servers.

## 8. Practical project 2 – Timestamped deployment log

Objective: Record deployment events with timestamps.

**Create:**

```bash
nano deployment_log.py

```

**Code:**

```python
from datetime import datetime

log_file = "deployment.log"

def write_log(message):
    timestamp = datetime.now().strftime(
```
        "%Y-%m-%d %H:%M:%S"
    )

```python
    with open(log_file, "a", encoding="utf-8") as file:
```
        file.write(f"[{timestamp}] {message}\n")

write_log("Deployment started")
write_log("Application files copied")
write_log("Application configuration completed")
write_log("Deployment finished")

```python
print("Deployment log created successfully")

```

**Run:**

```bash
python3 deployment_log.py
cat deployment.log

```

**Example output:**

[2026-12-21 18:30:45] Deployment started
[2026-12-21 18:30:45] Application files copied
[2026-12-21 18:30:45] Application configuration completed
[2026-12-21 18:30:45] Deployment finished
Your actual timestamps will differ.

Why use append mode ("a")?

It adds new entries to the end of the file without deleting previous log entries.

## 9. Practical project 3 – Deployment execution-time monitor

Objective: Calculate how long a simulated deployment takes.

**Create:**

```bash
nano deployment_timer.py

```

**Code:**

```python
import time
from datetime import datetime

print("Deployment started")

start_time = time.perf_counter()

start_datetime = datetime.now()

print("Start time:", start_datetime)

# Simulated deployment tasks
print("Step 1: Preparing application")
```
time.sleep(2)

```python
print("Step 2: Deploying application")
```
time.sleep(3)

```python
print("Step 3: Validating application")
```
time.sleep(2)

```python
end_time = time.perf_counter()

end_datetime = datetime.now()

execution_time = end_time - start_time

print("End time:", end_datetime)

print("Deployment completed")

print("Total execution time:",
```
      round(execution_time, 2), "seconds")

**Run:**

```bash
python3 deployment_timer.py

```
Expected execution time is approximately seven seconds.

Real-world DevOps application: This technique can measure the duration of deployment steps, backup jobs, test executions and automation scripts. The sleep() calls here only simulate work.

## 10. Practical project 4 – Backup age checker

Objective: Check how many days have passed since a backup date.

**Create:**

```bash
nano backup_age.py

```

**Code:**

```python
from datetime import datetime, date

backup_date_string = "2026-12-15"

backup_date = datetime.strptime(
```
    backup_date_string,
    "%Y-%m-%d"
).date()

```python
today = date.today()

backup_age = (today - backup_date).days

print("Backup date:", backup_date)
print("Today's date:", today)
print("Backup age:", backup_age, "days")

if backup_age > 7:
    print("WARNING: Backup is older than 7 days")
else:
    print("Backup is within the expected age")

```

**Run:**

```bash
python3 backup_age.py

```
Try changing the backup date and observe the result.

Important: This example checks a hardcoded date. It does not inspect the actual age or integrity of a backup file.

## 11. Practical project 5 – Command-line deployment report

This combines sys, datetime and os.

**Create:**

```bash
nano deployment_report.py

```

**Code:**

```python
import sys
import os
from datetime import datetime

if len(sys.argv) != 3:
    print("Usage: python3 deployment_report.py APP_NAME ENVIRONMENT")
```
    sys.exit(1)

```python
app_name = sys.argv[1]
environment = sys.argv[2]

timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

report_directory = "reports"

```
os.makedirs(report_directory, exist_ok=True)

```python
report_file = os.path.join(
```
    report_directory,
    "deployment_report.txt"
)

```python
with open(report_file, "a", encoding="utf-8") as file:
```
    file.write(f"Application: {app_name}\n")
    file.write(f"Environment: {environment}\n")
    file.write(f"Generated: {timestamp}\n")
    file.write("--------------------------\n")

```python
print("Deployment report generated:", report_file)

```
sys.exit(0)

**Run:**

```bash
python3 deployment_report.py department-app production

```
Check:

```bash
cat reports/deployment_report.txt

```
Try running it without arguments:

```bash
python3 deployment_report.py

```
It should display the usage instructions and exit with status 1.

## 12. Important differences to remember

Function

Module

Purpose

os.getcwd()

os

Current working directory

os.getenv()

os

Read environment variable

os.listdir()

os

List directory contents

sys.argv

sys

Command-line arguments

sys.exit()

sys

Exit Python program

sys.version

sys

Python version

time.sleep()

time

Pause execution

time.time()

time

Unix timestamp

time.perf_counter()

time

Measure elapsed duration

datetime.now()

datetime

Current local date/time

datetime.strptime()

datetime

Parse a date string

datetime.strftime()

datetime

Format a date/time

timedelta()

datetime

Represent a duration

## 13. Exercises with solutions

### Exercise 1 – Current directory

Write a program to display the current working directory.

**Solution:**

```python
import os

print("Current directory:", os.getcwd())

```

### Exercise 2 – Python version

Display the installed Python version.

**Solution:**

```python
import sys

print("Python version:", sys.version)

```

### Exercise 3 – Wait for five seconds

**Solution:**

```python
import time

print("Starting...")
```
time.sleep(5)
```python
print("Completed!")

```

### Exercise 4 – Display current date in DD-MM-YYYY format

**Solution:**

```python
from datetime import datetime

today = datetime.now()

print(today.strftime("%d-%m-%Y"))

```

### Exercise 5 – Read an application environment variable

**Solution:**

```python
import os

environment = os.getenv("APP_ENV", "development")

print("Application environment:", environment)

```

**Run:**

```bash
export APP_ENV=production
python3 exercise5.py

```

### Exercise 6 – Accept a server name from the terminal

**Solution:**

```python
import sys

if len(sys.argv) < 2:
    print("Please provide server name")
```
    sys.exit(1)

```python
server = sys.argv[1]

print("Server:", server)

```

**Run:**

```bash
python3 exercise6.py web01

```

### Exercise 7 – Calculate deployment duration

**Solution:**

```python
import time

start = time.perf_counter()

```
time.sleep(2)

```python
end = time.perf_counter()

print("Duration:", round(end - start, 2), "seconds")

```

## 14. Day 19 interview questions and answers

## 1. What is the os module?

It provides functions to interact with operating-system features such as directories, files and environment variables.

## 2. What is os.getcwd()?

It returns the current working directory.

## 3. What is os.listdir()?

It lists files and directories inside a specified directory.

## 4. What is os.getenv()?

It reads an environment variable and optionally returns a default value if it is missing.

## 5. What is the sys module?

It provides access to Python interpreter and runtime information.

## 6. What is sys.argv?

It is a list containing command-line arguments passed to a Python script.

## 7. What is sys.exit(0)?

It exits the script with a success status code.

## 8. What is the difference between exit codes 0 and 1?

0 conventionally means success; 1 conventionally indicates failure.

## 9. What is the time module?

It provides functions for time-related operations, such as delays and timestamps.

## 10. What does time.sleep(5) do?

It pauses program execution for approximately five seconds.

## 11. What is time.perf_counter()?

It provides a high-resolution performance counter suitable for measuring elapsed time.

## 12. What is the datetime module?

It provides classes for manipulating dates and times.

## 13. Difference between strftime() and strptime()?

strftime() formats a date/time object as a string; strptime() parses a string into a date/time object.

## 14. What is timedelta()?

It represents a duration between dates or times.

## 15. What is a Unix timestamp?

It represents elapsed seconds since the Unix epoch, 1 January 1970 UTC.

## 16. Why are timestamps important in DevOps?

They help track deployments, logs, backups, monitoring events and failures.

## 17. What is the difference between local time and UTC?

Local time follows a configured timezone; UTC is a global reference time.

## 18. How do you create nested directories?

os.makedirs("app/logs/archive", exist_ok=True)

## 19. How can you pass an application name to a Python script?

Use sys.argv.

## 20. How can Python calculate deployment execution time?

Record a start value and end value using time.perf_counter() and subtract them.

## 15. Knowledge check

### Day 19 quiz

0/5 answered

## 1. Which function returns the current working directory?

os.getcwd()

os.listdir()

sys.argv

## 2. Which module provides command-line arguments?

datetime

sys

time

## 3. Which function pauses execution?

time.wait()

time.pause()

time.sleep()

## 4. Which method converts a date object into a formatted string?

strftime()

strptime()

timedelta()

## 5. Which function is best suited to measuring elapsed execution time?

datetime.date()

time.perf_counter()

os.getcwd()

## 16. Day 19 completion checklist

**Your progress**

0/10

Understand the os module

Use os.getcwd() and os.listdir()

Read environment variables using os.getenv()

Understand sys.argv and sys.exit()

Use time.sleep()

Measure execution duration using time.perf_counter()

Format dates using strftime()

Parse dates using strptime()

Understand timedelta()

Complete all five practical projects

## 17. Day 20 preview

**Topic: Python Regular Expressions (re module)**

Next lesson will cover:

What are regular expressions?

re module introduction.

re.search()

re.match()

re.findall()

re.sub()

re.split()

Regex patterns and special characters.

Extract IP addresses from logs.

Find ERROR and WARNING messages.

DevOps log analysis mini-project.

Interview questions and exercises.

Real-world project: Build a Python log analyzer that extracts IP addresses, timestamps, error messages and warning messages from application logs.
