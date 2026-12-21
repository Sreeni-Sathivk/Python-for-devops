# Python for DevOps Engineers – Day 20 of 30

**Topic: Regular Expressions (Regex) – Python `re` Module**

Day 20

Beginner level

**Environment:** Ubuntu 24.04\
**Workspace:** `~/python-devops/day20`

## 1. Learning objectives

Today, you will learn:

1. What regular expressions are and why DevOps engineers use them.
2. Regex patterns and special characters.
3. Python's `re` module.
4. `re.search()`, `re.match()` and `re.findall()`.
5. `re.sub()` and `re.split()`.
6. How to extract IP addresses from log files.
7. How to identify ERROR and WARNING messages.
8. How to build a practical DevOps log analyzer.

## 2. What is a regular expression?

A **regular expression (Regex)** is a pattern used to search, match, extract, split or replace text.

For example, imagine an application log:

```text
2026-12-21 10:30:15 INFO Application started
2026-12-21 10:31:20 ERROR Database connection failed
2026-12-21 10:32:45 WARNING CPU usage is high
2026-12-21 10:33:10 ERROR Server connection timeout
```

As a DevOps engineer, you may want to:

- Find all ERROR messages.
- Extract IP addresses.
- Find timestamps.
- Identify failed login attempts.
- Extract HTTP status codes.
- Find application names.
- Remove unwanted text from logs.

You can do these tasks using regular expressions.

### Simple example

```python
import re
text = "Python is useful for DevOps"
result = re.search("Python", text)
print(result)
```

Expected output will show a match object because the word `Python` exists in the text.

If the text does not contain the word, `re.search()` returns `None`.

## 3. Create your Ubuntu workspace

```bash
mkdir -p ~/python-devops/day20
cd ~/python-devops/day20
pwd
```

Create your first Python file:

```bash
nano regex_basic.py
```

Enter:

```python
import re
text = "DevOps Engineer"
result = re.search("DevOps", text)
if result:
    print("Pattern found")
else:
    print("Pattern not found")
```

Run:

```bash
python3 regex_basic.py
```

Output:

```text
Pattern found
```

## 4. Import the `re` module

The `re` module is included in Python's standard library.

You do not need to install it using pip.

```python
import re
```

The most important functions are:

| Function         | Purpose                                    |
| ---------------- | ------------------------------------------ |
| `re.search()`    | Finds the first match anywhere in a string |
| `re.match()`     | Checks for a match at the beginning        |
| `re.fullmatch()` | Checks whether the entire string matches   |
| `re.findall()`   | Returns all non-overlapping matches        |
| `re.finditer()`  | Returns an iterator of match objects       |
| `re.sub()`       | Replaces matching text                     |
| `re.split()`     | Splits text using a pattern                |
| `re.compile()`   | Compiles a reusable regex pattern          |

## 5. Important regex special characters

Learn these characters carefully. They are used frequently in DevOps log analysis.

| Character | Meaning                                 | Example     |
| --------- | --------------------------------------- | ----------- |
| `.`       | Any character except newline by default | `a.c`       |
| `^`       | Beginning of string/line                | `^ERROR`    |
| `$`       | End of string/line                      | `failed$`   |
| `*`       | Zero or more repetitions                | `ab*`       |
| `+`       | One or more repetitions                 | `ab+`       |
| `?`       | Zero or one repetition                  | `colou?r`   |
| `{n}`     | Exactly n repetitions                   | `\d{4}`     |
| `{n,m}`   | Between n and m repetitions             | `\d{2,4}`   |
| `[]`      | Character set                           | `[abc]`     |
| `()`      | Capturing group                         | `(ERROR)`   |
| `\d`      | Digit                                   | `\d+`       |
| `\D`      | Non-digit                               | `\D+`       |
| `\w`      | Word character                          | `\w+`       |
| `\W`      | Non-word character                      | `\W`        |
| `\s`      | Whitespace                              | `\s+`       |
| `\S`      | Non-whitespace                          | `\S+`       |
| `\b`      | Word boundary                           | `\bERROR\b` |

