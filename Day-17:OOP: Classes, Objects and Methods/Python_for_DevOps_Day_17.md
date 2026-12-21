# Python for DevOps Engineers -- Day 17 of 30

## Object-Oriented Programming (OOP): Classes, Objects, Constructors and Methods

**Environment:** Ubuntu 24.04\
**Level:** Beginner\
**Course:** 30-Day Python for DevOps Engineers

------------------------------------------------------------------------

## 1. Learning objectives

By the end of this lesson, you will be able to:

1.  Explain what Object-Oriented Programming (OOP) is and why it is
    useful in DevOps.
2.  Create Python classes and objects.
3.  Define attributes and methods.
4.  Understand `self` and the `__init__()` constructor.
5.  Distinguish instance variables from class variables.
6.  Use instance methods, class methods and static methods.
7.  Build a small server-management application using classes and
    objects.

> **Important:** The server operations in this lesson are simulations.
> The examples do not connect to or control real servers.

------------------------------------------------------------------------

## 2. What is Object-Oriented Programming?

Object-Oriented Programming (OOP) is a programming approach in which
code is organized around **objects**. An object combines data
(attributes) and behavior (methods).

For example, a server has data such as its name, IP address and status.
It also has actions such as starting, stopping, restarting and
displaying its status.

In Python, a **class** defines the structure and behavior, while an
**object** is an instance created from that class.

### Why is OOP useful in DevOps?

DevOps automation often manages many resources:

-   Servers and virtual machines
-   Docker containers
-   Kubernetes pods and deployments
-   Jenkins jobs and pipelines
-   Cloud resources
-   Applications and monitoring checks

Classes let us represent these resources consistently and reuse the same
logic for multiple objects.

### OOP compared with procedural programming

  -----------------------------------------------------------------------
  Procedural approach                 OOP approach
  ----------------------------------- -----------------------------------
  Organizes code around functions and Organizes code around classes and
  steps                               objects

  Data may be passed between many     Data and related behavior can be
  functions                           grouped together

  Useful for small scripts and task   Useful for modeling reusable
  sequences                           resources and larger applications
  -----------------------------------------------------------------------

Neither approach is always better. Small automation scripts can be
procedural; OOP becomes useful when related data and behavior need to be
managed together.

------------------------------------------------------------------------

## 3. The four main OOP concepts

The four commonly taught OOP principles are:

1.  **Encapsulation:** Keep data and the methods that operate on it
    together; control how internal state is accessed or changed.
2.  **Inheritance:** Create a new class based on an existing class,
    reusing or extending its behavior.
3.  **Polymorphism:** Use a common interface while different object
    types provide their own behavior.
4.  **Abstraction:** Expose essential operations while hiding
    implementation details.

Today focuses on classes, objects, constructors and methods. Day 18
covers these four principles in more detail.

------------------------------------------------------------------------

## 4. What is a class?

A class is a blueprint or template used to create objects.

### Syntax

``` python
class ClassName:
    # attributes and methods
    pass
```

Example:

``` python
class Server:
    pass
```

`class` defines a class. `Server` is the class name. `pass` is a
placeholder that does nothing.

### Naming convention

Use PascalCase for class names:

-   `Server`
-   `DockerContainer`
-   `JenkinsJob`
-   `CloudResource`

------------------------------------------------------------------------

## 5. What is an object?

An object is an instance of a class.

``` python
class Server:
    pass

server1 = Server()
server2 = Server()

print(server1)
print(server2)
```

`Server()` creates an object. `server1` and `server2` refer to two
separate instances.

You may see output similar to:

``` text
<__main__.Server object at 0x...>
<__main__.Server object at 0x...>
```

The memory-address portion can differ each time.

### Class and object analogy

-   Class: blueprint for a house.
-   Object: an actual house built from that blueprint.
-   One class can create many objects.

------------------------------------------------------------------------

## 6. Attributes and methods

**Attributes** store an object's data. **Methods** are functions defined
inside a class that describe its behavior.

