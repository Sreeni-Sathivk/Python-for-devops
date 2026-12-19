

# Day 6 – Python Interview Questions for DevOps

## 1. Python Interview Questions and Answers

### Q1. What is a tuple?
A tuple is an ordered and immutable collection of elements.

### Q2. Can we modify a tuple?
No, we cannot directly modify its elements after creation.

### Q3. How do you create a tuple with one element?

```python
my_tuple = ("Docker",)
```

### Q4. What is a set?
A set is a collection of unique elements without guaranteed insertion order.

### Q5. How do you remove duplicates from a list?

Convert the list to a set.

```python
my_list = [10, 20, 20, 30, 30]
unique_list = list(set(my_list))
```

To preserve insertion order:

```python
unique_list = list(dict.fromkeys(my_list))
```

### Q6. What is the difference between union and intersection?

- Union combines unique elements from both sets.
- Intersection returns only common elements.

### Q7. What is a dictionary?
A dictionary stores data in key-value pairs.

```python
server = {
    "name": "Server1",
    "ip": "192.168.1.10"
}
```

### Q8. Can dictionary keys be duplicated?
No. Assigning a value to an existing key updates its value.

### Q9. What is the difference between get() and pop()?

- `get()` retrieves a value without removing the key.
- `pop()` removes the key and returns its value.

### Q10. What is the purpose of items()?
It allows you to iterate over dictionary key-value pairs.

### Q11. Can a dictionary contain another dictionary?
Yes. This is called a nested dictionary.

### Q12. What is a list of dictionaries?
A list where each element is a dictionary. It is commonly used to store multiple server records.

### Q13. Which data structure is useful for removing duplicate server names?
Set.

### Q14. Which data structure is useful for storing server configuration?
Dictionary.

### Q15. Why are dictionaries useful in DevOps automation?
They allow configuration and resource information to be stored and accessed using meaningful keys.

---

## 2. Day 6 – Practical Python Examples

### Example 1: Tuple

```python
servers = ("AWS", "Azure", "Docker", "Jenkins")

print(servers)
print(servers[0])
print(servers[1])
```

### Example 2: Set – Remove Duplicates

```python
servers = ["AWS", "Azure", "AWS", "Docker", "Azure"]

unique_servers = set(servers)

print(unique_servers)
```

### Example 3: Set Operations

```python
devops_tools = {"AWS", "Docker", "Jenkins"}
cloud_tools = {"AWS", "Azure", "Docker"}

print(devops_tools.union(cloud_tools))
print(devops_tools.intersection(cloud_tools))
print(devops_tools.difference(cloud_tools))
```

### Example 4: Dictionary

```python
server = {
    "name": "WebServer",
    "ip": "192.168.1.10",
    "status": "Running"
}

print(server.get("name"))
print(server.get("ip"))
print(server.items())
```

### Example 5: List of Dictionaries

```python
servers = [
    {"name": "Web01", "ip": "192.168.1.10"},
    {"name": "Web02", "ip": "192.168.1.11"},
    {"name": "DB01", "ip": "192.168.1.12"}
]

for server in servers:
    print(server["name"], server["ip"])
```

---

## 3. Day 6 – Interactive Quiz

**1. Which data structure is immutable?**

- [ ] List
- [ ] Tuple
- [ ] Dictionary

**2. Which data structure automatically removes duplicate elements?**

- [ ] List
- [ ] Tuple
- [ ] Set

**3. How do you create an empty set?**

- [ ] `{}`
- [ ] `set()`
- [ ] `[]`

**4. Which set method adds one element?**

- [ ] `add()`
- [ ] `append()`
- [ ] `insert()`

**5. Which set operation finds common elements?**

- [ ] Union
- [ ] Intersection
- [ ] Difference

**6. Which dictionary method safely retrieves a possibly missing key?**

- [ ] `pop()`
- [ ] `get()`
- [ ] `clear()`

**7. Which method returns dictionary key-value pairs?**

- [ ] `keys()`
- [ ] `values()`
- [ ] `items()`

**8. Which is a common structure for multiple server records?**

- [ ] List of dictionaries
- [ ] Single integer
- [ ] Single string

---

## 4. Day 6 – Practical DevOps Projects

### Project 1: Server Inventory Management

Create a Python program to store server details.

Requirements:
- Server name
- IP address
- Operating system
- Server status

### Project 2: Duplicate Server Detection

Create a Python program to identify duplicate server names using sets.

### Project 3: Inventory Comparison

Compare two server inventories and identify:
- Common servers
- New servers
- Removed servers

---

## 5. Day 6 – Completion Checklist

- [ ] Understand tuple creation and indexing.
- [ ] Practice tuple packing and unpacking.
- [ ] Understand set creation and duplicate removal.
- [ ] Practice `add()`, `update()`, `remove()`, `discard()`.
- [ ] Understand union, intersection and difference.
- [ ] Create dictionaries and access values.
- [ ] Practice `get()`, `update()`, `pop()`, `keys()`, `values()`, `items()`.
- [ ] Understand nested dictionaries and lists of dictionaries.
- [ ] Complete server inventory project.
- [ ] Complete duplicate detection project.
- [ ] Complete inventory comparison project.
- [ ] Complete interview questions and quiz.

**Day 6 Goal:** Understand Python data structures and use them in real-time DevOps automation.

