# Python for DevOps Engineers -- Day 18 of 30

## OOP Principles in Python: Inheritance, Encapsulation, Polymorphism and Abstraction

**Environment:** Ubuntu 24.04\
**Level:** Beginner\
**Previous lesson:** Day 17 -- Classes, Objects, Constructors and
Methods

------------------------------------------------------------------------

## 1. Learning objectives

By the end of this lesson, you will understand:

1.  Inheritance and its types.
2.  Parent and child classes.
3.  `super()` and method overriding.
4.  Encapsulation and access control.
5.  Properties, getters and setters.
6.  Polymorphism.
7.  Abstraction using Python's `abc` module.
8.  How to combine OOP principles in a DevOps automation project.

------------------------------------------------------------------------

## 2. Quick revision of Day 17

``` python
class Server:
    def __init__(self, name, ip_address):
        self.name = name
        self.ip_address = ip_address

    def show_details(self):
        print(f"Server: {self.name}")
        print(f"IP: {self.ip_address}")


server1 = Server("web-01", "192.168.1.10")
server1.show_details()
```

  Concept        Meaning
  -------------- --------------------------
  Class          Blueprint
  Object         Instance of a class
  Attribute      Data stored in an object
  Method         Function inside a class
  `self`         Current object
  `__init__()`   Initializes an object

------------------------------------------------------------------------

## 3. Four pillars of OOP

1.  **Inheritance:** Reuse properties and methods from another class.
2.  **Encapsulation:** Protect and control access to object data.
3.  **Polymorphism:** One common operation, different implementations.
4.  **Abstraction:** Expose essential behavior and hide implementation
    details.

These concepts are useful when building reusable automation frameworks
for servers, containers, cloud resources and deployment pipelines.

------------------------------------------------------------------------

## 4. Inheritance in Python

Inheritance allows one class to reuse attributes and methods from
another class.

-   **Parent class:** The class whose features are inherited.
-   **Child class:** The class that inherits those features.

### Syntax

``` python
class Parent:
    pass

class Child(Parent):
    pass
```

### Practical 1: Basic inheritance

Create a workspace and file:

``` bash
mkdir -p ~/python-devops/day18
cd ~/python-devops/day18
nano inheritance_basic.py
```

Add:

``` python
class Server:
    def __init__(self, name):
        self.name = name

    def show_name(self):
        print(f"Server name: {self.name}")


class WebServer(Server):
    def deploy_application(self):
        print("Deploying web application")


web = WebServer("web-server-01")

web.show_name()
web.deploy_application()
```

Run:

``` bash
python3 inheritance_basic.py
```

Expected output:

``` text
Server name: web-server-01
Deploying web application
```

### Explanation

-   `class Server:` creates the parent class.
-   `__init__()` initializes the server name.
-   `show_name()` is a method in the parent class.
-   `class WebServer(Server):` creates a child class.
-   `WebServer` inherits from `Server`.
-   `deploy_application()` is a method specific to `WebServer`.
-   `web = WebServer(...)` creates the child object.
-   `web.show_name()` calls the inherited parent method.
-   `web.deploy_application()` calls the child method.

The child class can use accessible parent methods without rewriting
them.

------------------------------------------------------------------------

## 5. Types of inheritance

Python supports several inheritance patterns.

### 5.1 Single inheritance

One child inherits from one parent.

``` python
class Server:
    def common_info(self):
        print("Common server information")


class WebServer(Server):
    def deploy(self):
        print("Deploying web server")


web = WebServer()
web.common_info()
web.deploy()
```

### 5.2 Multilevel inheritance

A class inherits from a child class, creating an inheritance chain.

``` python
class Server:
    def server_info(self):
        print("Server information")


class LinuxServer(Server):
    def install_packages(self):
        print("Installing Linux packages")


class WebServer(LinuxServer):
    def deploy_application(self):
        print("Deploying application")


web = WebServer()

web.server_info()
web.install_packages()
web.deploy_application()
```

The `WebServer` class can access methods inherited through `LinuxServer`
from `Server`.

### 5.3 Multiple inheritance

One child class inherits from more than one parent class.

