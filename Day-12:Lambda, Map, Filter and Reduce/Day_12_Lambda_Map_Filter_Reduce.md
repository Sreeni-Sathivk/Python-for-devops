# Python for DevOps Engineers – Day 12 of 30

**Topic:** Lambda Functions, `map()`, `filter()` and `reduce()`  
**Environment:** Ubuntu 24.04  
**Level:** Beginner  
**Workspace:** `~/python-devops/day12`

## Day 12 learning objectives

By the end of today's lesson, you will understand:

1. What lambda functions are and why they are useful.
2. The difference between normal functions and lambda functions.
3. How to use `map()` to transform data.
4. How to use `filter()` to filter data.
5. How to use `reduce()` to combine values.
6. How to use these functions with lists and dictionaries.
7. How to build a small DevOps server resource analysis project.

## 1. What is a lambda function?

A lambda function is a small anonymous function in Python.

- Anonymous means it does not need a normal function name.
- It can accept multiple arguments.
- It contains only one expression.
- It automatically returns the expression's result.

### Normal function

```python
def square(number):
    return number * number

result = square(5)
print(result)
```

Output:

```text
25
```

### Equivalent lambda function

```python
square = lambda number: number * number

result = square(5)
print(result)
```

Output:

```text
25
```

Both programs produce the same result.

### Lambda syntax

```python
lambda arguments: expression
```

Example:

```python
add = lambda a, b: a + b
print(add(10, 20))
```

Output:

```text
30
```

Explanation:

| Part | Meaning |
|---|---|
| `lambda` | Keyword |
| `a, b` | Arguments |
| `:` | Separates arguments and expression |
| `a + b` | Expression returned automatically |

### 1.1 Lambda with multiple arguments

```python
multiply = lambda a, b: a * b

print(multiply(10, 5))
print(multiply(20, 3))
```

Output:

```text
50
60
```

### 1.2 Lambda with a conditional expression

```python
check_cpu = lambda cpu: "HIGH" if cpu > 80 else "NORMAL"

print(check_cpu(90))
print(check_cpu(50))
```

Output:

```text
HIGH
NORMAL
```

This is useful for simple threshold checks.

### 1.3 Lambda vs. normal function

| Normal function | Lambda function |
|---|---|
| Uses `def` | Uses `lambda` |
| Can contain multiple statements | One expression only |
| Has a function name | Often assigned to a variable or used inline |
| Better for complex logic | Better for short operations |
| Uses explicit `return` | Returns the expression automatically |

**Important:** Do not use lambda for complicated logic. A normal `def` function is easier to read and maintain.

## 2. What is `map()`?

The `map()` function applies another function to every item in an iterable, such as a list or tuple.

### Syntax

```python
map(function, iterable)
```

It returns a map iterator. You can convert it to a list using `list()`.

### Example 1 – Double every number

```python
numbers = [10, 20, 30, 40, 50]

result = map(lambda x: x * 2, numbers)

print(list(result))
```

Output:

```text
[20, 40, 60, 80, 100]
```

Line-by-line explanation:

1. `numbers` stores five numbers.
2. `lambda x: x * 2` doubles one number.
3. `map()` applies the lambda to every number.
4. `list()` displays all transformed values.

### Example 2 – Convert server names to uppercase

```python
servers = ["web01", "web02", "app01", "db01"]

result = map(lambda server: server.upper(), servers)

print(list(result))
```

Output:

```text
['WEB01', 'WEB02', 'APP01', 'DB01']
```

### Example 3 – Add 10% to server storage values

```python
storage = [100, 200, 300, 400]

updated_storage = map(lambda size: size * 1.10, storage)

print(list(updated_storage))
```

Output (floating-point representation may vary):

```text
[110.00000000000001, 220.00000000000003, 330.0, 440.00000000000006]
```

For cleaner display, use rounding:

```python
storage = [100, 200, 300, 400]

updated_storage = map(lambda size: round(size * 1.10, 2), storage)

print(list(updated_storage))
```

Output:

```text
[110.0, 220.0, 330.0, 440.0]
```

**DevOps use cases for `map()`:**

- Convert server names to uppercase.
- Convert disk usage values.
- Transform configuration values.
- Format deployment information.
- Process lists of server metrics.

## 3. What is `filter()`?

The `filter()` function selects items from an iterable based on a condition. It keeps only the items for which the function returns `True`.

