# Day 24 – Python Networking for DevOps Engineers

## Socket Programming, TCP, UDP, IP Addresses, Ports and HTTP Requests

**Day:** 24 of 30  
**Level:** Hands-on practical

Welcome to Day 24!

Today we will learn how Python communicates with other servers and applications over a network.

As a DevOps Engineer, you regularly work with:

- Application servers
- Web servers
- Jenkins
- Docker
- Kubernetes
- AWS and Azure
- REST APIs
- Database servers
- Load balancers

Python networking knowledge helps you automate connectivity checks, API calls, application health checks and network troubleshooting.

## 1. Today's learning objectives

By the end of Day 24, you will understand:

1. What is computer networking?
2. What are IP addresses and ports?
3. What are TCP and UDP?
4. What is socket programming?
5. How to create a TCP client and server in Python.
6. How to create UDP communication.
7. How to use Python `requests`.
8. How to perform HTTP GET and POST requests.
9. How to handle network timeouts and errors.
10. How to build a real-time DevOps connectivity checker.

## 2. What is computer networking?

Computer networking means connecting two or more computers or devices so they can communicate and exchange information.

Example: Imagine you have two Ubuntu servers:

**Server A**
```text
192.168.1.10
Client
```

**Server B**
```text
192.168.1.20
Server
```

**Network communication:** Requests and responses travel between servers.

Server A can send a request to Server B. Server B processes it and sends a response.

**Real-time DevOps example:**

Your Jenkins server needs to communicate with a Tomcat server to deploy an application.

If Jenkins cannot connect to Tomcat, deployment may fail.

Python can automate the connectivity check.

## 3. What is an IP address?

An IP address identifies a network interface on an IP network.

There are two major versions.

### IPv4

Example:

```text
192.168.1.10
10.0.0.5
172.16.0.20
```

IPv4 uses 32 bits.

### IPv6

Example:

```text
2001:db8::1
```

IPv6 uses 128 bits.

### Practical 1: Check your Ubuntu IP address

Open terminal:

```bash
ip addr
```

Alternative:

```bash
hostname -I
```

To see routing information:

```bash
ip route
```

To inspect DNS resolver information:

```bash
resolvectl status
```

### Python practical: Get local hostname and IP

Create a workspace:

```bash
mkdir -p ~/python-devops/day24
cd ~/python-devops/day24
```

Create:

```bash
nano ip_address.py
```

Enter:

```python
import socket

hostname = socket.gethostname()
ip_address = socket.gethostbyname(hostname)

print("Hostname:", hostname)
print("IP Address:", ip_address)
```

Run:

```bash
python3 ip_address.py
```

Possible output:

```text
Hostname: ubuntu-server
IP Address: 127.0.1.1
```

**Important:** On Linux, hostname resolution may return a loopback address. This is not necessarily the machine's LAN IP. To inspect interface addresses, use `ip addr` or Python's `psutil.net_if_addrs()` from Day 23.

## 4. What is a port number?

An IP address identifies the network destination, while a port identifies the application or service endpoint on that machine.

Example:

```text
192.168.1.10:8080
```

Here:

- `192.168.1.10` = IP address
- `8080` = port number

### Common DevOps port numbers

| Port | Service | Purpose |
|---:|---|---|
| 22 | SSH | Remote server access |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web traffic |
| 443 | HTTPS | Secure web traffic |
| 3306 | MySQL | Database |
| 5432 | PostgreSQL | Database |
| 8080 | Tomcat / web apps | Application access |
| 9090 | Prometheus (default) | Monitoring |
| 3000 | Grafana (common default) | Dashboards |
| 6443 | Kubernetes API server | Cluster API |

These are common defaults; actual deployments may use different ports.

### Practical 2: Check listening ports in Ubuntu

```bash
sudo ss -tulnp
```

Explanation:

- `-t`: TCP
- `-u`: UDP
- `-l`: listening sockets
- `-n`: numeric addresses and ports
- `-p`: process information

Check a particular port:

```bash
sudo ss -tulnp | grep ':8080'
```

If nothing is returned, there may be no listening socket on that port in the current network namespace.

## 5. What is TCP?

TCP stands for **Transmission Control Protocol**.

TCP is a connection-oriented protocol.

It provides:

- Reliable data delivery.
- Ordered delivery of bytes.
- Error detection and retransmission.
- Flow and congestion control.

Example use cases:

- SSH
- HTTP and HTTPS
- Database connections
- Jenkins-to-agent communication, depending on configuration.

