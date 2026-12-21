# **Day 30 – Complete Python DevOps Automation Project**

Final day of your 30-day course

Today, we will combine your Python knowledge with real DevOps tools and build a practical **Python DevOps Automation Framework** on Ubuntu 24.04.

By the end of this project, you will have a Python CLI tool that can:

1. Monitor CPU, memory and disk usage.
2. Check application URLs and network connectivity.
3. Monitor Docker containers.
4. Monitor Kubernetes namespaces, pods and deployments.
5. Monitor Jenkins jobs and build status.
6. Generate JSON reports and timestamped logs.
7. Run selected checks independently or together.
8. Return proper exit codes for CI/CD pipelines.

We will use read-only monitoring operations by default. The project will not stop containers, delete Kubernetes resources, or trigger Jenkins builds.

## **1. Project architecture**

**Python DevOps Automation Framework**

main.py – CLI entry point

**System Monitor**

CPU, RAM, disk

**Network Check**

HTTP, connectivity

**Docker Monitor**

Container status

**Kubernetes Monitor**

Pods, deployments

**Jenkins Monitor**

Jobs, build results

**Report Generator**

JSON, log files

**Final Monitoring Report**

Terminal output · reports/devops_report.json · logs/

## **2. Create the project directory**

Open your Ubuntu 24.04 terminal.

```
mkdir -p ~/python-devops/day30
cd ~/python-devops/day30
```

Create the virtual environment:

```
sudo apt update
sudo apt install python3-venv python3-pip -y

python3 -m venv .venv
source .venv/bin/activate
```

Upgrade pip and install the required libraries:

```
python -m pip install --upgrade pip

python -m pip install psutil requests docker kubernetes PyYAML
```

Verify:

```
python --version
python -m pip list
```

**Why use a virtual environment?**

It isolates project dependencies from Ubuntu's system Python and prevents package conflicts.

## **3. Create the project structure**

Run:

```
mkdir -p monitors reports logs config tests
touch main.py config.py
touch monitors/__init__.py
touch monitors/system_monitor.py
touch monitors/network_check.py
touch monitors/docker_monitor.py
touch monitors/kubernetes_monitor.py
touch monitors/jenkins_monitor.py
touch monitors/report.py
touch tests/__init__.py
touch tests/test_status.py
touch .gitignore
```

Your directory structure:

```
day30/
│
├── main.py
├── config.py
├── .gitignore
│
├── config/
│   └── config.yaml
│
├── monitors/
│   ├── __init__.py
│   ├── system_monitor.py
│   ├── network_check.py
│   ├── docker_monitor.py
│   ├── kubernetes_monitor.py
│   ├── jenkins_monitor.py
│   └── report.py
│
├── reports/
├── logs/
└── tests/
    ├── __init__.py
    └── test_status.py
```

## **4. Configuration file**

Create:

```
nano config/config.yaml
```

Add:

```

system:
  cpu_warning: 75
  memory_warning: 80
  disk_warning: 80

network:
  urls:
    - "http://127.0.0.1:8080/"

jenkins:
  enabled: false

docker:
  enabled: true

kubernetes:
  enabled: true

```

Explanation:

- `cpu_warning`: CPU usage warning threshold.
- `memory_warning`: Memory warning threshold.
- `disk_warning`: Disk warning threshold.
- `urls`: Application endpoints to check.
- Docker and Kubernetes monitoring can be disabled if those tools are unavailable.
- Jenkins is disabled until you configure its credentials.

The URL above assumes a Tomcat application is reachable on the same Ubuntu machine. Because your Tomcat setup is on a separate server, replace it with your authorized Tomcat server URL when testing that application.

## **5. Create config.py**

This file loads YAML configuration.

```
nano config.py
```

```
from pathlib import Pathimport yamlBASE_DIR = Path(__file__).resolve().parentCONFIG_FILE = BASE_DIR / "config" / "config.yaml"def load_config():    with CONFIG_FILE.open("r", encoding="utf-8") as file:        return yaml.safe_load(file) or {}def get_config():    return load_config()
```

Explanation:

- `Path`: handles filesystem paths.
- `yaml.safe_load()`: reads YAML safely.
- `load_config()`: loads the configuration.
- `get_config()`: returns the configuration dictionary.

