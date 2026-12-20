# Python for DevOps Engineers – Day 14 of 30

**Topic:** Python Exception Handling – `try`, `except`, `else`, `finally`, `raise` and Custom Exceptions

**Environment:** Ubuntu 24.04  
**Level:** Beginner  
**Workspace:** `~/python-devops/day14`

## Day 14 learning objectives

By the end of this lesson, you will understand:

1. What errors and exceptions are.
2. Difference between syntax errors and runtime errors.
3. How to use `try` and `except`.
4. How to handle multiple exceptions.
5. How to use `else` and `finally`.
6. How to raise exceptions using `raise`.
7. How to create custom exceptions.
8. How to handle file, network and configuration errors.
9. How to build a reliable DevOps automation program.

## 1. What is an error in Python?

An error is a problem in a program that prevents it from executing correctly or produces an unintended result.

For example:

```python
a = 10
b = 0
result = a / b
print(result)
```

Output:

```text
ZeroDivisionError: division by zero
```

Python cannot divide a number by zero, so it raises an exception.

In DevOps automation, errors can happen when:

- A server is unreachable.
- A file does not exist.
- An API request fails.
- A package is missing.
- A configuration value is invalid.
- A deployment command returns a failure.

If your automation does not handle these situations, the program may terminate unexpectedly.

## 2. Types of Python errors

There are two important categories to understand.

### 2.1 Syntax errors

Syntax errors occur when Python code does not follow Python's grammar rules.

Example:

```python
if 10 > 5
    print("Valid")
```

Output:

```text
SyntaxError: expected ':'
```

Correction:

```python
if 10 > 5:
    print("Valid")
```

Output:

```text
Valid
```

Other common syntax mistakes:

```python
print("Hello"
```

Missing closing parenthesis.

```python
if x = 10:
    print(x)
```

Assignment operator used incorrectly in a condition.

### 2.2 Runtime errors (exceptions)

Runtime errors occur while the program is executing.

Example:

```python
number = int("hello")
print(number)
```

Output:

```text
ValueError: invalid literal for int() with base 10: 'hello'
```

The code is syntactically valid, but Python cannot convert `"hello"` into an integer.

### Common Python exceptions

| Exception | Meaning |
|---|---|
| `ZeroDivisionError` | Division by zero |
| `ValueError` | Invalid value |
| `TypeError` | Incorrect data type or operation |
| `NameError` | Variable or name not defined |
| `IndexError` | Invalid list index |
| `KeyError` | Dictionary key not found |
| `FileNotFoundError` | File does not exist |
| `PermissionError` | Insufficient permissions |
| `ImportError` | Import operation failed |
| `ModuleNotFoundError` | Module not found |
| `ConnectionError` | Connection-related failure |
| `TimeoutError` | Operation timed out |

## 3. What is exception handling?

Exception handling allows your program to detect and manage errors instead of terminating unexpectedly.

Python provides these important keywords:

| Keyword | Purpose |
|---|---|
| `try` | Contains code that might raise an exception |
| `except` | Handles an exception |
| `else` | Executes when the try block succeeds |
| `finally` | Executes whether an exception occurs or not |
| `raise` | Raises an exception manually |

### 3.1 Basic try and except

#### Without exception handling

```python
a = 10
b = 0
result = a / b
print(result)
print("Program completed")
```

The program stops at division by zero.

#### With exception handling

```python
try:
    a = 10
    b = 0
    result = a / b
    print(result)
except ZeroDivisionError:
    print("Cannot divide by zero")

print("Program completed")
```

Output:

```text
Cannot divide by zero
Program completed
```

### Understand the execution flow

1. Python enters the `try` block.
2. If no exception occurs, it skips the `except` block.
3. If an exception occurs, Python looks for a matching `except` handler.
4. After the handler completes, execution continues after the try/except statement.

### 3.2 Another example – Invalid user input

```python
try:
    age = int(input("Enter your age: "))
    print("Your age is:", age)
except ValueError:
    print("Please enter a valid number")
```