### TCP communication flow

TCP three-way handshake:

1. SYN
2. SYN-ACK
3. ACK

The ACK completes the three-way handshake. The TCP connection is then established, and application data can be exchanged.

## 6. What is UDP?

UDP stands for **User Datagram Protocol**.

UDP is connectionless.

Characteristics:

- No TCP-style connection establishment.
- No guarantee of delivery.
- No guarantee of ordering.
- Lower protocol overhead.
- Useful where low latency matters and the application can tolerate or handle loss.

Examples:

- DNS queries commonly use UDP.
- Real-time media applications.
- Some monitoring and telemetry systems.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Delivery guarantee | Yes, through retransmission | No |
| Ordering | Maintains byte-stream order | No guarantee |
| Overhead | Higher | Lower |
| Common use | HTTP, SSH | DNS, real-time traffic |

## 7. What is socket programming?

A socket is an endpoint used by applications to communicate across a network.

Python provides the built-in `socket` module.

You do not need to install a separate package.

```python
import socket
```

Socket programming allows us to build:

- TCP clients
- TCP servers
- UDP clients
- UDP servers
- Connectivity testing scripts

### Practical 3: Check a TCP port using Python

This is very useful in DevOps.

Suppose you want to check whether Tomcat is reachable on port 8080.

Create:

```bash
nano port_check.py
```

Enter:

```python
import socket

host = "127.0.0.1"
port = 8080

try:
    sock = socket.create_connection(
        (host, port),
        timeout=3
    )
    print(f"SUCCESS: {host}:{port} is reachable")
    sock.close()

except socket.timeout:
    print("ERROR: Connection timed out")

except ConnectionRefusedError:
    print("ERROR: Connection refused")

except OSError as error:
    print("ERROR:", error)
```

Run:

```bash
python3 port_check.py
```

Possible output if no application listens on port 8080:

```text
ERROR: Connection refused
```

If Tomcat is listening locally on port 8080, you may see:

```text
SUCCESS: 127.0.0.1:8080 is reachable
```

**Important:** This checks TCP connectivity only. It does not confirm that Tomcat is serving a healthy application.

## 8. Create a TCP server using Python

Now we will create a simple TCP server and a TCP client.

We will run them on the same Ubuntu machine.

### Practical 4: Create TCP server

Create:

```bash
nano tcp_server.py
```

Enter:

```python
import socket

host = "127.0.0.1"
port = 5000

server = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

server.setsockopt(
    socket.SOL_SOCKET,
    socket.SO_REUSEADDR,
    1
)

server.bind((host, port))
server.listen(1)

print(f"Server listening on {host}:{port}")

connection, address = server.accept()
print("Connected by:", address)

data = connection.recv(1024)
print("Received:", data.decode())

connection.sendall(b"Hello from Python TCP Server")

connection.close()
server.close()
```

### Understand the code

| Code | Explanation |
|---|---|
| `socket.socket()` | Creates a socket |
| `AF_INET` | Uses IPv4 |
| `SOCK_STREAM` | Uses TCP |
| `bind()` | Attaches socket to an address and port |
| `listen()` | Starts listening for connections |
| `accept()` | Accepts a client connection |
| `recv()` | Receives bytes |
| `sendall()` | Sends all provided bytes |
| `close()` | Closes socket |

Start the server:

```bash
python3 tcp_server.py
```

Expected output:

```text
Server listening on 127.0.0.1:5000
```

Keep this terminal running.

### Practical 5: Create TCP client

Open a second terminal.

Navigate to your directory:

```bash
cd ~/python-devops/day24
```

Create:

```bash
nano tcp_client.py
```

Enter:

```python
import socket

host = "127.0.0.1"
port = 5000

client = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

client.connect((host, port))

message = "Hello from Python TCP Client"
client.sendall(message.encode())

response = client.recv(1024)
print("Server response:", response.decode())

client.close()
```

Run:

```bash
python3 tcp_client.py
```

Expected output:

```text
Server response: Hello from Python TCP Server
```

In the server terminal, you should see something like:

```text
Connected by: ('127.0.0.1', 45678)
Received: Hello from Python TCP Client
```

The client and server communicate over a local TCP connection.

**Note:** This is a small learning example. It accepts only one client, and production protocols need framing, concurrency, timeouts and robust error handling.

## 9. UDP communication using Python

UDP sends independent datagrams rather than establishing a TCP connection.

### Practical 6: UDP server

Create:

```bash
nano udp_server.py
```

