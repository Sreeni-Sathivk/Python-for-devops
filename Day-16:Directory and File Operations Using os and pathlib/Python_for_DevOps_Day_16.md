# Python for DevOps Engineers -- Day 16 of 30

**Topic:** Python `os` and `pathlib` Modules -- File and Directory
Automation\
**Environment:** Ubuntu 24.04\
**Level:** Beginner\
**Workspace:** `~/python-devops/day16`

------------------------------------------------------------------------

## 1. Introduction

As a DevOps Engineer, you work with files and directories every day.
Common tasks include:

-   Creating application log directories.
-   Checking whether configuration files exist.
-   Creating backup folders.
-   Renaming deployment files.
-   Deleting temporary files.
-   Listing server log files.
-   Automating directory structures.

Python provides two important modules:

1.  `os` -- interacts with the operating system.
2.  `pathlib` -- provides an object-oriented way to work with file and
    directory paths.

Example application structure:

``` text
/opt/application/
    logs/
        application.log
        error.log
    backups/
    config/
        application.conf
```

Python can automate the creation and management of this structure.

## 2. Understand the `os` module

The `os` module is part of Python's standard library.

``` python
import os
```

Important functions:

  Function             Purpose
  -------------------- -------------------------------------
  `os.getcwd()`        Get current working directory
  `os.chdir()`         Change working directory
  `os.listdir()`       List files and directories
  `os.mkdir()`         Create one directory
  `os.makedirs()`      Create nested directories
  `os.remove()`        Delete a file
  `os.rename()`        Rename a file or directory
  `os.rmdir()`         Remove an empty directory
  `os.path.exists()`   Check whether a path exists
  `os.path.isfile()`   Check whether a path is a file
  `os.path.isdir()`    Check whether a path is a directory

## 3. Create your Day 16 workspace

``` bash
mkdir -p ~/python-devops/day16
cd ~/python-devops/day16
pwd
```

Expected output will look similar to:

``` text
/home/your-username/python-devops/day16
```

## 4. `os.getcwd()` -- Get current directory

Create `current_directory.py`:

``` python
import os

current_path = os.getcwd()

print("Current working directory:")
print(current_path)
```

Run:

``` bash
python3 current_directory.py
```

`os.getcwd()` returns the current working directory of the Python
process.

## 5. `os.chdir()` -- Change directory

Create `change_directory.py`:

``` python
import os

print("Before changing directory:")
print(os.getcwd())

os.chdir("/tmp")

print("After changing directory:")
print(os.getcwd())
```

Run:

``` bash
python3 change_directory.py
```

`os.chdir()` changes the working directory of the current Python
process, not the parent Ubuntu terminal.

## 6. `os.listdir()` -- List files and directories

Create `list_files.py`:

``` python
import os

files = os.listdir(".")

print("Files and directories:")

for item in files:
    print(item)
```

Run:

``` bash
python3 list_files.py
```

You can also list a specified directory:

``` python
import os

files = os.listdir("/tmp")

for item in files:
    print(item)
```

**DevOps use case:** List log files inside an application log directory.

## 7. `os.mkdir()` -- Create a directory

Create `create_directory.py`:

``` python
import os

directory = "logs"

if not os.path.exists(directory):
    os.mkdir(directory)
    print("Directory created successfully")
else:
    print("Directory already exists")
```

Run:

``` bash
python3 create_directory.py
ls -l
```

`os.mkdir()` creates one directory. It raises `FileExistsError` if the
directory already exists.

## 8. `os.makedirs()` -- Create nested directories

Suppose you need this structure:

``` text
application/
    logs/
        production/
    backups/
        daily/
    config/
```

Create `create_nested_directories.py`:

``` python
import os

directory = "application/logs/production"

os.makedirs(directory, exist_ok=True)

print("Nested directories created successfully")
```

Run:

``` bash
python3 create_nested_directories.py
find application -type d
```

Expected directory listing:

``` text
application
application/logs
application/logs/production
```

### Difference between `mkdir()` and `makedirs()`

  `os.mkdir()`                  `os.makedirs()`
  ----------------------------- ---------------------------------------
  Creates one directory         Creates nested directories
  Parent directory must exist   Can create missing parent directories
  No `exist_ok` parameter       Supports `exist_ok=True`