If the user enters:

```text
Enter your age: abc
```

Output:

```text
Please enter a valid number
```

The program handles the invalid input gracefully.

## 4. Handling multiple exceptions

Sometimes one block of code can produce different exceptions.

You can use multiple `except` blocks:

```python
try:
    number = int(input("Enter number: "))
    result = 100 / number
    print("Result:", result)
except ValueError:
    print("Please enter a valid integer")
except ZeroDivisionError:
    print("Number cannot be zero")
```

Example 1:

```text
Enter number: abc
Please enter a valid integer
```

Example 2:

```text
Enter number: 0
Number cannot be zero
```

Example 3:

```text
Enter number: 5
Result: 20.0
```

### Handling multiple exception types in one block

```python
try:
    number = int("abc")
except (ValueError, TypeError) as error:
    print("Error occurred:", error)
```

Output:

```text
Error occurred: invalid literal for int() with base 10: 'abc'
```

### What does `as error` mean?

It stores the exception object in the variable `error`.

You can print the actual error message:

```python
try:
    number = int("hello")
except ValueError as error:
    print("Exception:", error)
```

This is useful for troubleshooting automation scripts.

## 5. Using the else block

The `else` block executes only when the `try` block finishes without an exception.

### Syntax

```python
try:
    # Risky code
except ExceptionType:
    # Handle error
else:
    # Execute if no exception
```

### Example

```python
try:
    number = int("100")
except ValueError:
    print("Invalid number")
else:
    print("Conversion successful")
    print("Number:", number)
```

Output:

```text
Conversion successful
Number: 100
```

If the conversion fails, the `else` block will not execute.

### DevOps example – Deployment command result

```python
try:
    print("Starting deployment validation")
    result = 10 / 2
except ZeroDivisionError:
    print("Validation failed")
else:
    print("Validation successful")
    print("Result:", result)
```

Output:

```text
Starting deployment validation
Validation successful
Result: 5.0
```

## 6. Using the finally block

The `finally` block executes whether an exception occurs or not.

It is commonly used for cleanup operations.

Examples:

- Closing files.
- Closing connections.
- Releasing resources.
- Cleaning up temporary operations.

### Example 1 – Without exception

```python
try:
    print("Starting program")
    number = 100 / 10
    print("Result:", number)
except ZeroDivisionError:
    print("Error occurred")
finally:
    print("Program execution completed")
```

Output:

```text
Starting program
Result: 10.0
Program execution completed
```

### Example 2 – With exception

```python
try:
    print("Starting program")
    number = 100 / 0
except ZeroDivisionError:
    print("Division error occurred")
finally:
    print("Cleanup operation completed")
```

Output:

```text
Starting program
Division error occurred
Cleanup operation completed
```

### Difference between else and finally

| `else` | `finally` |
|---|---|
| Runs when try succeeds | Runs whether try succeeds or fails |
| Used for success-only logic | Used for cleanup |
| Does not run after an exception handled by except | Runs after exception handling |

**Important:** `finally` is normally executed even when an exception occurs. It is not an absolute guarantee if the process is forcibly terminated, the machine loses power, or the interpreter exits abruptly.

## 7. Using the raise keyword

The `raise` keyword allows you to generate an exception manually.

It is useful when you want to validate inputs before performing an operation.

### Example 1 – Validate CPU usage

```python
def check_cpu(cpu):
    if cpu < 0 or cpu > 100:
        raise ValueError("CPU must be between 0 and 100")
    print("CPU usage:", cpu, "%")

check_cpu(150)
```

Output:

```text
ValueError: CPU must be between 0 and 100
```

The function raises an exception because 150 is outside the valid range.

### Example 2 – Handle the raised exception

```python
def check_cpu(cpu):
    if cpu < 0 or cpu > 100:
        raise ValueError("Invalid CPU percentage")
    return "CPU value accepted"

try:
    result = check_cpu(150)
    print(result)
except ValueError as error:
    print("Validation Error:", error)
```

