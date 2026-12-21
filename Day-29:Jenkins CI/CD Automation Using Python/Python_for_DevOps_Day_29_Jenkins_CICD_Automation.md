# Day 29 – Jenkins CI/CD Automation Using Python

**Day 29 of 30**  
**Advanced DevOps practicals**

## 1. Today's learning objectives

Today we will learn how to automate Jenkins using Python.

You will learn:

1. What Jenkins API is and how it works.
2. How to connect Python to Jenkins.
3. How to install the Jenkins Python library.
4. How to authenticate securely.
5. How to list Jenkins jobs.
6. How to trigger Jenkins builds.
7. How to check build status.
8. How to retrieve console output.
9. How to identify failed builds.
10. How to automate Jenkins monitoring.
11. How to integrate Python automation with your Jenkins CI/CD pipeline.

**Real-time DevOps scenario:** You are managing a Jenkins server that builds and deploys your Java application. Your manager wants an automated Python report showing all Jenkins jobs, their latest build numbers, build results and failures.

We will use a Jenkins server as the target. The examples use placeholders for its URL and credentials; replace them with your own authorized Jenkins details.

## 2. What is Jenkins?

Jenkins is an automation server used to build, test and deploy applications.

Common Jenkins activities:

- Source-code checkout from GitHub.
- Maven builds.
- Unit testing.
- Docker image creation.
- Kubernetes deployment.
- Application deployment to Tomcat.
- Notifications and monitoring.

### Jenkins CI/CD workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Python Automation
    |
    +------> List Jenkins Jobs
    |
    +------> Trigger Builds
    |
    +------> Check Build Status
    |
    +------> Retrieve Console Logs
    |
    v
Monitoring Report
```

## 3. What is Jenkins API?

Jenkins provides an HTTP-based Remote Access API.

Python can communicate with Jenkins using HTTP requests.

For example:

```text
http://JENKINS_SERVER:8080/api/json
```

This endpoint returns Jenkins information in JSON format, subject to authentication and permissions.

### Common Jenkins API endpoints

| Endpoint | Purpose |
|---|---|
| `/api/json` | Jenkins information |
| `/job/JOB_NAME/api/json` | Job details |
| `/job/JOB_NAME/lastBuild/api/json` | Latest build information |
| `/job/JOB_NAME/BUILD_NUMBER/api/json` | Specific build details |
| `/job/JOB_NAME/lastBuild/consoleText` | Latest build console output |
| `/job/JOB_NAME/build` | Trigger a build without parameters |
| `/job/JOB_NAME/buildWithParameters` | Trigger a parameterized build |

If a job is inside folders, its URL includes the folder path, for example:

```text
/job/Department/job/Department-Management/api/json
```

## 4. Prepare Ubuntu 24.04 environment

Create the Day 29 workspace:

```bash
mkdir -p ~/python-devops/day29
cd ~/python-devops/day29
```

Create virtual environment:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install required packages:

```bash
python -m pip install jenkinsapi requests
```

We will use:

- `jenkinsapi`: Jenkins job and build interaction.
- `requests`: HTTP communication with Jenkins API.
- `os`: Reading environment variables.
- `json`: Processing JSON responses.
- `time`: Waiting for build completion.
- `datetime`: Recording monitoring timestamps.

Verify installation:

```bash
python -c "import requests, jenkinsapi; print('Libraries installed')"
```

## 5. Prepare Jenkins authentication

For Jenkins automation, use a dedicated Jenkins user with only the permissions required for the task.

### Step 1 – Identify your Jenkins URL

For example:

```text
http://192.168.1.100:8080
```

Replace this with your actual Jenkins URL.

If Jenkins is running on your local machine:

```text
http://localhost:8080
```

If Jenkins runs on another Ubuntu server, use that server's reachable hostname or IP.

### Step 2 – Generate Jenkins API token

In Jenkins:

1. Log in using your authorized Jenkins user.
2. Open your user profile.
3. Go to **Security**.
4. Find API Token.
5. Generate a new token.
6. Copy the token and store it securely.

Jenkins API tokens are preferable to putting your account password into scripts.

### Step 3 – Set environment variables

For this terminal session:

```bash
export JENKINS_URL="http://YOUR_JENKINS_SERVER:8080"
export JENKINS_USER="YOUR_JENKINS_USERNAME"
```

Enter the API token without displaying it in your terminal history:

```bash
read -rsp "Jenkins API token: " JENKINS_TOKEN
export JENKINS_TOKEN
echo
```

Verify that the variables are set without printing the token:

```bash
echo "$JENKINS_URL"
echo "$JENKINS_USER"
```

**Security:** Do not commit tokens to GitHub, print them in logs or put them directly into Python source code. For persistent and production use, prefer Jenkins credentials or a secrets manager.

## 6. Practical 1 – Connect Python to Jenkins

Create:

```bash
nano jenkins_connect.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

