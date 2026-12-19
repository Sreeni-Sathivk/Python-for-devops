# Python for DevOps Engineers – Day 4 of 30

## Topic: Python Strings and String Operations

# Part 14 – Day 4 Interview Questions and Answers

### Q1. What is a string in Python?

A string is a sequence of characters enclosed in single, double, or triple quotes.

Example:

```python
name = "DevOps Engineer"
message = 'Welcome to Python'
description = """Python automation for DevOps"""
```

### Q2. Is a Python string mutable or immutable?

A string is immutable. Individual characters cannot be changed after the string is created.

### Q3. What is string indexing?

Accessing individual characters using their positions. Positive indexing starts from 0.

```python
text = "PYTHON"

print(text[0])
print(text[1])
```

Output:

```text
P
Y
```

### Q4. What is negative indexing?

Accessing characters from the end of a string. `-1` represents the last character.

```python
text = "PYTHON"

print(text[-1])
print(text[-2])
```

Output:

```text
N
O
```

### Q5. What is string slicing?

Extracting a portion of a string using:

```python
string[start:end:step]
```

Example:

```python
text = "PYTHON"

print(text[0:3])
print(text[::-1])
```

Output:

```text
PYT
NOHTYP
```

### Q6. What is the difference between `find()` and `index()`?

- `find()` returns `-1` if the substring is absent.
- `index()` raises a `ValueError` if the substring is absent.

Example:

```python
text = "DevOps Engineer"

print(text.find("Python"))
print(text.index("Python"))
```

The second statement raises `ValueError`.

### Q7. What is the difference between `split()` and `join()`?

- `split()` converts a string into a list.
- `join()` combines strings from an iterable into one string.

Example:

```python
text = "AWS Azure Python"

words = text.split()
print(words)

result = "-".join(words)
print(result)
```

Output:

```text
['AWS', 'Azure', 'Python']
AWS-Azure-Python
```

### Q8. What is an f-string?

An f-string is a string formatting method that allows variables and expressions inside `{}`.

Example:

```python
server = "Web01"
cpu = 85

print(f"Server {server} CPU usage is {cpu}%")
```

Output:

```text
Server Web01 CPU usage is 85%
```

### Q9. What is the purpose of `strip()`?

It removes specified characters or whitespace from the beginning and end of a string.

Example:

```python
server = "  Web01  "

print(server.strip())
```

Output:

```text
Web01
```

### Q10. How do you identify errors in a log file using Python?

Read the file line by line, normalize the text using `lower()`, and check for keywords such as `error` or `failed`.

Example:

```python
log = "ERROR: Database connection failed"

if "error" in log.lower():
    print("Error found in log")
```

Output:

```text
Error found in log
```

### Q11. What is the difference between `is` and `==`?

- `==` compares values.
- `is` checks whether two references point to the same object.

### Q12. Can you concatenate a string and an integer directly?

No. Convert the integer to a string or use an f-string.

Example:

```python
server_count = 5

print("Total servers: " + str(server_count))
print(f"Total servers: {server_count}")
```

---

# Part 15 – Day 4 Interactive Quiz

**Day 4 Knowledge Check – 6 Questions**

### Q1. What is the index of the first character in Python?

- A. 1
- B. 0
- C. -1

**Correct answer: B – 0**

### Q2. What does `text[::-1]` do?

- A. Removes text
- B. Reverses the string
- C. Converts to lowercase

**Correct answer: B – Reverses the string**

### Q3. Which method removes leading and trailing whitespace?

- A. `split()`
- B. `strip()`
- C. `replace()`

**Correct answer: B – `strip()`**

### Q4. What does `find()` return when text is not found?

- A. 0
- B. None
- C. -1

**Correct answer: C – -1**

### Q5. Which method combines a list of strings?

- A. `join()`
- B. `split()`
- C. `count()`

**Correct answer: A – `join()`**

### Q6. Are Python strings mutable?

- A. Yes
- B. No
- C. Only numbers

**Correct answer: B – No**

---

# Part 16 – Day 4 Homework Assignments

Complete these five practical programs.

### Exercise 1: Convert Server Name to Uppercase

```python
server_name = "web01"

print(server_name.upper())
```

Expected output:

```text
WEB01
```

### Exercise 2: Extract Server Name

```python
server = "Web01-App01-DB01"

servers = server.split("-")

print(servers)
```

Expected output:

```text
['Web01', 'App01', 'DB01']
```

### Exercise 3: Reverse a String

```python
text = "DevOps"

print(text[::-1])
```

Expected output:

```text
spOveD
```

### Exercise 4: Check Error Messages

```python
log = "ERROR: Application deployment failed"

if "error" in log.lower():
    print("Application error detected")
else:
    print("No error found")
```

Expected output:

```text
Application error detected
```

### Exercise 5: Format Server Information

```python
server_name = "Web01"
ip_address = "192.168.1.10"
status = "Running"

print(f"Server: {server_name}")
print(f"IP Address: {ip_address}")
print(f"Status: {status}")
```

---

# Part 17 – Ubuntu Practical Lab

Create your Day 4 working directory:

```bash
mkdir -p ~/python-devops/day4
cd ~/python-devops/day4
```

Create the Python file:

```bash
nano strings.py
```

Add your Python programs, save the file, and execute:

```bash
python3 strings.py
```

Check Python version:

```bash
python3 --version
```

## Real-Time DevOps Practice: Search Errors in Log Files

Create a sample log file:

```bash
nano application.log
```

Add:

```text
INFO: Application started
ERROR: Database connection failed
INFO: Health check completed
WARNING: High memory usage
ERROR: Deployment failed
```

Create a Python script:

```bash
nano log_check.py
```

Add:

```python
with open("application.log", "r") as file:
    for line in file:
        if "error" in line.lower() or "failed" in line.lower():
            print(line.strip())
```

Execute:

```bash
python3 log_check.py
```

Expected output:

```text
ERROR: Database connection failed
ERROR: Deployment failed
```

---

# Part 18 – Day 4 Completion Checklist

## Your Learning Progress

**Target: 10/10**

- [ ] Understand strings and string creation.
- [ ] Practise positive indexing.
- [ ] Practise negative indexing.
- [ ] Practise slicing and reversing strings.
- [ ] Understand string concatenation.
- [ ] Practise f-strings.
- [ ] Understand `upper()`, `lower()` and `strip()`.
- [ ] Practise `split()`, `join()`, `find()` and `index()`.
- [ ] Complete all five homework programs.
- [ ] Complete the Ubuntu log monitoring exercise.

## Day 4 Final Learning Outcome

After completing Day 4, you should be able to:

1. Work with Python strings.
2. Extract server names and configuration details.
3. Format server information using f-strings.
4. Search application logs for errors.
5. Automate basic log analysis using Python.

**Next Lesson: Day 5 – Python Lists and Tuples with Real-Time DevOps Examples.**
