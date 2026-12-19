# Day 6 – Python Tuples, Sets and Dictionaries



30-Day Python for DevOps Engineer Course

Beginner level



Today we'll learn three important Python data structures:

1. **Tuples** – store ordered data that should not be changed.
2. **Sets** – store unique values and remove duplicates.
3. **Dictionaries** – store information as key-value pairs.

These are especially important in DevOps automation because server configurations, cloud resources, application settings, and deployment details are commonly represented using these structures.

## 1. Understanding the three data structures

**Tuple – Fixed information**

Ordered and immutable

`server_details = ("web01", "Linux", 22)`

**Set – Unique information**

Unique elements; no guaranteed order

`servers = {"web01", "db01", "app01"}`

**Dictionary – Key-value information**

Ordered mapping; mutable

`server = {"name": "web01", "status": "running"}`

| Feature    | Tuple   | Set                 | Dictionary            |
| ---------- | ------- | ------------------- | --------------------- |
| Syntax     | `()`    | `{}` or `set()`     | `{key: value}`        |
| Ordered    | Yes     | No guaranteed order | Yes (insertion order) |
| Mutable    | No      | Yes                 | Yes                   |
| Duplicates | Allowed | Not allowed         | Keys must be unique   |
| Access     | Index   | No indexing         | Key                   |

## 2. Python Tuples

### What is a tuple?

A tuple is an ordered collection of elements enclosed in parentheses.

Example:

```
server_details = ("web01", "Linux", 22)

print(server_details)
```

Output:

```
('web01', 'Linux', 22)
```

Here:

- `web01` is the server name.
- `Linux` is the operating system.
- `22` is the SSH port.

### Tuple characteristics

1. Maintains insertion order.
2. Allows duplicate elements.
3. Supports positive and negative indexing.
4. Supports slicing.
5. Immutable – you cannot directly add, remove, or replace elements.
6. Can contain different data types.

### A. Creating tuples

```
tools = ("Docker", "Jenkins", "Git")

print(tools)
```

Output:

```
('Docker', 'Jenkins', 'Git')
```

Empty tuple:

```
empty_tuple = ()

print(empty_tuple)
```

Tuple with one element:

```
tool = ("Docker",)

print(type(tool))
```

Output:

```
<class 'tuple'>
```

**Important:** The comma makes it a tuple. Without the comma, `("Docker")` is just a string.

### B. Accessing tuple elements

```
tools = ("Docker", "Jenkins", "Git", "Terraform")

print(tools[0])

print(tools[1])

print(tools[-1])

print(tools[-2])
```

Output:

```
Docker
Jenkins
Terraform
Git
```

### C. Tuple slicing

```
tools = ("Linux", "Git", "Docker", "Jenkins", "Kubernetes")

print(tools[0:3])

print(tools[2:])

print(tools[::-1])
```

Output:

```
('Linux', 'Git', 'Docker')
('Docker', 'Jenkins', 'Kubernetes')
('Kubernetes', 'Jenkins', 'Docker', 'Git', 'Linux')
```

### D. Tuple immutability

You cannot directly change a tuple element.

Incorrect:

```
servers = ("web01", "web02", "db01")servers[0] = "app01"
```

Output:

```
TypeError: 'tuple' object does not support item assignment
```

If you really need to update it, convert it to a list first:

```
servers = ("web01", "web02", "db01")
server_list = list(servers)server_list[0] = "app01"servers = tuple(server_list)

print(servers)
```

Output:

```
('app01', 'web02', 'db01')
```

### E. Important tuple methods

Tuples have two main methods:

| Method    | Purpose                             |
| --------- | ----------------------------------- |
| `count()` | Counts occurrences of a value       |
| `index()` | Finds the first position of a value |

Example:

```
tools = ("Docker", "Git", "Jenkins", "Git")

print(tools.count("Git"))

print(tools.index("Jenkins"))
```

Output:

```
2
2
```

You can also use built-in functions such as `len()`, `min()`, and `max()` where appropriate.

### F. Tuple packing and unpacking

Packing means putting multiple values into a tuple.

```
server = "web01", "Linux", 22print(server)
```

Unpacking means assigning tuple elements to separate variables.

```
server = ("web01", "Linux", 22)name, operating_system, port = serverprint(name)

print(operating_system)

print(port)
```