jenkins_url = jenkins_url.rstrip("/")

try:
    response = requests.get(
        f"{jenkins_url}/api/json",
        auth=(username, api_token),
        timeout=15
    )
    response.raise_for_status()
    data = response.json()

    print("Jenkins connection successful")
    print("Jenkins Mode:", data.get("mode"))
    print("Jenkins Description:", data.get("description"))
    print("Jenkins URL:", jenkins_url)

except requests.exceptions.Timeout:
    print("Connection timed out")
except requests.exceptions.RequestException as error:
    print("Jenkins request failed:", error)
```

Run:

```bash
python jenkins_connect.py
```

Expected illustrative output:

```text
Jenkins connection successful
Jenkins Mode: NORMAL
Jenkins Description: Jenkins CI Server
Jenkins URL: http://YOUR_JENKINS_SERVER:8080
```

### Explanation

| Python code | Purpose |
|---|---|
| `os.getenv()` | Reads environment variables |
| `requests.get()` | Sends HTTP GET request |
| `auth=(username, api_token)` | Authenticates using Jenkins user and API token |
| `timeout=15` | Waits up to 15 seconds |
| `raise_for_status()` | Raises an exception for HTTP error responses |
| `response.json()` | Converts JSON response into Python dictionary |

**Troubleshooting:** If you receive HTTP 403, check the Jenkins user's permissions and CSRF configuration. If you receive HTTP 401, check the username and API token.

## 7. Practical 2 – List all Jenkins jobs

Now we will retrieve all Jenkins jobs using Python.

Create:

```bash
nano list_jobs.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = f"{jenkins_url}/api/json"

try:
    response = requests.get(
        url,
        auth=(username, api_token),
        params={"tree": "jobs[name,color,url]"},
        timeout=15
    )
    response.raise_for_status()
    data = response.json()

    print("=" * 60)
    print("JENKINS JOB INVENTORY")
    print("=" * 60)

    for job in data.get("jobs", []):
        print("Job Name:", job["name"])
        print("Job URL:", job["url"])
        print("Job Status:", job["color"])
        print("-" * 60)

except requests.exceptions.RequestException as error:
    print("Unable to retrieve Jenkins jobs:", error)
```

Run:

```bash
python list_jobs.py
```

Example output:

```text
============================================================
JENKINS JOB INVENTORY
============================================================
Job Name: Department-Management
Job URL: http://jenkins:8080/job/Department-Management/
Job Status: blue
------------------------------------------------------------
Job Name: Docker-Build
Job URL: http://jenkins:8080/job/Docker-Build/
Job Status: red
------------------------------------------------------------
```

### Understand Jenkins job colors

| Color | Meaning |
|---|---|
| `blue` | Last build successful |
| `red` | Last build failed |
| `yellow` | Last build unstable |
| `grey` | No successful build yet or not built |
| `disabled` | Job disabled |
| `blue_anime` | Build running after a successful build |
| `red_anime` | Build running after a failed build |

Jenkins can use a different color convention depending on its theme and configuration. Treat the color as a visual status indicator, not a substitute for checking build results.

## 8. Practical 3 – Get Jenkins job details

Suppose you want to retrieve details of a particular job called `Department-Management`.

Create:

```bash
nano job_details.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

job_name = "Department-Management"
url = f"{jenkins_url}/job/{job_name}/api/json"