``` python
class Linux:
    def linux_info(self):
        print("Linux operating system")


class Monitoring:
    def monitor(self):
        print("Monitoring server")


class DevOpsServer(Linux, Monitoring):
    def deploy(self):
        print("Deploying application")


server = DevOpsServer()

server.linux_info()
server.monitor()
server.deploy()
```

### 5.4 Hierarchical inheritance

Multiple child classes inherit from one parent class.

``` python
class Server:
    def common_info(self):
        print("Common server information")


class WebServer(Server):
    def deploy_web(self):
        print("Deploying web application")


class DatabaseServer(Server):
    def deploy_database(self):
        print("Deploying database")


web = WebServer()
db = DatabaseServer()

web.common_info()
web.deploy_web()

db.common_info()
db.deploy_database()
```

### Inheritance summary

  Type           Structure
  -------------- --------------------------------
  Single         One parent → one child
  Multilevel     Grandparent → parent → child
  Multiple       Multiple parents → one child
  Hierarchical   One parent → multiple children

Python also permits more complex combinations, often called hybrid
inheritance.

------------------------------------------------------------------------

## 6. The `super()` function

`super()` gives a child class access to methods in the next class in the
method resolution order (MRO). It is commonly used to call the parent
initializer.

``` python
class Server:
    def __init__(self, name, ip_address):
        self.name = name
        self.ip_address = ip_address

    def show_details(self):
        print(f"Server: {self.name}")
        print(f"IP: {self.ip_address}")


class WebServer(Server):
    def __init__(self, name, ip_address, web_server_type):
        super().__init__(name, ip_address)
        self.web_server_type = web_server_type

    def show_web_details(self):
        self.show_details()
        print(f"Web server: {self.web_server_type}")


web = WebServer(
    "web-01",
    "192.168.1.10",
    "Nginx"
)

web.show_web_details()
```

Expected output:

``` text
Server: web-01
IP: 192.168.1.10
Web server: Nginx
```

### Why use `super()`?

Without `super()`, you may need to repeat parent initialization code in
every child class. `super()` helps reuse the parent implementation.

------------------------------------------------------------------------

## 7. Method overriding

Method overriding happens when a child class defines a method with the
same name as a method inherited from its parent.

The child implementation is used when called on the child object.

``` python
class Server:
    def deploy(self):
        print("Deploying a general server")


class WebServer(Server):
    def deploy(self):
        print("Deploying web application")


class DatabaseServer(Server):
    def deploy(self):
        print("Deploying database application")


web = WebServer()
db = DatabaseServer()

web.deploy()
db.deploy()
```

Expected output:

``` text
Deploying web application
Deploying database application
```

### Why is overriding useful in DevOps?

Different resources can share a common operation name but perform
different tasks, such as web server deployment, database deployment,
container deployment and Kubernetes deployment.

------------------------------------------------------------------------

## 8. Encapsulation in Python

Encapsulation means combining data and related methods inside a class
and controlling how the data is accessed or modified.

Python uses naming conventions rather than strict access modifiers like
some other languages.

### Public attributes

A public attribute can be accessed directly.

``` python
class Server:
    def __init__(self, name):
        self.name = name


server = Server("web-01")
print(server.name)

server.name = "web-02"
print(server.name)
```

### Protected-style attributes: single underscore

A single underscore means an attribute is intended for internal or
subclass use by convention.

``` python
class Server:
    def __init__(self):
        self._status = "Running"


server = Server()
print(server._status)
```

Python does not enforce this as private. It is a convention for
developers.

### Private-style attributes: double underscore

A double underscore triggers name mangling.

``` python
class Server:
    def __init__(self):
        self.__password = "example-secret"

    def show_password(self):
        print(self.__password)


server = Server()
server.show_password()
```

The double underscore makes direct access using `server.__password` fail
under the ordinary attribute name.

**Security note:** Name mangling is not encryption or secure secret
storage. Never store real passwords or API keys in source code. Use a
secrets manager or protected environment configuration.

------------------------------------------------------------------------

## 9. Getters and setters

A getter reads a value. A setter updates a value after applying
validation.

Python commonly implements this using the `@property` decorator.

### Practical example: Server CPU threshold

