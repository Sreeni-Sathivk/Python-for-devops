# Day 21 – JSON, YAML and Configuration Automation with Python

**Course:** Python for DevOps Engineers (Day 21 of 30)  
**Level:** Beginner-friendly  
**Environment:** Ubuntu 24.04  
**Workspace:** `~/python-devops/day21`

Day 21 of 30

Beginner-friendly

**Course:** Python for DevOps Engineers\
**Environment:** Ubuntu 24.04\
**Workspace:** `~/python-devops/day21`

## 1. Today's learning objectives

By the end of Day 21, you will understand:

1. What JSON is and why DevOps engineers use it.
2. JSON data types and Python data types.
3. Reading JSON files using `json.load()`.
4. Writing JSON files using `json.dump()`.
5. Converting JSON strings using `loads()` and `dumps()`.
6. What YAML is and how it differs from JSON.
7. Installing and using PyYAML.
8. Reading and writing YAML files.
9. Validating configuration files.
10. Building a practical DevOps configuration manager.

## 2. What is JSON?

JSON stands for **JavaScript Object Notation**.

JSON is a lightweight data format used to store and exchange information between applications.

DevOps engineers commonly use JSON for:

- AWS configuration and API responses.
- Azure service configurations.
- REST API requests and responses.
- Docker and Kubernetes-related tooling.
- Application configuration.
- Automation scripts.
- Monitoring data.

For example, imagine you have three servers.

You want to store their information:

- Server name
- IP address
- CPU usage
- Memory usage
- Status

JSON can store this information in a structured format.

### Example JSON

```
{
    "server_name": "web-server-01",
    "ip_address": "192.168.1.10",
    "cpu": 75,
    "memory": 80,
    "status": "running"
}
```

**Explanation:**

| JSON field    | Meaning         |
| ------------- | --------------- |
| `server_name` | Server hostname |
| `ip_address`  | Server IP       |
| `cpu`         | CPU usage       |
| `memory`      | Memory usage    |
| `status`      | Server status   |

JSON uses key-value pairs.

## 3. JSON data types

JSON supports these main data types:

| JSON type      | Example          | Python equivalent |
| -------------- | ---------------- | ----------------- |
| String         | `"Ubuntu"`       | `str`             |
| Number         | `100`            | `int`             |
| Decimal number | `85.5`           | `float`           |
| Boolean        | `true`           | `True`            |
| Array          | `[1, 2, 3]`      | `list`            |
| Object         | `{"name":"web"}` | `dict`            |
| Null           | `null`           | `None`            |

Important differences:

- JSON strings and keys use double quotes.
- JSON uses `true` and `false`, not Python's `True` and `False`.
- JSON uses `null`, not Python's `None`.
- JSON does not support Python tuples, sets, or comments.

## 4. Create your Day 21 workspace

Open Ubuntu terminal.

```
mkdir -p ~/python-devops/day21
cd ~/python-devops/day21
```

Verify:

```
pwd
```

Expected output:

```
/home/your-user/python-devops/day21
```

## 5. Python JSON module

Python provides a built-in module called `json`.

You do not need to install it using pip.

```
import json
```

There are four important JSON functions:

| Function       | Purpose                                |
| -------------- | -------------------------------------- |
| `json.load()`  | Read JSON from a file                  |
| `json.loads()` | Convert a JSON string into Python data |
| `json.dump()`  | Write Python data into a JSON file     |
| `json.dumps()` | Convert Python data into a JSON string |

Remember:

- `load` = file.
- `loads` = string.
- `dump` = write to file.
- `dumps` = create string.

## 6. Practical 1 – Convert Python dictionary into JSON

Create a file:

```
nano json_basic.py
```

Add:

```
import json

server = {
    "name": "web-server-01",
    "ip": "192.168.1.10",
    "cpu": 75,
    "memory": 80,
    "status": "running",
}

json_data = json.dumps(server)
print(json_data)
print(type(json_data))
```