try:
    response = requests.get(
        url,
        auth=(username, api_token),
        params={
            "tree": "name,buildable,lastBuild[number,result,url]"
        },
        timeout=15
    )
    response.raise_for_status()
    job = response.json()

    print("Job Name:", job.get("name"))
    print("Buildable:", job.get("buildable"))

    last_build = job.get("lastBuild")
    if last_build:
        print("Last Build Number:", last_build.get("number"))
        print("Last Build Result:", last_build.get("result"))
        print("Last Build URL:", last_build.get("url"))
    else:
        print("No build has run for this job yet")

except requests.exceptions.RequestException as error:
    print("Unable to retrieve job details:", error)
```

Run:

```bash
python job_details.py
```

**Note:** This simple example assumes a top-level job without spaces or folders. For jobs inside folders, construct the nested Jenkins job URL correctly and URL-encode individual job path segments.

## 9. Practical 4 – Trigger a Jenkins build using Python

**This sends a real build request.**

Now we will trigger a Jenkins job from Python.

Imagine your Jenkins job is:

```text
Department-Management
```

Create:

```bash
nano trigger_build.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

job_name = "Department-Management"
url = f"{jenkins_url}/job/{job_name}/build"

session = requests.Session()
session.auth = (username, api_token)

try:
    response = session.post(url, timeout=15)

    if response.status_code in (200, 201, 202):
        print("Build trigger request submitted")
        print("HTTP Status:", response.status_code)
        print("Queue URL:", response.headers.get("Location"))
    else:
        response.raise_for_status()

except requests.exceptions.RequestException as error:
    print("Unable to trigger build:", error)
```

Run:

```bash
python trigger_build.py
```

Expected illustrative output:

```text
Build trigger request submitted
HTTP Status: 201
Queue URL: http://jenkins:8080/queue/item/123/
```

The exact HTTP response and queue URL can vary.

### Important: CSRF crumb

Some Jenkins configurations require a CSRF crumb for POST requests.

If your build request returns HTTP 403, inspect the response. If it indicates a missing crumb, obtain one from Jenkins and send it with your POST request.

Add this before the build request:

```python
crumb_response = session.get(
    f"{jenkins_url}/crumbIssuer/api/json",
    timeout=15
)
crumb_response.raise_for_status()
crumb_data = crumb_response.json()

session.headers.update({
    crumb_data["crumbRequestField"]: crumb_data["crumb"]
})
```

Then execute the POST request.

Some Jenkins versions/configurations exempt API-token-authenticated requests from CSRF crumb checks. Do not disable Jenkins CSRF protection just to make a script work.

## 10. Practical 5 – Trigger parameterized Jenkins builds

Sometimes a Jenkins job accepts parameters.

For example:

- Environment: development, testing or production.
- Application version: 1.0, 2.0.
- Deployment type: Docker or Tomcat.

The endpoint is:

```text
/job/JOB_NAME/buildWithParameters
```

Create:

```bash
nano parameterized_build.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

job_name = "Department-Management"
url = f"{jenkins_url}/job/{job_name}/buildWithParameters"

parameters = {
    "ENVIRONMENT": "development",
    "APP_VERSION": "1.0",
    "DEPLOYMENT_TYPE": "tomcat"
}

session = requests.Session()
session.auth = (username, api_token)

try:
    response = session.post(
        url,
        data=parameters,
        timeout=15
    )
    response.raise_for_status()

    print("Parameterized build request submitted")
    print("Queue URL:", response.headers.get("Location"))

except requests.exceptions.RequestException as error:
    print("Unable to submit parameterized build:", error)
```

Run:

```bash
python parameterized_build.py
```

**Important:** The Jenkins job must actually define these parameter names. Use the exact parameter names configured in your Jenkins job.

For production deployments, do not allow a script to select production and deploy automatically without the appropriate approvals and authorization.

## 11. Practical 6 – Check the latest Jenkins build status

Now let's check whether the latest build was successful or failed.

Create:

```bash
nano build_status.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

job_name = "Department-Management"
url = f"{jenkins_url}/job/{job_name}/lastBuild/api/json"

try:
    response = requests.get(
        url,
        auth=(username, api_token),
        timeout=15
    )
    response.raise_for_status()
    build = response.json()

    number = build.get("number")
    result = build.get("result")
    building = build.get("building")

    print("Build Number:", number)

    if building:
        print("Build Status: RUNNING")
    elif result:
        print("Build Status:", result)
    else:
        print("Build Status: UNKNOWN")