Output:

```
web01
Linux
22
```

**DevOps use case:** A tuple can represent a fixed group of configuration values, such as a server name, operating system, and SSH port.

## 3. Python Sets

### What is a set?

A set is a collection of unique elements.

Example:

```
servers = {"web01", "web02", "web01", "db01"}

print(servers)
```

Possible output:

```
{'web01', 'web02', 'db01'}
```

Notice that `web01` appears only once.

### Set characteristics

1. Does not allow duplicate elements.
2. Does not support indexing or slicing.
3. Is mutable – you can add or remove elements.
4. Does not guarantee insertion order.
5. Can contain immutable elements such as strings, integers, and tuples.
6. Cannot contain mutable elements such as lists or dictionaries.

### A. Creating sets

```
tools = {"Docker", "Jenkins", "Git"}

print(tools)
```

An empty set must be created using `set()`:

```
my_set = set()

print(type(my_set))
```

Output:

```
<class 'set'>
```

Why not `{}`?

```
my_data = {}

print(type(my_data))
```

Output:

```
<class 'dict'>
```

Because `{}` creates an empty dictionary, not a set.

### B. Adding elements

Use `add()` to add one element.

```
servers = {"web01", "web02"}servers.add("db01")

print(servers)
```

Use `update()` to add multiple elements.

```
servers = {"web01", "web02"}servers.update(["db01", "app01"])

print(servers)
```

Remember:

- `add()` adds one element.
- `update()` adds elements from an iterable.

### C. Removing elements

| Method      | Purpose                                       |
| ----------- | --------------------------------------------- |
| `remove()`  | Removes a value; raises `KeyError` if missing |
| `discard()` | Removes a value; no error if missing          |
| `pop()`     | Removes and returns an arbitrary element      |
| `clear()`   | Removes all elements                          |

Example:

```
servers = {"web01", "web02", "db01"}servers.remove("web02")

print(servers)
```

Using `discard()`:

```
servers = {"web01", "db01"}servers.discard("app01")

print(servers)
```

No error occurs if `app01` is absent.

### D. Set operations – Very important

Set operations help compare two collections.

Suppose:

```
team_a = {"web01", "web02", "db01"}
team_b = {"web02", "app01", "db01"}
```

**1. Union – Combine both sets**

```

print(team_a.union(team_b))
```

Output:

```
{'web01', 'web02', 'db01', 'app01'}
```

Equivalent operator:

```

print(team_a | team_b)
```

**2. Intersection – Common elements**

```

print(team_a.intersection(team_b))
```

Output:

```
{'web02', 'db01'}
```

Equivalent operator:

```

print(team_a & team_b)
```

**3. Difference – Elements in the first set but not the second**

```

print(team_a.difference(team_b))
```

Output:

```
{'web01'}
```

Equivalent operator:

```

print(team_a - team_b)
```

**4. Symmetric difference – Elements in either set, but not both**

```

print(team_a.symmetric_difference(team_b))
```

Output:

```
{'web01', 'app01'}
```

Equivalent operator:

```

print(team_a ^ team_b)
```

**Set operations – DevOps example**

Team A and Team B server inventories

**Team A**

web01

web02

db01

**Team B**

web02

db01

app01

- Union: all four unique servers.
- Intersection: `web02`, `db01`.
- Difference A − B: `web01`.
- Symmetric difference: `web01`, `app01`.

### E. Removing duplicates using sets

This is one of the most common uses of sets.

```
servers = ["web01", "web02", "web01", "db01", "web02"]
unique_servers = set(servers)

print(unique_servers)
```

Output contains:

```
web01
web02
db01
```

If you want to preserve the original list order while removing duplicates, use:

```
servers = ["web01", "web02", "web01", "db01", "web02"]
unique_servers = list(dict.fromkeys(servers))

print(unique_servers)
```

Output:

```
['web01', 'web02', 'db01']
```

**DevOps use case:** Remove duplicate EC2 instance names, server hostnames, or Kubernetes resource names from collected data.

## 4. Python Dictionaries

### What is a dictionary?

A dictionary stores information in **key-value pairs**.

Example:

```
server = {
    "name": "web01",
    "os": "Ubuntu",
    "port": 22,
    "status": "running"}

print(server)
```

Output:

