# **Day 5 – Python Lists and List Methods**



30-Day Python for DevOps Engineer Course

Beginner level



Today we'll learn **Python Lists**, one of the most important data structures for DevOps automation.

In real DevOps work, you often need to manage:

- Multiple server names.
- AWS EC2 instance IDs.
- Docker containers.
- Kubernetes pods.
- Application log files.
- Deployment environments.
- Lists of failed and successful services.

Python lists help you store and manage these collections of information.

## **1. What is a list in Python?**

A list is a collection of multiple values stored in a single variable.

Example:

```python
server1 = "web01"
server2 = "web02"
server3 = "db01"
```

Instead of creating separate variables, use a list:

```python
servers = ["web01", "web02", "db01"]
print(servers)
```

Output:

```
['web01', 'web02', 'db01']
```

### **List characteristics**

1. Lists maintain insertion order.
2. Lists allow duplicate values.
3. Lists are mutable (you can change them).
4. Lists can contain different data types.
5. Lists support indexing and slicing.
6. Lists can contain other lists.

Example:

```python
details = ["web01", 22, 85.5, True]
print(details)
```

Output:

```
['web01', 22, 85.5, True]
```

Here, the list contains a string, integer, float, and Boolean.

## **2. Creating lists**

There are different ways to create lists.

### **Method 1: Using square brackets**

```python
servers = ["web01", "web02", "db01"]tools = ["Docker", "Jenkins", "Kubernetes"]
print(servers)
print(tools)
```

### **Method 2: Empty list**

```python
servers = []
print(servers)
```

Output:

```
[]
```

You can add values later.

### **Method 3: Using the list() constructor**

```python
tools = list(("Docker", "Jenkins", "Git"))
print(tools)
```

Output:

```
['Docker', 'Jenkins', 'Git']
```

### **Method 4: Creating a list from a string**

```python
name = "Python"letters = list(name)
print(letters)
```

Output:

```
['P', 'y', 't', 'h', 'o', 'n']
```

## **3. Accessing list elements using indexing**

Python list indexing starts from zero.

Consider:

```python
servers = ["web01", "web02", "db01", "app01"]
```

**List indexing**

**web01**

Index 0

**web02**

Index 1

**db01**

Index 2

**app01**

Index 3

Negative indexes: -4, -3, -2, -1 respectively.

Example:

```python
servers = ["web01", "web02", "db01", "app01"]
print(servers[0])
print(servers[1])
print(servers[2])
print(servers[3])
```

Output:

```
web01
web02
db01
app01
```

### **Negative indexing**

```python
servers = ["web01", "web02", "db01", "app01"]
print(servers[-1])
print(servers[-2])
```

Output:

```
app01
db01
```

**DevOps use case:** You may want to retrieve the latest server added to a server inventory using `servers[-1]`.

## **4. List slicing**

Slicing extracts a portion of a list.

Syntax:

```
list_name[start:end:step]
```

Example:

```python
servers = ["web01", "web02", "db01", "app01", "test01"]
print(servers[0:3])
print(servers[2:5])
print(servers[:3])
print(servers[2:])
print(servers[::-1])
```

Output:

```
['web01', 'web02', 'db01']
['db01', 'app01', 'test01']
['web01', 'web02', 'db01']
['db01', 'app01', 'test01']
['test01', 'app01', 'db01', 'web02', 'web01']
```

Remember: the ending index is excluded.

## **5. Updating list elements**

Lists are mutable, so you can change their values.

```python
servers = ["web01", "web02", "db01"]servers[1] = "app02"print(servers)
```

Output:

```
['web01', 'app02', 'db01']
```

Explanation:

- `servers[1]` accesses the second element.
- `=` replaces its old value.
- The original list is updated.

## **6. Adding elements to a list**

These are important list methods for DevOps automation.

### **A. append()**

Adds one element at the end of the list.

```python
servers = ["web01", "web02"]
servers.append("db01")
print(servers)
```

Output:

```
['web01', 'web02', 'db01']
```

### **B. insert()**

Adds an element at a specific position.

Syntax:

```
list.insert(index, value)
```

Example:

```python
servers = ["web01", "db01"]
servers.insert(1, "app01")
print(servers)
```