except requests.exceptions.RequestException as error:
    print("Unable to retrieve build status:", error)
```

Run:

```bash
python build_status.py
```

Example output:

```text
Build Number: 15
Build Status: SUCCESS
```

### Important Jenkins build fields

| Field | Meaning |
|---|---|
| `number` | Build number |
| `result` | SUCCESS, FAILURE, UNSTABLE or ABORTED |
| `building` | Whether build is currently running |
| `duration` | Build duration in milliseconds |
| `timestamp` | Build start timestamp in milliseconds |

## 12. Practical 7 – Retrieve Jenkins console output

When a build fails, DevOps Engineers need to investigate its logs.

Create:

```bash
nano console_output.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

job_name = "Department-Management"
url = f"{jenkins_url}/job/{job_name}/lastBuild/consoleText"

try:
    response = requests.get(
        url,
        auth=(username, api_token),
        timeout=30
    )
    response.raise_for_status()

    print("=" * 60)
    print("JENKINS BUILD CONSOLE OUTPUT")
    print("=" * 60)
    print(response.text)

except requests.exceptions.RequestException as error:
    print("Unable to retrieve console output:", error)
```

Run:

```bash
python console_output.py
```

Example output:

```text
Started by user
Running as SYSTEM
Building in workspace

[Pipeline] Start of Pipeline
[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] sh
+ mvn clean package
BUILD SUCCESS
[Pipeline] End of Pipeline
Finished: SUCCESS
```

This is illustrative console output.

### Real-time DevOps use case

If Maven compilation fails, Python can retrieve the Jenkins console output and save it for troubleshooting.

## 13. Practical 8 – Save Jenkins console logs to a file

Modify the previous example.

Create:

```bash
nano save_console_logs.py
```

Code:

```python
import os
import requests
from datetime import datetime

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

job_name = "Department-Management"
url = f"{jenkins_url}/job/{job_name}/lastBuild/consoleText"

try:
    response = requests.get(
        url,
        auth=(username, api_token),
        timeout=30
    )
    response.raise_for_status()

    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    filename = f"jenkins_console_{timestamp}.log"

    with open(filename, "w", encoding="utf-8") as file:
        file.write(response.text)

    print("Console logs saved:", filename)

except requests.exceptions.RequestException as error:
    print("Unable to save console logs:", error)
```

Run:

```bash
python save_console_logs.py
```

Check:

```bash
ls -lh jenkins_console_*.log
```

This creates a local log file. Protect the file because Jenkins console output can contain sensitive information if pipelines print secrets accidentally.

## 14. Practical 9 – Monitor Jenkins build failures

Now let's create an automated monitoring script.

Create:

```bash
nano failed_build_monitor.py
```

Code:

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = f"{jenkins_url}/api/json"

try:
    response = requests.get(
        url,
        auth=(username, api_token),
        params={
            "tree": "jobs[name,lastBuild[number,result,building]]"
        },
        timeout=15
    )
    response.raise_for_status()
    jobs = response.json().get("jobs", [])

    print("=" * 60)
    print("JENKINS FAILED BUILD MONITOR")
    print("=" * 60)

    for job in jobs:
        name = job["name"]
        build = job.get("lastBuild")

        if not build:
            status = "NOT_BUILT"
            number = "N/A"
        elif build.get("building"):
            status = "RUNNING"
            number = build.get("number")
        else:
            status = build.get("result") or "UNKNOWN"
            number = build.get("number")

        print(f"Job: {name} | Build: {number} | Status: {status}")

except requests.exceptions.RequestException as error:
    print("Unable to monitor Jenkins jobs:", error)
```

Run:

```bash
python failed_build_monitor.py
```

Example output:

```text
============================================================
JENKINS FAILED BUILD MONITOR
============================================================
Job: Department-Management | Build: 15 | Status: SUCCESS
Job: Docker-Build | Build: 8 | Status: FAILURE
Job: Kubernetes-Deploy | Build: 3 | Status: RUNNING
```

This example lists top-level jobs. For nested folders, use Jenkins folder-aware job discovery or a suitable recursive API query.