## **6. System monitoring module**

This module monitors the actual Ubuntu machine running the script.

Create:

```
nano monitors/system_monitor.py
```

```
import psutilimport shutilfrom datetime import datetime, timezonedef get_system_metrics():    cpu = psutil.cpu_percent(interval=1)    memory = psutil.virtual_memory()    disk = shutil.disk_usage("/")    return {        "checked_at": datetime.now(timezone.utc).isoformat(),        "hostname": __import__("socket").gethostname(),        "cpu_percent": cpu,        "memory_percent": memory.percent,        "memory_total_gb": round(memory.total / (1024 ** 3), 2),        "disk_percent": round(            disk.used / disk.total * 100, 2        ),        "disk_total_gb": round(disk.total / (1024 ** 3), 2)    }def check_system(config):    metrics = get_system_metrics()    cpu_limit = config.get("cpu_warning", 75)    memory_limit = config.get("memory_warning", 80)    disk_limit = config.get("disk_warning", 80)    alerts = []    if metrics["cpu_percent"] >= cpu_limit:        alerts.append("High CPU usage")    if metrics["memory_percent"] >= memory_limit:        alerts.append("High memory usage")
```

**How it works:**

| Python function           | Purpose                  |
| ------------------------- | ------------------------ |
| `psutil.cpu_percent()`    | CPU utilization          |
| `psutil.virtual_memory()` | RAM information          |
| `shutil.disk_usage("/")`  | Root filesystem usage    |
| `datetime.now()`          | UTC timestamp            |
| `config.get()`            | Reads threshold settings |

Example output (illustrative; your actual metrics will differ):

```
{
  "hostname": "ubuntu-server",
  "cpu_percent": 22.5,
  "memory_percent": 46.2,
  "disk_percent": 51.8,
  "alerts": [],
  "status": "HEALTHY"
}
```

## **7. Network and application health monitoring**

Create:

```
nano monitors/network_check.py
```

```
import requestsimport timedef check_url(url):    start = time.perf_counter()    try:        response = requests.get(            url,            timeout=10,            allow_redirects=True        )        latency = round(            (time.perf_counter() - start) * 1000, 2        )        response.raise_for_status()        return {            "url": url,            "status_code": response.status_code,            "latency_ms": latency,            "status": "HEALTHY"        }    except requests.Timeout:        return {            "url": url,            "status": "TIMEOUT"        }    except requests.RequestException as error:        return {            "url": url,
```

Important:

- `requests.get()` sends an HTTP GET request.
- `timeout=10` prevents waiting indefinitely.
- `perf_counter()` calculates response time.
- `raise_for_status()` treats HTTP error responses as failures.
- Redirects are followed; the final HTTP response is checked.

Test your Tomcat URL from Ubuntu:

```
curl -I http://YOUR_TOMCAT_SERVER_IP:8080/
```

Replace `YOUR_TOMCAT_SERVER_IP` with your authorized server address. Make sure the firewall allows the connection.

## **8. Docker monitoring module**

This module lists containers. It does not start, stop or delete anything.

Create:

```
nano monitors/docker_monitor.py
```

```
import dockerdef check_docker():    try:        client = docker.from_env()        client.ping()        containers = client.containers.list(all=True)        results = []        for container in containers:            container.reload()            results.append({                "name": container.name,                "status": container.status,                "image": container.image.tags            })        return {            "status": "HEALTHY",            "containers": results        }    except docker.errors.DockerException as error:        return {            "status": "UNAVAILABLE",            "error": str(error),            "containers": []        }
```

Test Docker:

```
sudo systemctl status docker
docker ps -a
```

If your user does not have Docker socket permissions, you can test using `sudo` for the Docker CLI, or configure appropriate Docker access. Membership in the Docker group grants powerful, effectively root-level access, so don't add users casually.

## **9. Kubernetes monitoring module**

This module reads Kubernetes cluster information using your existing kubeconfig.

Create:

```
nano monitors/kubernetes_monitor.py
```

