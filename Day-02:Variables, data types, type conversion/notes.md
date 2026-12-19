Day 2 – Variables and Data Types in Python

Topics:

What is a variable?

How to create variables.

Variable naming rules.

String data type.

Integer data type.

Float data type.

Boolean data type.

Type checking using type().

Type conversion.

Real-time DevOps server configuration program.

Top of Form

Python Variables and Data Types
1. Today's learning objectives
Today we will learn:

What is a variable?

How to create variables.

Variable naming rules.

Types of variables.

What are data types?

String (str)

Integer (int)

Float (float)

Boolean (bool)

List (list)

Tuple (tuple)

Set (set)

Dictionary (dict)

None (NoneType)

Type checking using type().

Type conversion.

Real-time DevOps examples.

These concepts are very important because DevOps automation scripts use variables to store server names, IP addresses, CPU usage, memory values, application statuses and cloud configurations.

Part 1 – Python Variables
2. What is a variable?
A variable is a name that refers to a value stored in a Python program.

In simple words:

A variable is like a container used to store information.

Imagine you are managing a Linux server.

You need to store:

Server name

IP address

Operating system

Server status

Instead of writing these values repeatedly, we can store them in variables.

Understanding the syntax

server_name = "Web-Server"

Explanation:

| Part | Meaning |

| --- | --- |

| server_name | Variable name |

| = | Assignment operator |

| "Web-Server" | Value |

The = operator assigns the value on the right to the variable on the left.

3. How to create variables in Python

variable_name = value

Examples:

name = "Sreeni"

You can choose meaningful names for variables.

Part 2 – Python Data Types
1. What are data types?
A data type tells Python what kind of value a variable refers to.

For example:

Name is text.

Age is a whole number.

CPU usage is a decimal or whole number.

Server status can be True or False.

Python has several built-in data types.

| Data type | Meaning | Example |

| --- | --- | --- |

| str | Text | "Ubuntu" |

| int | Integer | 100 |

| float | Decimal | 75.5 |

| bool | True or False | True |

| list | Ordered collection | [1, 2, 3] |

| tuple | Immutable ordered collection | (1, 2, 3) |

| set | Unique elements | {1, 2, 3} |

| dict | Key-value collection | {"name": "Web01"} |

| NoneType | No value | None |

Let's understand each one with DevOps examples.
7. String data type (str)
A string is a collection of characters used to represent text.

Examples:

server_name = "Web-Server"   operating system = "Ubuntu"   application = "Apache"

All these variables contain strings.

Syntax

variable = "text"

8. Integer data type (int)
An integer is a whole number without a decimal point.

Syntax

variable = integer_value

9. Float data type (float)
A float represents a number with a decimal point.

Syntax

variable = decimal_value

10. Boolean data type (bool)
Boolean data type stores only two possible values:

True

False

Notice that the first letter must be capitalized.

Syntax

variable = True


variable = False

Example: Server status

server_running = True

11. List data type (list)
A list stores multiple values in a single variable.

Lists are:

Ordered.

Changeable (mutable).

Allowed to contain duplicate values.

Able to store different data types.

Syntax

variable = [value1, value2, value3]

Example: Store multiple server names

servers = ["Web01", "App01", "DB01"]


print(servers)


print(type(servers))

Output:

['Web01', 'App01', 'DB01']

<class 'list'>

Access individual list elements

servers = ["Web01", "App01", "DB01"]


print(servers[0])


print(servers[1])


print(servers[2])

Output:

Web01

App01

DB01

Important: Python list indexing starts from zero.

| Index | Value |

| --- | --- |

| 0 | Web01 |

| 1 | App01 |

| 2 | DB01 |

Modify a list

servers = ["Web01", "App01", "DB01"]


servers[0] = "Web02"


print(servers)

Output:

['Web02', 'App01', 'DB01']

The original first element has been replaced.

Add an item

servers = ["Web01", "App01"]

servers.append("DB01")

print(servers)

Output:

['Web01', 'App01', 'DB01']

DevOps use cases

Lists are very important in DevOps automation.

You can use lists to store:

Multiple servers.

Docker container names.

Kubernetes pod names.

AWS EC2 instance IDs.

Application names.

Multiple IP addresses.
12. Tuple data type (tuple)
A tuple is similar to a list, but it cannot be changed after creation.

A tuple is:

Ordered.

Immutable.

Allows duplicate values.

Supports different data types.

Syntax

variable = (value1, value2, value3)

Example

server_details = ("Web01", "Ubuntu", "Running")


print(server_details)


print(type(server_details))

Output:

('Web01', 'Ubuntu', 'Running')

<class 'tuple'>

Access tuple values

server_details = ("Web01", "Ubuntu","Running")


print(server_details[0])


print(server_details[1])


print(server_details[2])

Output:

Web01

Ubuntu

Running

Can we modify a tuple?

server_details = ("Web01", "Ubuntu", "Running")


server_details[0] = "Web02"

This produces an error:

TypeError: 'tuple' object does not support item assignment

List vs Tuple

| Feature | List | Tuple |