```
{'name': 'web01', 'os': 'Ubuntu', 'port': 22, 'status': 'running'}
```

Understand the structure:

| Key      | Value     |
| -------- | --------- |
| `name`   | `web01`   |
| `os`     | `Ubuntu`  |
| `port`   | `22`      |
| `status` | `running` |

A dictionary is particularly useful because you can access information by meaningful keys instead of remembering numeric positions.

### Dictionary characteristics

1. Stores key-value pairs.
2. Maintains insertion order.
3. Is mutable.
4. Keys must be unique.
5. Values can be duplicated.
6. Keys must be hashable (such as strings, integers, or tuples of hashable values).
7. Values can be any Python data type, including lists and other dictionaries.

### A. Creating a dictionary

```
server = {
    "name": "web01",
    "environment": "production",
    "status": "running"}

print(server)
```

You can also create an empty dictionary:

```
server = {}

print(type(server))
```

Output:

```
<class 'dict'>
```

Another way:

```
server = dict(name="web01", status="running")

print(server)
```

### B. Accessing dictionary values

Use the key inside square brackets.

```
server = {
    "name": "web01",
    "os": "Ubuntu",
    "port": 22,
    "status": "running"}

print(server["name"])

print(server["os"])

print(server["port"])

print(server["status"])
```

Output:

```
web01
Ubuntu
22
running
```

### C. Using get()

`get()` retrieves a value safely.

```
server = {
    "name": "web01",
    "status": "running"}

print(server.get("name"))

print(server.get("environment"))
```

Output:

```
web01
None
```

You can specify a default value:

```

print(server.get("environment", "Not configured"))
```

Output:

```
Not configured
```

**Difference:**

```
server = {"name": "web01"}

print(server["environment"])
```

This raises `KeyError`.

But:

```

print(server.get("environment"))
```

Returns `None` instead.

Use `get()` when a key may not exist.

### D. Adding new key-value pairs

```
server = {
    "name": "web01",
    "status": "running"}server["environment"] = "production"server["port"] = 22print(server)
```

Output:

```
{
    'name': 'web01',
    'status': 'running',
    'environment': 'production',
    'port': 22
}
```

### E. Updating dictionary values

```
server = {
    "name": "web01",
    "status": "stopped"}server["status"] = "running"
print(server)
```

Output:

```
{'name': 'web01', 'status': 'running'}
```

You can also update several values:

```
server.update({
    "status": "running",
    "environment": "production"})

print(server)
```

`update()` adds new keys and updates existing keys.

### F. Removing dictionary elements

| Method       | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `pop("key")` | Removes the specified key and returns its value      |
| `popitem()`  | Removes and returns the last inserted key-value pair |
| `del`        | Deletes a specified key                              |
| `clear()`    | Removes all items                                    |

Example using `pop()`:

```
server = {
    "name": "web01",
    "os": "Ubuntu",
    "port": 22}
removed_value = server.pop("port")

print("Removed:", removed_value)

print(server)
```

Output:

```
Removed: 22
{'name': 'web01', 'os': 'Ubuntu'}
```

Example using `del`:

```
del server["os"]

print(server)
```

Example using `popitem()`:

```
server = {
    "name": "web01",
    "status": "running",
    "port": 22}

print(server.popitem())
```

Output:

```
('port', 22)
```

### G. Dictionary methods – Important

| Method         | Purpose                                            |
| -------------- | -------------------------------------------------- |
| `keys()`       | Returns all keys                                   |
| `values()`     | Returns all values                                 |
| `items()`      | Returns key-value pairs                            |
| `get()`        | Safely retrieves a value                           |
| `update()`     | Adds or updates entries                            |
| `pop()`        | Removes a specified key                            |
| `popitem()`    | Removes the last inserted pair                     |
| `copy()`       | Creates a shallow copy                             |
| `clear()`      | Removes all entries                                |
| `setdefault()` | Gets a key's value, or inserts a default if absent |

Example:

```
server = {
    "name": "web01",
    "os": "Ubuntu",
    "status": "running"}

print(server.keys())

print(server.values())

print(server.items())
```

Output:

```
dict_keys(['name', 'os', 'status'])
dict_values(['web01', 'Ubuntu', 'running'])
dict_items([('name', 'web01'), ('os', 'Ubuntu'), ('status', 'running')])
```