``` python
class Server:
    def show_details(self):
        print("Server details")

server1 = Server()
server1.show_details()
```

Output:

``` text
Server details
```

`show_details()` is a method because it is defined inside the class.

------------------------------------------------------------------------

## 7. Understanding `self`

`self` refers to the current object (the instance on which the method is
being called).

``` python
class Server:
    def show_name(self):
        print("Application server")

server1 = Server()
server1.show_name()
```

When you call `server1.show_name()`, Python automatically passes
`server1` as the first argument to the method. That is why the method is
defined with `self`.

`self` is a naming convention, not a Python keyword. You should use the
name `self` because it is the standard convention.

------------------------------------------------------------------------

## 8. The `__init__()` constructor

`__init__()` is an initializer method that Python calls automatically
after a new instance has been created. It is commonly called the
constructor in beginner tutorials, although technically `__new__()`
creates the instance and `__init__()` initializes it.

Use it to set the initial values of an object.

``` python
class Server:
    def __init__(self, name, ip_address):
        self.name = name
        self.ip_address = ip_address

    def show_details(self):
        print(f"Server Name: {self.name}")
        print(f"IP Address: {self.ip_address}")

server1 = Server("web-server-01", "192.168.1.10")
server1.show_details()
```

Output:

``` text
Server Name: web-server-01
IP Address: 192.168.1.10
```

### Line-by-line explanation

-   `class Server:` defines the class.
-   `def __init__(self, name, ip_address):` defines the initializer.
-   `self.name = name` stores the supplied name on this object.
-   `self.ip_address = ip_address` stores the IP address on this object.
-   `Server("web-server-01", "192.168.1.10")` creates and initializes an
    object.
-   `server1.show_details()` calls the object's method.

### Create multiple objects

``` python
class Server:
    def __init__(self, name, ip_address, environment):
        self.name = name
        self.ip_address = ip_address
        self.environment = environment

    def show_details(self):
        print(f"Name: {self.name}")
        print(f"IP: {self.ip_address}")
        print(f"Environment: {self.environment}")
        print("-" * 30)

server1 = Server("web-01", "192.168.1.10", "Production")
server2 = Server("db-01", "192.168.1.20", "Production")
server3 = Server("test-01", "192.168.1.30", "Testing")

server1.show_details()
server2.show_details()
server3.show_details()
```

Each object stores its own values, even though all objects use the same
class.

------------------------------------------------------------------------

## 9. Instance variables and class variables

### Instance variables

Instance variables belong to an individual object. They are usually
assigned using `self` inside `__init__()`.

### Class variables

Class variables are defined directly in the class body and are shared
through the class.

``` python
class Server:
    company = "Example IT Services"  # class variable

    def __init__(self, name, ip_address):
        self.name = name              # instance variable
        self.ip_address = ip_address  # instance variable

server1 = Server("web-01", "192.168.1.10")
server2 = Server("db-01", "192.168.1.20")

print(server1.name)
print(server2.name)
print(server1.company)
print(server2.company)
print(Server.company)
```

Output:

``` text
web-01
db-01
Example IT Services
Example IT Services
Example IT Services
```

### Difference

  -----------------------------------------------------------------------
  Instance variable                   Class variable
  ----------------------------------- -----------------------------------
  Belongs to an individual instance   Defined on the class and shared by
                                      instances

  Commonly assigned through `self`    Defined in the class body

  Each object can have a different    Normally one shared class-level
  value                               value
  -----------------------------------------------------------------------

Be careful when changing class variables through an instance: assigning
`server1.company = "Other"` creates or updates an instance attribute
that shadows the class variable for that object. It does not change the
class variable for all objects.

------------------------------------------------------------------------

## 10. Instance methods

An instance method works with an individual object and normally takes
`self` as its first parameter.

``` python
class Server:
    def __init__(self, name, status):
        self.name = name
        self.status = status

    def show_status(self):
        print(f"{self.name} status: {self.status}")

server1 = Server("web-01", "Running")
server1.show_status()
```

