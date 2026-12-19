# Python for DevOps Engineers – Day 2 of 30

## Day 2: Variables and Data Types

- **Operating system:** Ubuntu 24.04
- **Level:** Beginner

---

## Learning objectives

By the end of this lesson, you will understand:

1. What a variable is and how to create one.
2. Python variable naming rules.
3. Assigning values to multiple variables.
4. Python's built-in data types:
   - String (`str`)
   - Integer (`int`)
   - Float (`float`)
   - Boolean (`bool`)
   - List (`list`)
   - Tuple (`tuple`)
   - Set (`set`)
   - Dictionary (`dict`)
   - None (`NoneType`)
5. Type checking with `type()`.
6. Type conversion.
7. Practical examples related to DevOps.
8. How to create and run Python files on Ubuntu 24.04.

Variables and data types are essential in DevOps automation. Scripts use variables to store server names, IP addresses, CPU and memory usage, application statuses, and cloud configurations.

# Part 1 – Python Variables

## 1. What is a variable?

A variable is a name that refers to a value in a Python program.

In simple words, a variable is like a container used to store information.

Imagine you are managing a Linux server. You may need to store:

- Server name
- IP address
- Operating system
- Server status

Instead of writing these values repeatedly, store them in variables.

### Real-time example

```python
server_name = "Web-Server"
ip_address = "192.168.1.10"
operating_system = "Ubuntu 24.04"
server_status = "Running"
```

Here, we created four variables.

| Variable | Stored value |
|---|---|
| `server_name` | `Web-Server` |
| `ip_address` | `192.168.1.10` |
| `operating_system` | `Ubuntu 24.04` |
| `server_status` | `Running` |

### Understanding the syntax

```python
server_name = "Web-Server"
```

| Part | Meaning |
|---|---|
| `server_name` | Variable name |
| `=` | Assignment operator |
| `"Web-Server"` | Value |

The `=` operator assigns the value on the right to the variable on the left.

## 2. How to create variables in Python

### Syntax

```python
variable_name = value
```

### Examples

```python
name = "Nagarjuna"
age = 35
salary = 50000
experience = 10
```

Choose meaningful variable names so that your code is easy to understand.

### Example: DevOps Engineer details

```python
employee_name = "Nagarjuna"
job_role = "DevOps Engineer"
experience = 10
cloud_platform = "AWS"

print(employee_name)
print(job_role)
print(experience)
print(cloud_platform)
```

**Output:**

```text
Nagarjuna
DevOps Engineer
10
AWS
```

**Explanation:**

1. `employee_name` stores the employee name.
2. `job_role` stores the job title.
3. `experience` stores the experience as a number.
4. `cloud_platform` stores the cloud platform.
5. Each `print()` statement displays the corresponding variable value.

## 3. Variable naming rules

Python has rules for variable names.

| Rule | Valid or invalid example |
|---|---|
| Can contain letters | `server` |
| Can contain numbers | `server1` |
| Can contain underscores | `server_name` |
| Cannot start with a number | `1server` – invalid |
| Cannot contain spaces | `server name` – invalid |
| Cannot use special symbols such as `@` or `-` | `server-name` – invalid |
| Cannot use Python keywords | `if` – invalid |

**Best practice:** Use meaningful names, lowercase letters, and underscores.

```python
server_name = "Web01"
server_ip = "10.0.0.10"
cpu_usage = 75
memory_usage = 60
```

This naming style is called **snake_case**.

## 4. Assigning multiple variables

Python allows you to assign values to multiple variables in one line.

```python
web_server, app_server, db_server = "Web01", "App01", "DB01"

print(web_server)
print(app_server)
print(db_server)
```

**Output:**

```text
Web01
App01
DB01
```

You can also assign the same value to multiple variables:

```python
server1 = server2 = server3 = "Running"

print(server1)
print(server2)
print(server3)
```

**Output:**

```text
Running
Running
Running
```

# Part 2 – Python Data Types

## 5. What are data types?

A data type tells Python what kind of value a variable refers to.

For example:

- A name is text.
- Age is a whole number.
- CPU usage can be a decimal or whole number.
- Server status can be `True` or `False`.