```
from kubernetes import client, configfrom kubernetes.config.config_exception import ConfigExceptionfrom kubernetes.client.exceptions import ApiExceptiondef check_kubernetes():    try:        config.load_kube_config()        v1 = client.CoreV1Api()        apps = client.AppsV1Api()        namespaces = v1.list_namespace()        pods = v1.list_pod_for_all_namespaces()        deployments = apps.list_deployment_for_all_namespaces()        pod_results = []        for pod in pods.items:            pod_results.append({                "name": pod.metadata.name,                "namespace": pod.metadata.namespace,                "phase": pod.status.phase            })        deployment_results = []        for deployment in deployments.items:            deployment_results.append({                "name": deployment.metadata.name,                "namespace": deployment.metadata.namespace,                "desired": deployment.spec.replicas or 0,                "ready": deployment.status.ready_replicas or 0            })        return {
```

Check whether your cluster is available:

```
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
```

If you have not configured a cluster, the Python module will report it as unavailable rather than stopping the entire monitoring framework.

Note: `HEALTHY` here means the API query succeeded. You should separately inspect pod phases, readiness, restarts and deployment replica counts to assess workload health.

## **10. Jenkins monitoring module**

We will use Jenkins REST API with read-only GET requests.

First, configure environment variables in your terminal:

```
export JENKINS_URL="http://YOUR_JENKINS_SERVER:8080"
export JENKINS_USER="YOUR_JENKINS_USERNAME"

read -rsp "Enter Jenkins API token: " JENKINS_TOKEN
export JENKINS_TOKEN
echo
```

Create:

```
nano monitors/jenkins_monitor.py
```

```
import osimport requestsdef check_jenkins():    url = os.getenv("JENKINS_URL")    username = os.getenv("JENKINS_USER")    token = os.getenv("JENKINS_TOKEN")    if not all([url, username, token]):        return {            "status": "UNAVAILABLE",            "error": "Jenkins environment variables not configured"        }    try:        response = requests.get(            f"{url.rstrip('/')}/api/json",            auth=(username, token),            params={"tree": "jobs[name,color]"},            timeout=15        )        response.raise_for_status()        data = response.json()        jobs = []        for job in data.get("jobs", []):            jobs.append({                "name": job.get("name"),                "color": job.get("color")            })        return {            "status": "HEALTHY",
```

Jenkins job colors are useful indicators, but the latest build result is more authoritative. A job may be building, disabled or not yet built, so don't interpret every color as a simple success/failure.

For production, use HTTPS, a dedicated Jenkins account with only the required read permissions, and a securely managed API token.

## **11. Report generator**

Create:

```
nano monitors/report.py
```

```
import jsonimport loggingfrom pathlib import Pathfrom datetime import datetime, timezoneBASE_DIR = Path(__file__).resolve().parent.parentREPORT_DIR = BASE_DIR / "reports"LOG_DIR = BASE_DIR / "logs"REPORT_DIR.mkdir(exist_ok=True)LOG_DIR.mkdir(exist_ok=True)logging.basicConfig(    filename=LOG_DIR / "devops_automation.log",    level=logging.INFO,    format="%(asctime)s %(levelname)s %(message)s")def save_report(results):    timestamp = datetime.now(timezone.utc)    report = {        "generated_at": timestamp.isoformat(),        "results": results    }    filename = (        REPORT_DIR /        f"devops_report_{timestamp.strftime('%Y%m%d_%H%M%S')}.json"    )    with filename.open("w", encoding="utf-8") as file:        json.dump(report, file, indent=4)    logging.info("Monitoring report generated: %s", filename)
```

This creates timestamped JSON reports and a persistent log file.

## **12. Main Python application**

This is the central file. It connects all monitoring modules.

Create:

```
nano main.py
```

```
import argparseimport jsonimport sysfrom config import get_configfrom monitors.system_monitor import check_systemfrom monitors.network_check import check_networkfrom monitors.docker_monitor import check_dockerfrom monitors.kubernetes_monitor import check_kubernetesfrom monitors.jenkins_monitor import check_jenkinsfrom monitors.report import save_reportdef run_check(name, function):    print(f"\nChecking {name}...")    try:        result = function()        print(json.dumps(result, indent=4))        return result    except Exception as error:        print(f"{name} failed: {error}")        return {            "status": "FAILED",            "error": str(error)        }def main():    parser = argparse.ArgumentParser(        description="Python DevOps Automation Framework"    )    parser.add_argument(        "module",
```