``` python
class Server:
    def __init__(self, name, cpu_threshold):
        self.name = name
        self.cpu_threshold = cpu_threshold

    @property
    def cpu_threshold(self):
        return self.__cpu_threshold

    @cpu_threshold.setter
    def cpu_threshold(self, value):
        if not 1 <= value <= 100:
            raise ValueError("CPU threshold must be between 1 and 100")

        self.__cpu_threshold = value


server = Server("web-01", 80)

print(server.cpu_threshold)

server.cpu_threshold = 90
print(server.cpu_threshold)
```

Expected output:

``` text
80
90
```

Try setting an invalid value:

``` python
server.cpu_threshold = 150
```

Expected error:

``` text
ValueError: CPU threshold must be between 1 and 100
```

### Explanation

-   `@property` lets you read the value using attribute syntax.
-   `@cpu_threshold.setter` defines controlled assignment.
-   The setter validates the value.
-   The internal attribute `__cpu_threshold` stores the accepted value.

------------------------------------------------------------------------

## 10. Polymorphism in Python

Polymorphism means different object types can respond to the same
operation in different ways.

The word means "many forms."

### Practical DevOps example

``` python
class WebServer:
    def deploy(self):
        print("Deploying web application")


class DatabaseServer:
    def deploy(self):
        print("Deploying database application")


class DockerContainer:
    def deploy(self):
        print("Starting container deployment")


resources = [
    WebServer(),
    DatabaseServer(),
    DockerContainer()
]

for resource in resources:
    resource.deploy()
```

Expected output:

``` text
Deploying web application
Deploying database application
Starting container deployment
```

The loop calls `deploy()` on each object. Each object provides its own
implementation.

### Why is polymorphism useful?

It allows you to write common automation code without needing a separate
loop for every resource type.

------------------------------------------------------------------------

## 11. Abstraction in Python

Abstraction exposes essential operations while hiding implementation
details.

For example, a DevOps resource framework might require every resource to
implement a `deploy()` method. The framework does not need to know the
exact deployment steps for every resource.

Python supports abstract base classes through the `abc` module.

### Abstract class example

``` python
from abc import ABC, abstractmethod


class CloudResource(ABC):

    @abstractmethod
    def deploy(self):
        pass


class VirtualMachine(CloudResource):
    def deploy(self):
        print("Deploying virtual machine")


class StorageAccount(CloudResource):
    def deploy(self):
        print("Creating storage account")


vm = VirtualMachine()
storage = StorageAccount()

vm.deploy()
storage.deploy()
```

Expected output:

``` text
Deploying virtual machine
Creating storage account
```

### Important points

-   `ABC` is the base class for an abstract base class.
-   `@abstractmethod` marks a method that concrete child classes must
    implement.
-   You cannot instantiate `CloudResource` directly while it has an
    unimplemented abstract method.
-   Concrete child classes must implement all inherited abstract methods
    before they can be instantiated.

Example of an invalid operation:

``` python
resource = CloudResource()
```

Python raises a `TypeError` because the abstract method has not been
implemented.

------------------------------------------------------------------------

## 12. Hands-on practicals on Ubuntu 24.04

Create the workspace:

``` bash
mkdir -p ~/python-devops/day18
cd ~/python-devops/day18
```

Check Python:

``` bash
python3 --version
```

### Practical A: Inheritance

``` bash
nano inheritance.py
```

``` python
class CloudResource:
    def __init__(self, resource_name):
        self.resource_name = resource_name

    def show_resource(self):
        print(f"Resource: {self.resource_name}")


class AzureVM(CloudResource):
    def start(self):
        print(f"Starting Azure VM: {self.resource_name} (simulated)")


vm = AzureVM("azure-vm-01")
vm.show_resource()
vm.start()
```

Run:

``` bash
python3 inheritance.py
```

### Practical B: Encapsulation

``` bash
nano encapsulation.py
```

``` python
class Deployment:
    def __init__(self, environment):
        self.environment = environment
        self.__status = "Not Started"

    def update_status(self, status):
        allowed = ["Not Started", "Running", "Success", "Failed"]

        if status not in allowed:
            raise ValueError("Invalid deployment status")

        self.__status = status

    def show_status(self):
        print(f"Environment: {self.environment}")
        print(f"Status: {self.__status}")


deployment = Deployment("Production")
deployment.show_status()

deployment.update_status("Running")
deployment.show_status()
```

