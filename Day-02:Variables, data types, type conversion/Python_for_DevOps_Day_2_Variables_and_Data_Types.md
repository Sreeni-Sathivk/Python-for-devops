Python for DevOps Engineers – Day 2 of 30
Day 2 – Variables and Data Types
 Ubuntu 24.04
 Beginner Level

Python Variables and Data Types


1. Today's learning objectives
Today we will learn:
1. What is a variable?
2. How to create variables.
3. Variable naming rules.
4. Types of variables.
5. What are data types?
6. String (str)
7. Integer (int)
8. Float (float)
9. Boolean (bool)
10. List (list)
11. Tuple (tuple)
12. Set (set)
13. Dictionary (dict)
14. None (NoneType)
15. Type checking using type().
16. Type conversion.
17. Real-time DevOps examples.
These concepts are very important because DevOps automation scripts use variables to store server names, IP addresses, CPU usage, memory values, application statuses and cloud configurations.
Part 1 – Python Variables
2. What is a variable?
A variable is a name that refers to a value stored in a Python program.

In simple words:

A variable is like a container used to store information.

Imagine you are managing a Linux server.

You need to store:
- Server name
- IP address
- Operating system
- Server status
Instead of writing these values repeatedly, we can store them in variables.
Real-time example
server_name = "Web-Server"ip_address = "192.168.1.10"operating_system = "Ubuntu 24.04"server_status = "Running"


Here we created four variables.
How variables hold values
server_name
Web-Server


ip_address
192.168.1.10


operating_system
Ubuntu 24.04


server_status
Running




Understanding the syntax
server_name = "Web-Server"


Explanation:
Part	Meaning
server_name	Variable name
=	Assignment operator
"""Web-Server"""	Value
The = operator assigns the value on the right to the variable on the left.
3. How to create variables in Python
Syntax:
variable_name = value


Examples:
name = "Nagarjuna"age = 35salary = 50000experience = 10


You can choose meaningful names for variables.
Example: DevOps Engineer details
employee_name = "Nagarjuna"job_role = "DevOps Engineer"experience = 10cloud_platform = "AWS"print(employee_name)print(job_role)print(experience)print(cloud_platform)


Output:
Nagarjuna
DevOps Engineer
10
AWS


Line-by-line explanation
1. employee_name stores the employee name.
2. job_role stores the job title.
3. experience stores the experience as a number.
4. cloud_platform stores the cloud platform.
5. Each print() displays the corresponding variable value.
4. Variable naming rules
Python has certain rules for variable names.
Rule	Example
Can contain letters	server
Can contain numbers	server1
Can contain underscore	server_name
Cannot start with a number	1server Invalid
Cannot contain spaces	server name Invalid
Cannot use special symbols such as @ or -	server-name Invalid
Cannot use Python keywords	if Invalid
Best practice: Use meaningful names and lowercase letters with underscores.

For example:
server_name = "Web01"server_ip = "10.0.0.10"cpu_usage = 75memory_usage = 60


This naming style is called snake_case.
5. Assigning multiple variables
Python allows you to assign multiple variables in one line.

Example:
web_server, app_server, db_server = "Web01", "App01", "DB01"print(web_server)print(app_server)print(db_server)


Output:
Web01
App01
DB01


You can also assign the same value to multiple variables:
server1 = server2 = server3 = "Running"print(server1)print(server2)print(server3)


Output:
Running
Running
Running


Part 2 – Python Data Types
6. What are data types?
A data type tells Python what kind of value a variable refers to.

For example:
- Name is text.
- Age is a whole number.
- CPU usage is a decimal or whole number.
- Server status can be True or False.
Python has several built-in data types.
Data type	Meaning	Example
str	Text	"""Ubuntu"""
int	Integer	100
float	Decimal	75.5
bool	True or False	True
list	Ordered collection	[1, 2, 3]
tuple	Immutable ordered collection	(1, 2, 3)
set	Unique elements	{1, 2, 3}
dict	Key-value collection	"{""name"": ""Web01""}"
NoneType	No value	None
Let's understand each one with DevOps examples.
7. String data type (str)
A string is a collection of characters used to represent text.