Python has several built-in data types.

| Data type | Meaning | Example |
|---|---|---|
| `str` | Text | `"Ubuntu"` |
| `int` | Integer | `100` |
| `float` | Decimal number | `75.5` |
| `bool` | True or False | `True` |
| `list` | Ordered collection | `[1, 2, 3]` |
| `tuple` | Immutable ordered collection | `(1, 2, 3)` |
| `set` | Collection of unique elements | `{1, 2, 3}` |
| `dict` | Key-value collection | `{"name": "Web01"}` |
| `NoneType` | Absence of a value | `None` |

Let's understand each data type with DevOps examples.

## 6. String data type (`str`)

A string is a collection of characters used to represent text.

### Examples

```python
server_name = "Web-Server"
operating_system = "Ubuntu"
application = "Apache"
```

All these variables contain strings.

### Syntax

```python
variable = "text"
```

### Example

```python
server_name = "Web01"
server_status = "Running"

print(server_name)
print(server_status)
print(type(server_name))
```

**Output:**

```text
Web01
Running
<class 'str'>
```

**Explanation:**

- `server_name` stores text.
- `server_status` stores text.
- `type()` tells us the data type.
- `<class 'str'>` means the variable is a string.

### Single quotes and double quotes

Both are valid in Python:

```python
name = "Python"
name2 = 'Python'

print(name)
print(name2)
```

**Output:**

```text
Python
Python
```

### DevOps use cases

String variables are used to store:

- Server names
- IP addresses
- File paths
- Application names
- AWS region names
- Linux usernames
- Environment names such as Development and Production

## 7. Integer data type (`int`)

An integer is a whole number without a decimal point.

### Examples

```python
server_count = 10
port_number = 8080
cpu_cores = 4
memory_gb = 16
```

### Syntax

```python
variable = integer_value
```

### Example

```python
server_count = 5
cpu_cores = 8
port_number = 8080

print(server_count)
print(cpu_cores)
print(port_number)
print(type(server_count))
```

**Output:**

```text
5
8
8080
<class 'int'>
```

### DevOps use cases

Integer variables are useful for:

- Number of servers
- Number of CPU cores
- Port numbers
- Number of containers
- Retry counts
- Number of deployment attempts

## 8. Float data type (`float`)

A float represents a number with a decimal point.

### Examples

```python
cpu_usage = 75.5
memory_usage = 60.8
disk_usage = 85.5
response_time = 1.25
```

### Syntax

```python
variable = decimal_value
```

### Example

```python
cpu_usage = 75.5
memory_usage = 60.8
disk_usage = 85.5

print(cpu_usage)
print(memory_usage)
print(disk_usage)
print(type(cpu_usage))
```

**Output:**

```text
75.5
60.8
85.5
<class 'float'>
```

### DevOps use cases

Float variables are used for:

- CPU utilization percentages
- Memory utilization
- Disk utilization
- Application response time
- Network latency

## 9. Boolean data type (`bool`)

A Boolean variable stores only two possible values:

- `True`
- `False`

The first letter must be capitalized.

### Syntax

```python
variable = True
variable = False
```

### Example: Server status

```python
server_running = True
database_running = False

print(server_running)
print(database_running)
print(type(server_running))
```

**Output:**

```text
True
False
<class 'bool'>
```

### Line-by-line explanation

1. `server_running = True` means the server is marked as running.
2. `database_running = False` means the database is marked as not running.
3. `print()` displays the values.
4. `type()` identifies the Boolean data type.

### Real-time DevOps example

Imagine you want to check whether an application is available.

```python
application_available = True

if application_available:
    print("Application is available")
else:
    print("Application is unavailable")
```

**Output:**

```text
Application is available
```

We will learn `if` and `else` in detail on Day 7.

## 10. List data type (`list`)

A list stores multiple values in a single variable.

Lists are:

- Ordered.
- Changeable (mutable).
- Allowed to contain duplicate values.
- Able to store different data types.

### Syntax

```python
variable = [value1, value2, value3]
```

### Example: Store multiple server names