Output:

``` text
web-01 status: Running
```

------------------------------------------------------------------------

## 11. Methods with parameters

Methods can accept additional arguments.

``` python
class Server:
    def __init__(self, name):
        self.name = name

    def update_status(self, new_status):
        self.status = new_status
        print(f"{self.name} status updated to {self.status}")

server1 = Server("web-01")
server1.update_status("Running")
server1.update_status("Stopped")
```

Output:

``` text
web-01 status updated to Running
web-01 status updated to Stopped
```

The method updates the status attribute on that particular object.

------------------------------------------------------------------------

## 12. Class methods

A class method receives the class as its first argument, conventionally
named `cls`. Define it using `@classmethod`.

``` python
class Server:
    server_count = 0

    def __init__(self, name):
        self.name = name
        Server.server_count += 1

    @classmethod
    def show_server_count(cls):
        print(f"Total servers created: {cls.server_count}")

server1 = Server("web-01")
server2 = Server("db-01")
server3 = Server("app-01")

Server.show_server_count()
```

Output:

``` text
Total servers created: 3
```

Use a class method when the operation relates to the class itself, such
as a shared count or an alternative way to create instances.

------------------------------------------------------------------------

## 13. Static methods

A static method does not automatically receive `self` or `cls`. Define
it using `@staticmethod`.

``` python
class Server:
    @staticmethod
    def validate_ip(ip_address):
        parts = ip_address.split(".")

        if len(parts) != 4:
            return False

        try:
            return all(0 <= int(part) <= 255 for part in parts)
        except ValueError:
            return False

print(Server.validate_ip("192.168.1.10"))
print(Server.validate_ip("999.10.1.2"))
print(Server.validate_ip("hello"))
```

Output:

``` text
True
False
False
```

This is a simple format/range check for an IPv4 address. It does not
verify whether the address is assigned, reachable or allowed by your
network.

### Instance vs class vs static methods

  -----------------------------------------------------------------------
  Method type       Decorator         First automatic   Typical purpose
                                      argument          
  ----------------- ----------------- ----------------- -----------------
  Instance method   None              `self`            Read or update
                                                        one object's data

  Class method      `@classmethod`    `cls`             Work with
                                                        class-level data
                                                        or alternate
                                                        constructors

  Static method     `@staticmethod`   None              Related utility
                                                        logic that needs
                                                        no instance or
                                                        class state
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. Hands-on practicals on Ubuntu 24.04

### Step 1: Check Python

``` bash
python3 --version
```

Expected output will be similar to:

``` text
Python 3.x.x
```

### Step 2: Create the Day 17 workspace

``` bash
mkdir -p ~/python-devops/day17
cd ~/python-devops/day17
pwd
```

Expected path:

``` text
/home/your-user/python-devops/day17
```

### Step 3: Create a basic class

``` bash
nano class_object.py
```

Add:

``` python
class Server:
    def __init__(self, name):
        self.name = name

    def display(self):
        print(f"Server name: {self.name}")

server1 = Server("web-server-01")
server1.display()
```

Save in nano with `Ctrl+O`, Enter, then `Ctrl+X`.

Run:

``` bash
python3 class_object.py
```

Expected output:

``` text
Server name: web-server-01
```

### Step 4: Create a class with multiple objects

``` bash
nano multiple_servers.py
```

Add:

``` python
class Server:
    def __init__(self, name, ip, environment):
        self.name = name
        self.ip = ip
        self.environment = environment

    def display(self):
        print(
            f"Name: {self.name}, "
            f"IP: {self.ip}, "
            f"Environment: {self.environment}"
        )

servers = [
    Server("web-01", "192.168.1.10", "Production"),
    Server("db-01", "192.168.1.20", "Production"),
    Server("test-01", "192.168.1.30", "Testing"),
]

for server in servers:
    server.display()
```