### 5.1 Digit pattern – **`\d`

```python
import re
text = "Server ID is 12345"
result = re.findall(r"\d", text)
print(result)
```

Output:

```text
['1', '2', '3', '4', '5']
```

To find the complete number:

```python
import re
text = "Server ID is 12345"
result = re.findall(r"\d+", text)
print(result)
```

Output:

```text
['12345']
```

**Difference:**

- `\d` matches one digit.
- `\d+` matches one or more consecutive digits.

### 5.2 Word pattern – **`\w`

```python
import re
text = "DevOps Engineer 2026"
result = re.findall(r"\w+", text)
print(result)
```

Output:

```text
['DevOps', 'Engineer', '2026']
```

### 5.3 Whitespace pattern – **`\s`

```python
import re
text = "Python DevOps Engineer"
result = re.findall(r"\s", text)
print(result)
```

Output:

```text
[' ', ' ']
```

### 5.4 Find text at the beginning – **`^`

```python
import re
text = "ERROR: Database connection failed"
result = re.search(r"^ERROR", text)
if result:
    print("Log starts with ERROR")
```

### 5.5 Find text at the end – **`$`

```python
import re
text = "Database connection failed"
result = re.search(r"failed$", text)
if result:
    print("Log ends with failed")
```

### 5.6 Match a fixed number of digits

```python
import re
text = "Deployment ID: 1234"
result = re.findall(r"\d{4}", text)
print(result)
```

Output:

```text
['1234']
```

`{4}` means exactly four repetitions.

**Important:** Use raw strings such as `r"\d+"` for regex patterns. This avoids many problems with Python string backslash escaping.

## 6. **`re.search()`** – Search anywhere in a string

`re.search()` searches the entire string and returns the first match.

Syntax:

```python
re.search(pattern, string)
```

Example:

```python
import re
log = "2026-12-21
ERROR Database connection failed"
result = re.search(r"ERROR", log)
if result:
    print("Error found:", result.group())
    print("Start position:", result.start())
    print("End position:", result.end())
else:
    print("No error found")
```

Output:

```text
Error found: ERROR
Start position: 11
End position: 16
```

Important match-object methods:

| Method    | Purpose                         |
| --------- | ------------------------------- |
| `group()` | Returns matched text            |
| `start()` | Returns starting position       |
| `end()`   | Returns ending position         |
| `span()`  | Returns start and end positions |

## 7. **`re.match()`** – Match at the beginning

`re.match()` checks only the beginning of the string.

Example:

```python
import re
text = "ERROR: Application failed"
result = re.match(r"ERROR", text)
if result:
    print("Matched:", result.group())
else:
    print("Not matched")
```

Output:

```text
Matched: ERROR
```

Now try:

```python
import re
text = "Application ERROR occurred"
result = re.match(r"ERROR", text)
print(result)
```

Output:

```text
None
```

Why? Because `ERROR` is not at the beginning.

### Difference between **`search()`** and **`match()`

```python
import re
text = "Application ERROR occurred"
print(re.search(r"ERROR", text))
print(re.match(r"ERROR", text))
```

- `search()` looks anywhere.
- `match()` checks only at the beginning.

## 8. **`re.fullmatch()`** – Match the entire string

Use `fullmatch()` when the complete input must follow a pattern.

Example: Check whether a string contains exactly five digits.

```python
import re
server_id = "12345"
if re.fullmatch(r"\d{5}", server_id):
    print("Valid server ID")
else:
    print("Invalid server ID")
```

Try:

```python
server_id = "12345ABC"
```

It will be invalid because the entire string does not contain exactly five digits.

## 9. **`re.findall()`** – Find all matches

`re.findall()` returns a list containing all non-overlapping matches.

Example:

```python
import re
log = """
INFO Application started
ERROR Database connection failed
WARNING CPU usage high
ERROR Server timeout"""
errors = re.findall(r"ERROR", log)
print(errors)
print("Total errors:", len(errors))
```

Output:

```text
['ERROR', 'ERROR']
Total errors: 2
```

### Extract all numbers from a log

```python
import re
log = "CPU 85%, Memory 70%, Disk 90%"
numbers = re.findall(r"\d+", log)
print(numbers)
```

Output:

```text
['85', '70', '90']
```

### Extract all ERROR messages

```python
import re
log = """
INFO Application started
ERROR Database connection failed
WARNING CPU usage high
ERROR Server timeout"""
errors = re.findall(r"ERROR.*", log)
for error in errors:
    print(error)
```

Output:

```python
ERROR Database connection failed
ERROR Server timeout
```

`.*` means zero or more characters after `ERROR`, except newline by default.

## 10. **`re.sub()`** – Replace matching text

`re.sub()` replaces matching patterns with another value.

Syntax:

```python
re.sub(pattern, replacement, string)
```

Example:

```python
import re
text = "Server IP is 192.168.1.10"
result = re.sub(r"\d", "*", text)
print(result)
```

Output:

```python
Server IP is ***.***.*.*.**
```

### Replace ERROR with CRITICAL

```python
import re
log = "ERROR Database connection failed"
result = re.sub(r"ERROR", "CRITICAL", log)
print(result)
```

Output:

```text
CRITICAL Database connection failed
```

### Remove special characters

```python
import re
text = "DevOps@Engineer#2026!"
result = re.sub(r"[^a-zA-Z0-9 ]", "", text)
print(result)
```

Output:

```text
DevOpsEngineer2026
```

Explanation:

- `a-z` matches lowercase letters.
- `A-Z` matches uppercase letters.
- `0-9` matches digits.
- A space is allowed.
- `^` inside the character set means NOT.
- `[^...]` therefore matches characters outside the allowed set.

## 11. **`re.split()`** – Split text using a pattern

`re.split()` divides a string wherever the pattern matches.

Example:

```python
import re
text = "Linux,Python;Docker Kubernetes"
result = re.split(r"[,; ]+", text)
print(result)
```

Output:

```text
['Linux', 'Python', 'Docker', 'Kubernetes']
```

Explanation:

- `,` matches a comma.
- `;` matches a semicolon.
- A space matches a space.
- `+` means one or more consecutive separators.

### Split log messages

```python
import re
log = "ERROR: Database connection failed"
parts = re.split(r":\s*", log, maxsplit=1)
print(parts)
```

Output:

```text
['ERROR', 'Database connection failed']
```

## 12. Regex groups – Extract specific information

Groups allow you to extract individual sections from matching text.

Example:

```python
import re
log = "Server web01 CPU usage 85%"
pattern = r"Server (\w+) CPU usage (\d+)%"
result = re.search(pattern, log)
if result:
    print("Server:", result.group(1))
    print("CPU usage:", result.group(2))
```

Output:

```python
Server: web01
CPU usage: 85
```

Explanation:

- `(\w+)` captures the server name.
- `(\d+)` captures the CPU percentage.
- `group(1)` returns the first captured group.
- `group(2)` returns the second captured group.
- `group(0)` returns the entire match.

### Named groups

Named groups make complex patterns easier to understand.

```python
import re
log = "Server web01 CPU usage 85%"
pattern = (
    r"Server (?P<server>\w+) "
    r"CPU usage (?P<cpu>\d+)%"
)
result = re.search(pattern, log)
if result:
    print("Server:", result.group("server"))
    print("CPU:", result.group("cpu"))
    print("All values:", result.groupdict())
```

Output:

```python
Server: web01
CPU: 85
All values: {'server': 'web01', 'cpu': '85'}
```

## 13. Extract IP addresses from logs

This is an important DevOps use case.

Example log:

```text
192.168.1.10 connected to application
10.0.0.5 login successful
172.16.0.20 connection failed
```

### Basic IPv4 pattern