## 9. `os.path.exists()` -- Check whether a path exists

Create `check_path.py`:

``` python
import os

path = "application"

if os.path.exists(path):
    print("Path exists")
else:
    print("Path does not exist")
```

Run:

``` bash
python3 check_path.py
```

You can check multiple paths:

``` python
import os

paths = [
    "application",
    "application/logs",
    "application/config",
    "missing.txt"
]

for item in paths:
    if os.path.exists(item):
        print(item, "exists")
    else:
        print(item, "does not exist")
```

## 10. `os.path.isfile()` -- Check whether it is a file

Create `check_file.py`:

``` python
import os

path = "current_directory.py"

if os.path.isfile(path):
    print("This is a file")
else:
    print("This is not a file")
```

## 11. `os.path.isdir()` -- Check whether it is a directory

Create `check_directory.py`:

``` python
import os

path = "application"

if os.path.isdir(path):
    print("This is a directory")
else:
    print("This is not a directory")
```

### Important differences

  Function     Checks
  ------------ ----------------------------------
  `exists()`   Whether a path exists
  `isfile()`   Whether a path is a regular file
  `isdir()`    Whether a path is a directory

## 12. `os.rename()` -- Rename files and directories

Create a sample file:

``` bash
touch old_config.txt
```

Create `rename_file.py`:

``` python
import os

old_name = "old_config.txt"
new_name = "new_config.txt"

if os.path.exists(old_name):
    if os.path.exists(new_name):
        print("Destination already exists; not renaming")
    else:
        os.rename(old_name, new_name)
        print("File renamed successfully")
else:
    print("File does not exist")
```

Run:

``` bash
python3 rename_file.py
ls
```

Check the destination before renaming important production files because
rename behaviour can replace an existing destination on some systems.

## 13. `os.remove()` -- Delete a file

Create a sample file:

``` bash
touch temp.log
```

Create `delete_file.py`:

``` python
import os

file_name = "temp.log"

if os.path.isfile(file_name):
    os.remove(file_name)
    print("File deleted successfully")
else:
    print("File not found")
```

Run:

``` bash
python3 delete_file.py
```

**Production warning:** Never run automated deletion against important
directories without validating the target path and having an appropriate
backup or recovery process.

## 14. `os.rmdir()` -- Delete an empty directory

Create a directory:

``` bash
mkdir empty_folder
```

Python code:

``` python
import os

directory = "empty_folder"

if os.path.isdir(directory):
    os.rmdir(directory)
    print("Directory deleted")
else:
    print("Directory not found")
```

`os.rmdir()` removes only empty directories. It raises an `OSError` if
the directory is not empty.

------------------------------------------------------------------------

## 15. Introduction to `pathlib`

`pathlib` is a Python standard library module for object-oriented file
and path operations.

``` python
from pathlib import Path
```

Example:

``` python
from pathlib import Path

path = Path("application")

print(path.exists())
print(path.is_dir())
```

Expected output, if the directory exists:

``` text
True
True
```

### Important pathlib methods and properties

  Method / Property     Purpose
  --------------------- -----------------------------
  `Path.cwd()`          Current working directory
  `Path.home()`         User home directory
  `Path.exists()`       Check existence
  `Path.is_file()`      Check file
  `Path.is_dir()`       Check directory
  `Path.mkdir()`        Create directory
  `Path.iterdir()`      List directory contents
  `Path.rename()`       Rename path
  `Path.unlink()`       Delete file
  `Path.rmdir()`        Delete empty directory
  `Path.glob()`         Match files using a pattern
  `Path.read_text()`    Read text file
  `Path.write_text()`   Write text file

## 16. `Path.cwd()` -- Current directory

Create `pathlib_example.py`:

``` python
from pathlib import Path

current_path = Path.cwd()

print("Current directory:")
print(current_path)
```

Run:

``` bash
python3 pathlib_example.py
```

## 17. `Path.home()` -- Home directory

``` python
from pathlib import Path

home_directory = Path.home()

print(home_directory)
```