Output:

```text
Validation Error: Invalid CPU percentage
```

### Example 3 – Validate deployment environment

```python
def deploy(environment):
    if environment not in ["development", "testing", "production"]:
        raise ValueError("Invalid deployment environment")
    print("Deploying to:", environment)

try:
    deploy("staging")
except ValueError as error:
    print("Deployment Error:", error)
```

Output:

```text
Deployment Error: Invalid deployment environment
```

## 8. What are custom exceptions?

A custom exception is an exception class that you create for your own application.

Python already provides built-in exceptions, but sometimes your DevOps application needs more meaningful error types.

For example:

- Server unavailable.
- Deployment failed.
- Disk space insufficient.
- Invalid server configuration.

You can create custom exceptions by inheriting from `Exception`.

### Example 1 – Create a custom exception

```python
class ServerError(Exception):
    pass

def check_server(status):
    if status != "running":
        raise ServerError("Server is not running")
    print("Server is healthy")

try:
    check_server("stopped")
except ServerError as error:
    print("Server Error:", error)
```

Output:

```text
Server Error: Server is not running
```

Explanation:

1. `class ServerError(Exception)` creates a custom exception.
2. `pass` provides an empty class body.
3. `raise ServerError()` raises the exception.
4. `except ServerError` catches that specific exception.

### Example 2 – Multiple custom exceptions

```python
class ServerUnavailableError(Exception):
    pass

class DiskSpaceError(Exception):
    pass

def validate_server(status, disk_usage):
    if status != "running":
        raise ServerUnavailableError("Server is unavailable")
    if disk_usage > 90:
        raise DiskSpaceError("Disk usage is critical")
    return "Server validation successful"

try:
    result = validate_server("running", 95)
    print(result)
except ServerUnavailableError as error:
    print("Server Error:", error)
except DiskSpaceError as error:
    print("Disk Error:", error)
```

Output:

```text
Disk Error: Disk usage is critical
```

**DevOps benefit:** Custom exceptions make automation errors easier to identify and troubleshoot.

## 9. Exception handling with files

In DevOps, Python scripts often read:

- Configuration files.
- Log files.
- Server inventories.
- Deployment files.
- JSON and YAML files.

Files may not exist, or your program may not have permission to read them.

### Example 1 – FileNotFoundError

Create:

```bash
nano file_error.py
```

Code:

```python
try:
    file = open("server.txt", "r")
    content = file.read()
    print(content)
    file.close()
except FileNotFoundError:
    print("Server file does not exist")
```

Run:

```bash
python3 file_error.py
```

Output if the file is missing:

```text
Server file does not exist
```

### Example 2 – Using with open()

A better approach is to use a context manager.

```python
try:
    with open("server.txt", "r") as file:
        content = file.read()
        print(content)
except FileNotFoundError:
    print("File not found")
except PermissionError:
    print("Permission denied")
```

The `with` statement automatically closes the file when the block exits.

This is generally better than manually calling `close()`.

### Example 3 – Create and read a file

```bash
echo "web01
web02
app01" > servers.txt
```

Create Python script:

```bash
nano read_servers.py
```

Code:

```python
try:
    with open("servers.txt", "r") as file:
        servers = file.readlines()
        for server in servers:
            print(server.strip())
except FileNotFoundError:
    print("Server inventory file missing")
except PermissionError:
    print("Unable to access server inventory")
```

Run:

```bash
python3 read_servers.py
```

Output:

```text
web01
web02
app01
```

## 10. Exception handling with network operations

DevOps engineers frequently connect to:

- Linux servers.
- REST APIs.
- AWS services.
- Kubernetes clusters.
- Jenkins servers.
- Tomcat application servers.

Network operations can fail due to connection problems and timeouts.

Let's use the `requests` library.

### Step 1 – Activate your Day 13 virtual environment