### H. Iterating through dictionaries

**1. Iterate through keys**

```
server = {
    "name": "web01",
    "os": "Ubuntu",
    "status": "running"}

for key in server:
    print(key)
```

Output:

```
name
os
status
```

**2. Iterate through values**

```

for value in server.values():
    print(value)
```

Output:

```
web01
Ubuntu
running
```

**3. Iterate through keys and values**

```

for key, value in server.items():
    print(f"{key}: {value}")
```

Output:

```
name: web01
os: Ubuntu
status: running
```

This is especially useful when generating server reports.

### I. Nested dictionaries

A nested dictionary contains one or more dictionaries inside another dictionary.

Example:

```
servers = {
    "server1": {
    "name": "web01",
    "status": "running",
    "cpu": 45
},
    "server2": {
    "name": "db01",
    "status": "stopped",
    "cpu": 0
}}

print(servers["server1"]["name"])

print(servers["server2"]["status"])

print(servers["server1"]["cpu"])
```

Output:

```
web01
stopped
45
```

**Real DevOps use case:** This structure can represent multiple servers with their CPU usage, operating systems, environments, and service statuses.

### J. Dictionary inside a list

This is a very common structure in Python automation.

```
servers = [    {"name": "web01", "status": "running"},    {"name": "db01", "status": "stopped"},    {"name": "app01", "status": "running"}]

for server in servers:
    print(f"{server['name']} - {server['status']}")
```

Output:

```
web01 - running
db01 - stopped
app01 - running
```

This structure is useful when processing information returned from cloud APIs.

## 5. Real DevOps comparison – When should you use each?

| Scenario                                     | Recommended structure | Reason                                     |
| -------------------------------------------- | --------------------- | ------------------------------------------ |
| Fixed server configuration                   | Tuple                 | Values should not be modified accidentally |
| Remove duplicate server names                | Set                   | Keeps unique values                        |
| Store server configuration                   | Dictionary            | Easy access using named keys               |
| Store multiple server records                | List of dictionaries  | Each server has its own attributes         |
| Compare two teams' server inventories        | Sets                  | Union, intersection and difference         |
| Store ordered collection of deployment tools | List                  | Easy to add, remove and update             |

One important example to remember:

```
servers = [    {"name": "web01", "environment": "production", "status": "running"},    {"name": "db01", "environment": "production", "status": "stopped"},    {"name": "app01", "environment": "testing", "status": "running"}]
```

Here:

- The outer structure is a list.
- Each server record is a dictionary.
- The dictionary values include strings.

You will see this pattern frequently in Python DevOps scripts and API responses.

## 6. Ubuntu 24.04 practical – Create your Day 6 workspace

Open your Ubuntu terminal.

### Step 1: Create directory

```
mkdir -p ~/python-devops/day6
cd ~/python-devops/day6
```

### Step 2: Create a tuple program

```
nano tuple_example.py
```

Paste:

```
# Create
tupleserver_details = ("web01", "Ubuntu", 22)# Display tuple

print("Server Details:", server_details)# Access values

print("Server:", server_details[0])

print("Operating System:", server_details[1])

print("SSH Port:", server_details[2])# Display tuple length

print("Total details:", len(server_details))
```

Execute:

```
python3 tuple_example.py
```

Expected output:

```
Server Details: ('web01', 'Ubuntu', 22)
Server: web01
Operating System: Ubuntu
SSH Port: 22
Total details: 3
```

### Step 3: Create a set program

```
nano set_example.py
```

Paste:

```
# Server list containing
duplicatesservers = ["web01", "web02", "web01", "db01", "web02"]

print("Original Servers:", servers)# Convert list to
setunique_servers = set(servers)

print("Unique Servers:", unique_servers)# Count unique servers

print("Total Unique Servers:", len(unique_servers))
```

Run:

```
python3 set_example.py
```

Expected output will contain three unique servers. Their display order may vary.

### Step 4: Create a dictionary program

```
nano dictionary_example.py
```

Paste:

```
# Create server
dictionaryserver = {
    "name": "web01",
    "os": "Ubuntu",
    "port": 22,
    "status": "running"}# Display information

print("Server Name:",
server["name"])

print("Operating System:",
server["os"])

print("SSH Port:",
server["port"])

print("Status:",
server["status"])# Add new informationserver["environment"] = "production"# Update statusserver["status"] = "maintenance"# Display complete dictionary

print("\nUpdated Server Details:")

for key, value in server.items():
    print(f"{key}: {value}")
```