Expected output resembles:

``` text
/home/your-username
```

## 18. `Path.mkdir()` -- Create directories

Create `pathlib_create.py`:

``` python
from pathlib import Path

directory = Path("backup/daily")

directory.mkdir(parents=True, exist_ok=True)

print("Backup directories created")
```

Run:

``` bash
python3 pathlib_create.py
```

-   `parents=True`: Creates missing parent directories.
-   `exist_ok=True`: Does not raise an error if the directory already
    exists.

## 19. `Path.iterdir()` -- List files

Create `pathlib_list.py`:

``` python
from pathlib import Path

directory = Path(".")

for item in directory.iterdir():
    print(item)
```

Run:

``` bash
python3 pathlib_list.py
```

It lists entries immediately inside the current directory.

## 20. `Path.glob()` -- Find files by pattern

Create sample files:

``` bash
mkdir -p logs
touch logs/app.log logs/error.log logs/access.log logs/backup.txt
```

Create `find_logs.py`:

``` python
from pathlib import Path

log_directory = Path("logs")

for file in log_directory.glob("*.log"):
    print(file)
```

Run:

``` bash
python3 find_logs.py
```

Expected output:

``` text
logs/app.log
logs/error.log
logs/access.log
```

### Difference between `glob()` and `rglob()`

``` python
Path("logs").glob("*.log")
```

Finds matching files directly inside the directory.

``` python
Path("logs").rglob("*.log")
```

Searches recursively through nested directories.

## 21. Read and write files using pathlib

### Write

``` python
from pathlib import Path

file = Path("server.txt")

file.write_text(
    "Server Name: Web01\nStatus: Running\n",
    encoding="utf-8"
)

print("File written successfully")
```

### Read

``` python
from pathlib import Path

file = Path("server.txt")

content = file.read_text(encoding="utf-8")

print(content)
```

### Append

`Path.write_text()` overwrites existing content. For appending, use
`open()`:

``` python
from pathlib import Path

file = Path("server.txt")

with file.open("a", encoding="utf-8") as f:
    f.write("Environment: Production\n")
```

## 22. Difference between `os` and `pathlib`

  Feature             `os`                        `pathlib`
  ------------------- --------------------------- ------------------
  Current directory   `os.getcwd()`               `Path.cwd()`
  Home directory      `os.path.expanduser("~")`   `Path.home()`
  Check existence     `os.path.exists()`          `Path.exists()`
  Check file          `os.path.isfile()`          `Path.is_file()`
  Check directory     `os.path.isdir()`           `Path.is_dir()`
  Create directory    `os.makedirs()`             `Path.mkdir()`
  List directory      `os.listdir()`              `Path.iterdir()`
  Rename              `os.rename()`               `Path.rename()`
  Delete file         `os.remove()`               `Path.unlink()`

**Recommendation:** Learn both because you will encounter both in real
Python projects. For new file and path manipulation code, `pathlib` is
generally a clean choice.

------------------------------------------------------------------------

## 23. Real-time DevOps project -- Automated backup directory management

### Project scenario

Suppose your application stores configuration and log files. You need a
Python script that:

1.  Creates a backup directory.
2.  Checks whether a configuration file exists.
3.  Copies the configuration file into the backup directory.
4.  Generates a backup report.

### Step 1: Create the project

``` bash
mkdir -p ~/python-devops/day16/backup_project
cd ~/python-devops/day16/backup_project
mkdir -p application/config
```

Create a sample configuration:

``` bash
nano application/config/app.conf
```

Add:

``` text
APP_NAME=DepartmentManagement
ENVIRONMENT=Production
PORT=8080
DATABASE=department_db
```

### Step 2: Project structure

``` text
backup_project/
└── application/
    └── config/
        └── app.conf
```

### Step 3: Write the backup automation script

Create `backup.py`:

``` python
from pathlib import Path
import shutil
from datetime import datetime

# Define directories
app_directory = Path("application")
config_file = app_directory / "config" / "app.conf"

backup_directory = Path("backups")

# Create backup directory
backup_directory.mkdir(parents=True, exist_ok=True)

# Check configuration file
if config_file.is_file():

    # Create timestamp
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    # Create backup filename
    backup_file = backup_directory / f"app_{timestamp}.conf"

    # Copy configuration file
    shutil.copy2(config_file, backup_file)

    # Generate report
    report_file = backup_directory / "backup_report.txt"

    with report_file.open("a", encoding="utf-8") as report:
        report.write(f"Backup completed: {timestamp}\n")
        report.write(f"Source: {config_file}\n")
        report.write(f"Destination: {backup_file}\n")

    print("Backup completed successfully")
    print(f"Backup file: {backup_file}")

else:
    print("Configuration file not found")
```

### Step 4: Execute the script

``` bash
python3 backup.py
```

Expected output:

``` text
Backup completed successfully
Backup file: backups/app_<timestamp>.conf
```

The timestamp depends on when you run it.

### Step 5: Verify backup

``` bash
find . -type f
```

Expected structure:

``` text
./application/config/app.conf
./backup.py
./backups/app_<timestamp>.conf
./backups/backup_report.txt
```

Read the backup report:

``` bash
cat backups/backup_report.txt
```

Verify the copied configuration:

``` bash
cat backups/app_*.conf
```

**Important:** This is a local demonstration using sample configuration
data. A production backup solution should also include retention
policies, access controls, encryption where appropriate, backup
verification and off-host storage.

## 24. Bonus: Find large log files

A useful DevOps task is identifying large log files that consume disk
space.

Create `large_logs.py`:

``` python
from pathlib import Path

log_directory = Path("logs")

for file in log_directory.glob("*.log"):

    if file.is_file():

        size = file.stat().st_size

        size_kb = size / 1024

        print(f"{file.name}: {size_kb:.2f} KB")
```

Run:

``` bash
python3 large_logs.py
```

Explanation:

-   `glob("*.log")` finds log files.
-   `is_file()` confirms the path is a file.
-   `stat().st_size` gets file size in bytes.
-   Dividing by 1024 converts bytes into KB.

This is useful when building log cleanup and disk monitoring automation.

------------------------------------------------------------------------

## 25. Common mistakes and troubleshooting

  --------------------------------------------------------------------------------
  Error                            Reason                  Solution
  -------------------------------- ----------------------- -----------------------
  `FileNotFoundError`              Path does not exist     Check path and filename

  `FileExistsError`                Directory already       Use `exist_ok=True`
                                   exists                  

  `FileNotFoundError` with         Parent directory        Use `parents=True`
  `mkdir()`                        missing                 

  `PermissionError`                Insufficient            Check ownership and
                                   permissions             permissions

  `OSError: Directory not empty`   `rmdir()` used on       Remove contents
                                   non-empty directory     carefully first

  No files from `glob()`           Wrong directory or      Check directory and
                                   pattern                 file extension
  --------------------------------------------------------------------------------

## 26. Exercises with solutions

### Exercise 1: Display the current working directory

``` python
import os

print(os.getcwd())
```

### Exercise 2: Create a directory named `devops`

``` python
import os

os.makedirs("devops", exist_ok=True)
```

### Exercise 3: List all files in the current directory using pathlib

``` python
from pathlib import Path

for item in Path(".").iterdir():
    print(item)
```

### Exercise 4: Check whether `application.log` exists

``` python
from pathlib import Path

file = Path("application.log")

if file.exists():
    print("File exists")
else:
    print("File does not exist")
```

### Exercise 5: Find all `.log` files in the current directory

``` python
from pathlib import Path

for file in Path(".").glob("*.log"):
    print(file)
```

### Exercise 6: Create nested directories `project/logs/production`

``` python
from pathlib import Path

Path("project/logs/production").mkdir(
    parents=True,
    exist_ok=True
)
```

### Exercise 7: Display the size of a file in KB

``` python
from pathlib import Path

file = Path("application.log")

if file.is_file():
    print(file.stat().st_size / 1024, "KB")
```

------------------------------------------------------------------------

## 27. 20 Python interview questions and answers

**1. What is the `os` module?**\
It is a Python standard library module used to interact with the
operating system.

**2. What is `os.getcwd()`?**\
It returns the current working directory.