Run:

``` bash
python3 multiple_servers.py
```

Expected output:

``` text
Name: web-01, IP: 192.168.1.10, Environment: Production
Name: db-01, IP: 192.168.1.20, Environment: Production
Name: test-01, IP: 192.168.1.30, Environment: Testing
```

------------------------------------------------------------------------

## 15. Mini-project: Server Management System

This project models a small server inventory. The `start`, `stop` and
`restart` methods update an in-memory status value only. They do not
execute Linux commands or operate real infrastructure.

### Create the project file

``` bash
nano server.py
```

Add:

``` python
class Server:
    company = "DevOps Training Lab"

    def __init__(self, name, ip_address, environment):
        self.name = name
        self.ip_address = ip_address
        self.environment = environment
        self.status = "Stopped"

    def start(self):
        self.status = "Running"
        print(f"{self.name} started successfully (simulated).")

    def stop(self):
        self.status = "Stopped"
        print(f"{self.name} stopped successfully (simulated).")

    def restart(self):
        self.status = "Running"
        print(f"{self.name} restarted successfully (simulated).")

    def show_status(self):
        print(
            f"Server: {self.name} | "
            f"IP: {self.ip_address} | "
            f"Environment: {self.environment} | "
            f"Status: {self.status}"
        )


web_server = Server("web-server-01", "192.168.1.10", "Production")
db_server = Server("db-server-01", "192.168.1.20", "Production")

web_server.show_status()
web_server.start()
web_server.show_status()

db_server.start()
db_server.restart()
db_server.stop()
db_server.show_status()
```

Run:

``` bash
python3 server.py
```

Example output:

``` text
Server: web-server-01 | IP: 192.168.1.10 | Environment: Production | Status: Stopped
web-server-01 started successfully (simulated).
Server: web-server-01 | IP: 192.168.1.10 | Environment: Production | Status: Running
db-server-01 started successfully (simulated).
db-server-01 restarted successfully (simulated).
db-server-01 stopped successfully (simulated).
Server: db-server-01 | IP: 192.168.1.20 | Environment: Production | Status: Stopped
```

### Understand the project

-   `Server` is the class.
-   `web_server` and `db_server` are separate objects.
-   `name`, `ip_address`, `environment` and `status` are instance
    attributes.
-   `start()`, `stop()`, `restart()` and `show_status()` are instance
    methods.
-   Each object has its own status.

### Extend the project

Add a method called `is_running()` that returns `True` when the status
is `"Running"` and `False` otherwise.

One possible solution:

``` python
def is_running(self):
    return self.status == "Running"
```

Call it like this:

``` python
print(web_server.is_running())
```

------------------------------------------------------------------------

## 16. Bonus example: Docker container class

This is an in-memory teaching example, not a real Docker integration.

``` python
class Container:
    def __init__(self, container_name, image):
        self.container_name = container_name
        self.image = image
        self.status = "Created"

    def start(self):
        self.status = "Running"
        print(f"Container {self.container_name} is running (simulated).")

    def stop(self):
        self.status = "Stopped"
        print(f"Container {self.container_name} is stopped (simulated).")

    def show_details(self):
        print(f"Name: {self.container_name}")
        print(f"Image: {self.image}")
        print(f"Status: {self.status}")


container1 = Container("nginx-container", "nginx:latest")
container1.show_details()
container1.start()
container1.show_details()
```

A real Docker automation program would use a Docker API or command-line
integration, which is outside this example.

------------------------------------------------------------------------

## 17. Bonus example: Jenkins job class

This example models job information and a simulated run.

``` python
class JenkinsJob:
    def __init__(self, job_name, branch):
        self.job_name = job_name
        self.branch = branch
        self.last_status = "Not Run"

    def run_job(self):
        self.last_status = "SUCCESS"
        print(f"Job {self.job_name} completed (simulated).")

    def show_job(self):
        print(f"Job: {self.job_name}")
        print(f"Branch: {self.branch}")
        print(f"Last status: {self.last_status}")


job1 = JenkinsJob("department-management", "main")
job1.show_job()
job1.run_job()
job1.show_job()
```