```bash
source ~/python-devops/day13/.venv/bin/activate
```

### Step 2 – Create a network error example

```bash
cd ~/python-devops/day14
nano network_check.py
```

Code:

```python
import requests

url = "https://example.com"

try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
    print("Website is reachable")
    print("HTTP Status:", response.status_code)
except requests.exceptions.Timeout:
    print("Request timed out")
except requests.exceptions.ConnectionError:
    print("Connection failed")
except requests.exceptions.HTTPError as error:
    print("HTTP Error:", error)
except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

Run:

```bash
python network_check.py
```

Possible successful output:

```text
Website is reachable
HTTP Status: 200
```

The result depends on network connectivity and the remote website.

### Understand these important methods

| Code | Purpose |
|---|---|
| `requests.get()` | Sends HTTP GET request |
| `timeout=5` | Sets a request timeout |
| `raise_for_status()` | Raises HTTPError for unsuccessful HTTP status |
| `status_code` | Displays HTTP status |
| `RequestException` | Base exception for requests-related errors |

**Important:** Put specific exception handlers before the general `RequestException` handler.

## 11. The finally block in DevOps automation

Consider a deployment script that opens a file or establishes a resource that needs cleanup.

```python
def deployment():
    try:
        print("Starting deployment")
        result = 100 / 10
        print("Deployment result:", result)
    except ZeroDivisionError:
        print("Deployment calculation failed")
    finally:
        print("Closing deployment resources")
        print("Deployment process finished")

deployment()
```

Output:

```text
Starting deployment
Deployment result: 10.0
Closing deployment resources
Deployment process finished
```

In real projects, use `with` for files and many resource types because it provides structured cleanup.

## 12. Ubuntu 24.04 hands-on practical

Let's create the Day 14 workspace and run the examples.

### Step 1 – Create directory

```bash
mkdir -p ~/python-devops/day14
cd ~/python-devops/day14
```

### Step 2 – Check Python

```bash
python3 --version
```

### Step 3 – Create exception example

```bash
nano exception_basic.py
```

Code:

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print("Result:", result)
except ValueError:
    print("Invalid input")
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print("Operation successful")
finally:
    print("Execution completed")
```

Run:

```bash
python3 exception_basic.py
```

Try these inputs:

| Input | Expected behavior |
|---|---|
| `10` | Displays 10.0 |
| `0` | Displays division error |
| `abc` | Displays invalid input |

### Step 4 – Create raise example

```bash
nano raise_example.py
```

Code:

```python
def validate_disk(disk):
    if disk < 0 or disk > 100:
        raise ValueError("Disk usage must be between 0 and 100")
    return "Disk value accepted"

try:
    print(validate_disk(95))
except ValueError as error:
    print("Validation failed:", error)
```

Run:

```bash
python3 raise_example.py
```

Output:

```text
Disk value accepted
```

Change `95` to `150` and run again.

Expected output:

```text
Validation failed: Disk usage must be between 0 and 100
```

### Step 5 – Create custom exception

```bash
nano custom_exception.py
```

Code:

```python
class DeploymentError(Exception):
    pass

def deployment(status):
    if status != "success":
        raise DeploymentError("Application deployment failed")
    print("Application deployed successfully")

try:
    deployment("failed")
except DeploymentError as error:
    print("Deployment Error:", error)
```

Run:

```bash
python3 custom_exception.py
```

Output:

```text
Deployment Error: Application deployment failed
```

## 13. Real-time DevOps mini project – Server health checker with exception handling

Now let's build a more complete project.

**Project objective:** Validate multiple server records, check CPU and memory thresholds, handle invalid data and generate a monitoring report without stopping the entire program because of one bad server record.

### Step 1 – Create file

```bash
nano server_health_checker.py
```

### Step 2 – Add the complete code

