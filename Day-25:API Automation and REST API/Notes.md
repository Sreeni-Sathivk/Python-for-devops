# Day 25 – REST API Automation with Python for DevOps Engineers

**Day:** 25 of 30  
**Level:** Hands-on practical

Welcome to Day 25!

Today we will learn **REST API automation using Python**.

REST API automation is one of the most important skills for DevOps Engineers because modern DevOps tools communicate with each other through APIs.

For example:

- Jenkins API – Retrieve job information and build status.
- GitHub API – Retrieve repository and commit information.
- Docker API – Interact with Docker Engine.
- Kubernetes API – Manage cluster resources.
- AWS APIs – Automate cloud infrastructure.
- Azure APIs – Automate Azure resources.
- Monitoring APIs – Retrieve system metrics and alerts.

By the end of today's lesson, you will build a Python REST API automation project.

## 1. Today's learning objectives

1. Understand APIs and REST APIs.
2. Understand REST architecture.
3. Learn API endpoints.
4. Understand HTTP methods.
5. Learn HTTP headers.
6. Understand JSON request and response bodies.
7. Learn query parameters.
8. Understand API authentication.
9. Automate GET, POST, PUT, PATCH and DELETE requests.
10. Handle API errors and timeouts.
11. Build a complete DevOps REST API automation project.

## 2. What is an API?

API stands for **Application Programming Interface**.

An API allows two applications or systems to communicate with each other.

### Simple example

Imagine you are using a food delivery application.

1. You open the application.
2. You search for a restaurant.
3. The application sends a request to its backend API.
4. The backend processes the request.
5. The API sends restaurant information back.
6. The application displays the results.

**Client Application**  
Python / Browser / Mobile app

**API Request**

**REST API**  
Receives and processes the request

**Backend processing**

**Database / Backend**  
Stores or retrieves information

API response returns to the client.

**DevOps example:**

You want Python to retrieve the latest Jenkins build status.

Instead of manually opening Jenkins, your Python script can call the Jenkins API and read the build information.

## 3. What is a REST API?

REST stands for **Representational State Transfer**.

REST is an architectural style for designing network-based APIs.

A REST API generally uses HTTP methods to interact with resources.

Example:

```text
https://api.example.com/users
```

This is an API endpoint.

Here:

- `https` – protocol
- `api.example.com` – server
- `/users` – resource path

### REST API characteristics

1. Client-server architecture.
2. Stateless communication.
3. Resource-based URLs.
4. Uses standard HTTP methods.
5. Commonly exchanges JSON data.
6. Supports standard HTTP status codes.

### What does stateless mean?

Each request should contain the information required by the server to process it.

The server does not rely on remembering previous client requests as part of the REST interaction model.

For example, if authentication is required, the client typically supplies the required authentication token with each request.

## 4. What is an API endpoint?

An endpoint is a URL through which an API resource can be accessed.

Examples:

| Endpoint | Purpose |
|---|---|
| `/users` | Retrieve users |
| `/users/10` | Retrieve user with ID 10 |
| `/products` | Retrieve products |
| `/orders` | Retrieve orders |
| `/health` | Application health check |
| `/builds` | Build information |

Example complete endpoint:

```text
https://jsonplaceholder.typicode.com/users
```

We will use JSONPlaceholder, a public demonstration API, for our initial practicals.

It is not a real production database. Some operations are simulated and may not persist changes.

## 5. HTTP methods in REST API

HTTP methods describe the operation requested by the client.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | Get users |
| POST | Create a resource | Create a user |
| PUT | Replace a resource | Replace user details |
| PATCH | Partially update | Update username |
| DELETE | Delete a resource | Delete user |

### GET

Used to retrieve information.

```http
GET /users
```

### POST

Used to submit data, commonly to create a resource.

```http
POST /users
```

### PUT

Used to replace the target resource's representation.

```http
PUT /users/10
```

### PATCH

Used to partially modify a resource.

```http
PATCH /users/10
```

### DELETE

Used to request deletion of a resource.

```http
DELETE /users/10
```