**Important implementation detail:** An unavailable optional integration is not automatically considered a failure in this first version. It is reported as `UNAVAILABLE`. For a production pipeline, decide which integrations are mandatory and make their unavailable status fail the pipeline if required.

## **13. Run your project**

Activate your virtual environment:

```
cd ~/python-devops/day30
source .venv/bin/activate
```

Run individual checks:

```
python main.py system
python main.py network
python main.py docker
python main.py kubernetes
python main.py jenkins
```

Run all checks:

```
python main.py all
```

Example output (illustrative):

```
Checking System Monitoring...

{
    "hostname": "ubuntu-server",
    "cpu_percent": 22.5,
    "memory_percent": 46.2,
    "disk_percent": 51.8,
    "alerts": [],
    "status": "HEALTHY"
}

Checking Docker Monitoring...
{
    "status": "HEALTHY",
    "containers": []
}

================================
PYTHON DEVOPS AUTOMATION REPORT
================================

Overall result: COMPLETED
```

Check generated reports:

```
ls -lh reports/
cat reports/devops_report_*.json
```

Check logs:

```
tail -f logs/devops_automation.log
```

## **14. Add requirements.txt**

Create the dependency file:

```
nano requirements.txt
```

Add:

```
psutil
requests
docker
kubernetes
PyYAML
```

In future, you can install all dependencies using:

```
python -m pip install -r requirements.txt
```

## **15. Add .gitignore**

Create or edit:

```
nano .gitignore
```

Add:

```
.venv/
__pycache__/
*.pyc

.env
*.pem
*.key

logs/*.log
reports/*.json

.pytest_cache/
.coverage
```

**Why?** Your virtual environment, generated reports, logs and private credentials should not be committed to GitHub.

## **16. Write a unit test**

Python provides a built-in testing framework called `unittest`.

Create:

```
nano tests/test_status.py
```

Add:

```
import unittestfrom unittest.mock import patchfrom monitors.system_monitor import check_systemclass TestSystemMonitor(unittest.TestCase):    @patch("monitors.system_monitor.get_system_metrics")    def test_healthy_system(self, mock_metrics):        mock_metrics.return_value = {            "cpu_percent": 30,            "memory_percent": 40,            "disk_percent": 50        }        result = check_system({            "cpu_warning": 75,            "memory_warning": 80,            "disk_warning": 80        })        self.assertEqual(result["status"], "HEALTHY")        self.assertEqual(result["alerts"], [])    @patch("monitors.system_monitor.get_system_metrics")    def test_high_cpu_warning(self, mock_metrics):        mock_metrics.return_value = {            "cpu_percent": 95,            "memory_percent": 40,            "disk_percent": 50        }        result = check_system({            "cpu_warning": 75,
```

Run the tests:

```
python -m unittest discover -s tests -v
```

Expected output:

```
test_healthy_system ... ok
test_high_cpu_warning ... ok

Ran 2 tests

OK
```

**What did we learn?**

- `unittest.TestCase`: creates a test class.
- `@patch`: replaces the real monitoring function with controlled test data.
- `assertEqual()`: compares expected and actual results.
- `assertIn()`: checks whether an item exists in a list.

Mocking allows you to test monitoring logic without changing your actual server resources.

## **17. Integrate the project with Jenkins CI/CD**

Now we will connect the Python project to Jenkins.

Your pipeline will:

1. Get source code from GitHub.
2. Create a Python virtual environment.
3. Install dependencies.
4. Execute unit tests.
5. Run system monitoring.
6. Fail if the required checks return a non-zero exit code.

Create a file named `Jenkinsfile`:

```
nano Jenkinsfile
```

Add:

```

pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python Setup') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Unit Testing') {
            steps {
                sh '''
                    .venv/bin/python -m unittest discover -s tests -v
                '''
            }
        }

        stage('System Monitoring') {
            steps {
                sh '''
                    .venv/bin/python main.py system
                '''
            }
        }
    }

    post {
        success {
            echo 'Python DevOps automation completed successfully.'
        }

        failure {
            echo 'Python DevOps automation failed. Check console output.'
        }

        always {
            echo 'Monitoring pipeline execution completed.'
        }
    }
}

```