Run:

```
python3 json_basic.py
```

Expected output:

```
{"name": "web-server-01", "ip": "192.168.1.10", "cpu": 75, "memory": 80, "status": "running"}
<class 'str'>
```

### Explanation

- `import json`: imports the JSON module.
- `server`: Python dictionary.
- `json.dumps(server)`: converts the dictionary into a JSON-formatted string.
- `type(json_data)`: confirms that the result is a Python string.

**Important:** `json.dumps()` does not create a file. It creates a string.

## 7. Practical 2 – Make JSON output readable

Create:

```
nano json_pretty.py
```

Add:

```
import json

server = {
    "name": "web-server-01",
    "ip": "192.168.1.10",
    "cpu": 75,
    "memory": 80,
    "status": "running",
}

json_data = json.dumps(server, indent=4)
print(json_data)
```

Run:

```
python3 json_pretty.py
```

Expected output:

```
{
    "name": "web-server-01",
    "ip": "192.168.1.10",
    "cpu": 75,
    "memory": 80,
    "status": "running"
}
```

`indent=4` makes JSON easier for humans to read.

## 8. Practical 3 – Write JSON into a file

Now let's create a real JSON configuration file.

Create:

```
nano json_write.py
```

Add:

```
import json

server = {
    "name": "web-server-01",
    "ip": "192.168.1.10",
    "cpu": 75,
    "memory": 80,
    "status": "running",
}

with open("server.json", "w", encoding="utf-8") as file:
    json.dump(server, file, indent=4)

print("JSON file created successfully")
```

Run:

```
python3 json_write.py
```

Check the file:

```
cat server.json
```

Expected output:

```
{
    "name": "web-server-01",
    "ip": "192.168.1.10",
    "cpu": 75,
    "memory": 80,
    "status": "running"
}
```

### **Difference between **`dump()`** and **`dumps()`

**Using **`dump()`**:**

```
json.dump(server, file, indent=4)
```

Writes JSON directly into a file.

**Using **`dumps()`**:**

```
json_data = json.dumps(server, indent=4)
```

Returns JSON as a string.

## 9. Practical 4 – Read JSON from a file

Create:

```
nano json_read.py
```

Add:

```
import json

with open("server.json", "r", encoding="utf-8") as file:
    server = json.load(file)

print(server)
print("Server name:", server["name"])
print("IP address:", server["ip"])
print("CPU:", server["cpu"])
print("Memory:", server["memory"])
print("Status:", server["status"])
```

Run:

```
python3 json_read.py
```

Expected output:

```
{'name': 'web-server-01', 'ip': '192.168.1.10', 'cpu': 75, 'memory': 80, 'status': 'running'}
Server name: web-server-01
IP address: 192.168.1.10
CPU: 75
Memory: 80
Status: running
```

Notice that Python converts the JSON object into a dictionary.

## 10. Practical 5 – Convert JSON string into Python dictionary

Create:

```
nano json_loads.py
```

Add:

```
import json

json_string = """{
    "server": "web-01",
    "cpu": 85,
    "status": "running"
}"""

server = json.loads(json_string)
print(server)
print(type(server))
print(server["server"])
print(server["cpu"])
```

Run:

```
python3 json_loads.py
```

Expected output:

```
{'server': 'web-01', 'cpu': 85, 'status': 'running'}
<class 'dict'>
web-01
85
```

`json.loads()` converts a JSON string into a Python object.

## 11. Practical 6 – Work with multiple servers in JSON

This is an important DevOps example.

Create:

```
nano servers.json
```

Add:

```
{
    "servers": [
        {
            "name": "web-01",
            "ip": "192.168.1.10",
            "cpu": 75,
            "status": "running"
        },
        {
            "name": "web-02",
            "ip": "192.168.1.11",
            "cpu": 92,
            "status": "running"
        },
        {
            "name": "db-01",
            "ip": "192.168.1.20",
            "cpu": 45,
            "status": "stopped"
        }
    ]
}
```

