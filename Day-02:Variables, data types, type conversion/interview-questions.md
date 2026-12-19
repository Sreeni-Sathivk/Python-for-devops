# Python for DevOps Engineers – Day 2 of 30

# Day 2 Interview Preparation

## 21. Important Interview Questions and Answers

**Q1. What is a variable in Python?**

A variable is a name that refers to a value stored in a Python program.

**Q2. What are data types?**

Data types define the kind of values stored in variables.

**Q3. What is the difference between int and float?**

- `int`: Whole numbers, such as 10 and 100.
- `float`: Decimal numbers, such as 10.5 and 100.75.

**Q4. What is a string?**

A string is a sequence of characters enclosed in single or double quotes.

**Q5. What is a Boolean data type?**

It represents either `True` or `False`.

**Q6. What is the difference between a list and tuple?**

A list is mutable, meaning it can be modified. A tuple is immutable, meaning its elements cannot be reassigned after creation.

**Q7. What is a dictionary?**

A dictionary stores information in key-value pairs.

**Q8. What is a set?**

A set stores unique elements and does not support indexing.

**Q9. What is the purpose of type()?**

It identifies the data type of a variable.

**Q10. What is type conversion?**

Changing one data type into another, such as converting a string into an integer.

**Q11. Can a Python variable change its data type?**

Yes. Python is dynamically typed.

Example:

```python
value = 100
print(type(value))

value = "Python"
print(type(value))
```

Output:

```text
<class 'int'>
<class 'str'>
```

**Q12. What is the difference between `=` and `==`?**

- `=` assigns a value.
- `==` compares two values for equality.

We will practise `==` on Day 3.

---

# Part 6 – Day 2 Assignments

Try these exercises independently.

## Exercise 1: Employee Information

Create a Python program containing:

- Employee name.
- Employee ID.
- Experience.
- Salary.
- Job role.
- Active employee status.

Print all details and their data types.

## Exercise 2: Server Information

Create variables for three servers:

```text
Web01
App01
DB01
```

Store the following information:

- Server name.
- IP address.
- CPU usage.
- Memory usage.
- Server status.

## Exercise 3: AWS Information

Create variables for:

```text
AWS Region = ap-south-1
EC2 Instances = 5
Storage = 100.5
Environment = Production
Monitoring Enabled = True
```

Print all values and their types.

## Exercise 4: Type Conversion

Write a program:

```python
cpu_usage = "85"
memory_usage = "70"
disk_usage = "90"
```

Convert all three values into integers.

Print their values and data types.

## Exercise 5: Identify Data Types

What is the data type of each value?

```python
a = "DevOps"
b = 100
c = 75.5
d = True
e = [1, 2, 3]
f = (10, 20, 30)
g = {"AWS", "Azure"}
h = {"name": "Web01"}
i = None
```

---

# Part 7 – Day 2 Practice Quiz

**Day 2 Assessment – 7 Questions**

### Q1. Which data type stores text?

- A. `int`
- B. `str`
- C. `float`
- D. `bool`

### Q2. Which data type stores decimal values?

- A. `int`
- B. `list`
- C. `float`
- D. `tuple`

### Q3. Which collection allows modification?

- A. `tuple`
- B. `list`
- C. `None`
- D. `str`

### Q4. Which data type stores key-value pairs?

- A. `set`
- B. `tuple`
- C. `dict`
- D. `int`

### Q5. What does `type(100)` return?

- A. `str`
- B. `float`
- C. `int`
- D. `bool`

### Q6. Which function converts a string containing digits into an integer?

- A. `str()`
- B. `int()`
- C. `float()`
- D. `type()`

### Q7. What does None represent?

- A. Zero
- B. False
- C. Absence of a value
- D. Empty string

---

# Part 8 – Day 2 Completion Checklist

## Your Learning Progress

**Target: 10/10**

- [ ] Understand variables and assignment.
- [ ] Understand variable naming rules.
- [ ] Learn `str`, `int`, `float` and `bool`.
- [ ] Learn `list`, `tuple` and `set`.
- [ ] Learn dictionary and None.
- [ ] Understand `type()`.
- [ ] Practise type conversion.
- [ ] Complete Ubuntu practical.
- [ ] Complete interview questions.
- [ ] Complete the practice quiz.

---

## Day 2 Final Learning Outcome

After completing Day 2, you should be able to:

1. Create Python variables.
2. Work with different Python data types.
3. Store server and AWS configuration details.
4. Convert data types.
5. Write basic Python scripts for DevOps automation.
6. Explain Python variables and data types in interviews.