Run:

``` bash
python3 encapsulation.py
```

### Practical C: Polymorphism

``` bash
nano polymorphism.py
```

``` python
class Docker:
    def deploy(self):
        print("Deploying using Docker")


class Kubernetes:
    def deploy(self):
        print("Deploying using Kubernetes")


class VirtualMachine:
    def deploy(self):
        print("Deploying to virtual machine")


resources = [
    Docker(),
    Kubernetes(),
    VirtualMachine()
]

for resource in resources:
    resource.deploy()
```

Run:

``` bash
python3 polymorphism.py
```

### Practical D: Abstraction

``` bash
nano abstraction.py
```

``` python
from abc import ABC, abstractmethod


class Deployment(ABC):

    @abstractmethod
    def execute(self):
        pass


class JenkinsDeployment(Deployment):
    def execute(self):
        print("Executing Jenkins deployment (simulated)")


class KubernetesDeployment(Deployment):
    def execute(self):
        print("Executing Kubernetes deployment (simulated)")


deployments = [
    JenkinsDeployment(),
    KubernetesDeployment()
]

for deployment in deployments:
    deployment.execute()
```

Run:

``` bash
python3 abstraction.py
```

------------------------------------------------------------------------

## 13. Complete mini-project: DevOps Resource Management Framework

This project combines all four OOP principles.

**Project goal:** Model different DevOps resources and provide a common
deployment interface.

The actions are simulated. The project does not connect to Azure,
Docker, Jenkins or Kubernetes.

### Step 1: Create the project

``` bash
mkdir -p ~/python-devops/day18/devops_framework
cd ~/python-devops/day18/devops_framework
nano resource_manager.py
```

### Step 2: Add the code

``` python
from abc import ABC, abstractmethod


class DevOpsResource(ABC):

    def __init__(self, name, environment):
        self.name = name
        self.environment = environment
        self.__status = "Not Deployed"

    @property
    def status(self):
        return self.__status

    def update_status(self, new_status):
        allowed_statuses = [
            "Not Deployed",
            "Deploying",
            "Deployed",
            "Failed"
        ]

        if new_status not in allowed_statuses:
            raise ValueError("Invalid resource status")

        self.__status = new_status

    @abstractmethod
    def deploy(self):
        pass


    def show_details(self):
        print(f"Resource: {self.name}")
        print(f"Environment: {self.environment}")
        print(f"Status: {self.status}")
        print("-" * 40)


class DockerResource(DevOpsResource):

    def deploy(self):
        self.update_status("Deploying")
        print(f"Building Docker image for {self.name} (simulated)")
        self.update_status("Deployed")


class KubernetesResource(DevOpsResource):

    def deploy(self):
        self.update_status("Deploying")
        print(f"Deploying Kubernetes workload {self.name} (simulated)")
        self.update_status("Deployed")


class AzureVMResource(DevOpsResource):

    def deploy(self):
        self.update_status("Deploying")
        print(f"Provisioning Azure VM {self.name} (simulated)")
        self.update_status("Deployed")


resources = [
    DockerResource("department-app", "Production"),
    KubernetesResource("department-api", "Production"),
    AzureVMResource("department-vm", "Testing")
]

for resource in resources:
    resource.deploy()
    resource.show_details()
```

### Step 3: Run the project

``` bash
python3 resource_manager.py
```

Example output:

``` text
Building Docker image for department-app (simulated)
Resource: department-app
Environment: Production
Status: Deployed
----------------------------------------
Deploying Kubernetes workload department-api (simulated)
Resource: department-api
Environment: Production
Status: Deployed
----------------------------------------
Provisioning Azure VM department-vm (simulated)
Resource: department-vm
Environment: Testing
Status: Deployed
----------------------------------------
```

### Step 4: Understand the four OOP principles in this project

  -----------------------------------------------------------------------
  Principle                           Where it is used
  ----------------------------------- -----------------------------------
  Inheritance                         Docker, Kubernetes and Azure VM
                                      resource classes inherit from
                                      `DevOpsResource`

  Encapsulation                       `__status` is managed through
                                      `status` and `update_status()`

  Polymorphism                        Each resource implements its own
                                      `deploy()` method

  Abstraction                         `DevOpsResource` requires child
                                      classes to implement `deploy()`
  -----------------------------------------------------------------------