```python
class InvalidServerError(Exception):
    pass

class ResourceLimitError(Exception):
    pass

def validate_server(server):
    if "name" not in server:
        raise InvalidServerError("Server name missing")

    if "cpu" not in server:
        raise InvalidServerError("CPU value missing")

    if "memory" not in server:
        raise InvalidServerError("Memory value missing")

    cpu = server["cpu"]
    memory = server["memory"]

    if not isinstance(cpu, (int, float)):
        raise InvalidServerError("CPU must be numeric")

    if not isinstance(memory, (int, float)):
        raise InvalidServerError("Memory must be numeric")

    if not 0 <= cpu <= 100:
        raise InvalidServerError("Invalid CPU percentage")

    if not 0 <= memory <= 100:
        raise InvalidServerError("Invalid memory percentage")

def check_server(server):
    validate_server(server)

    name = server["name"]
    cpu = server["cpu"]
    memory = server["memory"]

    if cpu > 85 or memory > 85:
        raise ResourceLimitError("Resource usage is high")

    return f"{name} : HEALTHY"

def main():
    servers = [
        {"name": "web01", "cpu": 40, "memory": 55},
        {"name": "web02", "cpu": 90, "memory": 70},
        {"name": "app01", "cpu": 60, "memory": 95},
        {"name": "db01", "cpu": 45, "memory": 60},
        {"name": "test01", "cpu": 150, "memory": 50},
        {"cpu": 30, "memory": 40},
    ]

    print("========== SERVER HEALTH REPORT ==========\n")

    for server in servers:
        name = server.get("name", "UNKNOWN")

        try:
            print(check_server(server))
        except ResourceLimitError as error:
            print(f"{name} : {error}")
        except InvalidServerError as error:
            print(f"{name} : {error}")

    print("\nMonitoring completed")

if __name__ == "__main__":
    main()
```

### Step 3 – Execute the program

```bash
python3 server_health_checker.py
```

Expected output:

```text
========== SERVER HEALTH REPORT ==========

web01 : HEALTHY
web02 : Resource usage is high
app01 : Resource usage is high
db01 : HEALTHY
test01 : Invalid CPU percentage
UNKNOWN : Server name missing

Monitoring completed
```

### Step 4 – Understand the project

| Component | Purpose |
|---|---|
| `InvalidServerError` | Handles invalid server records |
| `ResourceLimitError` | Handles high resource usage |
| `validate_server()` | Checks required data and valid percentages |
| `check_server()` | Evaluates server health |
| `main()` | Processes every server |
| `try` | Attempts server validation |
| `except` | Handles errors for each server |

**Important DevOps concept:** The exception handler is inside the loop. This allows the program to continue checking the next server even if one server record contains invalid information.

These are simulated server records, not live Ubuntu or cloud server metrics.

## 14. Common mistakes and troubleshooting

### Mistake 1 – Using a broad exception unnecessarily

Avoid:

```python
try:
    result = 10 / 0
except:
    print("Something went wrong")
```

Better:

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

Specific exceptions make debugging easier.

### Mistake 2 – Incorrect exception order

Incorrect:

```python
try:
    number = int("abc")
except Exception:
    print("General error")
except ValueError:
    print("Invalid value")
```

The general exception handler catches the error first, so the `ValueError` handler cannot be reached.

Correct:

```python
try:
    number = int("abc")
except ValueError:
    print("Invalid value")
except Exception:
    print("General error")
```

### Mistake 3 – Putting risky code outside try

```python
number = int("abc")

try:
    print(number)
except ValueError:
    print("Invalid number")
```

The error occurs before entering the `try` block.

Correct:

```python
try:
    number = int("abc")
    print(number)
except ValueError:
    print("Invalid number")
```

### Mistake 4 – Using finally instead of except

`finally` is for cleanup. It does not automatically handle an exception.

Use `except` to handle the error.

### Mistake 5 – Ignoring the actual error message

Avoid:

```python
except Exception:
    print("Failed")
```

Prefer:

```python
except Exception as error:
    print("Failed:", error)
```

For production applications, use the `logging` module to record errors with timestamps and traceback information.

