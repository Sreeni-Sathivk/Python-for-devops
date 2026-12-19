Day 5 – Python Lists and List Methods
30-Day Python for DevOps Engineer Course
 Beginner level


Today we'll learn Python Lists, one of the most important data structures for DevOps automation.

In real DevOps work, you often need to manage:
- Multiple server names.
- AWS EC2 instance IDs.
- Docker containers.
- Kubernetes pods.
- Application log files.
- Deployment environments.
- Lists of failed and successful services.
Python lists help you store and manage these collections of information.
1. What is a list in Python?
A list is a collection of multiple values stored in a single variable.

Example:
server1 = "web01"server2 = "web02"server3 = "db01"


Instead of creating separate variables, use a list:
servers = ["web01", "web02", "db01"]print(servers)


Output:
['web01', 'web02', 'db01']


List characteristics
1. Lists maintain insertion order.
2. Lists allow duplicate values.
3. Lists are mutable (you can change them).
4. Lists can contain different data types.
5. Lists support indexing and slicing.
6. Lists can contain other lists.
Example:
details = ["web01", 22, 85.5, True]print(details)


Output:
['web01', 22, 85.5, True]


Here, the list contains a string, integer, float, and Boolean.
