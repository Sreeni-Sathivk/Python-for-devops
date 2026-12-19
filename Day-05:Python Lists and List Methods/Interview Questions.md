# Python for DevOps Engineers – Day 5

## Topic: Python Lists and List Operations

## 1. Interview Questions and Answers

### Q1. What is a list in Python?
A list is an ordered, mutable collection of elements enclosed in square brackets.

```python
servers = ["web01", "app01", "db01"]
print(servers)
```

### Q2. Are duplicate values allowed in a list?
Yes. Lists allow duplicate elements.

### Q3. Are lists mutable or immutable?
Lists are mutable. We can add, remove, and update elements.

### Q4. Difference between `append()` and `extend()`?
- `append()` adds one object.
- `extend()` adds elements from an iterable individually.

```python
servers = ["web01", "app01"]
servers.append("db01")
servers.extend(["test01", "prod01"])
print(servers)
```

### Q5. Difference between `remove()` and `pop()`?
- `remove()` deletes a matching value.
- `pop()` deletes an element by index and returns the removed value.

### Q6. Difference between `sort()` and `sorted()`?
- `sort()` modifies the original list.
- `sorted()` returns a new sorted list.

### Q7. Difference between `reverse()` and `sort()`?
- `reverse()` reverses the existing order.
- `sort()` arranges values in sorted order.

### Q8. What is list indexing?
Accessing an element using its position. Positive indexing starts from zero.

### Q9. What is list slicing?
Extracting a portion of a list using `list[start:end:step]`.

### Q10. How do you check whether an element exists in a list?
Use the `in` operator.

```python
if "web01" in servers:
    print("Server found")
```

### Q11. How do you find the number of elements in a list?
Use `len()`.

### Q12. How do you copy a list?
Use `copy()` or slicing. Both create shallow copies.

### Q13. Can a Python list store different data types?
Yes. It can contain strings, integers, floats, Boolean values, and other lists.

### Q14. What is a nested list?
A list containing another list as an element.

### Q15. Give a real-time DevOps use case for lists.
Lists can store server inventories, AWS instance IDs, Docker container names, Kubernetes pod names, and failed deployment environments.

---

## 2. Day 5 Interactive Quiz

### Q1. Which brackets are used to create a Python list?
- A. `()`
- B. `{}`
- C. `[]`

**Answer: C – `[]`**

### Q2. Which method adds one element at the end?
- A. `extend()`
- B. `append()`
- C. `insert()`

**Answer: B – `append()`**

### Q3. Which method adds multiple elements from another list?
- A. `extend()`
- B. `remove()`
- C. `pop()`

**Answer: A – `extend()`**

### Q4. What does `pop()` return?
- A. The list length
- B. The removed element
- C. The first element always

**Answer: B – The removed element**

### Q5. Which function returns the number of list elements?
- A. `count()`
- B. `index()`
- C. `len()`

**Answer: C – `len()`**

### Q6. What does `sort()` do?
- A. Sorts the original list
- B. Creates a copy only
- C. Deletes duplicates

**Answer: A – Sorts the original list**

### Q7. What is the output of `servers[-1]`?
- A. First element
- B. Last element
- C. Second element

**Answer: B – Last element**

### Q8. Are Python lists mutable?
- A. Yes
- B. No
- C. Only if strings

**Answer: A – Yes**

---

## 3. Day 5 Homework Assignments

### Exercise 1: Create a Server Inventory

```python
servers = ["web01", "app01", "db01", "test01"]

print("Server Inventory:")

for server in servers:
    print(server)
```

### Exercise 2: Add and Remove Servers