Examples:
server_name = "Web-Server"operating_system = "Ubuntu"application = "Apache"


All these variables contain strings.
Syntax
variable = "text"


Example
server_name = "Web01"server_status = "Running"print(server_name)print(server_status)print(type(server_name))


Output:
Web01
Running
<class 'str'>


Explanation
- server_name stores text.
- server_status stores text.
- type() tells us the data type.
- <class 'str'> means the variable is a string.
Single quotes and double quotes
Both are valid:
name = "Python"name2 = 'Python'print(name)print(name2)


Output:
Python
Python


DevOps use cases
String variables are used to store:
- Server names.
- IP addresses.
- File paths.
- Application names.
- AWS region names.
- Linux usernames.
- Environment names such as Development and Production.
8. Integer data type (int)
An integer is a whole number without a decimal point.

Examples:
server_count = 10port_number = 8080cpu_cores = 4memory_gb = 16


Syntax
variable = integer_value


Example
server_count = 5cpu_cores = 8port_number = 8080print(server_count)print(cpu_cores)print(port_number)print(type(server_count))


Output:
5
8
8080
<class 'int'>


DevOps use cases
Integer variables are useful for:
- Number of servers.
- Number of CPU cores.
- Port numbers.
- Number of containers.
- Retry counts.
- Number of deployment attempts.
9. Float data type (float)
A float represents a number with a decimal point.

Examples:
cpu_usage = 75.5memory_usage = 60.8disk_usage = 85.5response_time = 1.25


Syntax
variable = decimal_value


Example
cpu_usage = 75.5memory_usage = 60.8disk_usage = 85.5print(cpu_usage)print(memory_usage)print(disk_usage)print(type(cpu_usage))


Output:
75.5
60.8
85.5
<class 'float'>


DevOps use cases
Float variables are used for:
- CPU utilization percentages.
- Memory utilization.
- Disk utilization.
- Application response time.
- Network latency.
10. Boolean data type (bool)
Boolean data type stores only two possible values:
- True
- False
Notice that the first letter must be capitalized.
Syntax
variable = Truevariable = False


Example: Server status
server_running = Truedatabase_running = Falseprint(server_running)print(database_running)print(type(server_running))


Output:
True
False
<class 'bool'>


Line-by-line explanation
1. server_running = True means the server is marked as running.
2. database_running = False means the database is marked as not running.
3. print() displays the values.
4. type() identifies the Boolean data type.
Real-time DevOps example
Imagine you want to check whether an application is available.
application_available = Trueif application_available:    print("Application is available")else:    print("Application is unavailable")


Output:
Application is available


We will learn if and else in detail on Day 7.
11. List data type (list)
A list stores multiple values in a single variable.

Lists are:
- Ordered.
- Changeable (mutable).
- Allowed to contain duplicate values.
- Able to store different data types.
Syntax
variable = [value1, value2, value3]


Example: Store multiple server names
servers = ["Web01", "App01", "DB01"]print(servers)print(type(servers))


Output:
['Web01', 'App01', 'DB01']
<class 'list'>


Access individual list elements
servers = ["Web01", "App01", "DB01"]print(servers[0])print(servers[1])print(servers[2])


Output:
Web01
App01
DB01


Important: Python list indexing starts from zero.
Index	Value
0	Web01
1	App01
2	DB01
Modify a list
servers = ["Web01", "App01", "DB01"]servers[0] = "Web02"print(servers)


Output:
['Web02', 'App01', 'DB01']


The original first element has been replaced.
Add an item
servers = ["Web01", "App01"]servers.append("DB01")print(servers)


Output:
['Web01', 'App01', 'DB01']


DevOps use cases
Lists are very important in DevOps automation.

You can use lists to store:
- Multiple servers.
- Docker container names.
- Kubernetes pod names.
- AWS EC2 instance IDs.
- Application names.
- Multiple IP addresses.
12. Tuple data type (tuple)
A tuple is similar to a list, but it cannot be changed after creation.