### Syntax

```python
filter(function, iterable)
```

### Example 1 – Filter numbers greater than 50

```python
numbers = [10, 25, 50, 75, 100, 125]

result = filter(lambda x: x > 50, numbers)

print(list(result))
```

Output:

```text
[75, 100, 125]
```

Explanation:

- `lambda x: x > 50` checks each number.
- Numbers greater than 50 return `True`.
- `filter()` keeps only those numbers.

### Example 2 – Find production servers

```python
servers = [
    "web01",
    "prod-web01",
    "app01",
    "prod-db01",
    "test-server"
]

production_servers = filter(
    lambda server: server.startswith("prod"),
    servers
)

print(list(production_servers))
```

Output:

```text
['prod-web01', 'prod-db01']
```

### Example 3 – Filter high CPU servers

```python
cpu_usage = [25, 45, 65, 85, 95, 30]

high_cpu = filter(lambda cpu: cpu > 80, cpu_usage)

print(list(high_cpu))
```

Output:

```text
[85, 95]
```

### Example 4 – Filter healthy servers

```python
servers = [
    {"name": "web01", "status": "running"},
    {"name": "web02", "status": "stopped"},
    {"name": "app01", "status": "running"},
    {"name": "db01", "status": "stopped"}
]

healthy_servers = filter(
    lambda server: server["status"] == "running",
    servers
)

for server in healthy_servers:
    print(server["name"])
```

Output:

```text
web01
app01
```

### `map()` vs. `filter()`

| `map()` | `filter()` |
|---|---|
| Transforms every item | Selects matching items |
| Returns transformed values | Returns original matching items |
| Applies a function to every item | Uses a condition |
| Example: double CPU values | Example: find CPU above 80% |

## 4. What is `reduce()`?

The `reduce()` function repeatedly combines items from an iterable to produce a single result.

It is available in the `functools` module, so you must import it.

### Syntax

```python
from functools import reduce

reduce(function, iterable)
```

### Example 1 – Add all numbers

```python
from functools import reduce

numbers = [10, 20, 30, 40, 50]

total = reduce(lambda a, b: a + b, numbers)

print(total)
```

Output:

```text
150
```

### How does reduce work?

Step-by-step calculation:

```text
10 + 20 = 30
30 + 30 = 60
60 + 40 = 100
100 + 50 = 150
```

Final result: `150`

Explanation:

- The first value becomes the initial accumulator.
- The second value is combined with it.
- The result is used in the next operation.
- This continues until all values are processed.

### Example 2 – Find total disk usage

```python
from functools import reduce

disk_usage = [40, 60, 75, 90]

total = reduce(lambda a, b: a + b, disk_usage)

print("Total disk usage:", total, "GB")
```

Output:

```text
Total disk usage: 265 GB
```

### Example 3 – Find maximum CPU value using reduce

```python
from functools import reduce

cpu_usage = [35, 80, 45, 95, 60]

maximum = reduce(
    lambda a, b: a if a > b else b,
    cpu_usage
)

print("Maximum CPU:", maximum)
```

Output:

```text
Maximum CPU: 95
```

### Example 4 – Use reduce with an initial value

```python
from functools import reduce

numbers = [10, 20, 30]

total = reduce(lambda a, b: a + b, numbers, 100)

print(total)
```

Output:

```text
160
```

Here, `100` is the initial accumulator value.

**Important:** For simple addition, Python's built-in `sum()` is usually clearer than `reduce()`.

```python
numbers = [10, 20, 30]

print(sum(numbers))
```

Use `reduce()` when you need a custom repeated combination operation.

## 5. Difference between `map()`, `filter()` and `reduce()`

| Function | Purpose | Example result |
|---|---|---|
| `map()` | Transform each item | `[20, 40, 60]` |
| `filter()` | Select matching items | `[60, 80]` |
| `reduce()` | Combine items into one result | `200` |

Remember this simple rule:

- **Map:** Change the data.
- **Filter:** Select the data.
- **Reduce:** Combine the data.

## 6. Combining lambda, map and filter

Let's combine the concepts.

### Example – Find high CPU values and increase them by 10%

```python
cpu_usage = [25, 45, 65, 85, 95, 30]

high_cpu = filter(
    lambda cpu: cpu > 60,
    cpu_usage
)

updated_cpu = map(
    lambda cpu: cpu + 10,
    high_cpu
)

print(list(updated_cpu))
```