## 15. Important DevOps best practices

1. Handle specific exceptions whenever possible.
2. Do not silently ignore important errors.
3. Use `finally` or context managers for cleanup.
4. Validate user inputs and configuration values.
5. Use meaningful custom exceptions.
6. Log errors in production automation.
7. Use timeouts for network operations.
8. Avoid exposing passwords, tokens and other secrets in error messages.
9. Handle errors at the appropriate level of the application.
10. Do not use exception handling to hide programming bugs.

### 15.1 Exception handling in a Jenkins pipeline

Imagine Jenkins executes a Python deployment script:

```groovy
pipeline {
    agent any

    stages {
        stage('Python Deployment') {
            steps {
                sh 'python3 deployment.py'
            }
        }
    }
}
```

If an unhandled exception causes Python to exit with a non-zero status, the shell step normally fails and Jenkins marks the stage as failed.

For example:

```python
raise RuntimeError("Deployment failed")
```

This is how Python exceptions can communicate failures to CI/CD pipelines.

## 16. Day 14 practical exercises

Try these exercises yourself.

| Exercise | Task |
|---|---|
| 1 | Handle division by zero using `try-except`. |
| 2 | Handle invalid integer input using `ValueError`. |
| 3 | Handle `FileNotFoundError` when reading a file. |
| 4 | Use `else` after successful integer conversion. |
| 5 | Use `finally` to display a cleanup message. |
| 6 | Raise `ValueError` if CPU is outside 0–100. |
| 7 | Create a custom `ServerError` exception. |
| 8 | Handle multiple exceptions in one program. |
| 9 | Check five servers and continue after an invalid server record. |
| 10 | Build a deployment checker that handles invalid environments and deployment failures. |

### 16.1 Exercise solutions

**Solution 1 – Division by zero**

```python
try:
    print(100 / 0)
except ZeroDivisionError:
    print("Cannot divide by zero")
```

**Solution 2 – Invalid integer**

```python
try:
    number = int("hello")
except ValueError:
    print("Invalid integer")
```

**Solution 3 – File not found**

```python
try:
    with open("missing.txt", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("File does not exist")
```

**Solution 4 – Else block**

```python
try:
    number = int("100")
except ValueError:
    print("Invalid input")
else:
    print("Successful:", number)
```

**Solution 5 – Finally block**

```python
try:
    print("Starting operation")
except Exception as error:
    print(error)
finally:
    print("Cleanup completed")
```

**Solution 6 – CPU validation**

```python
def check_cpu(cpu):
    if not 0 <= cpu <= 100:
        raise ValueError("Invalid CPU value")
    return "Valid CPU"

try:
    print(check_cpu(150))
except ValueError as error:
    print(error)
```

**Solution 7 – Custom exception**

```python
class ServerError(Exception):
    pass

try:
    raise ServerError("Server is down")
except ServerError as error:
    print(error)
```

**Solution 8 – Multiple exceptions**

```python
try:
    number = int(input("Enter number: "))
    print(100 / number)
except ValueError:
    print("Enter a valid number")
except ZeroDivisionError:
    print("Number cannot be zero")
```

**Solution 9 – Multiple server records**

```python
servers = [
    {"name": "web01", "cpu": 40},
    {"name": "web02", "cpu": 90},
    {"name": "app01", "cpu": "invalid"},
    {"name": "db01", "cpu": 50},
]

for server in servers:
    try:
        cpu = server["cpu"]

        if not isinstance(cpu, (int, float)):
            raise ValueError("CPU must be numeric")

        if not 0 <= cpu <= 100:
            raise ValueError("Invalid CPU percentage")

        print(server["name"], "CPU:", cpu)

    except (ValueError, KeyError) as error:
        print(server.get("name", "UNKNOWN"), "Error:", error)
```

**Solution 10 – Deployment checker**