Create:

```
nano server_inventory.py
```

Add:

```
import json

with open("servers.json", "r", encoding="utf-8") as file:
    data = json.load(file)

servers = data["servers"]

for server in servers:
    print("Server:", server["name"])
    print("IP:", server["ip"])
    print("CPU:", server["cpu"])
    print("Status:", server["status"])
    print("----------------------")
```

Run:

```
python3 server_inventory.py
```

Expected output:

```
Server: web-01
IP: 192.168.1.10
CPU: 75
Status: running
----------------------
Server: web-02
IP: 192.168.1.11
CPU: 92
Status: running
----------------------
Server: db-01
IP: 192.168.1.20
CPU: 45
Status: stopped
----------------------
```

### Find servers with high CPU usage

Create:

```
nano high_cpu_servers.py
```

```
import jsonwith open("servers.json", "r", encoding="utf-8") as file:    data = json.load(file)for server in data["servers"]:    if server["cpu"] >= 80:        print(            f"ALERT: {server['name']} "            f"has high CPU usage: {server['cpu']}%"        )
```

Expected output:

```
ALERT: web-02 has high CPU usage: 92%
```

These are sample metrics from a local JSON file, not live server measurements.

## 12. Handling invalid JSON

Sometimes JSON files contain syntax mistakes.

For example:

```
{
    "name": "web-01",
    "cpu": 75,
}
```

The trailing comma is invalid JSON.

Create:

```
nano json_exception.py
```

```
import jsontry:    with open("server.json", "r", encoding="utf-8") as file:        data = json.load(file)    print("JSON loaded successfully")    print(data)except FileNotFoundError:    print("Configuration file not found")except json.JSONDecodeError as error:    print("Invalid JSON:", error)except OSError as error:    print("File operation failed:", error)
```

Run:

```
python3 json_exception.py
```

This combines Day 14 exception handling with Day 21 JSON processing.

## 13. What is YAML?

Important DevOps concept

YAML stands for **YAML Ain't Markup Language**.

YAML is a human-readable format used for configuration files.

It is especially common in:

- Ansible playbooks.
- Kubernetes manifests.
- Docker Compose files.
- CI/CD pipeline configuration.
- Application settings.
- Infrastructure automation.

Example:

```
server:
  name: web-server-01
  ip: 192.168.1.10
  cpu: 75
  memory: 80
  status: running
```

Compare this with JSON:

```
{
    "server": {
        "name": "web-server-01",
        "ip": "192.168.1.10",
        "cpu": 75,
        "memory": 80,
        "status": "running"
    }
}
```

YAML is often shorter and easier for people to edit.

## 14. JSON vs YAML

| Feature        | JSON                         | YAML                |
| -------------- | ---------------------------- | ------------------- |
| Readability    | Structured                   | Very human-readable |
| Syntax         | Braces and brackets          | Indentation         |
| Comments       | Not supported                | Supported           |
| Python library | `json`                       | PyYAML              |
| Common use     | APIs and data exchange       | Configuration       |
| Indentation    | Not structurally significant | Significant         |

**Important:** YAML indentation matters. Use spaces, not tabs.

## 15. Install PyYAML on Ubuntu 24.04

Python's `json` module is built in, but YAML support requires a third-party package.

Ubuntu may prevent installing Python packages directly into its system-managed Python environment (PEP 668).

Use a virtual environment.

```
cd ~/python-devops/day21

sudo apt update
sudo apt install python3-venv -y

python3 -m venv .venv

source .venv/bin/activate

python -m pip install --upgrade pip

python -m pip install PyYAML
```

Verify:

```
python -c "import yaml; print(yaml.__version__)"
```

Expected: a PyYAML version number.

Whenever you return to this project in a new terminal, activate the environment:

```
cd ~/python-devops/day21
source .venv/bin/activate
```

When finished:

```
deactivate
```