Enter:

```python
import socket

host = "127.0.0.1"
port = 5001

server = socket.socket(
    socket.AF_INET,
    socket.SOCK_DGRAM
)

server.bind((host, port))

print("UDP Server listening...")

data, address = server.recvfrom(1024)
print("Client:", address)
print("Message:", data.decode())

server.sendto(
    b"Hello from UDP Server",
    address
)

server.close()
```

Run:

```bash
python3 udp_server.py
```

### Practical 7: UDP client

Open another terminal.

Create:

```bash
nano udp_client.py
```

Enter:

```python
import socket

host = "127.0.0.1"
port = 5001

client = socket.socket(
    socket.AF_INET,
    socket.SOCK_DGRAM
)

client.settimeout(3)

client.sendto(
    b"Hello from UDP Client",
    (host, port)
)

data, address = client.recvfrom(1024)
print("Server response:", data.decode())

client.close()
```

Run:

```bash
python3 udp_client.py
```

Expected output:

```text
Server response: Hello from UDP Server
```

UDP does not establish a TCP-style connection. The timeout in this example prevents the client from waiting indefinitely if no response arrives.

## 10. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and web servers.

Example:

Your browser sends an HTTP request to a website, and the server returns an HTTP response.

### HTTP request methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Submit or create data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers |

### HTTP status codes

| Code | Meaning |
|---:|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Real-time DevOps example

Suppose your application is running on Tomcat.

Your application health URL is:

```text
http://localhost:8080/health
```

You want to verify whether the application returns HTTP 200.

Python can automate this check.

## 11. Python requests library

`requests` is a third-party Python package used for HTTP communication.

It is commonly used for:

- REST API calls
- Application health checks
- Automation scripts
- CI/CD integrations
- Cloud API integrations

### Install requests

Inside your Day 24 virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests
```

If your virtual environment already exists, activate it instead of creating another one.

Verify:

```bash
python -c "import requests; print(requests.__version__)"
```

### Practical 8: HTTP GET request

Create:

```bash
nano get_request.py
```

Enter:

```python
import requests

url = "https://httpbin.org/get"

try:
    response = requests.get(
        url,
        timeout=10
    )

    print("Status Code:", response.status_code)
    print("Response:", response.text)

except requests.exceptions.Timeout:
    print("Request timed out")

except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

Run:

```bash
python get_request.py
```

Expected output includes:

```text
Status Code: 200
Response: {
  ...
}
```

The actual response contains JSON information about the request.

**Explanation:**

- `requests.get()` sends an HTTP GET request.
- `timeout=10` sets the timeout in seconds.
- `response.status_code` returns the HTTP status.
- `response.text` returns the response body as text.
- `RequestException` handles common request-related errors.

### Practical 9: GET request and JSON response

Create:

```bash
nano get_json.py
```

Enter:

```python
import requests

url = "https://httpbin.org/get"

try:
    response = requests.get(url, timeout=10)
    response.raise_for_status()

    data = response.json()

    print("URL:", data["url"])
    print("Headers:", data["headers"])

except requests.exceptions.RequestException as error:
    print("HTTP Error:", error)

except ValueError:
    print("Response is not valid JSON")
```

Run:

```bash
python get_json.py
```

`response.json()` converts a valid JSON response into Python objects.

`raise_for_status()` raises an HTTP error for unsuccessful HTTP status codes, such as 404 or 500.

## 12. HTTP POST request

POST is generally used to submit data to a server.

Create:

```bash
nano post_request.py
```

Enter:

```python
import requests

url = "https://httpbin.org/post"

data = {
    "username": "devops_user",
    "role": "DevOps Engineer",
    "tool": "Python"
}

try:
    response = requests.post(
        url,
        json=data,
        timeout=10
    )

    response.raise_for_status()

    print("Status Code:", response.status_code)
    print("Response:", response.json())

except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

Run:

```bash
python post_request.py
```

Expected status:

```text
Status Code: 200
```

The endpoint echoes the submitted data.

**Important:** `json=data` serializes the Python dictionary as JSON and sets the appropriate JSON content type.

## 13. GET vs POST

| Feature | GET | POST |
|---|---|---|
| Main purpose | Retrieve data | Submit data |
| Request body | Usually not used | Commonly used |
| Typical use | Read server health | Submit application data |
| Safe method | Yes, by HTTP semantics | Not necessarily |
| Idempotent | Yes, by HTTP semantics | Not necessarily |

## 14. HTTP timeout and exception handling

Network communication can fail for several reasons:

- Server unavailable.
- DNS resolution failure.
- Firewall blocking traffic.
- Incorrect URL.
- Connection timeout.
- SSL certificate problem.
- HTTP error response.

Create:

```bash
nano request_error_handling.py
```

Enter:

```python
import requests