```python
servers = ["Web01", "App01", "DB01"]

print(servers)
print(type(servers))
```

**Output:**

```text
['Web01', 'App01', 'DB01']
<class 'list'>
```

### Access individual list elements

```python
servers = ["Web01", "App01", "DB01"]

print(servers[0])
print(servers[1])
print(servers[2])
```

**Output:**

```text
Web01
App01
DB01
```

Python list indexing starts from zero.

| Index | Value |
|---:|---|
| `0` | `Web01` |
| `1` | `App01` |
| `2` | `DB01` |

### Modify a list

```python
servers = ["Web01", "App01", "DB01"]
servers[0] = "Web02"

print(servers)
```

**Output:**

```text
['Web02', 'App01', 'DB01']
```

The original first element has been replaced.

### Add an item

```python
servers = ["Web01", "App01"]
servers.append("DB01")

print(servers)
```

**Output:**

```text
['Web01', 'App01', 'DB01']
```

### DevOps use cases

Lists are important in DevOps automation. You can use lists to store:

- Multiple servers
- Docker container names
- Kubernetes pod names
- AWS EC2 instance IDs
- Application names
- Multiple IP addresses

## 11. Tuple data type (`tuple`)

A tuple is similar to a list, but it cannot be changed after creation.

A tuple is:

- Ordered.
- Immutable.
- Able to contain duplicate values.
- Able to store different data types.

### Syntax

```python
variable = (value1, value2, value3)
```

### Example

```python
server_details = ("Web01", "Ubuntu", "Running")

print(server_details)
print(type(server_details))
```

**Output:**

```text
('Web01', 'Ubuntu', 'Running')
<class 'tuple'>
```

### Access tuple values

```python
server_details = ("Web01", "Ubuntu", "Running")

print(server_details[0])
print(server_details[1])
print(server_details[2])
```

**Output:**

```text
Web01
Ubuntu
Running
```

### Can we modify a tuple?

```python
server_details = ("Web01", "Ubuntu", "Running")
server_details[0] = "Web02"
```

This produces an error:

```text
TypeError: 'tuple' object does not support item assignment
```

### List vs Tuple

| Feature | List | Tuple |
|---|---|---|
| Brackets | `[]` | `()` |
| Ordered | Yes | Yes |
| Changeable | Yes | No |
| Duplicates | Yes | Yes |

### DevOps use case

Use tuples when you want to keep a collection of values unchanged, such as fixed configuration details or a fixed set of environment identifiers.

## 12. Set data type (`set`)

A set stores unique values.

### Important characteristics

- Does not allow duplicate values.
- Is mutable.
- Does not support indexing.
- Does not guarantee a particular display order.

### Syntax

```python
variable = {value1, value2, value3}
```

### Example

```python
servers = {"Web01", "App01", "DB01", "Web01"}

print(servers)
print(type(servers))
```

**Possible output:**

```text
{'Web01', 'App01', 'DB01'}
<class 'set'>
```

Notice that `Web01` appears only once. The display order may vary.

### Add an element

```python
servers = {"Web01", "App01"}
servers.add("DB01")

print(servers)
```

**Possible output:**

```text
{'Web01', 'App01', 'DB01'}
```

### DevOps use cases

Sets can be useful for:

- Removing duplicate server names
- Finding unique IP addresses
- Comparing application environments
- Identifying unique AWS resource identifiers

## 13. Dictionary data type (`dict`)

A dictionary stores information as key-value pairs.

This is one of the most important Python data types for DevOps Engineers.

### Simple explanation

Imagine you want to store complete information about one server. Instead of creating separate variables for every detail, you can store everything in one dictionary.

### Syntax

```python
variable = {
    "key1": "value1",
    "key2": "value2"
}
```

### Example: Server information

```python
server = {
    "name": "Web01",
    "ip": "192.168.1.10",
    "os": "Ubuntu",
    "status": "Running"
}

print(server)
```

**Output:**

```text
{'name': 'Web01', 'ip': '192.168.1.10', 'os': 'Ubuntu', 'status': 'Running'}
```

### Understand each key-value pair