## 16. Practical 7 – Read YAML file using Python

Create:

```
nano server.yaml
```

Add:

```
server:
  name: web-server-01
  ip: 192.168.1.10
  cpu: 75
  memory: 80
  status: running
```

Create:

```
nano yaml_read.py
```

Add:

```
import yaml

with open("server.yaml", "r", encoding="utf-8") as file:
    data = yaml.safe_load(file)

print(data)
print("Server name:", data["server"]["name"])
print("IP address:", data["server"]["ip"])
print("CPU:", data["server"]["cpu"])
print("Status:", data["server"]["status"])
```

Run:

```
python yaml_read.py
```

Expected output:

```
{'server': {'name': 'web-server-01', 'ip': '192.168.1.10', 'cpu': 75, 'memory': 80, 'status': 'running'}}
Server name: web-server-01
IP address: 192.168.1.10
CPU: 75
Status: running
```

### Why **`yaml.safe_load()`**?

Use `yaml.safe_load()` when loading YAML configuration from files.

It parses standard YAML data types without constructing arbitrary Python objects.

Avoid using unrestricted `yaml.load()` on untrusted YAML.

## 17. Practical 8 – Write YAML file using Python

Create:

```
nano yaml_write.py
```

Add:

```
import yamlserver = {    "server": {        "name": "web-server-02",        "ip": "192.168.1.11",        "cpu": 65,        "memory": 70,        "status": "running"    }}with open("output.yaml", "w", encoding="utf-8") as file:    yaml.safe_dump(server, file, sort_keys=False)print("YAML file created successfully")
```

Run:

```
python yaml_write.py
```

Check:

```
cat output.yaml
```

Expected output:

```
server:
  name: web-server-02
  ip: 192.168.1.11
  cpu: 65
  memory: 70
  status: running
```

`yaml.safe_dump()` converts Python data into YAML and writes it to a file.

## 18. Practical 9 – YAML with multiple servers

Create:

```
nano servers.yaml
```

```
servers:
  - name: web-01
    ip: 192.168.1.10
    cpu: 75
    status: running

  - name: web-02
    ip: 192.168.1.11
    cpu: 92
    status: running

  - name: db-01
    ip: 192.168.1.20
    cpu: 45
    status: stopped
```

Create:

```
nano yaml_server_monitor.py
```

```
import yaml

with open("servers.yaml", "r", encoding="utf-8") as file:
    data = yaml.safe_load(file)

for server in data["servers"]:
    print(
        f"Server: {server['name']} | "
        f"CPU: {server['cpu']}% | "
        f"Status: {server['status']}"
    )
    if server["cpu"] >= 80:
        print("WARNING: High CPU usage")
```

Run:

```
python yaml_server_monitor.py
```

Expected output:

```
Server: web-01 | CPU: 75% | Status: running
Server: web-02 | CPU: 92% | Status: running
WARNING: High CPU usage
Server: db-01 | CPU: 45% | Status: stopped
```

Again, these are example configuration values, not live monitoring results.

## 19. Main project – DevOps Configuration Manager

Hands-on project

Now let's combine:

- Python dictionaries.
- JSON.
- YAML.
- Functions.
- Loops.
- Conditional statements.
- Exception handling.

### Project architecture

**Configuration files**

`config.json` or `config.yaml`

**Python Configuration Manager**

Read → Parse → Validate

**Deployment Readiness Report**

Valid configuration / Errors / Warnings

### Step 1 – Create project directory

```
cd ~/python-devops/day21

mkdir -p devops_config_manager
cd devops_config_manager
```

### Step 2 – Create JSON configuration

```
nano config.json
```

Add:

```
{
    "environment": "production",
    "application": "department-management",
    "servers": [
        {
            "name": "web-01",
            "ip": "192.168.1.10",
            "cpu": 75,
            "memory": 70,
            "status": "running"
        },
        {
            "name": "web-02",
            "ip": "192.168.1.11",
            "cpu": 92,
            "memory": 85,
            "status": "running"
        },
        {
            "name": "db-01",
            "ip": "192.168.1.20",
            "cpu": 45,
            "memory": 60,
            "status": "stopped"
        }
    ]
}
```