| --- | --- | --- |

| Brackets | [] | () |

| Ordered | Yes | Yes |

| Changeable | Yes | No |

| Duplicates | Yes | Yes |

DevOps use case

Use tuples when you want to keep a collection of values unchanged, such as fixed configuration details or a fixed set of environment identifiers.
13. Set data type (set)
A set stores unique values.

Important characteristics:

Does not allow duplicate values.

Is mutable.

Does not support indexing.

Does not guarantee a particular display order.

Syntax

variable = {value1, value2, value3}

Example

servers = {"Web01", "App01", "DB01", "Web01"}


print(servers)


print(type(servers))

Possible output:

{'Web01', 'App01', 'DB01'}

<class 'set'>

Notice that Web01 appears only once.

Add an element

servers = {"Web01", "App01"}

servers.add("DB01")

print(servers)

Possible output:

{'Web01', 'App01', 'DB01'}

DevOps use cases

Sets can be useful for:

Removing duplicate server names.

Finding unique IP addresses.

Comparing application environments.

Identifying unique AWS resource identifiers.
14. Dictionary data type (dict)
A dictionary stores information as key-value pairs.

This is one of the most important Python data types for DevOps Engineers.

Simple explanation

Imagine you want to store complete information about one server.

Instead of creating separate variables for every detail, you can store everything in one dictionary.

Syntax

variable = {    "key1": "value1",    "key2": "value2"}

Example: Server information

server = {    "name": "Web01",    "ip": "192.168.1.10",    "os": "Ubuntu",    "status": "Running"}


print(server)

Output:

{'name': 'Web01', 'ip': '192.168.1.10', 'os': 'Ubuntu', 'status': 'Running'}

Understand each line

| Code | Explanation |

| --- | --- |

| "name" | Key |

| "Web01" | Value |

| "ip" | Key |

| "192.168.1.10" | Value |

| "os" | Key |

| "Ubuntu" | Value |

| "status" | Key |

| "Running" | Value |

Access dictionary values

server = { "name": "Web01",   "ip": "192.168.1.10",  "status": "Running"}


print(server["name"])


print(server["ip"])


print(server["status"])

Output:

Web01

192.168.1.10

Running

Modify dictionary values

server = {    "name": "Web01",    "status": "Running"}server["status"] = "Stopped"print(server)

Output:

{'name': 'Web01', 'status': 'Stopped'}

Add a new key-value pair

server = {    "name": "Web01",   "status": "Running"}


server["environment"] = "Production"


print(server)

Output:

{'name': 'Web01', 'status': 'Running', 'environment': 'Production'}

DevOps use cases

Dictionaries are commonly used to store:

Server configurations.

AWS EC2 instance details.

Docker container information.

Kubernetes deployment information.

Application configurations.

API response data.

Remember: Lists, dictionaries and sets are used extensively in practical Python automation.
15. None data type (NoneType)
None represents the absence of a value.

For example, you have a server variable, but you have not yet assigned the server IP address.

server_ip = None


print(server_ip)


print(type(server_ip))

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

# Stringserver_name = "Web01"


# Integercpu_cores = 4


# Floatcpu_usage = 75.5


# Booleanserver_running = True


# Listservers = ["Web01", "App01", "DB01"]


# Tupleregions = ("Hyderabad", "Mumbai", "Chennai")


# Setapplications = {"Apache", "Nginx", "Apache"}


# Dictionaryserver = {    "name": "Web01",    "status": "Running"}


# Noneserver_ip = None


print(server_name)


print(cpu_cores)


print(cpu_usage)


print(server_running)


print(servers)


print(regions)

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

| Function | Converts into |

| --- | --- |

| int() | Integer |

| float() | Float |

| str() | String |

| bool() | Boolean |

| list() | List |

| tuple() | Tuple |

| set() | Set |

Day 2 Interview Preparation
21. Important interview questions and answers
Q1. What is a variable in Python?

A variable is a name that refers to a value stored in a Python program.

Q2. What are data types?

Data types define the kind of values stored in variables.

Q3. What is the difference between int and float?

int: Whole numbers, such as 10 and 100.

float: Decimal numbers, such as 10.5 and 100.75.

Q4. What is a string?

A string is a sequence of characters enclosed in single or double quotes.

Q5. What is a Boolean data type?

It represents either True or False.

Q6. What is the difference between a list and tuple?

A list is mutable, meaning it can be modified. A tuple is immutable, meaning its elements cannot be reassigned after creation.

Q7. What is a dictionary?

A dictionary stores information in key-value pairs.

Q8. What is a set?

A set stores unique elements and does not support indexing.

Q9. What is the purpose of type()?

It identifies the data type of a variable.

Q10. What is type conversion?

Changing one data type into another, such as converting a string into an integer.

Q11. Can a Python variable change its data type?

Yes. Python is dynamically typed.

Example:

value = 100


print(type(value))


value = "Python"


print(type(value))

Output:

<class 'int'>

<class 'str'>

Q12. What is the difference between = and ==?

= assigns a value.

== compares two values for equality.