Output:

```text
[75, 95, 105]
```

Explanation:

1. Original CPU values are stored in a list.
2. `filter()` selects values greater than 60.
3. `map()` adds 10 to each selected value.
4. `list()` displays the result.

**Note:** The value `105` is just the result of this mathematical exercise; it is not a valid percentage CPU reading.

## 7. Ubuntu 24.04 practical exercises

Let's create your Day 12 workspace.

### Step 1 – Create directory

```bash
mkdir -p ~/python-devops/day12
cd ~/python-devops/day12
```

Check:

```bash
pwd
```

### Step 2 – Check Python

```bash
python3 --version
```

### Step 3 – Lambda practical

Create a file:

```bash
nano lambda_example.py
```

Add:

```python
square = lambda x: x * x
add = lambda a, b: a + b
check_cpu = lambda cpu: "HIGH" if cpu > 80 else "NORMAL"

print("Square:", square(5))
print("Addition:", add(10, 20))
print("CPU Status:", check_cpu(90))
```

Run:

```bash
python3 lambda_example.py
```

Expected output:

```text
Square: 25
Addition: 30
CPU Status: HIGH
```

### Step 4 – Map practical

Create:

```bash
nano map_example.py
```

Add:

```python
servers = ["web01", "web02", "app01", "db01"]

server_names = map(lambda server: server.upper(), servers)

print(list(server_names))
```

Run:

```bash
python3 map_example.py
```

Expected output:

```text
['WEB01', 'WEB02', 'APP01', 'DB01']
```

### Step 5 – Filter practical

Create:

```bash
nano filter_example.py
```

Add:

```python
disk_usage = [30, 45, 65, 85, 95, 50]

critical_disks = filter(
    lambda disk: disk > 80,
    disk_usage
)

print("Critical disk usage:", list(critical_disks))
```

Run:

```bash
python3 filter_example.py
```

Expected output:

```text
Critical disk usage: [85, 95]
```

### Step 6 – Reduce practical

Create:

```bash
nano reduce_example.py
```

Add:

```python
from functools import reduce

storage = [100, 200, 300, 400]

total_storage = reduce(
    lambda a, b: a + b,
    storage
)

print("Total storage:", total_storage, "GB")
```

Run:

```bash
python3 reduce_example.py
```

Expected output:

```text
Total storage: 1000 GB
```

## 8. Real-time DevOps mini project – Server resource analysis

**Project objective:** Analyze multiple server CPU readings, identify high CPU servers, convert CPU values and calculate total resource usage.

### Step 1 – Create project file

```bash
nano server_resource_analysis.py
```

### Step 2 – Add the code

```python
from functools import reduce

servers = [
    {"name": "web01", "cpu": 45, "memory": 60},
    {"name": "web02", "cpu": 85, "memory": 75},
    {"name": "app01", "cpu": 65, "memory": 80},
    {"name": "db01", "cpu": 95, "memory": 90},
    {"name": "test01", "cpu": 30, "memory": 40}
]


# Function 1: Display all servers
def display_servers():
    print("\nALL SERVERS")
    for server in servers:
        print(server)


# Function 2: Filter high CPU servers
def high_cpu_servers():
    return list(
        filter(
            lambda server: server["cpu"] > 80,
            servers
        )
    )


# Function 3: Convert server names to uppercase
def uppercase_server_names():
    return list(
        map(
            lambda server: server["name"].upper(),
            servers
        )
    )


# Function 4: Calculate total CPU value
def total_cpu():
    cpu_values = map(lambda server: server["cpu"], servers)
    return reduce(lambda a, b: a + b, cpu_values)


# Function 5: Display high CPU servers
def display_high_cpu():
    print("\nHIGH CPU SERVERS")
    for server in high_cpu_servers():
        print(f'{server["name"]} - CPU: {server["cpu"]} %')


# Main program
if __name__ == "__main__":
    display_servers()

    print("\nUPPERCASE SERVER NAMES")
    print(uppercase_server_names())

    display_high_cpu()

    print("\nTOTAL CPU VALUE")
    print(total_cpu())
```

### Step 3 – Run project

```bash
python3 server_resource_analysis.py
```

Expected key output:

```text
UPPERCASE SERVER NAMES
['WEB01', 'WEB02', 'APP01', 'DB01', 'TEST01']

HIGH CPU SERVERS
web02 - CPU: 85 %
db01 - CPU: 95 %

TOTAL CPU VALUE
320
```

### Step 4 – Understand the project

| Function | Python concept |
|---|---|
| `display_servers()` | Function and loop |
| `high_cpu_servers()` | `filter()` and lambda |
| `uppercase_server_names()` | `map()` and lambda |
| `total_cpu()` | `map()` and `reduce()` |
| `display_high_cpu()` | Functions and loops |

**Real-world note:** These CPU and memory values are sample data, not readings from actual Linux servers. We will learn to collect live system metrics in a later lesson.

## 9. More DevOps practical examples

### Example 1 – Filter production servers

```python
servers = [
    {"name": "web01", "env": "production"},
    {"name": "test01", "env": "testing"},
    {"name": "db01", "env": "production"},
    {"name": "dev01", "env": "development"}
]

production = list(
    filter(lambda server: server["env"] == "production", servers)
)

for server in production:
    print(server["name"])
```

Output:

```text
web01
db01
```

### Example 2 – Calculate average CPU

```python
from functools import reduce

cpu = [40, 50, 60, 70, 80]

total = reduce(lambda a, b: a + b, cpu)
average = total / len(cpu)

print("Average CPU:", average)
```

Output:

```text
Average CPU: 60.0
```

### Example 3 – Filter servers with high memory

```python
servers = [
    {"name": "web01", "memory": 40},
    {"name": "web02", "memory": 85},
    {"name": "app01", "memory": 70},
    {"name": "db01", "memory": 95}
]

high_memory = list(
    filter(lambda server: server["memory"] > 80, servers)
)

for server in high_memory:
    print(server["name"], server["memory"])
```

Output:

```text
web02 85
db01 95
```

## 10. Common mistakes and troubleshooting

### Mistake 1 – Forgetting `list()`

```python
numbers = [10, 20, 30]

result = map(lambda x: x * 2, numbers)

print(result)
```

You will see a map iterator representation rather than the transformed values.

Correction:

```python
print(list(result))
```

### Mistake 2 – Forgetting the reduce import

Incorrect:

```python
result = reduce(lambda a, b: a + b, [1, 2, 3])
```

Error:

```text
NameError: name 'reduce' is not defined
```

Correction:

```python
from functools import reduce
```

### Mistake 3 – Using `=` instead of `==` in a condition

Incorrect:

```python
filter(lambda x: x = 80, numbers)
```

Correct:

```python
filter(lambda x: x == 80, numbers)
```

### Mistake 4 – Trying to write multiple statements in a lambda

Lambda supports a single expression, not a normal multi-statement function body.

Use `def` when the logic requires multiple steps.

### Mistake 5 – Reusing an exhausted iterator

```python
numbers = [10, 20, 30]

result = map(lambda x: x * 2, numbers)

print(list(result))
print(list(result))
```

Output:

```text
[20, 40, 60]
[]
```

Map and filter return iterators that are consumed when iterated. Create a new iterator or store the result as a list if you need to reuse it.

## 11. Day 12 exercises

Try these without looking at the solutions first.

1. Write a lambda function to find the cube of a number.
2. Use lambda to find the largest of two numbers.
3. Use `map()` to convert these server names to uppercase: `["web01", "app01", "db01"]`.
4. Use `map()` to add 5 to each CPU value in `[30, 50, 70, 90]`.
5. Use `filter()` to select numbers greater than 50 from `[10, 40, 60, 80, 100]`.
6. Use `filter()` to select production servers from a list of dictionaries.
7. Use `reduce()` to calculate the sum of `[100, 200, 300, 400]`.
8. Use `reduce()` to find the maximum number in `[20, 80, 45, 95, 60]`.
9. Calculate the average CPU usage of five servers.
10. Build a server report that displays only servers with CPU usage above 80%.

## 12. Exercise solutions

### Solution 1 – Cube

```python
cube = lambda x: x ** 3

print(cube(5))
```

Output: `125`

### Solution 2 – Largest number

```python
largest = lambda a, b: a if a > b else b

print(largest(20, 50))
```

Output: `50`

### Solution 3 – Uppercase server names

```python
servers = ["web01", "app01", "db01"]

result = list(map(lambda x: x.upper(), servers))

print(result)
```

### Solution 4 – Add 5 to CPU