```python
class DeploymentError(Exception):
    pass

def deploy(environment):
    if environment not in ["development", "testing", "production"]:
        raise ValueError("Invalid environment")

    if environment == "production":
        print("Production deployment validation required")

    print("Deploying to:", environment)

try:
    deploy("staging")
except ValueError as error:
    print("Deployment validation failed:", error)
except DeploymentError as error:
    print("Deployment failed:", error)
finally:
    print("Deployment process finished")
```

## 17. Important Python interview questions and answers

**1. What is an exception in Python?**

An exception is an event that occurs during program execution and interrupts the normal flow.

**2. What is exception handling?**

It is a mechanism for detecting and handling runtime errors using `try`, `except` and related keywords.

**3. What is the difference between syntax errors and exceptions?**

Syntax errors are caused by invalid Python grammar. Exceptions occur during program execution.

**4. What is the purpose of try?**

It contains code that might raise an exception.

**5. What is the purpose of except?**

It handles exceptions raised inside the associated `try` block.

**6. What is the purpose of else?**

It executes when the `try` block completes without an exception.

**7. What is the purpose of finally?**

It executes during normal exception-handling flow whether the operation succeeds or fails, commonly for cleanup.

**8. What is the difference between raise and except?**

`raise` generates an exception; `except` handles an exception.

**9. Can we use multiple except blocks?**

Yes. Different exception types can have different handlers.

**10. What is a custom exception?**

A user-defined exception class, normally created by inheriting from `Exception`.

**11. What is ZeroDivisionError?**

It occurs when division or modulo operations use zero as the divisor.

**12. What is ValueError?**

It occurs when a function receives an argument of the correct general type but an inappropriate value.

**13. What is TypeError?**

It occurs when an operation or function is applied to an object of an inappropriate type.

**14. What is FileNotFoundError?**

It occurs when a requested file or directory cannot be found.

**15. What is the purpose of `as error`?**

It assigns the caught exception object to a variable so its message and details can be inspected.

**16. Can we use try without except?**

Yes, a `try` statement can use `finally` without `except`.

**17. Can we use finally without except?**

Yes. A `try-finally` statement is valid.

**18. Why should we avoid bare except?**

It can catch unexpected exceptions, including exceptions that should generally be allowed to propagate, making debugging difficult.

**19. How do you handle network timeouts?**

Use appropriate timeout settings and handle timeout exceptions, such as `requests.exceptions.Timeout`.

**20. Why is exception handling important in DevOps?**

It helps automation scripts handle server failures, deployment errors, file problems, network issues and invalid configurations more reliably.

## 18. Day 14 interactive quiz

**Day 14 knowledge test**

Select one answer for each question.

1. Which keyword handles an exception?
   - `try`
   - `except`
   - `raise`
   - `finally`

2. Which block executes when try completes successfully?
   - `finally`
   - `raise`
   - `else`
   - `except`

3. Which exception occurs when dividing by zero?
   - `ValueError`
   - `TypeError`
   - `ZeroDivisionError`
   - `KeyError`

4. Which keyword manually raises an exception?
   - `raise`
   - `except`
   - `error`
   - `throw`

5. Which exception occurs when a file is missing?
   - `FileNotFoundError`
   - `NameError`
   - `IndexError`
   - `ImportError`

6. How do you create a custom exception?
   - Inherit from `Exception`
   - Use `print()`
   - Use `finally`
   - Use `input()`

7. Why is try-except inside a server loop useful?
   - It stops all servers
   - It lets processing continue after a handled server error
   - It deletes bad servers
   - It automatically repairs servers

## 19. Day 14 completion checklist

- [ ] I understand syntax errors and runtime exceptions.
- [ ] I can use try and except.
- [ ] I can handle multiple exception types.
- [ ] I understand else and finally.
- [ ] I can raise exceptions manually.
- [ ] I can create custom exceptions.
- [ ] I can handle missing files.
- [ ] I understand network timeout handling.
- [ ] I completed the server health checker project.
- [ ] I completed the interview questions.