**3. What is `os.chdir()`?**\
It changes the current working directory of the Python process.

**4. What is `os.listdir()`?**\
It lists entries inside a directory.

**5. Difference between `mkdir()` and `makedirs()`?**\
`mkdir()` creates one directory, while `makedirs()` can create nested
directories.

**6. What is `exist_ok=True`?**\
It prevents an error when the directory already exists.

**7. What is `os.path.exists()`?**\
It checks whether a path exists.

**8. Difference between `isfile()` and `isdir()`?**\
One checks regular files; the other checks directories.

**9. What is `os.remove()`?**\
It deletes a file.

**10. What is `os.rmdir()`?**\
It removes an empty directory.

**11. What is pathlib?**\
It is a standard library module for object-oriented file and path
manipulation.

**12. What is `Path.cwd()`?**\
It returns the current working directory as a `Path` object.

**13. What is `Path.home()`?**\
It returns the current user's home directory.

**14. What is `Path.iterdir()`?**\
It iterates over the immediate contents of a directory.

**15. What is `glob()`?**\
It finds files and directories matching a specified pattern.

**16. Difference between `glob()` and `rglob()`?**\
`glob()` searches the specified directory; `rglob()` searches
recursively.

**17. What does `Path.unlink()` do?**\
It deletes a file or symbolic link.

**18. How do you check whether a configuration file exists?**\
Use `Path.exists()` or `Path.is_file()`.

**19. What is the purpose of `shutil`?**\
It provides high-level file operations such as copying and moving files
and directories.

**20. How is pathlib useful in DevOps?**\
It helps automate configuration management, log processing, directory
creation, deployment and backup operations.

------------------------------------------------------------------------

## 28. Day 16 quiz

1.  Which function returns the current working directory?

    -   A. `os.listdir()`
    -   B. `os.getcwd()`
    -   C. `os.mkdir()`
    -   D. `os.remove()`

    **Answer:** B. `os.getcwd()`

2.  Which method creates nested directories using pathlib?

    -   A. `Path.mkdir(parents=True)`
    -   B. `Path.unlink()`
    -   C. `Path.iterdir()`
    -   D. `Path.cwd()`

    **Answer:** A. `Path.mkdir(parents=True)`

3.  Which method searches for files matching `*.log`?

    -   A. `Path.rename()`
    -   B. `Path.glob()`
    -   C. `Path.home()`
    -   D. `Path.unlink()`

    **Answer:** B. `Path.glob()`

4.  Which method deletes a file using pathlib?

    -   A. `Path.rmdir()`
    -   B. `Path.unlink()`
    -   C. `Path.mkdir()`
    -   D. `Path.cwd()`

    **Answer:** B. `Path.unlink()`

5.  Which module provides `copy2()`?

    -   A. `os`
    -   B. `pathlib`
    -   C. `shutil`
    -   D. `sys`

    **Answer:** C. `shutil`

------------------------------------------------------------------------

## 29. Day 16 completion checklist

-   [ ] Understand the `os` module.
-   [ ] Use `os.getcwd()` and `os.chdir()`.
-   [ ] List files with `os.listdir()`.
-   [ ] Create directories with `mkdir()` and `makedirs()`.
-   [ ] Check paths using `exists()`, `isfile()` and `isdir()`.
-   [ ] Rename and delete files safely.
-   [ ] Understand pathlib `Path` objects.
-   [ ] Use `Path.iterdir()` and `Path.glob()`.
-   [ ] Read and write using pathlib.
-   [ ] Complete the automated backup project.
-   [ ] Understand `shutil.copy2()`.

## 30. What you will learn on Day 17

**Object-Oriented Programming (OOP) in Python**

Topics:

1.  What is OOP?
2.  Classes and objects.
3.  `class` keyword.
4.  `__init__()` constructor.
5.  `self` keyword.
6.  Instance variables and methods.
7.  Class variables.
8.  Creating multiple objects.
9.  Real-time DevOps server management using Python classes.
10. Interview questions and hands-on exercises.

**Day 16 takeaway:** You can now automate file and directory management,
locate log files, check deployment paths, and create local backup
reports using Python.