**Important interview point:**

PUT is generally idempotent: repeating the same request should have the same intended effect as making it once.

POST is not generally idempotent.

PATCH is not guaranteed to be idempotent; it depends on the operation.

## 6. HTTP status codes

API responses contain HTTP status codes.

| Code | Meaning | Category |
|---:|---|---|
| 200 | OK | Success |
| 201 | Created | Success |
| 202 | Accepted | Success |
| 204 | No Content | Success |
| 301 | Moved Permanently | Redirect |
| 400 | Bad Request | Client error |
| 401 | Unauthorized | Client error |
| 403 | Forbidden | Client error |
| 404 | Not Found | Client error |
| 405 | Method Not Allowed | Client error |
| 409 | Conflict | Client error |
| 429 | Too Many Requests | Client error |
| 500 | Internal Server Error | Server error |
| 502 | Bad Gateway | Server error |
| 503 | Service Unavailable | Server error |
| 504 | Gateway Timeout | Server error |

### Important differences

- **401:** Authentication is missing or invalid.
- **403:** Server understood the request but refuses authorization.
- **404:** Requested resource was not found.
- **500:** Unexpected server-side error.
- **503:** Service temporarily unavailable.
- **429:** API rate limit has been exceeded.

## 7. Prepare Ubuntu 24.04 environment

Let's create your Day 25 workspace.

### Step 1: Create directory

```bash
mkdir -p ~/python-devops/day25
cd ~/python-devops/day25
```

### Step 2: Create virtual environment

```bash
python3 -m venv .venv
```

If venv is missing:

```bash
sudo apt update
sudo apt install python3-venv -y
```

### Step 3: Activate environment

```bash
source .venv/bin/activate
```

### Step 4: Install requests

```bash
python -m pip install --upgrade pip
python -m pip install requests
```

### Step 5: Verify installation

```bash
python -c "import requests; print(requests.__version__)"
```

Expected output: installed requests version.

## 8. Practical 1 – First REST API GET request

Let's retrieve users from a public REST API.

Create:

```bash
nano api_get.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users"

try:
    response = requests.get(
        url,
        timeout=10
    )

    print("Status Code:", response.status_code)
    print("Response:", response.text)

except requests.exceptions.RequestException as error:
    print("API request failed:", error)
```

Run:

```bash
python api_get.py
```

Possible output:

```text
Status Code: 200
Response: [
  {
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret"
  }
]
```

The actual response contains multiple users and additional fields.

### Line-by-line explanation

```python
import requests
```

Imports the requests library.

```python
url = "https://jsonplaceholder.typicode.com/users"
```

Stores the API endpoint.

```python
response = requests.get(url, timeout=10)
```

Sends an HTTP GET request and sets a timeout.

```python
response.status_code
```

Returns the HTTP response status.

```python
response.text
```

Returns the response body as text.

## 9. Practical 2 – Convert API JSON response into Python data

Most REST APIs return JSON.

Python can convert JSON into dictionaries and lists.

Create:

```bash
nano api_json.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users"

try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()

    users = response.json()

    print("Total Users:", len(users))

    for user in users:
        print("ID:", user["id"])
        print("Name:", user["name"])
        print("Email:", user["email"])
        print("-------------------")

except requests.exceptions.RequestException as error:
    print("API Error:", error)

except ValueError:
    print("Invalid JSON response")
```

Run:

```bash
python api_json.py
```

Possible output:

```text
Total Users: 10

ID: 1
Name: Leanne Graham
Email: Sincere@april.biz
-------------------
```

### Understand these functions

| Function | Explanation |
|---|---|
| `requests.get()` | Sends GET request |
| `response.raise_for_status()` | Raises HTTPError for unsuccessful HTTP responses |
| `response.json()` | Converts JSON response into Python data |
| `len(users)` | Counts returned users |
| `for user in users` | Iterates through users |

**Important:** `response.json()` can fail if the response body is not valid JSON, even if the HTTP status is successful.

## 10. Practical 3 – API query parameters