A tuple is:
- Ordered.
- Immutable.
- Allows duplicate values.
- Supports different data types.
Syntax
variable = (value1, value2, value3)


Example
server_details = ("Web01", "Ubuntu", "Running")print(server_details)print(type(server_details))


Output:
('Web01', 'Ubuntu', 'Running')
<class 'tuple'>


Access tuple values
server_details = ("Web01", "Ubuntu", "Running")print(server_details[0])print(server_details[1])print(server_details[2])


Output:
Web01
Ubuntu
Running


Can we modify a tuple?
server_details = ("Web01", "Ubuntu", "Running")server_details[0] = "Web02"


This produces an error:
TypeError: 'tuple' object does not support item assignment


List vs Tuple
Feature	List	Tuple
Brackets	[]	()
Ordered	Yes	Yes
Changeable	Yes	No
Duplicates	Yes	Yes
DevOps use case
Use tuples when you want to keep a collection of values unchanged, such as fixed configuration details or a fixed set of environment identifiers.
13. Set data type (set)
A set stores unique values.

Important characteristics:
- Does not allow duplicate values.
- Is mutable.
- Does not support indexing.
- Does not guarantee a particular display order.
Syntax
variable = {value1, value2, value3}


Example
servers = {"Web01", "App01", "DB01", "Web01"}print(servers)print(type(servers))


Possible output:
{'Web01', 'App01', 'DB01'}
<class 'set'>


Notice that Web01 appears only once.
Add an element
servers = {"Web01", "App01"}servers.add("DB01")print(servers)


Possible output:
{'Web01', 'App01', 'DB01'}


DevOps use cases
Sets can be useful for:
- Removing duplicate server names.
- Finding unique IP addresses.
- Comparing application environments.
- Identifying unique AWS resource identifiers.
14. Dictionary data type (dict)
A dictionary stores information as key-value pairs.

This is one of the most important Python data types for DevOps Engineers.
Simple explanation
Imagine you want to store complete information about one server.

Instead of creating separate variables for every detail, you can store everything in one dictionary.
Syntax
variable = {    "key1": "value1",    "key2": "value2"}


Example: Server information
server = {    "name": "Web01",    "ip": "192.168.1.10",    "os": "Ubuntu",    "status": "Running"}print(server)


Output:
{'name': 'Web01', 'ip': '192.168.1.10', 'os': 'Ubuntu', 'status': 'Running'}


Understand each line
Code	Explanation
"""name"""	Key
"""Web01"""	Value
"""ip"""	Key
"""192.168.1.10"""	Value
"""os"""	Key
"""Ubuntu"""	Value
"""status"""	Key
"""Running"""	Value
Access dictionary values
server = {    "name": "Web01",    "ip": "192.168.1.10",    "status": "Running"}print(server["name"])print(server["ip"])print(server["status"])


Output:
Web01
192.168.1.10
Running


Modify dictionary values
server = {    "name": "Web01",    "status": "Running"}server["status"] = "Stopped"print(server)


Output:
{'name': 'Web01', 'status': 'Stopped'}


Add a new key-value pair
server = {    "name": "Web01",    "status": "Running"}server["environment"] = "Production"print(server)


Output:
{'name': 'Web01', 'status': 'Running', 'environment': 'Production'}


DevOps use cases
Dictionaries are commonly used to store:
- Server configurations.
- AWS EC2 instance details.
- Docker container information.
- Kubernetes deployment information.
- Application configurations.
- API response data.
Remember: Lists, dictionaries and sets are used extensively in practical Python automation.
15. None data type (NoneType)
None represents the absence of a value.

For example, you have a server variable, but you have not yet assigned the server IP address.
server_ip = Noneprint(server_ip)print(type(server_ip))


Output:
None
<class 'NoneType'>


You can assign a value later:
server_ip = Noneserver_ip = "192.168.1.10"print(server_ip)


Output:
192.168.1.10