### Step 5: Extend the project

Add a new class called `JenkinsResource` that inherits from
`DevOpsResource`.

It should:

1.  Implement the `deploy()` method.
2.  Set the status to `"Deploying"`.
3.  Print a simulated Jenkins pipeline execution message.
4.  Set the status to `"Deployed"`.
5.  Add a `JenkinsResource` object to the `resources` list.

------------------------------------------------------------------------

## 14. Important differences for interviews

### Inheritance vs polymorphism

  -----------------------------------------------------------------------
  Inheritance                         Polymorphism
  ----------------------------------- -----------------------------------
  Reuses or extends another class     Allows different implementations of
                                      a common operation

  Defines an `is-a` relationship      Defines a common behavior or
                                      interface

  Example: `WebServer` inherits from  Different resources implement
  `Server`                            `deploy()`
  -----------------------------------------------------------------------

### Encapsulation vs abstraction

  -----------------------------------------------------------------------
  Encapsulation                       Abstraction
  ----------------------------------- -----------------------------------
  Controls access to internal data    Hides implementation details behind
                                      an interface

  Example: validate a CPU threshold   Example: require each deployment
  before updating it                  resource to implement `deploy()`

  Focuses on data and access          Focuses on essential behavior
  -----------------------------------------------------------------------

### Overriding vs overloading

-   **Overriding:** A child class provides its own implementation of an
    inherited method.
-   **Overloading:** Traditional signature-based method overloading is
    not directly supported in Python in the same way as Java. Python
    commonly uses default arguments, `*args`, or other techniques to
    handle varying inputs.

------------------------------------------------------------------------

## 15. Common mistakes

1.  Forgetting to call `super().__init__()` when the parent initializer
    is needed.
2.  Using `self` incorrectly in instance methods.
3.  Assuming `_attribute` is strictly private. It is only a convention.
4.  Assuming `__attribute` provides strong security. Name mangling is
    not a security boundary.
5.  Forgetting to implement an abstract method in a concrete child
    class.
6.  Using inheritance where object composition would be simpler.
7.  Repeating parent logic unnecessarily instead of reusing it.
8.  Confusing method overriding with method overloading.

------------------------------------------------------------------------

## 16. Exercises with solutions

### Exercise 1: Single inheritance

Create a parent class `LinuxServer` with a method `install_package()`.
Create a child class `UbuntuServer` with a method `update_system()`.

**Solution:**

``` python
class LinuxServer:
    def install_package(self):
        print("Installing package (simulated)")


class UbuntuServer(LinuxServer):
    def update_system(self):
        print("Updating Ubuntu system (simulated)")


server = UbuntuServer()
server.install_package()
server.update_system()
```

### Exercise 2: Method overriding

Create a parent class `Deployment` with a `run()` method. Override it in
a child class `JenkinsDeployment`.

**Solution:**

``` python
class Deployment:
    def run(self):
        print("Running general deployment")


class JenkinsDeployment(Deployment):
    def run(self):
        print("Running Jenkins pipeline (simulated)")


job = JenkinsDeployment()
job.run()
```

### Exercise 3: Encapsulation

Create a class `Server` with a private-style `__status` attribute.
Provide a method that only accepts `"Running"` or `"Stopped"`.

**Solution:**

``` python
class Server:
    def __init__(self):
        self.__status = "Stopped"

    def set_status(self, status):
        if status not in ["Running", "Stopped"]:
            raise ValueError("Invalid status")

        self.__status = status

    def get_status(self):
        return self.__status


server = Server()
server.set_status("Running")
print(server.get_status())
```

### Exercise 4: Polymorphism

Create `DockerDeployment` and `KubernetesDeployment` classes. Both
should implement `deploy()`. Call them in one loop.

**Solution:**

``` python
class DockerDeployment:
    def deploy(self):
        print("Docker deployment (simulated)")


class KubernetesDeployment:
    def deploy(self):
        print("Kubernetes deployment (simulated)")


deployments = [DockerDeployment(), KubernetesDeployment()]

for deployment in deployments:
    deployment.deploy()
```