## 15. Practical 10 – Use Jenkins Python library (`jenkinsapi`)

So far we used the `requests` library to communicate with Jenkins REST API.

Now let's understand `jenkinsapi`.

It provides Python classes and methods for working with Jenkins jobs and builds.

Create:

```bash
nano jenkinsapi_example.py
```

Code:

```python
import os
from jenkinsapi.jenkins import Jenkins

jenkins_url = os.getenv("JENKINS_URL")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

try:
    server = Jenkins(
        jenkins_url,
        username=username,
        password=api_token
    )

    print("Connected to Jenkins")

    for job_name, job in server.get_jobs():
        print("Job Name:", job_name)
        print("Last Build Number:", job.get_last_buildnumber())

except Exception as error:
    print("Jenkins error:", error)
```

Run:

```bash
python jenkinsapi_example.py
```

### Difference between `requests` and `jenkinsapi`

| Feature | Requests | JenkinsAPI |
|---|---|---|
| Type | General HTTP library | Jenkins-specific library |
| REST API calls | Yes | Yes, through its abstractions |
| Flexibility | High | Jenkins-focused |
| API control | Direct HTTP requests | Library methods |
| Learning value | Understand HTTP and Jenkins API | Convenient Jenkins operations |

For this course, we use `requests` for most practicals because it makes the underlying Jenkins API communication easier to understand.

## 16. Practical 11 – Complete Jenkins monitoring project

Now let's combine what we learned.

**Project:** Jenkins Job and Build Monitoring System

### Requirements

Our Python program should:

1. Connect to Jenkins.
2. Retrieve all top-level jobs.
3. Retrieve the latest build number.
4. Identify build status.
5. Display running and failed jobs.
6. Generate a JSON report.
7. Exit with a non-zero code if a build has failed.

Create the project directory:

```bash
mkdir -p ~/python-devops/day29/jenkins_monitor
cd ~/python-devops/day29/jenkins_monitor
```

Create:

```bash
nano jenkins_monitor.py
```

**Source lesson note:** The supplied project code ends after `response.raise_for_status()`. The remaining implementation was not included in the source text, so the code below is a completed, working example of the stated requirements.

```python
import os
import sys
import json
import requests
from datetime import datetime, timezone

JENKINS_URL = os.getenv("JENKINS_URL", "").rstrip("/")
USERNAME = os.getenv("JENKINS_USER")
API_TOKEN = os.getenv("JENKINS_TOKEN")


def get_jenkins_jobs():
    if not all([JENKINS_URL, USERNAME, API_TOKEN]):
        raise ValueError("Jenkins environment variables are missing")

    url = f"{JENKINS_URL}/api/json"

    response = requests.get(
        url,
        auth=(USERNAME, API_TOKEN),
        params={
            "tree": "jobs[name,url,lastBuild[number,result,building]]"
        },
        timeout=20
    )
    response.raise_for_status()

    return response.json().get("jobs", [])


def build_job_report(jobs):
    report_jobs = []
    failed_jobs = 0
    running_jobs = 0

    for job in jobs:
        build = job.get("lastBuild")

        if not build:
            build_number = None
            status = "NOT_BUILT"
        else:
            build_number = build.get("number")

            if build.get("building"):
                status = "RUNNING"
                running_jobs += 1
            else:
                status = build.get("result") or "UNKNOWN"

        if status == "FAILURE":
            failed_jobs += 1

        report_jobs.append({
            "job_name": job.get("name"),
            "job_url": job.get("url"),
            "build_number": build_number,
            "status": status
        })

    return {
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "jenkins_url": JENKINS_URL,
        "total_jobs": len(report_jobs),
        "failed_jobs": failed_jobs,
        "running_jobs": running_jobs,
        "jobs": report_jobs
    }


def main():
    try:
        jobs = get_jenkins_jobs()
        report = build_job_report(jobs)

        print("=" * 60)
        print("JENKINS AUTOMATION MONITOR")
        print("=" * 60)

        for job in report["jobs"]:
            print(
                f'{job["job_name"]} | '
                f'Build: {job["build_number"]} | '
                f'Status: {job["status"]}'
            )

        report_file = "jenkins_report.json"

        with open(report_file, "w", encoding="utf-8") as file:
            json.dump(report, file, indent=4)

        print()
        print("Report saved:", report_file)
        print("Total jobs:", report["total_jobs"])
        print("Failed jobs:", report["failed_jobs"])
        print("Running jobs:", report["running_jobs"])

        if report["failed_jobs"] > 0:
            print("Monitoring result: FAILED")
            sys.exit(1)

        print("Monitoring result: SUCCESS")
        sys.exit(0)

    except requests.exceptions.RequestException as error:
        print("Jenkins API error:", error)
        sys.exit(2)
    except (ValueError, OSError) as error:
        print("Monitoring error:", error)
        sys.exit(2)


if __name__ == "__main__":
    main()
```