Query parameters allow us to filter or customize API requests.

Example:

```text
https://jsonplaceholder.typicode.com/posts?userId=1
```

Here:

- `posts` is the resource.
- `userId=1` is the query parameter.

Create:

```bash
nano api_params.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

params = {
    "userId": 1
}

try:
    response = requests.get(
        url,
        params=params,
        timeout=10
    )

    response.raise_for_status()

    posts = response.json()

    print("Total Posts:", len(posts))

    for post in posts:
        print("Post ID:", post["id"])
        print("Title:", post["title"])
        print("-------------------")

except requests.exceptions.RequestException as error:
    print("API Error:", error)
```

Run:

```bash
python api_params.py
```

### Why use `params`?

Instead of manually adding query parameters to the URL, requests automatically constructs the URL and encodes the parameter values.

## 11. Practical 4 – HTTP POST request

Let's create a sample user.

Create:

```bash
nano api_post.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users"

user_data = {
    "name": "DevOps Engineer",
    "username": "devops_user",
    "email": "devops@example.com"
}

try:
    response = requests.post(
        url,
        json=user_data,
        timeout=10
    )

    print("Status Code:", response.status_code)
    print("Response:", response.json())

except requests.exceptions.RequestException as error:
    print("API Error:", error)

except ValueError:
    print("Invalid JSON response")
```

Run:

```bash
python api_post.py
```

Expected status code:

```text
201
```

The response normally contains a generated ID.

**Note:** JSONPlaceholder simulates resource creation. It does not permanently save the created user.

### `json=` vs `data=`

```python
requests.post(url, json=user_data)
```

Sends JSON data and automatically sets the JSON content type.

```python
requests.post(url, data=user_data)
```

Typically sends form-encoded data when the value is a dictionary.

## 12. Practical 5 – HTTP PUT request

PUT is used to replace a resource representation.

Create:

```bash
nano api_put.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users/1"

updated_user = {
    "id": 1,
    "name": "Updated DevOps Engineer",
    "username": "updated_user",
    "email": "updated@example.com"
}

try:
    response = requests.put(
        url,
        json=updated_user,
        timeout=10
    )

    response.raise_for_status()

    print("Status Code:", response.status_code)
    print("Updated User:", response.json())

except requests.exceptions.RequestException as error:
    print("API Error:", error)
```

Run:

```bash
python api_put.py
```

Expected status:

```text
200
```

## 13. Practical 6 – HTTP PATCH request

PATCH is used to partially update a resource.

Create:

```bash
nano api_patch.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users/1"

updated_data = {
    "name": "Python DevOps Engineer"
}

try:
    response = requests.patch(
        url,
        json=updated_data,
        timeout=10
    )

    response.raise_for_status()

    print("Status Code:", response.status_code)
    print("Updated Data:", response.json())

except requests.exceptions.RequestException as error:
    print("API Error:", error)
```

Run:

```bash
python api_patch.py
```

Expected status:

```text
200
```

## 14. Practical 7 – HTTP DELETE request

DELETE requests a resource deletion.

Create:

```bash
nano api_delete.py
```

Enter:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users/1"

try:
    response = requests.delete(
        url,
        timeout=10
    )

    print("Status Code:", response.status_code)

    if response.status_code in (200, 202, 204):
        print("Delete request successful")
    else:
        print("Delete request returned:", response.status_code)

except requests.exceptions.RequestException as error:
    print("API Error:", error)
```

Run:

```bash
python api_delete.py
```

JSONPlaceholder normally returns:

```text
Status Code: 200
Delete request successful
```

Remember, this is a demonstration API, so the operation is not a permanent database deletion.

## 15. What are HTTP headers?

Headers carry additional information with an HTTP request or response.

Examples:

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_TOKEN
```

### Common headers

| Header | Purpose |
|---|---|
| `Content-Type` | Describes request body format |
| `Accept` | Indicates acceptable response format |
| `Authorization` | Carries authentication credentials |
| `User-Agent` | Identifies the client |
| `Cache-Control` | Controls caching behavior |