url = "https://httpbin.org/delay/5"

try:
    response = requests.get(
        url,
        timeout=2
    )

    response.raise_for_status()
    print("Status:", response.status_code)

except requests.exceptions.Timeout:
    print("ERROR: Server response timed out")

except requests.exceptions.ConnectionError:
    print("ERROR: Unable to connect to server")

except requests.exceptions.HTTPError as error:
    print("HTTP ERROR:", error)

except requests.exceptions.RequestException as error:
    print("REQUEST ERROR:", error)
```

Run:

```bash
python request_error_handling.py
```

This endpoint intentionally delays its response. Since our timeout is two seconds, a timeout is expected if the request takes longer than the configured timeout.

**Important:** Requests' timeout is not necessarily a strict total wall-clock deadline for the entire operation. It primarily controls how long the client waits for connection and response activity.

## 15. Real-time DevOps project – Application Health Checker

**Main project**

Now let's create a project that checks whether multiple application endpoints are healthy.

### Scenario

You are working as a DevOps Engineer.

Your company has three application endpoints:

1. Application 1 – Employee Management
2. Application 2 – Department Management
3. Application 3 – Payment Management

You need to check their HTTP status codes automatically.

### Step 1: Create project directory

```bash
mkdir -p ~/python-devops/day24/health_checker
cd ~/python-devops/day24/health_checker
```

### Step 2: Create Python script

```bash
nano application_health.py
```

Enter the supplied code:

```python
import requests
from datetime import datetime

applications = {
    "Employee Management": "https://httpbin.org/status/200",
    "Department Management": "https://httpbin.org/status/200",
    "Payment Management": "https://httpbin.org/status/503"
}

def check_application(name, url):
    print("\nChecking:", name)

    try:
        response = requests.get(
            url,
            timeout=10
        )

        if 200 <= response.status_code < 300:
            print("STATUS: HEALTHY")
        else:
            print("STATUS: UNHEALTHY")

        print("HTTP Code:", response.status_code)

# Source lesson ends here; the remaining function, exception handling,
# main loop and report-generation implementation were not supplied.
```

### Step 3: Execute

```bash
python application_health.py
```

**Note:** The supplied code is incomplete, so it will define the function but will not run checks or print the full sample report shown below. The remaining implementation was not included in the lesson text.

Possible intended output shown in the lesson:

```text
APPLICATION HEALTH REPORT
Time: 2026-12-21 15:20:00
--------------------------------

Checking: Employee Management
STATUS: HEALTHY
HTTP Code: 200

Checking: Department Management
STATUS: HEALTHY
HTTP Code: 200

Checking: Payment Management
STATUS: UNHEALTHY
HTTP Code: 503

Health check completed
```

These URLs are demonstration endpoints, not your actual department management application.

### Step 4: Understand the project

- `applications` stores application names and URLs.
- `check_application()` checks one endpoint.
- `requests.get()` sends the HTTP request.
- `response.status_code` identifies the HTTP result.
- `200–299` indicates a successful HTTP response.
- `except` blocks handle network failures.
- `main()` loops through all applications.

### Step 5: Try your Tomcat application

Since your Jenkins and Tomcat learning project uses a separate Tomcat 10.1 server, you can later replace the demonstration URL with your actual application endpoint.

For example:

```python
applications = {
    "Department Management":
        "http://YOUR_TOMCAT_SERVER_IP:8080/department/health"
}
```

Replace the URL with an actual endpoint your application provides.

If your application does not have a `/health` endpoint, use an existing page URL temporarily. Remember that a successful page response does not necessarily prove database or business functionality is healthy.

## 16. Important Linux networking commands for DevOps

Learn these commands alongside Python.

| Command | Purpose |
|---|---|
| `ip addr` | Display IP addresses |
| `ip route` | Display routing table |
| `ping google.com` | Test ICMP connectivity |
| `curl -I https://example.com` | Inspect HTTP response headers |
| `curl -v https://example.com` | Debug HTTP/TLS communication |
| `ss -tulnp` | Show listening ports |
| `nslookup google.com` | DNS lookup |
| `dig google.com` | DNS lookup |
| `traceroute google.com` | Trace network path |
| `nc -vz HOST PORT` | Test TCP connectivity |