### Step 3 – Create Python configuration manager

Create:

```
nano config_manager.py
```

Add the complete code:

```
import jsonfrom pathlib import Pathdef load_config(file_name):    path = Path(file_name)    try:        with path.open("r", encoding="utf-8") as file:            return json.load(file)    except FileNotFoundError:        print(f"ERROR: File not found: {path}")    except json.JSONDecodeError as error:        print(f"ERROR: Invalid JSON: {error}")    except OSError as error:        print(f"ERROR: Cannot read configuration: {error}")    return Nonedef validate_config(config):    errors = []    if not isinstance(config, dict):        return ["Configuration must be a JSON object"]    required_fields = ["environment", "application", "servers"]    for field in required_fields:        if field not in config:            errors.append(f"Missing required field: {field}")    servers = config.get("servers")    if not isinstance(servers, list):
```

### Step 4 – Run the project

```
python3 config_manager.py
```

Expected output includes:

```
Configuration validation successful.

========== DEVOPS CONFIGURATION REPORT ==========
Environment: production
Application: department-management

Server details:
----------------------------------------
Name: web-01
IP: 192.168.1.10
CPU: 75
Memory: 70
Status: running
----------------------------------------
Name: web-02
IP: 192.168.1.11
CPU: 92
Memory: 85
Status: running
WARNING: High CPU usage
----------------------------------------
Name: db-01
IP: 192.168.1.20
CPU: 45
Memory: 60
Status: stopped
WARNING: Server is not running

Report completed.
=================================================
```

### Step 5 – Test configuration validation

Open `config.json` and change one CPU value to:

```
"cpu": 150
```

Run again:

```
python3 config_manager.py
```

Expected validation error:

```
Configuration validation failed:
- Server 2: cpu must be between 0 and 100
```

The program generates a readiness report from configuration data. It does not connect to servers or perform deployments.

### Step 6 – Optional: Support YAML too

If PyYAML is installed in your Day 21 virtual environment, you can extend `load_config()` to support both file types.

Replace the original `load_config()` with:

```
import jsonimport yamlfrom pathlib import Pathdef load_config(file_name):    path = Path(file_name)    try:        with path.open("r", encoding="utf-8") as file:            if path.suffix == ".json":                return json.load(file)            elif path.suffix in (".yaml", ".yml"):                return yaml.safe_load(file)            else:                print("Unsupported configuration format")                return None    except FileNotFoundError:        print("Configuration file not found")    except json.JSONDecodeError as error:        print("Invalid JSON:", error)    except yaml.YAMLError as error:        print("Invalid YAML:", error)    except OSError as error:        print("File operation error:", error)    return None
```

Then change:

```
config = load_config("config.json")
```

to:

```
config = load_config("config.yaml")
```

Create `config.yaml` with the equivalent configuration structure before running it.

## 20. Exercises with solutions

### Exercise 1 – Create a JSON dictionary

Create a Python dictionary containing:

- Server name
- IP address
- CPU usage
- Status

Convert it to a JSON string.

**Solution:**

```
import jsonserver = {    "name": "app-01",    "ip": "10.0.0.10",    "cpu": 60,    "status": "running"}print(json.dumps(server, indent=4))
```

### Exercise 2 – Read a JSON file

Read `servers.json` and print all server names.

**Solution:**

```
import jsonwith open("servers.json", "r", encoding="utf-8") as file:    data = json.load(file)for server in data["servers"]:    print(server["name"])
```

### Exercise 3 – Find high CPU servers

Print server names where CPU is greater than 80%.

**Solution:**

```
import jsonwith open("servers.json", "r", encoding="utf-8") as file:    data = json.load(file)for server in data["servers"]:    if server["cpu"] > 80:        print(server["name"])
```