Run:

```
python3 dictionary_example.py
```

Expected output:

```
Server Name: web01
Operating System: Ubuntu
SSH Port: 22
Status: running

Updated Server Details:
name: web01
os: Ubuntu
port: 22
status: maintenance
environment: production
```

## 7. Real-time DevOps project 1 – Complete server inventory management

Hands-on project

**Scenario:** You are a DevOps engineer responsible for managing Linux servers. Your manager wants a report containing server name, operating system, environment, CPU usage, and status.

We'll use a list of dictionaries.

### Step 1: Create the file

```
nano server_management.py
```

### Step 2: Add this code

```
# Server
inventoryservers = [    {
    "name": "web01",
    "os": "Ubuntu",
    "environment": "production",
    "cpu": 45,
    "status": "running"
},    {
    "name": "db01",
    "os": "Ubuntu",
    "environment": "production",
    "cpu": 90,
    "status": "running"
},    {
    "name": "app01",
    "os": "Amazon Linux",
    "environment": "testing",
    "cpu": 35,
    "status": "stopped"
}]# Display server report

print("SERVER INVENTORY REPORT")

print("-----------------------")

for server in servers:
    print(f"Server Name: {server['name']}")
print(f"Operating System: {server['os']}")
print(f"Environment: {server['environment']}")
```

### Step 3: Run the script

```
python3 server_management.py
```

Expected high CPU report:

```
HIGH CPU ALERT
WARNING: db01 CPU usage is 90%

Total Servers: 3
```

### Step 4: Understand the project

| Python concept | How we used it                  |
| -------------- | ------------------------------- |
| List           | Stores multiple server records  |
| Dictionary     | Stores each server's properties |
| String         | Stores name, OS and status      |
| Integer        | Stores CPU usage                |
| `for` loop     | Processes each server           |
| `if` condition | Detects high CPU usage          |
| `len()`        | Counts servers                  |
| f-string       | Formats the report              |

This is sample inventory data, not live server monitoring.

## 8. Real-time DevOps project 2 – Duplicate server detection

**Scenario:** Your team receives server names from different monitoring sources. Some names appear multiple times. You need to identify duplicates.

Create:

```
nano duplicate_servers.py
```

Code:

```
# Server names collected from different
sourcesservers = [    "web01",
    "web02",
    "db01",
    "web01",
    "app01",
    "db01",
    "web02"]# Convert list into
setunique_servers = set(servers)# Calculate duplicate
countduplicate_count = len(servers) - len(unique_servers)

print("Original Server Count:", len(servers))

print("Unique Server Count:", len(unique_servers))

print("Duplicate Entries:", duplicate_count)

print("\nUnique Servers:")

for server in unique_servers:
    print(server)
```

Run:

```
python3 duplicate_servers.py
```

Expected summary:

```
Original Server Count: 7
Unique Server Count: 4
Duplicate Entries: 3
```

**Learning:** Sets help remove duplicates, and `len()` helps calculate the difference.

## 9. Real-time DevOps project 3 – Compare server inventories

**Scenario:** Team A and Team B maintain separate server inventories. Your manager wants to know which servers are common and which are missing from each team's list.

Create:

```
nano compare_servers.py
```

Code:

```
# Team A
inventoryteam_a = {"web01", "web02", "db01", "app01"}# Team B
inventoryteam_b = {"web02", "db01", "monitor01"}# Common
serverscommon_servers = team_a.intersection(team_b)# Servers only in Team
Aonly_team_a = team_a.difference(team_b)# Servers only in Team
Bonly_team_b = team_b.difference(team_a)# All
serversall_servers = team_a.union(team_b)

print("COMMON SERVERS:")

print(common_servers)

print("\nONLY IN TEAM A:")

print(only_team_a)

print("\nONLY IN TEAM B:")

print(only_team_b)

print("\nALL SERVERS:")

print(all_servers)
```

Run:

```
python3 compare_servers.py
```

Expected information:

```
COMMON SERVERS:
web02, db01

ONLY IN TEAM A:
web01, app01

ONLY IN TEAM B:
monitor01

ALL SERVERS:
web01, web02, db01, app01, monitor01
```