**Jenkins practical steps**

1. Push the project to your GitHub repository.
2. Open Jenkins.
3. Select **New Item**.
4. Enter `Python-DevOps-Automation`.
5. Select **Pipeline**.
6. Configure your GitHub repository under Pipeline SCM.
7. Set the script path to `Jenkinsfile`.
8. Save and select **Build Now**.
9. Open Console Output to inspect each stage.

The Jenkins agent must have Python 3, `venv` support and permission to access the required resources.

Your initial pipeline runs system monitoring only. You can later add Docker, Kubernetes and Jenkins API checks as separate stages, with the appropriate permissions and credentials.

## **18. Push your project to GitHub**

First, initialize Git:

```
git init
git add .
git status
git commit -m "Complete Python DevOps automation framework"
```

Set your remote repository using the actual URL of your GitHub repository:

```
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git branch -M main
git push -u origin main
```

Verify:

```
git status
git log --oneline
```

Never commit Jenkins tokens, AWS access keys, private SSH keys or passwords.

## **19. Troubleshooting guide**

| Problem                       | Possible reason                        | Solution                                       |
| ----------------------------- | -------------------------------------- | ---------------------------------------------- |
| `ModuleNotFoundError`         | Dependency missing                     | Activate venv and install requirements         |
| Docker connection error       | Docker daemon unavailable              | Check `sudo systemctl status docker`           |
| Docker permission denied      | Socket access issue                    | Review Docker permissions                      |
| Kubernetes connection refused | Cluster unavailable                    | Run `kubectl get nodes`                        |
| Kubernetes 403                | Insufficient RBAC permissions          | Check service account permissions              |
| Jenkins 401                   | Incorrect username/token               | Verify credentials                             |
| Jenkins 403                   | Insufficient permissions or CSRF issue | Check Jenkins permissions and API requirements |
| Network timeout               | Server unreachable or slow             | Check IP, firewall and timeout                 |
| YAML error                    | Incorrect indentation                  | Validate YAML formatting                       |
| JSON error                    | Invalid JSON file                      | Check commas, quotes and brackets              |
| Jenkins pipeline failed       | Test or script returned non-zero       | Inspect Console Output                         |

Useful commands:

```
python --version
python -m pip list
docker ps -a
kubectl get nodes
kubectl get pods -A
sudo systemctl status jenkins
sudo systemctl status docker
```

## **20. Real-time DevOps scenario**

Imagine you are working as a DevOps Engineer.

Your team asks you to check:

- Whether the Ubuntu server has high CPU usage.
- Whether the Tomcat application is responding.
- Whether Docker containers are running.
- Whether Kubernetes deployments have ready replicas.
- Whether Jenkins jobs are reporting failures.

Your framework runs these checks and generates a report.

**Example monitoring report**

Ubuntu server

HEALTHY

Tomcat application

HEALTHY

Docker

HEALTHY

Kubernetes

UNAVAILABLE

Jenkins

HEALTHY

Illustrative report only, not live monitoring results.

The generated JSON file can be consumed by another monitoring system, reporting tool or future dashboard.

## **21. Practical assignments**

Try these assignments independently.

**Project completion tracker**

0/12 completed

Create the project directory and virtual environment.

Install all Python dependencies.

Load CPU, memory and disk thresholds from YAML.

Check your actual Ubuntu system resources.

Check your separate Tomcat server URL.

List Docker containers using Python.

List Kubernetes pods using Python.

Connect to Jenkins using an API token.

Generate timestamped JSON reports.

Write and execute unit tests.

Push the project to GitHub.

Execute the project through Jenkins.

## **22. Python DevOps interview questions and answers**

**1. Why is Python used in DevOps?**

Python automates infrastructure monitoring, deployments, API interactions, cloud operations and CI/CD tasks.

**2. What is a virtual environment?**

An isolated Python environment used to manage project-specific dependencies.

**3. What is psutil?**

A Python library used to monitor CPU, memory, disk, processes and network statistics.