DevOps use case: A deployment result, server IP address or API response may initially be unknown, so you can use None to represent that absence.
16. Complete data types practical program
Create a file called datatypes.py.
# Stringserver_name = "Web01"# Integercpu_cores = 4# Floatcpu_usage = 75.5# Booleanserver_running = True# Listservers = ["Web01", "App01", "DB01"]# Tupleregions = ("Hyderabad", "Mumbai", "Chennai")# Setapplications = {"Apache", "Nginx", "Apache"}# Dictionaryserver = {    "name": "Web01",    "status": "Running"}# Noneserver_ip = Noneprint(server_name)print(cpu_cores)print(cpu_usage)print(server_running)print(servers)print(regions)


Run:
python3 datatypes.py


This single program demonstrates the main Python built-in data types.
Part 3 – Type Checking and Type Conversion
17. What is type() in Python?
The type() function identifies the data type of a value or variable.
Syntax
type(variable)


Example:
name = "Python"age = 30salary = 45000.50active = Trueprint(type(name))print(type(age))print(type(salary))print(type(active))


Output:
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>


Why is type() important in DevOps?
Suppose an API gives you a CPU usage value as text:
cpu_usage = "85"


You want to perform a mathematical comparison. You should first understand and, if appropriate, convert its data type.
18. What is type conversion?
Type conversion means changing a value from one data type to another.

Important conversion functions:
Function	Converts into
int()	Integer
float()	Float
str()	String
bool()	Boolean
list()	List
tuple()	Tuple
set()	Set
Example 1: String to Integer
server_count = "10"server_count = int(server_count)print(server_count)print(type(server_count))


Output:
10
<class 'int'>


Explanation:
- Initially, "10" is a string.
- int() converts it into an integer.
- Now you can use it for numerical operations.
Example 2: Integer to String
server_count = 10server_count = str(server_count)print(server_count)print(type(server_count))


Output:
10
<class 'str'>


Example 3: Integer to Float
cpu_usage = 75cpu_usage = float(cpu_usage)print(cpu_usage)print(type(cpu_usage))


Output:
75.0
<class 'float'>


Example 4: Float to Integer
memory_usage = 85.9memory_usage = int(memory_usage)print(memory_usage)


Output:
85


Notice that int() removes the decimal part; it does not round to the nearest integer.
19. Real-time DevOps practical: Server resource information
Let's combine variables, data types and type conversion.

Create:
nano server_resources.py


Enter:
server_name = "Web01"cpu_usage = "85"memory_usage = "70"disk_usage = "90"cpu_usage = int(cpu_usage)memory_usage = int(memory_usage)disk_usage = int(disk_usage)print("Server Name:", server_name)print("CPU Usage:", cpu_usage)print("Memory Usage:", memory_usage)print("Disk Usage:", disk_usage)


Output:
Server Name: Web01
CPU Usage: 85
Memory Usage: 70
Disk Usage: 90


Explanation
1. server_name stores the server name as a string.
2. cpu_usage initially stores "85" as a string.
3. memory_usage stores "70" as a string.
4. disk_usage stores "90" as a string.
5. int() converts each resource value into an integer.
6. print() displays the server resource information.
This is a simulated monitoring example. Later we will learn how to collect actual CPU, memory and disk metrics from Linux.
Part 4 – Ubuntu 24.04 Hands-on Lab
20. Create your Day 2 project
Open your Ubuntu terminal.

Step 1: Create directory
mkdir -p ~/python-devops/day2


Step 2: Navigate into the directory
cd ~/python-devops/day2


Step 3: Create Python file
nano variables.py


Step 4: Enter the following program
# Server Informationserver_name = "Web01"server_ip = "192.168.1.10"server_count = 5cpu_usage = 75.5server_running = Trueprint("Server Name:", server_name)print("Server IP:", server_ip)print("Server Count:", server_count)print("CPU Usage:", cpu_usage)print("Server Running:", server_running)print("Data Type:", type(server_name))print("Data Type:", type(server_ip))print("Data Type:", type(server_count))print("Data Type:", type(cpu_usage))print("Data Type:", type(server_running))


Step 5: Execute the program
python3 variables.py


Expected output:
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


Step 6: Verify your files
ls -l


You should see:
variables.py