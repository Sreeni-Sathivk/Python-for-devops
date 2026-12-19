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

Explanation: Floor division