Some commands may require installation:

```bash
sudo apt update
sudo apt install curl dnsutils netcat-openbsd traceroute -y
```

### DevOps troubleshooting example

Suppose Tomcat is not accessible.

Check in this order:

```bash
ping TOMCAT_SERVER_IP
```

```bash
nc -vz TOMCAT_SERVER_IP 8080
```

```bash
curl -I http://TOMCAT_SERVER_IP:8080
```

```bash
sudo ss -tulnp | grep ':8080'
```

The commands help distinguish network reachability, TCP port availability and HTTP response issues.

## 17. Real-time DevOps interview questions and answers

**1. What is socket programming?**

Socket programming is a method of enabling communication between applications over a network.

**2. What is an IP address?**

An IP address identifies a network interface on an IP network.

**3. What is a port?**

A port identifies a service or application endpoint on a host.

**4. What is TCP?**

TCP is a reliable, connection-oriented transport protocol.

**5. What is UDP?**

UDP is a connectionless transport protocol that does not guarantee delivery or ordering.

**6. What is the difference between TCP and UDP?**

TCP provides reliable, ordered delivery. UDP has lower protocol overhead but does not provide those guarantees.

**7. What is a socket?**

A socket is a communication endpoint.

**8. What is the purpose of `socket.AF_INET`?**

It specifies IPv4 addressing.

**9. What is `socket.SOCK_STREAM`?**

It specifies a stream socket, typically used with TCP.

**10. What is `socket.SOCK_DGRAM`?**

It specifies a datagram socket, typically used with UDP.

**11. What does `bind()` do?**

It associates a socket with a local IP address and port.

**12. What does `listen()` do?**

It marks a TCP socket as ready to accept incoming connections.

**13. What does `accept()` do?**

It accepts a pending client connection on a listening TCP socket.

**14. What does `connect()` do?**

It attempts to establish a connection to a remote socket endpoint.

**15. What is HTTP?**

HTTP is an application-layer protocol used for communication between clients and servers.

**16. What is the difference between GET and POST?**

GET retrieves information, while POST commonly submits information.

**17. What is an HTTP 404 error?**

The requested resource was not found.

**18. What is an HTTP 503 error?**

The server is currently unable to handle the request, commonly due to temporary unavailability or overload.

**19. Why do we use a timeout in requests?**

To prevent a script from waiting indefinitely for network activity.

**20. How can Python help DevOps Engineers with networking?**

Python can automate port checks, API requests, endpoint health checks, connectivity tests and network monitoring.

## 18. Hands-on assignments

Try these five tasks yourself.

**Assignment tracker: 0/5 completed**

1. **Write a Python program to display your Ubuntu hostname and IP address.**  
   Hint: Use the socket module.

2. **Create a TCP port checker for port 22.**  
   Hint: Use `socket.create_connection()` with a timeout.

3. **Create a TCP client and server using port 5002.**  
   Hint: Use `bind()`, `listen()`, `accept()`, `connect()` and `sendall()`.

4. **Write an HTTP GET request and print the status code.**  
   Hint: Use `requests.get()` and `response.status_code`.

5. **Create a health checker for three application URLs.**  
   Hint: Use a dictionary, for loop, requests and exception handling.

## 19. Day 24 knowledge test

**Test your knowledge: 0/5 answered**

**1. Which Python module provides socket programming?**

- os
- socket
- json
- time

**2. Which socket type is typically used for TCP?**

- SOCK_DGRAM
- SOCK_STREAM
- SOCK_RAW
- AF_INET

**3. Which port is commonly used by SSH?**

- 80
- 443
- 22
- 8080

**4. Which requests function sends an HTTP GET request?**

- `requests.post()`
- `requests.get()`
- `requests.put()`
- `requests.delete()`

**5. What does HTTP 503 mean?**

- OK
- Not Found
- Unauthorized
- Service Unavailable

**Submit answers** (self-check; no answer key was supplied in the lesson text).

## 20. Day 24 completion checklist

**Course progress: 0%**

- [ ] Understand IP addresses and ports
- [ ] Understand TCP and UDP
- [ ] Practised Python socket programming
- [ ] Created TCP server and client
- [ ] Created UDP server and client
- [ ] Practised HTTP GET and POST
- [ ] Understood network timeout handling
- [ ] Completed application health checker
- [ ] Practised Linux networking commands
- [ ] Reviewed interview questions