A real Jenkins integration would call Jenkins through its API or another
supported interface.

------------------------------------------------------------------------

## 18. Common mistakes

### Mistake 1: Forgetting `self`

Incorrect:

``` python
class Server:
    def show_status():
        print("Running")
```

Correct:

``` python
class Server:
    def show_status(self):
        print("Running")
```

### Mistake 2: Forgetting parentheses when creating an object

Incorrect:

``` python
server1 = Server
```

This assigns the class itself, not a new instance.

Correct:

``` python
server1 = Server()
```

If the class has required initializer arguments, supply them.

### Mistake 3: Using an attribute before assigning it

If `self.name` is never initialized, trying to read it can raise
`AttributeError`. Initialize required attributes in `__init__()`.

### Mistake 4: Confusing a class variable with an instance variable

A class variable is shared by default. Use instance variables for values
that should differ between objects.

### Mistake 5: Calling a method without required arguments

If a method is defined as `def update_status(self, new_status):`, call
it with a status:

``` python
server1.update_status("Running")
```

------------------------------------------------------------------------

## 19. Exercises

Try these before checking the solutions.

### Exercise 1: Create a server class

Create a `Server` class with:

-   `name`
-   `ip_address`
-   `status`

Create two objects and print their details.

### Exercise 2: Add methods

Add `start()` and `stop()` methods. Each method should update the
object's status and print a message.

### Exercise 3: Count objects

Create a class variable named `server_count`. Increase it every time a
server object is created. Add a class method to display the count.

### Exercise 4: Create a Docker container class

Add the attributes `container_name`, `image` and `status`. Add methods
to start and stop the simulated container.

### Exercise 5: Add IP validation

Create a static method that accepts an IPv4 address string and returns
`True` for a valid four-part numeric address in the range 0--255,
otherwise `False`.

------------------------------------------------------------------------

## 20. Exercise solutions

### Solution 1 and 2

``` python
class Server:
    def __init__(self, name, ip_address):
        self.name = name
        self.ip_address = ip_address
        self.status = "Stopped"

    def start(self):
        self.status = "Running"
        print(f"{self.name} started (simulated).")

    def stop(self):
        self.status = "Stopped"
        print(f"{self.name} stopped (simulated).")

    def show_details(self):
        print(self.name, self.ip_address, self.status)


server1 = Server("web-01", "192.168.1.10")
server2 = Server("db-01", "192.168.1.20")

server1.start()
server2.start()
server1.show_details()
server2.show_details()
```

### Solution 3

``` python
class Server:
    server_count = 0

    def __init__(self, name):
        self.name = name
        Server.server_count += 1

    @classmethod
    def show_count(cls):
        print(f"Total servers: {cls.server_count}")


server1 = Server("web-01")
server2 = Server("db-01")
server3 = Server("app-01")

Server.show_count()
```

### Solution 4

``` python
class Container:
    def __init__(self, container_name, image):
        self.container_name = container_name
        self.image = image
        self.status = "Stopped"

    def start(self):
        self.status = "Running"

    def stop(self):
        self.status = "Stopped"

    def show_details(self):
        print(self.container_name, self.image, self.status)


container1 = Container("nginx-01", "nginx:latest")
container1.start()
container1.show_details()
```

### Solution 5

``` python
class Server:
    @staticmethod
    def validate_ip(ip_address):
        parts = ip_address.split(".")

        if len(parts) != 4:
            return False

        try:
            numbers = [int(part) for part in parts]
        except ValueError:
            return False

        return all(0 <= number <= 255 for number in numbers)


print(Server.validate_ip("192.168.1.10"))
print(Server.validate_ip("300.168.1.10"))
```

------------------------------------------------------------------------

## 21. Interview questions and answers

### 1. What is OOP?