Output:

```
['web01', 'app01', 'db01']
```

### **C. extend()**

Adds multiple elements from another iterable to the end.

```python
servers = ["web01", "web02"]new_servers = ["db01", "app01"]
servers.extend(new_servers)
print(servers)
```

Output:

```
['web01', 'web02', 'db01', 'app01']
```

### **Difference between append() and extend()**

```python
servers = ["web01", "web02"]
servers.append(["db01", "app01"])
print(servers)
```

Output:

```
['web01', 'web02', ['db01', 'app01']]
```

Here, `append()` adds the entire list as one element.

Now try `extend()`:

```python
servers = ["web01", "web02"]
servers.extend(["db01", "app01"])
print(servers)
```

Output:

```
['web01', 'web02', 'db01', 'app01']
```

**Remember this difference**

**append()**

Adds one object

`["web01", ["db01", "app01"]]`

**extend()**

Adds individual elements

`["web01", "db01", "app01"]`

## **7. Removing elements from a list**

There are four important ways to remove elements.

### **A. remove()**

Removes a specific value.

```python
servers = ["web01", "web02", "db01"]
servers.remove("web02")
print(servers)
```

Output:

```
['web01', 'db01']
```

If the value doesn't exist, Python raises `ValueError`.

### **B. pop()**

Removes an element by index and returns the removed value.

```python
servers = ["web01", "web02", "db01"]removed_server = servers.pop(1)
print("Removed:", removed_server)
print("Remaining:", servers)
```

Output:

```
Removed: web02
Remaining: ['web01', 'db01']
```

If you don't provide an index, `pop()` removes the last element.

```python
servers = ["web01", "web02", "db01"]
servers.pop()
print(servers)
```

Output:

```
['web01', 'web02']
```

### **C. clear()**

Removes all elements from the list.

```python
servers = ["web01", "web02", "db01"]
servers.clear()
print(servers)
```

Output:

```
[]
```

### **D. del keyword**

Deletes an element or a range of elements.

```python
servers = ["web01", "web02", "db01", "app01"]
del servers[1]
print(servers)
```

Output:

```
['web01', 'db01', 'app01']
```

Delete a range:

```python
servers = ["web01", "web02", "db01", "app01"]
del servers[1:3]
print(servers)
```

Output:

```
['web01', 'app01']
```

### **Difference between remove(), pop(), clear(), and del**

| Operation         | What it does                               |
| ----------------- | ------------------------------------------ |
| `remove("web02")` | Removes a matching value                   |
| `pop(1)`          | Removes an element by index and returns it |
| `pop()`           | Removes the last element                   |
| `clear()`         | Empties the entire list                    |
| `del servers[1]`  | Deletes an element by index                |

## **8. Sorting list elements**

Sorting means arranging elements in order.

### **A. sort()**

Sorts the original list in ascending order by default.

```python
servers = ["web03", "web01", "web02"]
servers.sort()
print(servers)
```

Output:

```
['web01', 'web02', 'web03']
```

Descending order:

```python
servers = ["web03", "web01", "web02"]
servers.sort(reverse=True)
print(servers)
```

Output:

```
['web03', 'web02', 'web01']
```

### **B. sorted()**

`sorted()` returns a new sorted list without modifying the original.

```python
servers = ["web03", "web01", "web02"]new_servers = sorted(servers)
print("Original:", servers)
print("Sorted:", new_servers)
```

Output:

```
Original: ['web03', 'web01', 'web02']
Sorted: ['web01', 'web02', 'web03']
```

### **C. reverse()**

Reverses the current order of the list.

```python
servers = ["web01", "web02", "db01"]
servers.reverse()
print(servers)
```

Output:

```
['db01', 'web02', 'web01']
```

Important: `reverse()` does not sort. It simply reverses the existing order.

## **9. Searching and counting list elements**

### **A. index()**

Returns the position of a value.

```python
servers = ["web01", "web02", "db01"]
print(servers.index("db01"))
```

Output:

```
2
```

### **B. count()**

Counts how many times a value occurs.

```python
servers = ["web01", "web02", "web01", "db01"]
print(servers.count("web01"))
```

Output:

```
2
```

### **C. in and not in**

Checks whether an element exists in a list.

```python
servers = ["web01", "web02", "db01"]
print("web01" in servers)
print("app01" in servers)
print("app01" not in servers)
```

Output:

```
True
False
True
```

**DevOps example:** Before restarting a server, check whether its name exists in your inventory.

## **10. Copying lists**

Python provides two common ways to copy a list.

### **A. copy()**

```python
servers = ["web01", "web02", "db01"]backup_servers = servers.copy()
print(servers)
print(backup_servers)
```

### **B. Using list slicing**

```python
servers = ["web01", "web02", "db01"]backup_servers = servers[:]
print(backup_servers)
```

### **Important: Assignment is not the same as copying**

Consider:

```python
servers = ["web01", "web02"]backup_servers = servers
backup_servers.append("db01")
print(servers)
print(backup_servers)
```

Output:

```
['web01', 'web02', 'db01']
['web01', 'web02', 'db01']
```

Why? Both variables refer to the same list.

Correct approach:

```python
servers = ["web01", "web02"]backup_servers = servers.copy()
backup_servers.append("db01")
print("Original:", servers)
print("Copy:", backup_servers)
```

Output:

```
Original: ['web01', 'web02']
Copy: ['web01', 'web02', 'db01']
```

Note: `copy()` creates a shallow copy. If your list contains nested lists or dictionaries, changes to those inner objects can still be shared. We'll learn more about this later.

## **11. Other useful list operations**

| Operation      | Purpose                              |
| -------------- | ------------------------------------ |
| `len(servers)` | Number of elements                   |
| `min(numbers)` | Smallest value                       |
| `max(numbers)` | Largest value                        |
| `sum(numbers)` | Sum of numeric values                |
| `any(values)`  | True if at least one value is truthy |
| `all(values)`  | True if all values are truthy        |

Example:

```python
cpu_usage = [45, 70, 85, 92, 60]
print("Total servers:", len(cpu_usage))
print("Highest CPU:", max(cpu_usage))
print("Lowest CPU:", min(cpu_usage))
print("Average CPU:", sum(cpu_usage) / len(cpu_usage))
```

Output:

```
Total servers: 5
Highest CPU: 92
Lowest CPU: 45
Average CPU: 70.4
```

This is useful when analyzing monitoring data.

## **12. Iterating through a list using a for loop**

Iteration means accessing list elements one by one.

Example:

```python
servers = ["web01", "web02", "db01", "app01"]
for server in servers:
    print(server)
```

Output:

```
web01
web02
db01
app01
```

Explanation:

1. `servers` contains four server names.
2. `for server in servers` takes each element one by one.
3. `print(server)` displays the current element.

### **DevOps example: Print server inventory**

```python
servers = ["web01", "web02", "db01", "app01"]
for server in servers:
    print(f"Checking server: {server}")
```

Output:

```
Checking server: web01
Checking server: web02
Checking server: db01
Checking server: app01
```

This example prints the inventory. It does not actually connect to or check those servers.

### **Iterating with enumerate()**

`enumerate()` gives you both the index and the value.

```python
servers = ["web01", "web02", "db01"]
for index, server in enumerate(servers):
    print(f"{index}: {server}")
```

Output:

```
0: web01
1: web02
2: db01
```

To start numbering at 1:

```python
for index, server in enumerate(servers, start=1):
    print(f"{index}. {server}")
```

Output:

```
1. web01
2. web02
3. db01
```

## **13. Nested lists**

A nested list means a list inside another list.

Example:

```python
servers = [    ["web01", "production", "running"],    ["db01", "production", "stopped"],    ["app01", "testing", "running"]]
print(servers[0])
print(servers[0][0])
print(servers[1][2])
```

Output:

```
['web01', 'production', 'running']
web01
stopped
```

Explanation:

- `servers[0]` accesses the first inner list.
- `servers[0][0]` accesses the first value in that inner list.
- `servers[1][2]` accesses the status of the second server.

Nested lists are useful for learning structured data, although dictionaries are usually clearer for named fields. We'll study dictionaries on Day 6.

## **14. Ubuntu 24.04 practical – Create your Day 5 workspace**