| Key | Value |
|---|---|
| `"name"` | `"Web01"` |
| `"ip"` | `"192.168.1.10"` |
| `"os"` | `"Ubuntu"` |
| `"status"` | `"Running"` |

### Access dictionary values

```python
server = {
    "name": "Web01",
    "ip": "192.168.1.10",
    "status": "Running"
}

print(server["name"])
print(server["ip"])
print(server["status"])
```

**Output:**

```text
Web01
192.168.1.10
Running
```

### Modify dictionary values

```python
server = {
    "name": "Web01",
    "status": "Running"
}

server["status"] = "Stopped"

print(server)
```

**Output:**

```text
{'name': 'Web01', 'status': 'Stopped'}
```

### Add a new key-value pair

```python
server = {
    "name": "Web01",
    "status": "Running"
}

server["environment"] = "Production"

print(server)
```

**Output:**

```text
{'name': 'Web01', 'status': 'Running', 'environment': 'Production'}
```

### DevOps use cases

Dictionaries are commonly used to store:

- Server configurations
- AWS EC2 instance details
- Docker container information
- Kubernetes deployment information
- Application configurations
- API response data

**Remember:** Lists, dictionaries, and sets are used extensively in practical Python automation.

## 14. None data type (`NoneType`)

`None` represents the absence of a value.

For example, you have a server variable, but you have not yet assigned the server IP address.

```python
server_ip = None

print(server_ip)
print(type(server_ip))
```

**Output:**

```text
None
<class 'NoneType'>
```

You can assign a value later:

```python
server_ip = None
server_ip = "192.168.1.10"

print(server_ip)
```

**Output:**

```text
192.168.1.10
```

### DevOps use case

A deployment result, server IP address, or API response may initially be unknown. You can use `None` to represent that absence.

## 15. Complete data types practical program

Create a file called `datatypes.py`.

```python
# String
server_name = "Web01"

# Integer
cpu_cores = 4

# Float
cpu_usage = 75.5

# Boolean
server_running = True

# List
servers = ["Web01", "App01", "DB01"]

# Tuple
regions = ("Hyderabad", "Mumbai", "Chennai")

# Set
applications = {"Apache", "Nginx", "Apache"}

# Dictionary
server = {
    "name": "Web01",
    "status": "Running"
}

# None
server_ip = None

print(server_name)
print(cpu_cores)
print(cpu_usage)
print(server_running)
print(servers)
print(regions)
print(applications)
print(server)
print(server_ip)
```

Run the program:

```bash
python3 datatypes.py
```

This single program demonstrates the main Python built-in data types.

# Part 3 – Type Checking and Type Conversion

## 16. What is `type()` in Python?

The `type()` function identifies the data type of a value or variable.

### Syntax

```python
type(variable)
```

### Example

```python
name = "Python"
age = 30
salary = 45000.50
active = True

print(type(name))
print(type(age))
print(type(salary))
print(type(active))
```

**Output:**

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

### Why is `type()` important in DevOps?

Suppose an API gives you a CPU usage value as text:

```python
cpu_usage = "85"
```

You want to perform a mathematical comparison. First understand the data type and, if appropriate, convert it to a numeric type.

## 17. What is type conversion?

Type conversion means changing a value from one data type to another.

### Important conversion functions

| Function | Converts into |
|---|---|
| `int()` | Integer |
| `float()` | Float |
| `str()` | String |
| `bool()` | Boolean |
| `list()` | List |
| `tuple()` | Tuple |
| `set()` | Set |

### Example 1: String to Integer

```python
server_count = "10"
server_count = int(server_count)

print(server_count)
print(type(server_count))
```

**Output:**

```text
10
<class 'int'>
```

**Explanation:**

- Initially, `"10"` is a string.
- `int()` converts it into an integer.
- Now you can use it for numerical operations.

### Example 2: Integer to String

```python
server_count = 10
server_count = str(server_count)

print(server_count)
print(type(server_count))
```

**Output:**

```text
10
<class 'str'>
```

### Example 3: Integer to Float