### Exercise 4 – Create a YAML file

Create a YAML configuration for:

- Application name: payment-service
- Environment: production
- Port: 8080

**Solution:**

```
application: payment-service
environment: production
port: 8080
```

### Exercise 5 – Read YAML using Python

**Solution:**

```
import yamlwith open("application.yaml", "r", encoding="utf-8") as file:    data = yaml.safe_load(file)print("Application:", data["application"])print("Environment:", data["environment"])print("Port:", data["port"])
```

### Exercise 6 – Validate a deployment configuration

Check whether the required keys `application`, `environment`, and `port` exist.

**Solution:**

```
config = {    "application": "payment-service",    "environment": "production",    "port": 8080}required_keys = ["application", "environment", "port"]for key in required_keys:    if key not in config:        print("Missing:", key)print("Validation completed")
```

## 21. Interview questions and answers

**1. What is JSON?**

JSON is a lightweight data-interchange format used to exchange structured information between applications.

**2. What is YAML?**

YAML is a human-readable data serialization format commonly used for configuration.

**3. What is the difference between JSON and YAML?**

JSON uses braces, brackets and quoted keys. YAML commonly uses indentation and is often easier to edit manually.

**4. What is Python's JSON module?**

The built-in `json` module provides functions to read, write and convert JSON data.

**5. What is **`json.load()`**?**

It reads JSON data from a file and converts it into Python objects.

**6. What is **`json.loads()`**?**

It converts a JSON string into Python objects.

**7. What is **`json.dump()`**?**

It writes Python data into a JSON file.

**8. What is **`json.dumps()`**?**

It converts Python data into a JSON-formatted string.

**9. What is the difference between **`dump()`** and **`dumps()`**?**

`dump()` writes to a file-like object; `dumps()` returns a string.

**10. What is PyYAML?**

PyYAML is a third-party Python package for parsing and writing YAML.

**11. How do you install PyYAML?**

```
python -m pip install PyYAML
```

Prefer installing it inside a virtual environment.

**12. What is **`yaml.safe_load()`**?**

It parses YAML using safe handling of standard YAML data types.

**13. What is **`yaml.safe_dump()`**?**

It serializes Python data into YAML.

**14. Why is YAML indentation important?**

Indentation defines the structure and nesting of YAML data.

**15. Can JSON contain comments?**

No. Standard JSON syntax does not support comments.

**16. Can YAML contain comments?**

Yes. YAML uses `#` for comments.

**17. What is a JSON object in Python?**

It normally becomes a Python dictionary.

**18. What is a JSON array in Python?**

It normally becomes a Python list.

**19. What exception occurs when JSON syntax is invalid?**

`json.JSONDecodeError`.

**20. How do DevOps engineers use JSON and YAML?**

They use them for API communication, server configuration, automation, deployment manifests, pipelines and infrastructure tooling.

## 22. Knowledge check

**Day 21 quiz**

0/5 answered

**1. Which function reads JSON directly from a file?**

json.dumps()

json.load()

json.loads()

**2. Which function converts a JSON string into a Python dictionary?**

json.loads()

json.dump()

json.load()

**3. Which YAML function is recommended for safely parsing ordinary configuration?**

yaml.load() without a loader

yaml.safe_load()

yaml.dump()

**4. Which format treats indentation as structurally important?**

JSON

YAML

Both equally

**5. What Python type normally represents a JSON array?**

tuple

set

list

Submit answers

## 23. Day 21 completion checklist

**Your progress**

## 0/10

Understand JSON and YAML formats

Understand JSON data types

Use json.load() and json.loads()

Use json.dump() and json.dumps()

Create and read JSON files

Install PyYAML in a virtual environment

Read YAML using yaml.safe_load()

Write YAML using yaml.safe_dump()

Complete the DevOps Configuration Manager

Complete the exercises and quiz