OOP is a programming paradigm that organizes code around objects
containing data and behavior.

### 2. What is a class?

A class is a blueprint used to create objects.

### 3. What is an object?

An object is an instance of a class.

### 4. What is the difference between a class and an object?

A class defines the structure; an object is a particular instance
created from that class.

### 5. What is `self`?

`self` refers to the current instance. Python passes the instance
automatically when an instance method is called through an object.

### 6. Is `self` a Python keyword?

No. It is a strong naming convention, not a reserved keyword.

### 7. What is `__init__()`?

It is an initializer method automatically called after an instance is
created, commonly used to initialize its attributes.

### 8. Is `__init__()` technically the method that creates the object?

No. `__new__()` creates the instance; `__init__()` initializes it.

### 9. What is an instance variable?

A variable associated with an individual object, often assigned through
`self`.

### 10. What is a class variable?

A variable defined in the class body and shared at class level by
instances unless shadowed by an instance attribute.

### 11. What is an instance method?

A method that operates on an instance and normally receives `self` as
its first argument.

### 12. What is a class method?

A method decorated with `@classmethod` that receives the class as `cls`.

### 13. What is a static method?

A method decorated with `@staticmethod` that receives no automatic
instance or class argument.

### 14. What is the difference between a class method and a static method?

A class method receives `cls` and can work with class-level state. A
static method receives no automatic `self` or `cls`.

### 15. Can one class create multiple objects?

Yes. Each call to the class creates another instance.

### 16. Can objects of the same class have different attribute values?

Yes. Each instance can store its own instance-attribute values.

### 17. Why is OOP useful in DevOps?

It helps model reusable resources such as servers, containers, cloud
resources and jobs, grouping their data and operations together.

### 18. What is encapsulation?

Encapsulation groups data and related behavior together and provides
controlled access to internal state.

### 19. What is inheritance?

Inheritance allows a class to reuse or extend behavior from another
class.

### 20. What is polymorphism?

Polymorphism allows different object types to respond to a common
operation or interface in their own way.

------------------------------------------------------------------------

## 22. Day 17 quick revision

  Concept             Meaning
  ------------------- ------------------------------------------
  Class               Blueprint for creating objects
  Object              Instance of a class
  Attribute           Data stored on an object or class
  Method              Function defined inside a class
  `self`              Reference to the current instance
  `__init__()`        Initializes a newly created instance
  Instance variable   Data belonging to an individual object
  Class variable      Data defined at class level
  `@classmethod`      Method that receives `cls`
  `@staticmethod`     Method with no automatic `self` or `cls`

### Useful commands

``` bash
mkdir -p ~/python-devops/day17
cd ~/python-devops/day17
nano server.py
python3 server.py
```

------------------------------------------------------------------------

## 23. Day 17 completion checklist

Tick each item after you can explain or perform it:

-   [ ] I can explain OOP.
-   [ ] I understand the difference between a class and an object.
-   [ ] I can create a class.
-   [ ] I can create multiple objects.
-   [ ] I understand attributes and methods.
-   [ ] I understand `self`.
-   [ ] I can use `__init__()`.
-   [ ] I understand instance and class variables.
-   [ ] I can write instance methods.
-   [ ] I understand class methods and static methods.
-   [ ] I completed the simulated Server Management System.

------------------------------------------------------------------------

## 24. Day 18 preview

**Day 18 -- The Four OOP Principles in Python**

We will cover:

1.  Inheritance and types of inheritance.
2.  Parent and child classes.
3.  `super()` and method overriding.
4.  Encapsulation and controlled access to attributes.
5.  Properties, getters and setters.
6.  Polymorphism and common interfaces.
7.  Abstraction using the `abc` module.
8.  A DevOps resource framework that models different resource types.

**Practice goal:** Build a reusable resource-management example using
inheritance, encapsulation, polymorphism and abstraction.

------------------------------------------------------------------------

**End of Day 17 -- Python for DevOps Engineers**