The order of set elements may vary.

**Real-world use:** This logic can help compare deployment inventories, environment configurations, or resource lists collected from different teams.

## 10. Real-time DevOps project 4 – Environment configuration checker

**Scenario:** You have application configurations for development, testing, and production. You want to check whether the required settings exist.

Create:

```
nano config_checker.py
```

Code:

```
# Application
configurationconfig = {
    "application": "payment-service",
    "environment": "production",
    "port": 8080,
    "database": "payment_db",
    "debug": False}# Required configuration
keysrequired_keys = {
    "application",
    "environment",
    "port",
    "database",
    "debug"}# Get configured
keysconfigured_keys = set(config.keys())# Find missing
keysmissing_keys = required_keys - configured_keysprint("APPLICATION CONFIGURATION CHECK")

print("--------------------------------")

if missing_keys:
    print("Missing configurations:", missing_keys)
else:
    print("All required configurations are available")

print("\nApplication:", config.get("application"))

print("Environment:", config.get("environment"))

print("Port:", config.get("port"))

print("Debug:", config.get("debug"))
```

Run:

```
python3 config_checker.py
```

Expected output:

```
APPLICATION CONFIGURATION CHECK
--------------------------------
All required configurations are available

Application: payment-service
Environment: production
Port: 8080
Debug: False
```

Try removing the `database` entry and run the program again. It should report the missing configuration.

**DevOps use case:** Validate required deployment settings before starting an application. This example checks key presence, not whether each value is valid.

## 11. Important differences – Interview revision

| Question                        | Answer                                                             |
| ------------------------------- | ------------------------------------------------------------------ |
| List vs tuple                   | List is mutable; tuple is immutable                                |
| Tuple vs set                    | Tuple is ordered and allows duplicates; set stores unique elements |
| Set vs dictionary               | Set stores unique values; dictionary stores key-value pairs        |
| `add()` vs `update()`           | `add()` inserts one set element; `update()` inserts multiple       |
| `remove()` vs `discard()`       | `remove()` raises an error if missing; `discard()` does not        |
| `get()` vs `[]` in dictionaries | `get()` safely handles missing keys; `[]` raises `KeyError`        |
| `keys()` vs `values()`          | Returns dictionary keys vs values                                  |
| `items()`                       | Returns key-value pairs                                            |
| `pop()` in a dictionary         | Removes a specified key and returns its value                      |
| `pop()` in a list               | Removes an element by index and returns it                         |

## 12. Day 6 exercises

Complete these exercises on Ubuntu.

**Exercise 1 – Tuple**

Create:

```
devops_tools = ("Linux", "Git", "Docker", "Jenkins", "Terraform")
```

Tasks:

1. Print the first tool.
2. Print the last tool.
3. Print the first three tools.
4. Find the position of `Jenkins`.
5. Count how many times `Docker` appears.
6. Explain why you cannot modify the tuple directly.

**Exercise 2 – Set**

Create:

```
servers = ["web01", "web02", "web01", "db01", "app01", "db01"]
```

Tasks:

1. Convert the list into a set.
2. Print the unique server names.
3. Add `monitor01`.
4. Remove `web02`.
5. Find the total number of unique servers.

**Exercise 3 – Set operations**

Create:

```
aws_servers = {"web01", "web02", "db01"}
azure_servers = {"web02", "app01", "db01"}
```

Tasks:

1. Find all servers.
2. Find common servers.
3. Find servers only in AWS.
4. Find servers only in Azure.
5. Find servers that are exclusive to either cloud.

**Exercise 4 – Dictionary**

Create:

```
server = {
    "name": "web01",
    "os": "Ubuntu",
    "cpu": 85,
    "status": "running"}
```

Tasks:

1. Print the server name.
2. Print the operating system.
3. Change CPU usage to 60.
4. Add environment as production.
5. Add SSH port 22.
6. Print all key-value pairs.
7. Remove the status key.

**Exercise 5 – Complete DevOps inventory**

Create a list of at least five dictionaries representing servers.

Each server must have:

- Name
- Operating system
- Environment
- CPU usage
- Status

Write a program to:

1. Display all servers.
2. Find stopped servers.
3. Find servers with CPU above 80%.
4. Count production servers.
5. Print a final summary.