### Practical 8 – Send custom headers

Create:

```bash
nano api_headers.py
```

Enter:

```python
import requests

url = "https://httpbin.org/headers"

headers = {
    "Accept": "application/json",
    "User-Agent": "Python-DevOps-Monitor",
    "X-Environment": "Production"
}

try:
    response = requests.get(
        url,
        headers=headers,
        timeout=10
    )

    response.raise_for_status()

    print(response.json())

except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

Run:

```bash
python api_headers.py
```

The demonstration API echoes request headers.

## 16. API authentication

Many production APIs require authentication.

Common methods include:

1. API key.
2. Bearer token.
3. Basic authentication.
4. OAuth 2.0.
5. Client certificates.

### What is a Bearer token?

A bearer token is a credential that allows a client to access protected resources according to the token's permissions.

Example header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Practical 9 – Bearer token example

Create:

```bash
nano api_auth.py
```

Enter:

```python
import os
import requests

url = "https://api.example.com/users"

token = os.getenv("API_TOKEN")

if not token:
    raise SystemExit("API_TOKEN environment variable is missing")

headers = {
    "Authorization": f"Bearer {token}",
    "Accept": "application/json"
}

try:
    response = requests.get(
        url,
        headers=headers,
        timeout=10
    )

    response.raise_for_status()

    print("Status:", response.status_code)
    print(response.json())

except requests.exceptions.RequestException as error:
    print("API Error:", error)
```

The URL is a placeholder, so replace it with your real API endpoint.

Set a token in your terminal:

```bash
export API_TOKEN="your_actual_token"
```

Run:

```bash
python api_auth.py
```

Do not put real API tokens directly into source code or commit them to GitHub.

For a persistent production solution, use a secure secrets manager or CI/CD credentials store.

## 17. API response validation

In DevOps automation, checking only whether the API request succeeded is not enough.

You should also validate the returned data.

Example:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users/1"

try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()

    user = response.json()

    if "id" in user and "name" in user and "email" in user:
        print("API response validation successful")
        print("User:", user["name"])
    else:
        print("API response validation failed")

except requests.exceptions.RequestException as error:
    print("API Error:", error)
```

### Why is validation important?

Suppose an API returns HTTP 200 but the expected `status` field is missing.

The HTTP request succeeded, but your automation may still be unable to continue safely.

Therefore, validate:

- HTTP status.
- JSON format.
- Required fields.
- Field types.
- Business-level values.

## 18. API error handling and retries

Real-time APIs can fail temporarily because of:

- Network problems.
- Server overload.
- Rate limits.
- Temporary service unavailability.
- Gateway errors.

A simple retry mechanism can help with temporary failures.

Create:

```bash
nano api_retry.py
```

Enter:

```python
import requests
import time

url = "https://jsonplaceholder.typicode.com/users"
max_attempts = 3

for attempt in range(1, max_attempts + 1):
    try:
        print(f"Attempt {attempt}")

        response = requests.get(
            url,
            timeout=5
        )

        response.raise_for_status()

        print("API request successful")
        print("Status:", response.status_code)
        break

    except requests.exceptions.RequestException as error:
        print("API request failed:", error)

        if attempt < max_attempts:
            print("Retrying in 3 seconds...")
            time.sleep(3)
```

Run:

```bash
python api_retry.py
```

**Important production considerations:**

- Retry only errors that may be temporary.
- Respect `Retry-After` when an API returns HTTP 429 or 503 with that header.
- Use exponential backoff and jitter for repeated failures.
- Avoid blindly retrying non-idempotent POST requests because duplicate resources may be created.
- Set connection and response timeouts.
- Log failures without exposing secrets.

## 19. Real-time DevOps project – Multi-API Health Monitoring

**Main project**

Now we will build a practical REST API monitoring system.

### Scenario

You are a DevOps Engineer responsible for checking multiple application services.

Your monitoring script must:

1. Call multiple API endpoints.
2. Check HTTP status codes.
3. Measure response time.
4. Identify healthy and unhealthy services.
5. Handle connection errors and timeouts.
6. Generate a monitoring report.