Run:

```bash
python jenkins_monitor.py
```

Example output:

```text
============================================================
JENKINS AUTOMATION MONITOR
============================================================
Department-Management | Build: 15 | Status: SUCCESS
Docker-Build | Build: 8 | Status: FAILURE
Kubernetes-Deploy | Build: 3 | Status: RUNNING

Report saved: jenkins_report.json
Total jobs: 3
Failed jobs: 1
Running jobs: 1
Monitoring result: FAILED
```

Check JSON report:

```bash
cat jenkins_report.json
```

### Why use `sys.exit(1)`?

Jenkins and other CI/CD systems interpret process exit codes.

| Exit code | Meaning |
|---|---|
| `0` | Successful execution |
| `1` | Monitoring detected a failure |
| `2` | API or monitoring error |

This makes Python useful in automated pipelines.

**Note:** This project checks each job's latest build only. A running build is not treated as a failure. In a production monitoring system, you may also want to report unstable and aborted builds separately.

## 17. Practical 12 – Integrate Python with your Jenkins pipeline

Now let's integrate the monitoring project with Jenkins.

The following Jenkins pipeline checks out a GitHub repository and executes your Python script.

Create `Jenkinsfile`:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                sh '''
                    python3 -m venv .venv

                    .venv/bin/python -m pip install \
                        --upgrade pip

                    .venv/bin/python -m pip install \
                        requests
                '''
            }
        }

        stage('Jenkins Monitoring') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jenkins-monitor-api',
                        usernameVariable: 'JENKINS_USER',
                        passwordVariable: 'JENKINS_TOKEN'
                    )
                ]) {
                    sh '''
                        export JENKINS_URL="http://YOUR_JENKINS_SERVER:8080"

                        .venv/bin/python jenkins_monitor.py
                    '''
                }
            }
        }
    }
}
```

### Configure Jenkins credentials

Create a Jenkins credential:

- Kind: Username with password.
- ID: `jenkins-monitor-api`.
- Username: Your dedicated Jenkins automation user.
- Password: Its Jenkins API token.

The pipeline injects the values into environment variables for the Python process.

**Important:** This example assumes the Jenkins monitoring target is reachable from the agent and that the credential has sufficient read permissions. Avoid making the monitoring job monitor itself unless you have designed for that recursion.

For a production deployment, use HTTPS with certificate verification and an approved secrets-management approach.

## 18. Real-time scenario – Jenkins + Maven + Tomcat Department Management project

Let's connect today's lesson to your Java application deployment workflow.

Imagine your project has this workflow:

```text
GitHub
  |
  v
Jenkins Pipeline
  |
  v
Maven Build
  |
  v
Generate WAR File
  |
  v
Deploy to Tomcat 10.1
  |
  v
Application Health Check
  |
  v