```python
cpu = [30, 50, 70, 90]

result = list(map(lambda x: x + 5, cpu))

print(result)
```

Output: `[35, 55, 75, 95]`

### Solution 5 – Filter numbers

```python
numbers = [10, 40, 60, 80, 100]

result = list(filter(lambda x: x > 50, numbers))

print(result)
```

Output: `[60, 80, 100]`

### Solution 6 – Production servers

```python
servers = [
    {"name": "web01", "env": "production"},
    {"name": "test01", "env": "testing"},
    {"name": "db01", "env": "production"}
]

result = list(
    filter(lambda server: server["env"] == "production", servers)
)

print(result)
```

### Solution 7 – Total storage

```python
from functools import reduce

storage = [100, 200, 300, 400]

total = reduce(lambda a, b: a + b, storage)

print(total)
```

Output: `1000`

### Solution 8 – Maximum number

```python
from functools import reduce

numbers = [20, 80, 45, 95, 60]

maximum = reduce(
    lambda a, b: a if a > b else b,
    numbers
)

print(maximum)
```

Output: `95`

### Solution 9 – Average CPU

```python
cpu = [40, 50, 60, 70, 80]

average = sum(cpu) / len(cpu)

print(average)
```

Output: `60.0`

### Solution 10 – High CPU report

```python
servers = [
    {"name": "web01", "cpu": 45},
    {"name": "web02", "cpu": 85},
    {"name": "app01", "cpu": 65},
    {"name": "db01", "cpu": 95}
]

high_cpu = filter(lambda server: server["cpu"] > 80, servers)

for server in high_cpu:
    print(server["name"], server["cpu"])
```

Output:

```text
web02 85
db01 95
```

## 13. Important Python interview questions

1. **What is a lambda function?**  
   An anonymous function that contains one expression.

2. **What is the syntax of lambda?**  
   `lambda arguments: expression`

3. **What is `map()`?**  
   It applies a function to every item in an iterable.

4. **What is `filter()`?**  
   It selects items that satisfy a condition.

5. **What is `reduce()`?**  
   It repeatedly combines items into one result.

6. **Which module provides reduce?**  
   `functools`.

7. **Does map return a list directly in Python 3?**  
   No. It returns an iterator.

8. **Does filter return a list directly?**  
   No. It returns an iterator.

9. **Can lambda accept multiple arguments?**  
   Yes.

10. **Can lambda contain multiple statements?**  
    No, it contains a single expression.

11. **What is the difference between map and filter?**  
    Map transforms values; filter selects values.

12. **What is the difference between filter and reduce?**  
    Filter returns matching items; reduce combines items into one result.

13. **How do you convert a map iterator into a list?**  
    `list(map_object)`

14. **Can map work with multiple iterables?**  
    Yes, the function must accept corresponding arguments from each iterable.

15. **What are practical DevOps applications of these functions?**  
    Processing server inventories, filtering resource alerts, transforming configurations and aggregating monitoring metrics.

## 14. Interactive Day 12 quiz

Test your understanding. Select one answer for each question.

### 1. Which keyword creates a lambda function?

- A. `def`
- B. `lambda`
- C. `function`
- D. `map`

### 2. What does `map()` do?

- A. Deletes values
- B. Transforms every item
- C. Stops a loop
- D. Combines all items

### 3. Which function selects items based on a condition?

- A. `map()`
- B. `reduce()`
- C. `filter()`
- D. `print()`

### 4. Where do we import `reduce()` from?

- A. `os`
- B. `sys`
- C. `functools`
- D. `math`

### 5. What is the output of the following code?

```python
list(map(lambda x: x * 2, [2, 4, 6]))
```

- A. `[2, 4, 6]`
- B. `[4, 8, 12]`
- C. `[8, 16, 24]`
- D. `12`

## 15. Day 12 completion checklist

Track your course progress:

- [ ] I understand lambda functions.
- [ ] I can write lambda with one argument.
- [ ] I can write lambda with multiple arguments.
- [ ] I understand `map()`.
- [ ] I understand `filter()`.
- [ ] I understand `reduce()`.
- [ ] I can import reduce from `functools`.
- [ ] I can combine map and filter.
- [ ] I completed the Ubuntu practicals.
- [ ] I completed the server resource analysis project.

---

**End of Day 12 – Python for DevOps Engineers**