### Exercise 5: Abstraction

Create an abstract class called `CloudResource` with an abstract method
`create()`. Implement it in `AzureVM`.

**Solution:**

``` python
from abc import ABC, abstractmethod


class CloudResource(ABC):

    @abstractmethod
    def create(self):
        pass


class AzureVM(CloudResource):
    def create(self):
        print("Creating Azure VM (simulated)")


vm = AzureVM()
vm.create()
```

------------------------------------------------------------------------

## 17. 20 Python OOP interview questions and answers

**1. What is inheritance?**\
Inheritance allows a child class to reuse or extend features of a parent
class.

**2. What is a parent class?**\
The class from which another class inherits.

**3. What is a child class?**\
The class that inherits from another class.

**4. What is `super()`?**\
It provides access to the next implementation in the method resolution
order, commonly used to call a parent initializer.

**5. What is method overriding?**\
When a child class defines its own implementation of an inherited
method.

**6. What is single inheritance?**\
One child class inherits from one parent class.

**7. What is multiple inheritance?**\
One child class inherits from more than one parent class.

**8. What is multilevel inheritance?**\
Inheritance across a chain of classes.

**9. What is hierarchical inheritance?**\
Multiple child classes inherit from one parent class.

**10. What is encapsulation?**\
Grouping data and behavior and controlling access to internal state.

**11. Does Python have strict private variables?**\
Python primarily uses naming conventions and name mangling rather than
strict private access modifiers.

**12. What does a single underscore mean?**\
It conventionally marks an attribute or method as internal or
non-public.

**13. What does a double underscore do?**\
It triggers name mangling for an attribute or method name.

**14. What is a property in Python?**\
A descriptor that lets you expose method-based logic through attribute
access, often for validation.

**15. What is a setter?**\
A method used to control how a property is assigned.

**16. What is polymorphism?**\
Different object types can provide different implementations of a common
operation.

**17. What is abstraction?**\
Exposing essential behavior while hiding implementation details.

**18. What is an abstract class?**\
A class that can define abstract methods and cannot be instantiated
while required abstract methods remain unimplemented.

**19. What is the purpose of `@abstractmethod`?**\
It marks a method that concrete subclasses must implement.

**20. Why use OOP in DevOps automation?**\
It helps build reusable and maintainable models for infrastructure
resources, deployments, containers and automation jobs.

------------------------------------------------------------------------

## 18. Day 18 quick knowledge check

1.  Which OOP principle allows a child class to reuse parent-class
    methods?\
    **Answer:** Inheritance.

2.  What does `super()` commonly help with?\
    **Answer:** Calling the next implementation in the MRO, often the
    parent initializer.

3.  Which decorator defines a property setter?\
    **Answer:** `@property_name.setter`, for example
    `@cpu_threshold.setter`.

4.  Which module provides `ABC` and `abstractmethod`?\
    **Answer:** `abc`.

5.  Different resource classes implementing `deploy()` is an example of
    what?\
    **Answer:** Polymorphism.

------------------------------------------------------------------------

## 19. Day 18 completion checklist

-   [ ] I understand inheritance.
-   [ ] I can create parent and child classes.
-   [ ] I understand single, multilevel, multiple and hierarchical
    inheritance.
-   [ ] I can use `super()`.
-   [ ] I understand method overriding.
-   [ ] I understand encapsulation.
-   [ ] I can use properties and setters.
-   [ ] I understand polymorphism.
-   [ ] I can create abstract classes using `abc`.
-   [ ] I completed the DevOps Resource Management Framework.
-   [ ] I can explain all four OOP principles in an interview.

------------------------------------------------------------------------

## 20. Day 19 preview

**Python Standard Library for DevOps: `os`, `sys`, `time` and
`datetime`**

We will learn:

-   Operating system information using `os`.
-   Python interpreter and command-line arguments using `sys`.
-   Delays and execution timing using `time`.
-   Dates, timestamps and formatting using `datetime`.
-   Practical system-information and log-timestamp scripts.
-   DevOps automation examples on Ubuntu 24.04.

**Practice goal:** Build a Python system-information and
timestamp-reporting tool.

------------------------------------------------------------------------

**End of Day 18 -- Python for DevOps Engineers**