Python Jenkins Monitoring
```

Example Python monitoring tasks:

| Task | Python automation |
|---|---|
| Check latest Jenkins build | Jenkins API |
| Identify Maven build failure | Build result and console logs |
| Check deployment job | Job details |
| Retrieve build logs | Console text API |
| Generate monitoring report | Python JSON |
| Fail monitoring pipeline | Non-zero exit code |

This is a practical combination of Python, Jenkins, GitHub, Maven and Tomcat.

## 19. Troubleshooting Jenkins Python automation

| Problem | Possible reason | What to check |
|---|---|---|
| Connection refused | Jenkins is unavailable | Jenkins service and URL |
| HTTP 401 | Invalid credentials | Username and API token |
| HTTP 403 | Missing permissions or CSRF crumb | Jenkins permissions and crumb |
| HTTP 404 | Incorrect job URL | Job name and folder path |
| Timeout | Network or slow Jenkins | Timeout, connectivity |
| JSON decoding error | Unexpected API response | Response content and status |
| Build trigger not working | Job permission or parameters | Job configuration |
| No build information | Job has never run | Trigger an authorized test build |
| SSL certificate error | Certificate not trusted | Configure trusted CA certificate |

Useful Ubuntu commands:

```bash
sudo systemctl status jenkins
```

```bash
curl -I http://YOUR_JENKINS_SERVER:8080
```

```bash
ss -tlnp | grep 8080
```

Check Jenkins logs:

```bash
sudo journalctl -u jenkins -n 100 --no-pager
```

Check Python packages:

```bash
python -m pip list
```

## 20. Jenkins automation best practices

1. Use API tokens instead of account passwords.
2. Create a dedicated Jenkins automation account.
3. Give the account only required permissions.
4. Store credentials in Jenkins Credentials or an approved secrets manager.
5. Never commit tokens to GitHub.
6. Set HTTP timeouts.
7. Handle HTTP errors properly.
8. Use HTTPS and certificate verification in production.
9. Avoid triggering production builds without authorization and approvals.
10. Save useful monitoring reports.
11. Use structured logging.
12. Avoid printing confidential console output.
13. Handle running builds separately from failed builds.
14. Use retries carefully for temporary network errors.
15. Use non-zero exit codes when a required pipeline check fails.

## 21. Exercises with solutions

### Exercise 1 – Connect to Jenkins

Write a Python program to retrieve Jenkins server information.

**Solution:**

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = f"{jenkins_url}/api/json"

response = requests.get(
    url,
    auth=(username, api_token),
    timeout=15
)
response.raise_for_status()

print(response.json())
```

### Exercise 2 – List all Jenkins jobs

**Solution:**

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = f"{jenkins_url}/api/json"

response = requests.get(
    url,
    auth=(username, api_token),
    params={"tree": "jobs[name]"},
    timeout=15
)
response.raise_for_status()

for job in response.json().get("jobs", []):
    print(job["name"])
```

### Exercise 3 – Check the latest build result

**Solution:**

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = (
    f"{jenkins_url}/job/Department-Management/"
    "lastBuild/api/json"
)

response = requests.get(
    url,
    auth=(username, api_token),
    timeout=15
)
response.raise_for_status()

build = response.json()

print("Build Number:", build.get("number"))
print("Build Result:", build.get("result"))
print("Currently Building:", build.get("building"))
```

### Exercise 4 – Retrieve console logs

**Solution:**

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = (
    f"{jenkins_url}/job/Department-Management/"
    "lastBuild/consoleText"
)

response = requests.get(
    url,
    auth=(username, api_token),
    timeout=30
)
response.raise_for_status()

print(response.text)
```

### Exercise 5 – Trigger a Jenkins build

**Solution:**

```python
import os
import requests

jenkins_url = os.getenv("JENKINS_URL", "").rstrip("/")
username = os.getenv("JENKINS_USER")
api_token = os.getenv("JENKINS_TOKEN")

if not all([jenkins_url, username, api_token]):
    raise SystemExit("Jenkins environment variables are missing")

url = f"{jenkins_url}/job/Department-Management/build"

response = requests.post(
    url,
    auth=(username, api_token),
    timeout=15
)
response.raise_for_status()