```python
cpu_usage = 75
cpu_usage = float(cpu_usage)

print(cpu_usage)
print(type(cpu_usage))
```

**Output:**

```text
75.0
<class 'float'>
```

### Example 4: Float to Integer

```python
memory_usage = 85.9
memory_usage = int(memory_usage)

print(memory_usage)
```

**Output:**

```text
85
```

**Important:** `int()` removes the decimal part; it does not round to the nearest integer.

## 18. Real-time DevOps practical: Server resource information

Let's combine variables, data types, and type conversion.

Create the file:

```bash
nano server_resources.py
```

Enter the following program:

```python
server_name = "Web01"

cpu_usage = "85"
memory_usage = "70"
disk_usage = "90"

# Convert string values into integers
cpu_usage = int(cpu_usage)
memory_usage = int(memory_usage)
disk_usage = int(disk_usage)

print("Server Name:", server_name)
print("CPU Usage:", cpu_usage)
print("Memory Usage:", memory_usage)
print("Disk Usage:", disk_usage)
```

**Output:**

```text
Server Name: Web01
CPU Usage: 85
Memory Usage: 70
Disk Usage: 90
```

### Explanation

1. `server_name` stores the server name as a string.
2. `cpu_usage` initially stores `"85"` as a string.
3. `memory_usage` stores `"70"` as a string.
4. `disk_usage` stores `"90"` as a string.
5. `int()` converts each resource value into an integer.
6. `print()` displays the server resource information.

This is a simulated monitoring example. Later, we will learn how to collect actual CPU, memory, and disk metrics from Linux.

# Part 4 – Ubuntu 24.04 Hands-on Lab

## 19. Create your Day 2 project

Open your Ubuntu terminal.

### Step 1: Create a directory

```bash
mkdir -p ~/python-devops/day2
```

### Step 2: Navigate into the directory

```bash
cd ~/python-devops/day2
```

### Step 3: Create a Python file

```bash
nano variables.py
```

### Step 4: Enter the following program

```python
# Server Information
server_name = "Web01"
server_ip = "192.168.1.10"
server_count = 5
cpu_usage = 75.5
server_running = True

print("Server Name:", server_name)
print("Server IP:", server_ip)
print("Server Count:", server_count)
print("CPU Usage:", cpu_usage)
print("Server Running:", server_running)

print("Data Type:", type(server_name))
print("Data Type:", type(server_ip))
print("Data Type:", type(server_count))
print("Data Type:", type(cpu_usage))
print("Data Type:", type(server_running))
```

Save and exit Nano:

- Press `Ctrl + O` to save.
- Press `Enter` to confirm the filename.
- Press `Ctrl + X` to exit.

### Step 5: Execute the program

```bash
python3 variables.py
```

### Expected output

```text
Server Name: Web01
Server IP: 192.168.1.10
Server Count: 5
CPU Usage: 75.5
Server Running: True
Data Type: <class 'str'>
Data Type: <class 'str'>
Data Type: <class 'int'>
Data Type: <class 'float'>
Data Type: <class 'bool'>
```

### Step 6: Verify your files

```bash
ls -l
```

You should see:

```text
variables.py
```

---

## Day 2 summary

In this lesson, you learned:

- How to create and assign Python variables.
- Variable naming rules and snake_case.
- How to assign multiple variables.
- Python data types: `str`, `int`, `float`, `bool`, `list`, `tuple`, `set`, `dict`, and `NoneType`.
- How to check data types using `type()`.
- How to convert values using `int()`, `float()`, and `str()`.
- How to create and execute Python programs on Ubuntu 24.04.
- How variables and data types are used in DevOps examples.

## Practice tasks

1. Create variables for a WebLogic server name, host IP, listen port, and server status.
2. Create a list containing three application server names.
3. Create a dictionary containing a server name, IP address, operating system, and status.
4. Print the data type of each variable using `type()`.
5. Convert a CPU usage value stored as a string into an integer.
6. Create and run a Python file named `devops_day2_practice.py`.

**Suggested project directory:**

```text
~/python-devops/
└── day2/
    ├── variables.py
    ├── datatypes.py
    └── server_resources.py
```