```python
import re
log = """
192.168.1.10 connected to application
10.0.0.5 login successful
172.16.0.20 connection failed"""
pattern = r"\b(?:\d{1,3}\.){3}\d{1,3}\b"
ip_addresses = re.findall(pattern, log)
print(ip_addresses)
```

Output:

```text
['192.168.1.10', '10.0.0.5', '172.16.0.20']
```

Explanation:

- `\b` checks a word boundary.
- `\d{1,3}` matches one to three digits.
- `\.` matches a literal dot.
- `{3}` means repeat the preceding group three times.
- `(?:...)` creates a non-capturing group.

**Important:** This pattern extracts IPv4-shaped text. It does not validate that every octet is between 0 and 255. For actual IP validation, use Python's `ipaddress` module.

### Validate extracted IP addresses

```python
import re
import ipaddress
log = """
192.168.1.10 connected
999.999.999.999 invalid address
10.0.0.5 connected
"""
pattern = r"\b(?:\d{1,3}\.){3}\d{1,3}\b"
candidates = re.findall(pattern, log)
for candidate in candidates:
    try:
        ip = ipaddress.ip_address(candidate)
        print("Valid IP:", ip)
    except ValueError:
        print("Invalid IP:", candidate)
```

Expected output:

```text
Valid IP: 192.168.1.10
Invalid IP: 999.999.999.999
Valid IP: 10.0.0.5
```

## 14. Regex flags

Flags change how regular expressions behave.

### 14.1 **`re.IGNORECASE`

Search without considering uppercase/lowercase differences.

```python
import re
text = "error: database failed"
result = re.search(r"ERROR", text, re.IGNORECASE)
if result:
    print("Error found")
```

### 14.2 **`re.MULTILINE`

Makes `^` and `$` work at the beginning and end of each line, rather than only at the beginning and end of the complete string.

```python
import re
logs = """
INFO Application started
ERROR Database failed
INFO Application stopped"""
errors = re.findall(
    r"^ERROR.*",
    logs,
    re.MULTILINE
)
print(errors)
```

Output:

```text
['
ERROR Database failed']
```

### 14.3 **`re.DOTALL`

Normally, `.` does not match newline characters. `re.DOTALL` allows it to match newlines too.

```python
import re
text = """ERROR:Databaseconnection failed"""
result = re.search(r"ERROR:.*failed", text, re.DOTALL)
print(result.group() if result else "No match")
```

## 15. **`re.compile()`** – Reuse regex patterns

If you use the same pattern multiple times, you can compile it once.

```python
import re
pattern = re.compile(r"ERROR", re.IGNORECASE)
logs = [
    "INFO Application started",
    "ERROR Database failed",
    "error Network timeout",
    "WARNING CPU high",
]
for log in logs:
    if pattern.search(log):
        print(log)
```

Output:

```python
ERROR Database failed
error Network timeout
```

Benefits:

- Makes reusable patterns easier to organize.
- Avoids repeatedly writing the same pattern.
- Can improve clarity in larger log-processing programs.

## 16. Practical project 1 – Application log analyzer

**Objective:** Read a log file and count INFO, WARNING and ERROR messages.

### Step 1 – Create a sample log file

```bash
nano application.log
```

Add:

```text
2026-12-21 10:00:00 INFO Application started
2026-12-21 10:01:00 INFO User login successful
2026-12-21 10:02:00 WARNING CPU usage is high
2026-12-21 10:03:00 ERROR Database connection failed
2026-12-21 10:04:00 ERROR Application timeout
2026-12-21 10:05:00 WARNING Memory usage is high
2026-12-21 10:06:00 INFO Application recovered
```

Save the file.

### Step 2 – Create the Python script

```bash
nano log_analyzer.py
```

Code:

```python
import re
log_file = "application.log"
with open(log_file, "r", encoding="utf-8") as file:
    logs = file.read()
info_count = len(re.findall(r"\bINFO\b", logs))
warning_count = len(re.findall(r"\bWARNING\b", logs))
error_count = len(re.findall(r"\bERROR\b", logs))
print("===== APPLICATION LOG REPORT =====")
print("INFO messages:", info_count)
print("WARNING messages:", warning_count)
print("ERROR messages:", error_count)
print("===================================")
```

Run:

```bash
python3 log_analyzer.py
```

Expected output:

```text
===== APPLICATION LOG REPORT =====
INFO messages: 3
WARNING messages: 2
ERROR messages: 2
===================================
```

### Step 3 – Display only ERROR messages

Add this code:

```python
errors = re.findall(r"^.*\bERROR\b.*$", logs, re.MULTILINE)
print("\nERROR DETAILS:")
for error in errors:
    print(error)
```

You now have a simple application log analyzer.

## 17. Practical project 2 – Extract IP addresses and timestamps

**Objective:** Extract IP addresses, dates and error messages from an application log.

### Step 1 – Create sample log file

```bash
nano server.log
```

Add:

```text
2026-12-21 10:00:00 INFO 192.168.1.10 Application started
2026-12-21 10:01:00 ERROR 10.0.0.5 Database connection failed
2026-12-21 10:02:00 WARNING 172.16.0.20 CPU usage high
2026-12-21 10:03:00 ERROR 192.168.1.25 Server timeout
```

### Step 2 – Create Python script

```bash
nano server_log_parser.py
```

Code:

```python
import re
import ipaddress

with open("server.log", "r", encoding="utf-8") as file:
    logs = file.read()
timestamp_pattern = r"\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}"
ip_pattern = r"\b(?:\d{1,3}\.){3}\d{1,3}\b"
timestamps = re.findall(timestamp_pattern, logs)
ip_candidates = re.findall(ip_pattern, logs)
errors = re.findall(
    r"^.*\bERROR\b.*$",
    logs,
    re.MULTILINE
)
print("===== SERVER LOG REPORT =====")
print("\nTIMESTAMPS:")
for timestamp in timestamps:
    print(timestamp)
print("\nVALID IP ADDRESSES:")
for candidate in ip_candidates:
    try:
        print(ipaddress.ip_address(candidate))
    except ValueError:
        print("Invalid IP:", candidate)
print("\nERROR MESSAGES:")
```

Run:

```bash
python3 server_log_parser.py
```

Expected findings:

- Four timestamps.
- Four valid IP addresses.
- Two ERROR messages.

This is a simplified log parser. In real environments, log formats can vary, so patterns should be adjusted to the actual application log format.

## 18. Practical project 3 – Failed login detector

**Objective:** Identify failed login attempts in a Linux-style authentication log.

Create:

```bash
nano login_detector.py
```

Code:

```python
import re
log_data = """
Dec 21 10:00:00 server sshd: Failed password for user admin from 192.168.1.10
Dec 21 10:01:00 server sshd: Accepted password for user ubuntu from 192.168.1.20
Dec 21 10:02:00 server sshd: Failed password for user root from 10.0.0.5
"""
pattern = re.compile(
    r"Failed password for (?:invalid user )?(\w+) from ([\d.]+)"
)
matches = pattern.findall(log_data)
print("===== FAILED LOGIN REPORT =====")
for username, ip_address in matches:
    print("Username:", username)
    print("Source IP:", ip_address)
    print("----------------------")
print("Total failed attempts:", len(matches))
```

Expected output:

```text
===== FAILED LOGIN REPORT =====
Username: admin
Source IP: 192.168.1.10
----------------------
Username: root
Source IP: 10.0.0.5
----------------------
Total failed attempts: 2
```

This is a training example using sample log text. It does not inspect live authentication activity or establish that a login attempt is malicious.

## 19. Practical project 4 – HTTP status code analyzer

**Objective:** Identify HTTP status codes from web server logs.

Create:

```bash
nano http_analyzer.py
```

Code:

```python
import re
logs = """
GET /index.html 200
GET /login 200
POST /login 401
GET /admin 403
GET /missing-page 404
GET /api/data 500
"""
pattern = r"\b(200|201|301|302|400|401|403|404|500|502|503)\b"
status_codes = re.findall(pattern, logs)
print("HTTP Status Codes:")
for code in status_codes:
    print(code)
print("Total requests:", len(status_codes))
print("Failed server responses:", len(re.findall(r"\b5\d{2}\b", logs)))
```

Expected output:

```text
HTTP Status Codes:
200
200
401
403
404
500
Total requests: 6
Failed server responses: 1
```

Remember:

| HTTP code | Meaning               |
| --------- | --------------------- |
| 200       | OK                    |
| 201       | Created               |
| 301       | Moved Permanently     |
| 302       | Found / Redirect      |
| 400       | Bad Request           |
| 401       | Unauthorized          |
| 403       | Forbidden             |
| 404       | Not Found             |
| 500       | Internal Server Error |
| 502       | Bad Gateway           |
| 503       | Service Unavailable   |

## 20. Common regex mistakes and troubleshooting

| Mistake                                     | Problem                                             | Correct approach           |
| ------------------------------------------- | --------------------------------------------------- | -------------------------- |
| Using `match()` for text in the middle      | It checks only the beginning                        | Use `search()`             |
| Using `\d` when you need a complete number  | Matches one digit                                   | Use `\d+`                  |
| Forgetting `r` before regex strings         | Backslash escaping can become confusing             | Prefer `r"\d+"`            |
| Using `.` to match a literal dot            | `.` matches almost any character                    | Use `\.`                   |
| Assuming an IP regex validates addresses    | It may match invalid octets                         | Validate with `ipaddress`  |
| Using `findall()` for only the first result | Returns all non-overlapping matches                 | Use `search()`             |
| Forgetting `re.MULTILINE`                   | `^` and `$` may not behave as expected across lines | Use the flag when required |

### Debugging tip

Test patterns with small sample strings before applying them to large production logs.

You can also print match details:

```python
import re
text = "ERROR Database connection failed"
result = re.search(r"ERROR", text)
if result:
    print("Match:", result.group())
    print("Position:", result.span())
```

## 21. Exercises with solutions

### Exercise 1 – Find all numbers

Input:

```python
text = "Server CPU 85 and Memory 70"
```

**Solution:**

```python
import re
numbers = re.findall(r"\d+", text)
print(numbers)
```

Output:

```text
['85', '70']
```

### Exercise 2 – Find all ERROR messages

Input:

```python
logs = """
INFO Application started
ERROR Database failed
WARNING CPU high
ERROR Network timeout
"""
```

**Solution:**

```python
import re
errors = re.findall(r"ERROR.*", logs)
print(errors)
```

### Exercise 3 – Replace WARNING with ALERT

**Solution:**

```python
import re
text = "WARNING CPU usage high"
result = re.sub(r"WARNING", "ALERT", text)
print(result)
```

### Exercise 4 – Extract an email address

**Solution:**

```python
import re
text = "Contact admin@example.com for support"
pattern = r"[\w.+-]+@[\w.-]+\.[A-Za-z]{2,}"
emails = re.findall(pattern, text)
print(emails)
```

This is a useful introductory pattern, not a complete validator for every possible email address.

### Exercise 5 – Extract IPv4-shaped values

**Solution:**

```python
import re
text = "Servers: 192.168.1.10 and 10.0.0.5"
pattern = r"\b(?:\d{1,3}\.){3}\d{1,3}\b"
print(re.findall(pattern, text))
```

### Exercise 6 – Check whether a string starts with ERROR

**Solution:**

```python
import re
text = "ERROR: Application failed"
if re.match(r"ERROR", text):
    print("Error found at beginning")
```

### Exercise 7 – Split a string using commas and spaces

**Solution:**

```python
import re
text = "Linux, Python Docker Kubernetes"
result = re.split(r"[, ]+", text)
print(result)
```