print("Build request submitted")
print("Queue URL:", response.headers.get("Location"))
```

This assumes the Jenkins configuration permits API-token-authenticated POST requests without an additional crumb. Otherwise, add the CSRF crumb as demonstrated earlier.

## 22. Day 29 interview questions and answers

**1. What is Jenkins?**

Jenkins is an automation server used for CI/CD pipelines.

**2. What is Jenkins API?**

It is an HTTP-based interface for accessing Jenkins information and performing authorized operations.

**3. How can Python connect to Jenkins?**

Using HTTP libraries such as `requests` or Jenkins-specific libraries such as `jenkinsapi`.

**4. What is a Jenkins API token?**

It is a credential used to authenticate API requests.

**5. What is the Jenkins `/api/json` endpoint?**

It provides Jenkins information in JSON format.

**6. How do you list Jenkins jobs using Python?**

Use the Jenkins `/api/json` endpoint and retrieve the `jobs` field.

**7. How do you trigger a Jenkins build using Python?**

Send an authorized HTTP POST request to the job's `/build` endpoint.

**8. What is `buildWithParameters`?**

It triggers a parameterized Jenkins build.

**9. How do you check the latest build status?**

Use `/job/JOB_NAME/lastBuild/api/json`.

**10. How do you retrieve Jenkins console output?**

Use `/job/JOB_NAME/lastBuild/consoleText`.

**11. What does HTTP 401 mean?**

Authentication failed or credentials are invalid.

**12. What does HTTP 403 mean?**

The request is forbidden. It may be caused by insufficient permissions or CSRF protection.

**13. What is a Jenkins crumb?**

A CSRF protection token used for applicable Jenkins POST requests.

**14. What is `requests.raise_for_status()`?**

It raises an HTTP error exception for unsuccessful HTTP responses.

**15. What is the purpose of `os.getenv()`?**

It reads environment variables, such as Jenkins URLs and credentials.

**16. Why should we not hardcode API tokens?**

Hardcoded credentials can accidentally be exposed through Git repositories, logs or shared code.

**17. What is Jenkins build result SUCCESS?**

It indicates that Jenkins completed the build successfully.

**18. What is the difference between build status and build result?**

Build status may indicate whether a build is currently running; build result describes its final outcome.

**19. How can Python help in Jenkins troubleshooting?**

Python can retrieve build information, collect console logs, identify failures and generate reports.

**20. How can Python be integrated into Jenkins CI/CD?**

A Jenkins pipeline can execute Python scripts using shell steps to automate monitoring, validation and other DevOps activities.

## 23. Knowledge check – Day 29

**Test your knowledge**

1. Which Python library is used to make HTTP requests to Jenkins?
   - A. docker
   - B. requests
   - C. boto3
   - D. psutil

2. Which Jenkins endpoint lists jobs?
   - A. `/api/json`
   - B. `/build`
   - C. `/consoleText`
   - D. `/stop`

3. Which HTTP method triggers a Jenkins build?
   - A. GET
   - B. POST
   - C. DELETE
   - D. HEAD

4. Which field tells whether a build is currently running?
   - A. number
   - B. result
   - C. building
   - D. duration

5. What exit code normally indicates a successful Python script?
   - A. 1
   - B. 2
   - C. 0
   - D. 255

## 24. Day 29 practical completion checklist

**Day 29 progress – 0/15**

- [ ] Create Python virtual environment
- [ ] Install requests and jenkinsapi
- [ ] Configure Jenkins URL and API token
- [ ] Connect Python to Jenkins
- [ ] List Jenkins jobs
- [ ] Retrieve job details
- [ ] Trigger Jenkins build
- [ ] Trigger parameterized build
- [ ] Check latest build status
- [ ] Retrieve Jenkins console output
- [ ] Save console logs to file
- [ ] Identify failed Jenkins jobs
- [ ] Generate JSON monitoring report
- [ ] Integrate Python script into Jenkinsfile
- [ ] Understand Jenkins credentials and security

## 25. Day 30 preview – Complete Python DevOps automation project

**Final day of the course**

On Day 30, we will combine the skills from the previous 29 days into one practical project.

**Complete project: Python DevOps Automation Framework**

| Module | Automation |
|---|---|
| Linux | Server information and health |
| Python | Functions, OOP and exception handling |
| Files | Log processing and report generation |
| Networking | Application connectivity checks |
| AWS | EC2 and S3 automation using Boto3 |
| Docker | Container monitoring |
| Kubernetes | Pod and deployment monitoring |
| Jenkins | Job and build monitoring |
| GitHub | Source-code integration |
| Reporting | JSON and log reports |

**Day 29 takeaway:** You can now use Python to connect to Jenkins, trigger builds, monitor build status, retrieve logs and generate automated CI/CD reports.

When you're ready, say **Day 30** to start your final end-to-end Python DevOps automation project.