### Step 1: Create project directory

```bash
mkdir -p ~/python-devops/day25/devops_api_monitor
cd ~/python-devops/day25/devops_api_monitor
```

### Step 2: Create Python script

```bash
nano api_monitor.py
```

Enter the supplied code:

```python
import requests
import time
from datetime import datetime

services = {
    "User API":
        "https://jsonplaceholder.typicode.com/users",
    "Posts API":
        "https://jsonplaceholder.typicode.com/posts",
    "Comments API":
        "https://jsonplaceholder.typicode.com/comments"
}

def check_api(service_name, url):
    print("\nChecking:", service_name)

    start_time = time.perf_counter()

    try:
        response = requests.get(
            url,
            timeout=10
        )

        response.raise_for_status()

        end_time = time.perf_counter()

# Source lesson ends here; the remaining function, exception handling,
# service loop and report-generation implementation were not supplied.
```

### Step 3: Execute project

```bash
python api_monitor.py
```

**Note:** The supplied project code is incomplete. It defines the service list and starts the `check_api()` function, but does not include the remaining function body, service loop or report-generation code. Therefore, running this exact code will not generate the sample report below.

Possible output shown in the lesson:

```text
================================
DEVOPS API MONITORING REPORT
Time: 2026-12-21 15:30:00
================================

Checking: User API
Status: HEALTHY
HTTP Code: 200
Response Time: 250.45 ms

Checking: Posts API
Status: HEALTHY
HTTP Code: 200
Response Time: 180.35 ms

Checking: Comments API
Status: HEALTHY
HTTP Code: 200
Response Time: 190.20 ms

Monitoring completed
```

Response times are examples. Actual values depend on your internet connection and the API service.

### Step 4: Understand the project architecture

**Python API Monitor**

Starts the monitoring script.

**Services monitored:**

- User API
- Posts API
- Comments API

**Health and Response-Time Report**

HTTP status / latency / error details.

### Step 5: How can we use this with Jenkins?

You can run this script from a Jenkins pipeline.

Example Jenkins pipeline stage:

```groovy
stage('API Health Check') {
    steps {
        sh '''
            source .venv/bin/activate
            python api_monitor.py
        '''
    }
}
```

For this to work, the Jenkins agent must have the project files and virtual environment prepared. Also, make sure your script exits with a non-zero code when a required health check fails; otherwise Jenkins may report success even if the application is unhealthy.

## 20. Organize your Day 25 project files

Your workspace should look like this:

```text
day25/
│
├── .venv/
│
├── api_get.py
├── api_json.py
├── api_params.py
├── api_post.py
├── api_put.py
├── api_patch.py
├── api_delete.py
├── api_headers.py
├── api_auth.py
├── api_retry.py
│
├── devops_api_monitor/
│   └── api_monitor.py
│
└── requirements.txt
```

Generate requirements:

```bash
python -m pip freeze > requirements.txt
```

To recreate the environment later:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 21. Common API troubleshooting

| Problem | Possible reason | What to check |
|---|---|---|
| Connection timeout | Slow or unreachable server | Network, firewall, timeout |
| Connection refused | No service listening | Host and port |
| HTTP 401 | Authentication issue | Token and credentials |
| HTTP 403 | Permission issue | API access policy |
| HTTP 404 | Incorrect endpoint | URL and resource ID |
| HTTP 429 | Rate limit | Retry-After and request frequency |
| HTTP 500 | Server-side error | API server logs |
| Invalid JSON | Response isn't valid JSON | Content type and response body |
| SSL error | Certificate verification issue | Certificate chain and hostname |

Do not disable TLS certificate verification with `verify=False` as a routine workaround. Fix certificate trust and hostname configuration instead.

## 22. Hands-on assignments

Try these tasks on Ubuntu.

**Assignment tracker: 0/5 completed**

1. **Retrieve all users from JSONPlaceholder and print their names.**  
   Hint: Use GET, `response.json()` and a for loop.