**4. What is the difference between&#x20;**`requests.get()`**&#x20;and&#x20;**`requests.post()`**?**

GET retrieves information; POST generally submits data or requests creation of a resource.

**5. What is REST API?**

An architectural style for communication between systems using resources and HTTP methods.

**6. What is JSON?**

A lightweight data-interchange format used for transmitting structured data.

**7. What is YAML?**

A human-readable data serialization format commonly used for configuration files.

**8. What is Boto3?**

The AWS SDK for Python.

**9. What is Paramiko?**

A Python library used for SSH connections and remote command execution.

**10. What is Docker SDK for Python?**

A library that allows Python programs to interact with Docker Engine.

**11. What is Kubernetes Python client?**

A library that allows Python programs to communicate with the Kubernetes API.

**12. How do you monitor Jenkins using Python?**

Use the Jenkins REST API with authenticated HTTP requests.

**13. What is exception handling?**

Handling runtime errors using `try`, `except`, `else` and `finally`.

**14. What is subprocess?**

A Python module for executing external operating-system commands.

**15. What is the difference between&#x20;**`return`**&#x20;and&#x20;**`print()`**?**

`return` sends a value back to the caller; `print()` displays information.

**16. Why use logging instead of print?**

Logging provides severity levels, timestamps, persistent output and configurable handlers.

**17. What is a Python decorator?**

A function that wraps another function to extend or modify its behavior.

**18. Why should credentials not be hardcoded?**

Hardcoded credentials can leak through source code, Git history and logs.

**19. How can Python integrate with Jenkins?**

Through REST API calls, command execution in pipeline stages and Python-based test scripts.

**20. How can Python help with server monitoring?**

It can collect CPU, memory, disk and network information, apply thresholds and generate alerts and reports.

## **23. Final knowledge assessment**

**Final quiz**

0/5 answered

**1. Which library monitors CPU and RAM?**

requests

psutil

PyYAML

**2. Which method sends an HTTP GET request?**

requests.get()

requests.put()

requests.delete()

**3. Which Python library communicates with Docker Engine?**

Paramiko

docker

datetime

**4. Which file commonly stores a Jenkins pipeline?**

Jenkinsfile

Dockerfile

requirements.txt

**5. Which function writes Python data to a JSON file?**

json.loads()

json.load()

json.dump()

Submit answers

## **24. How to explain this project in a DevOps interview**

You can describe your project like this:

**Project: Python-Based DevOps Automation and Monitoring Framework**

Developed a modular Python automation framework on Ubuntu 24.04 to monitor Linux system resources, application endpoints, Docker containers, Kubernetes workloads and Jenkins jobs.

**Technologies:** Python 3, Ubuntu Linux, psutil, Requests, Docker SDK, Kubernetes Python Client, Jenkins REST API, YAML, JSON, Git, GitHub and Jenkins.

**Responsibilities and implementation:**

- Automated CPU, memory and disk monitoring using Python.
- Implemented HTTP application health checks and response-time measurement.
- Integrated Docker and Kubernetes APIs for infrastructure monitoring.
- Integrated Jenkins REST API for CI/CD job monitoring.
- Implemented exception handling, structured logging and JSON report generation.
- Created unit tests using Python unittest.
- Integrated the automation framework into a Jenkins pipeline.
- Used Git and GitHub for source-code management.

**Outcome:** Developed a reusable, modular monitoring framework that consolidates multiple DevOps checks and produces structured reports for operational visibility.

Only claim the integrations and pipeline stages you have actually implemented and tested.

## **25. Final 30-day course completion**

30-day course completed

You have covered the following learning areas:

| Days  | Topics                                                                    |
| ----- | ------------------------------------------------------------------------- |
| 1–5   | Python fundamentals, strings and lists                                    |
| 6–10  | Collections, conditions, loops and functions                              |
| 11–15 | Function arguments, functional programming, modules, exceptions and files |
| 16–20 | Filesystem automation, OOP, standard library and regex                    |
| 21–25 | JSON, YAML, subprocess, monitoring, networking and REST APIs              |
| 26–30 | SSH, AWS, Docker, Kubernetes, Jenkins and final project                   |
