# Python for DevOps Engineers – Day 3 of 30

## Topic: Python Operators

# Part 11 – Day 3 Interview Questions

| Question | Answer |
|---|---|
| What are Python operators? | Symbols or keywords that perform operations on values. |
| What is `+`? | Addition operator. |
| What is `%`? | Modulus operator; returns the remainder. |
| What is `//`? | Floor division operator. |
| What is `**`? | Exponentiation operator. |
| What is `==`? | Checks equality between two values. |
| What is `!=`? | Checks inequality. |
| What is `and`? | Returns a truthy result only when both operands are truthy. |
| What is `or`? | Returns a truthy result when at least one operand is truthy. |
| What is `not`? | Reverses the truth value. |
| What is `is`? | Checks object identity. |
| What is `in`? | Checks membership in a collection. |

## Advanced Interview Questions

### Q1. What is the difference between `=` and `==`?

- `=` assigns a value.
- `==` compares two values.

Example:

```python
a = 10
b = 10

print(a == b)
```

Output:

```text
True
```

### Q2. What is the difference between `/` and `//`?

- `/` performs division and returns a float.
- `//` performs floor division and rounds the result down.

Example:

```python
print(10 / 3)
print(10 // 3)
```

Output:

```text
3.3333333333333335
3
```

### Q3. What is the difference between `and` and `or`?

- `and`: Both conditions must be true.
- `or`: At least one condition must be true.

Example:

```python
cpu = 60
memory = 70

print(cpu < 80 and memory < 80)
print(cpu > 80 or memory > 80)
```

Output:

```text
True
False
```

### Q4. What is the difference between `is` and `==`?

- `==` compares values.
- `is` compares object identity (whether two references point to the same object).

Example:

```python
a = [10, 20]
b = [10, 20]

print(a == b)
print(a is b)
```

Output:

```text
True
False
```

### Q5. What is operator precedence?

Operator precedence defines the order in which operators are evaluated in an expression.

Example:

```python
result = 10 + 5 * 2
print(result)
```

Output:

```text
20
```

Multiplication has higher precedence than addition.

### Q6. What is the use of membership operators in DevOps?

Membership operators help check whether a server, application, IP address, service or configuration value exists in a collection.

Example:

```python
servers = ["Web01", "App01", "DB01"]

print("Web01" in servers)
print("Test01" not in servers)
```

Output:

```text
True
True
```

---

# Part 12 – Day 3 Practice Test

**Day 3 Assessment – 8 Questions**

Try answering these questions without looking at the notes.

### Q1. What is the output of `10 + 5 * 2`?

- A. 30
- B. 20
- C. 25
- D. 15

**Correct answer: B – 20**

Explanation: Multiplication has higher precedence than addition.

### Q2. What does `10 % 3` return?

- A. 3
- B. 0
- C. 1
- D. 10

**Correct answer: C – 1**

Explanation: The remainder after dividing 10 by 3 is 1.

### Q3. Which operator checks equality?

- A. `=`
- B. `!=`
- C. `==`
- D. `>`

**Correct answer: C – `==`**

Explanation: `==` compares two values.

### Q4. Which logical operator requires both conditions to be true?

- A. `or`
- B. `not`
- C. `and`
- D. `in`

**Correct answer: C – `and`**

Explanation: `and` requires both operands to be truthy.

### Q5. Which operator checks whether an item exists in a list?

- A. `is`
- B. `in`
- C. `==`
- D. `not`

**Correct answer: B – `in`**

Explanation: `in` checks collection membership.

### Q6. What is the output of `10 // 3`?

- A. 3.33
- B. 4
- C. 3
- D. 1

**Correct answer: C – 3**

Explanation: Floor division returns the greatest integer less than or equal to the division result.

### Q7. Which operator checks whether two references point to the same object?

- A. `==`
- B. `=`
- C. `is`
- D. `!=`

**Correct answer: C – `is`**

Explanation: `is` checks object identity.

### Q8. What is the output of `not True`?

- A. True
- B. False
- C. None
- D. Error

**Correct answer: B – False**

Explanation: `not` reverses the Boolean value.

## Your Day 3 Score

**7/8 – Good performance!**

Review the floor division operator (`//`) and practise the examples again.

---

# Part 13 – Day 3 Homework Assignments

Complete these five programs on Ubuntu.

## Exercise 1: Calculate Total Server Storage

Create a Python program to calculate total storage.

```python
web_server_storage = 100
app_server_storage = 200
db_server_storage = 500

total_storage = web_server_storage + app_server_storage + db_server_storage

print("Total Storage:", total_storage, "GB")
```

Expected output:

```text
Total Storage: 800 GB
```

## Exercise 2: Calculate Free Memory

```python
total_memory = 16
used_memory = 10

free_memory = total_memory - used_memory

print("Free Memory:", free_memory, "GB")
```

Expected output:

```text
Free Memory: 6 GB
```

## Exercise 3: Check Whether CPU Utilization Exceeds 80%

```python
cpu_usage = 85

if cpu_usage > 80:
    print("WARNING: High CPU utilization")
else:
    print("CPU utilization is normal")
```

Expected output:

```text
WARNING: High CPU utilization
```

## Exercise 4: Check Whether Both CPU and Memory Are Below 80%

```python
cpu_usage = 60
memory_usage = 70

if cpu_usage < 80 and memory_usage < 80:
    print("Server health is normal")
else:
    print("WARNING: Server resource utilization is high")
```

Expected output:

```text
Server health is normal
```

## Exercise 5: Check Whether Web01 Exists in a Server List

```python
servers = ["Web01", "App01", "DB01"]

if "Web01" in servers:
    print("Web01 server exists")
else:
    print("Web01 server not found")
```

Expected output:

```text
Web01 server exists
```

---

# Part 14 – Ubuntu Practical Lab

Create your Day 3 working directory:

```bash
mkdir -p ~/python-devops/day3
cd ~/python-devops/day3
```

Create the Python file:

```bash
nano operators.py
```

Write your Python code, save the file, and execute:

```bash
python3 operators.py
```

Check the Python version:

```bash
python3 --version
```

---

# Day 3 Completion Checklist

- [ ] Understand arithmetic operators.
- [ ] Understand comparison operators.
- [ ] Understand logical operators.
- [ ] Understand assignment operators.
- [ ] Understand membership operators.
- [ ] Understand identity operators.
- [ ] Practise operator precedence.
- [ ] Complete all five homework programs.
- [ ] Run Python programs successfully on Ubuntu.
- [ ] Prepare for Day 3 interview questions.

## Day 3 Final Learning Outcome

After completing Day 3, you should be able to:

1. Perform mathematical calculations using Python.
2. Compare server resource utilization.
3. Use logical operators for server health checks.
4. Check whether servers exist in a list.
5. Write basic conditional expressions for DevOps automation.

**Next Lesson: Day 4 – Python Conditional Statements (if, elif, else) with Real-Time DevOps Examples.**