Output:

```text
['Linux', 'Python', 'Docker', 'Kubernetes']
```

### Exercise 8 – Extract server name and CPU usage

Input:

```python
text = "Server web01 CPU usage 90%"
```

**Solution:**

```python
import re
pattern = r"Server (\w+) CPU usage (\d+)%"
result = re.search(pattern, text)
if result:
    print("Server:", result.group(1))
    print("CPU:", result.group(2))
```

## 22. Day 20 interview questions and answers

**1. What is Regex?**

Regex is a pattern used to search, match, extract, split or replace text.

**2. Which Python module supports Regex?**

The `re` module.

**3. Does Python require a pip installation for `re`?**

No. It is included in Python's standard library.

**4. What is **`re.search()`**?**

It searches for the first matching pattern anywhere in a string.

**5. What is **`re.match()`**?**

It checks for a match only at the beginning of a string.

**6. What is **`re.fullmatch()`**?**

It checks whether the entire string matches the pattern.

**7. What is **`re.findall()`**?**

It returns a list of all non-overlapping matches.

**8. What is **`re.sub()`**?**

It replaces text matching a pattern with replacement text.

**9. What is **`re.split()`**?**

It splits a string using a regex pattern.

**10. What does **`\d`** mean?**

It matches a digit.

**11. What does **`\d+`** mean?**

It matches one or more consecutive digits.

**12. What does **`\w`** mean?**

It matches word characters, including letters, digits and underscore.

**13. What does **`\s`** mean?**

It matches whitespace characters.

**14. What does **`^`** mean?**

It matches the beginning of a string or line, depending on regex flags.

**15. What does **`$`** mean?**

It matches the end of a string or line, depending on regex flags.

**16. What does **`.*`** mean?**

It matches zero or more characters, except newline by default.

**17. What is **`re.compile()`**?**

It compiles a pattern into a reusable regex object.

**18. What is **`re.IGNORECASE`**?**

It allows case-insensitive matching.

**19. What is a capturing group?**

A section enclosed in parentheses `()` that captures part of a match.

**20. How do DevOps engineers use Regex?**

They use it to analyze application logs, extract IP addresses, detect errors, identify failed logins and process server monitoring data.

## 23. Day 20 knowledge check

**Day 20 quiz**

0/5 answered

**1. Which function searches anywhere in a string?**

re.match()

re.search()

re.fullmatch()

**2. Which pattern matches one or more digits?**

\d

\d+

\s+

**3. Which function replaces matching text?**

re.sub()

re.split()

re.findall()

**4. Which flag enables case-insensitive matching?**

re.MULTILINE

re.DOTALL

re.IGNORECASE

**5. Which function returns all non-overlapping matches?**

re.findall()

re.match()

re.fullmatch()

Submit answers

## 24. Day 20 completion checklist

**Your progress**

## 0/10

Understand what regular expressions are

Import and use the re module

Understand regex special characters

Use re.search() and re.match()

Use re.fullmatch() and re.findall()

Use re.sub() and re.split()

Understand capturing groups

Extract IP addresses and validate them

Use regex flags and re.compile()

Complete the log analyzer projects

## 25. Day 21 preview

**Topic: JSON, YAML and Configuration File Automation**

Next lesson will cover:

1. What is JSON?
2. Python `json` module.
3. `json.load()` and `json.loads()`.
4. `json.dump()` and `json.dumps()`.
5. Reading and writing JSON configuration files.
6. YAML basics and PyYAML.
7. Reading YAML files with `safe_load()`.
8. Writing YAML configuration files.
9. Handling configuration data in Python dictionaries.
10. DevOps project: read application configuration and validate deployment settings.

**Real-world project:** Build a Python configuration manager that reads JSON and YAML files, validates server settings and generates a deployment configuration report.

**Day 20 is complete.** Practise the three log-analysis projects on Ubuntu 24.04, especially extracting IP addresses, detecting failed logins and counting application errors.