2. **Retrieve posts belonging to user ID 2.**  
   Hint: Use `params={'userId': 2}`.

3. **Create a sample post using an HTTP POST request.**  
   Hint: Use `requests.post()` with `json=payload`.

4. **Send a custom User-Agent header.**  
   Hint: Use the `headers` parameter in `requests.get()`.

5. **Build an API health checker for three URLs and print response time.**  
   Hint: Use `time.perf_counter()` and requests.

## 23. DevOps interview questions and answers

**1. What is an API?**

An API is an interface that allows software applications to communicate.

**2. What is REST?**

REST is an architectural style for designing network APIs around resources.

**3. What is a REST API?**

A REST API is an API that follows REST architectural constraints and commonly uses HTTP.

**4. What is an endpoint?**

An endpoint is a URL through which an API resource can be accessed.

**5. What is JSON?**

JSON is a lightweight data interchange format commonly used in API communication.

**6. What is the difference between GET and POST?**

GET retrieves information, while POST commonly submits data or creates resources.

**7. What is the difference between PUT and PATCH?**

PUT generally replaces a resource representation, while PATCH applies a partial update.

**8. What is HTTP 200?**

The request was successfully processed.

**9. What is HTTP 201?**

The request successfully created a resource.

**10. What is HTTP 204?**

The request succeeded and the response has no content.

**11. What is HTTP 401?**

Authentication is missing or invalid.

**12. What is HTTP 403?**

The server refuses access to the requested resource.

**13. What is HTTP 404?**

The requested resource was not found.

**14. What is HTTP 500?**

An internal server error occurred.

**15. What is an API token?**

An API token is a credential used to authenticate and authorize API requests.

**16. What is a request header?**

A header provides additional information about the request, such as content type or authentication.

**17. What is a query parameter?**

A query parameter provides additional information to customize an API request.

**18. What is `response.json()`?**

It parses a valid JSON response into Python objects.

**19. Why use `raise_for_status()`?**

It raises an HTTPError for unsuccessful HTTP response status codes.

**20. How is REST API automation useful in DevOps?**

It automates CI/CD integrations, infrastructure management, application health checks and monitoring.

## 24. Day 25 knowledge test

**5-question quiz: 0/5 answered**

**1. What does REST stand for?**

- Remote Execution System Tool
- Representational State Transfer
- Resource Execution Server Technology
- Remote Server Transfer

**2. Which HTTP method retrieves information?**

- POST
- PUT
- GET
- DELETE

**3. Which HTTP status code indicates resource creation?**

- 200
- 201
- 404
- 500

**4. Which requests function converts a JSON response into Python data?**

- `response.text()`
- `response.json()`
- `response.status()`
- `response.data()`

**5. Which HTTP status means Too Many Requests?**

- 401
- 403
- 429
- 503

**Submit answers** (self-check; no answer key was supplied in the lesson text).

## 25. Day 25 completion checklist

**Your Day 25 progress: 0%**

- [ ] Understand API and REST API concepts
- [ ] Understand REST endpoints
- [ ] Learn GET and POST methods
- [ ] Practise PUT and PATCH methods
- [ ] Practise DELETE method
- [ ] Understand HTTP status codes
- [ ] Practise headers and query parameters
- [ ] Understand API authentication
- [ ] Practise API exception handling
- [ ] Complete DevOps API monitoring project
- [ ] Understand Jenkins API automation use case
- [ ] Review interview questions

**0 of 12 completed**

## 26. Day 26 preview – SSH Automation using Paramiko

Tomorrow we will learn:

1. What is SSH?
2. How SSH works.
3. SSH password and key-based authentication.
4. What is Paramiko?
5. Install Paramiko.
6. Connect to a remote Ubuntu server.
7. Execute remote Linux commands.
8. Retrieve remote server information.
9. Upload and download files using SFTP.
10. Build a multi-server SSH automation project.

**Today's important commands:**

```bash
cd ~/python-devops/day25
source .venv/bin/activate

python api_get.py
python api_json.py
python api_post.py
python devops_api_monitor/api_monitor.py
```
