# Day 28 – Docker and Kubernetes Automation Using Python

**Day 28 of 30**  
**Hands-on DevOps training**

## 1. Today's learning objectives

Today we will learn how to automate Docker and Kubernetes using Python.

By the end of this lesson, you will understand how to:

1. Connect Python to Docker.
2. List Docker containers and images.
3. Start, stop and restart containers.
4. Create and remove containers.
5. Retrieve container logs.
6. Build Docker images using Python.
7. Connect Python to a Kubernetes cluster.
8. List Kubernetes pods and deployments.
9. Create and scale Kubernetes deployments.
10. Build a practical container-monitoring automation project.

**Real-time DevOps scenario:** You are working as a DevOps Engineer. Your team manages Docker containers and Kubernetes applications. Instead of executing every command manually, you will write Python scripts to automate container management and cluster monitoring.

## 2. Understand Docker automation using Python

### What is Docker?

Docker is a container platform used to package and run applications with their dependencies.

For example, suppose you have a Java application running on Tomcat 10.1. You can package it into a Docker image and run it as a container.

### Important Docker concepts

| Concept | Meaning |
|---|---|
| Docker Image | Template used to create containers |
| Docker Container | Running or stopped instance of an image |
| Dockerfile | Instructions to build an image |
| Docker Engine | Docker runtime and daemon |
| Docker Hub | Container image registry |
| Volume | Persistent or shared container storage |
| Network | Communication between containers |

### Docker commands vs Python automation

Manual Docker command:

```bash
docker ps
```

Python automation:

```python
import docker

client = docker.from_env()
containers = client.containers.list()

for container in containers:
    print(container.name)
```

Python communicates with the Docker Engine through the Docker SDK.

## 3. Prepare Ubuntu 24.04 Docker environment

First, check whether Docker is installed.

```bash
docker --version
```

Check Docker service:

```bash
sudo systemctl status docker
```

Check Docker information:

```bash
docker info
```

If Docker is not installed, you can install Docker Engine using the official Docker Ubuntu repository.

For an existing lab, avoid reinstalling Docker unnecessarily. Follow the official installation instructions for your Ubuntu version if needed.

### Start Docker service

```bash
sudo systemctl enable --now docker
```

Check:

```bash
sudo systemctl status docker
```

Test Docker:

```bash
sudo docker run hello-world
```

Expected result: Docker downloads and runs the hello-world image, then displays a success message.

### Important Docker permissions

For this course, use:

```bash
sudo docker ps
```

when your user does not have Docker socket access.

You may optionally add your user to the Docker group:

```bash
sudo usermod -aG docker "$USER"
```

Then log out and log back in.

**Security warning:** Membership in the Docker group effectively grants root-level control over the host. Use it only on a machine where you understand and accept that security implication.

## 4. Install Docker SDK for Python

Create the Day 28 workspace:

```bash
mkdir -p ~/python-devops/day28
cd ~/python-devops/day28
```

Create a virtual environment:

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

Install Docker SDK:

```bash
python -m pip install docker
```

Verify:

```bash
python -c "import docker; print(docker.__version__)"
```

Expected output: installed Docker SDK version.

### What is Docker SDK for Python?

It is a Python library that provides an interface to the Docker Engine API.

Main operations:

- Connect to Docker Engine.
- List containers.
- Start and stop containers.
- Build images.
- Pull images.
- Inspect containers.
- Retrieve logs.

## 5. Practical 1 – Connect Python to Docker

Create:

```bash
nano docker_connect.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    print("Docker connection successful")
    print("Docker version:")
    version = client.version()
    print(version["Version"])
except docker.errors.DockerException as error:
    print("Docker connection failed:", error)
finally:
    client.close()
```

Run:

```bash
python docker_connect.py
```

If your Docker daemon requires elevated access, you may need to configure socket permissions or run the script with appropriate privileges. Avoid running arbitrary Python projects as root simply to bypass permissions.

### Explanation

- `import docker`: imports Docker SDK.
- `docker.from_env()`: creates a client using Docker environment settings.
- `client.version()`: retrieves Docker Engine version information.
- `client.close()`: closes the client connection.

## 6. Practical 2 – List all Docker containers

Create:

```bash
nano list_containers.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    containers = client.containers.list(all=True)

    for container in containers:
        print("Container ID:", container.short_id)
        print("Container Name:", container.name)
        print("Image:", container.image.tags)
        print("Status:", container.status)
        print("-" * 40)
finally:
    client.close()
```

Run:

```bash
python list_containers.py
```

Example output:

```text
Container ID: abc123
Container Name: tomcat-container
Image: ['tomcat:10.1']
Status: running
----------------------------------------
Container ID: xyz456
Container Name: nginx-container
Image: ['nginx:latest']
Status: exited
----------------------------------------
```

The output is illustrative.

### Understand `all=True`

```python
client.containers.list(all=True)
```

- `all=True`: lists running and stopped containers.
- Default `all=False`: lists only running containers.

## 7. Practical 3 – List Docker images

Create:

```bash
nano list_images.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    images = client.images.list()

    for image in images:
        print("Image ID:", image.short_id)
        print("Tags:", image.tags)
        print("-" * 40)
finally:
    client.close()
```

Run:

```bash
python list_images.py
```

You can compare this output with:

```bash
docker images
```

## 8. Practical 4 – Start and stop Docker containers

**Changes container state**

Before running this example, create a test container.

```bash
docker run -d --name python-nginx-lab -p 8085:80 nginx:alpine
```

Check:

```bash
docker ps
```

Create Python script:

```bash
nano container_control.py
```

Code:

```python
import docker

client = docker.from_env()
CONTAINER_NAME = "python-nginx-lab"

try:
    container = client.containers.get(CONTAINER_NAME)
    print("Current status:", container.status)

    container.stop()
    print("Container stopped")

    container.reload()
    print("Status:", container.status)

    container.start()
    print("Container started")

    container.reload()
    print("Final status:", container.status)
finally:
    client.close()
```

Run:

```bash
python container_control.py
```

Verify:

```bash
docker ps
```

### Important methods

| Method | Purpose |
|---|---|
| `containers.get()` | Get container by name or ID |
| `container.start()` | Start container |
| `container.stop()` | Stop container |
| `container.restart()` | Restart container |
| `container.reload()` | Refresh container attributes |
| `container.remove()` | Remove container |
| `container.logs()` | Retrieve container logs |

## 9. Practical 5 – Retrieve Docker container logs

Create:

```bash
nano container_logs.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    container = client.containers.get("python-nginx-lab")
    logs = container.logs(tail=50)
    print(logs.decode("utf-8", errors="replace"))
finally:
    client.close()
```

Run:

```bash
python container_logs.py
```

### Explanation

```python
container.logs(tail=50)
```

Retrieves the last 50 log lines from the container.

This is useful when troubleshooting:

- Application errors.
- Container startup failures.
- Web server errors.
- Deployment problems.

## 10. Practical 6 – Create and remove Docker containers

Create:

```bash
nano create_container.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    container = client.containers.run(
        "nginx:alpine",
        name="python-created-nginx",
        detach=True,
        ports={"80/tcp": 8086}
    )

    print("Container created")
    print("Container ID:", container.short_id)
    print("Container Name:", container.name)
finally:
    client.close()
```

Run:

```bash
python create_container.py
```

Verify:

```bash
docker ps
```

Test the web server locally:

```bash
curl http://localhost:8086
```

### Remove container using Python

Create:

```bash
nano remove_container.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    container = client.containers.get("python-created-nginx")
    container.stop()
    container.remove()
    print("Container removed successfully")
finally:
    client.close()
```

Run:

```bash
python remove_container.py
```

**Important:** The Python script creates and removes a real Docker container. Use only your lab container.

## 11. Practical 7 – Build a Docker image using Python

Create a project directory:

```bash
mkdir -p ~/python-devops/day28/myapp
cd ~/python-devops/day28/myapp
```

Create `app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        message = b"Hello from Python Docker Automation!"
        self.send_response(200)
        self.send_header("Content-type", "text/plain")
        self.end_headers()
        self.wfile.write(message)


server = HTTPServer(("0.0.0.0", 8000), MyHandler)
print("Application running on port 8000")
server.serve_forever()
```

Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

EXPOSE 8000

CMD ["python", "app.py"]
```

Create a Python build script in the Day 28 directory:

```bash
cd ~/python-devops/day28
nano build_image.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    image, logs = client.images.build(
        path="./myapp",
        tag="python-devops-app:v1"
    )

    print("Docker image built successfully")
    print("Image ID:", image.short_id)

    for log in logs:
        if "stream" in log:
            print(log["stream"].strip())
finally:
    client.close()
```

Run:

```bash
python build_image.py
```

Verify:

```bash
docker images
```

You should see:

```text
python-devops-app   v1
```

The image contains a small Python HTTP application. It is a learning example, not a production-hardened web service.

## 12. Practical 8 – Run the Python Docker image

Create:

```bash
nano run_image.py
```

Code:

```python
import docker

client = docker.from_env()

try:
    container = client.containers.run(
        "python-devops-app:v1",
        name="python-devops-app-container",
        detach=True,
        ports={"8000/tcp": 8087}
    )

    print("Application container started")
    print("Container ID:", container.short_id)
finally:
    client.close()
```

Run:

```bash
python run_image.py
```

Test:

```bash
curl http://localhost:8087
```

Expected response:

```text
Hello from Python Docker Automation!
```

# Part 2 – Kubernetes automation using Python

## 13. What is Kubernetes?

Kubernetes is an open-source container orchestration platform. It automates the deployment, scaling and management of containerized applications.

Suppose your company has 20 application containers. Managing each container manually becomes difficult. Kubernetes helps you manage them through a cluster.

### Important Kubernetes concepts

| Concept | Meaning |
|---|---|
| Cluster | Group of machines managed by Kubernetes |
| Node | Machine that runs Kubernetes workloads |
| Pod | Smallest deployable Kubernetes unit |
| Container | Application runtime inside a pod |
| Deployment | Manages application replicas and updates |
| Service | Provides network access to pods |
| Namespace | Logical grouping of Kubernetes resources |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration data |
| ReplicaSet | Maintains the desired number of pods |

### Kubernetes architecture

**Control plane**

- API Server
- Scheduler
- Controller Manager
- etcd

**Worker node**

- Kubelet
- Container runtime
- Pods

Python communicates with Kubernetes through its API Server.

## 14. Prepare Kubernetes environment

First check whether `kubectl` is installed:

```bash
kubectl version --client
```

Check cluster connectivity:

```bash
kubectl cluster-info
```

Check nodes:

```bash
kubectl get nodes
```

Check pods:

```bash
kubectl get pods -A
```

If you already have a Kubernetes cluster, use it for today's exercises.

If you don't have a cluster, you can create a local learning cluster with Minikube.

### Install Minikube on Ubuntu 24.04

For an x86_64 Ubuntu machine:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

Install:

```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Check:

```bash
minikube version
```

You need a supported container or virtual machine driver. If Docker is installed and working, you can use the Docker driver:

```bash
minikube start --driver=docker
```

Check:

```bash
kubectl get nodes
```

Expected example:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   2m    v1.xx.x
```

The exact version depends on the version installed.

**Important:** A local Minikube cluster is suitable for learning, not a replacement for a production Kubernetes cluster.

## 15. Install Kubernetes Python SDK

Activate your Day 28 virtual environment:

```bash
cd ~/python-devops/day28
source .venv/bin/activate
```

Install the Kubernetes client:

```bash
python -m pip install kubernetes
```

Verify:

```bash
python -c "import kubernetes; print('Kubernetes SDK installed')"
```

### What is Kubernetes Python SDK?

It is a Python library that communicates with the Kubernetes API Server.

Using this library, Python can:

- List pods.
- Create pods.
- List deployments.
- Create deployments.
- Scale deployments.
- Retrieve pod logs.
- Delete Kubernetes resources.

## 16. How Python connects to Kubernetes

The Kubernetes Python SDK can load configuration from your local kubeconfig file.

Normally:

```text
~/.kube/config
```

This file contains cluster connection details and authentication configuration.

Check it:

```bash
ls -l ~/.kube/config
```

Check the current context:

```bash
kubectl config current-context
```

### Basic Python connection

Create:

```bash
nano k8s_connect.py
```

Code:

```python
from kubernetes import config
from kubernetes.client import ApiClient

try:
    config.load_kube_config()
    api_client = ApiClient()
    print("Kubernetes connection successful")
    print("API server configuration loaded")
    api_client.close()
except Exception as error:
    print("Kubernetes connection failed:", error)
```

Run:

```bash
python k8s_connect.py
```

This loads your kubeconfig. The following API operations will confirm whether your identity can access cluster resources.

For an application running inside a Kubernetes pod, the usual approach is:

```python
config.load_incluster_config()
```

This uses the pod's service account configuration rather than the local kubeconfig.

## 17. Practical 9 – List Kubernetes namespaces

Create:

```bash
nano list_namespaces.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
v1 = client.CoreV1Api()

namespaces = v1.list_namespace()

for namespace in namespaces.items:
    print("Namespace:", namespace.metadata.name)
    print("Status:", namespace.status.phase)
    print("-" * 40)
```

Run:

```bash
python list_namespaces.py
```

Compare with:

```bash
kubectl get namespaces
```

### Explanation

- `CoreV1Api()`: provides access to core Kubernetes resources.
- `list_namespace()`: retrieves namespaces.
- `metadata.name`: gives the namespace name.
- `status.phase`: gives the namespace status.

## 18. Practical 10 – List Kubernetes pods

Create:

```bash
nano list_pods.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
v1 = client.CoreV1Api()
namespace = "default"

pods = v1.list_namespaced_pod(namespace=namespace)

for pod in pods.items:
    print("Pod Name:", pod.metadata.name)
    print("Namespace:", pod.metadata.namespace)
    print("Status:", pod.status.phase)
    print("-" * 40)
```

Run:

```bash
python list_pods.py
```

Compare with:

```bash
kubectl get pods -n default
```

### List pods across all namespaces

Replace:

```python
pods = v1.list_namespaced_pod(namespace=namespace)
```

With:

```python
pods = v1.list_pod_for_all_namespaces()
```

Now Python can retrieve pods from all namespaces that your Kubernetes identity is authorized to access.

## 19. Practical 11 – List Kubernetes deployments

Deployments are important because they manage the desired number of application replicas.

Create:

```bash
nano list_deployments.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
apps_v1 = client.AppsV1Api()

deployments = apps_v1.list_namespaced_deployment(namespace="default")

for deployment in deployments.items:
    print("Deployment:", deployment.metadata.name)
    print("Desired replicas:", deployment.spec.replicas)
    print(
        "Available replicas:",
        deployment.status.available_replicas
    )
    print("-" * 40)
```

Run:

```bash
python list_deployments.py
```

Compare with:

```bash
kubectl get deployments
```

**Important:** `available_replicas` can be `None` when no replicas are available yet. That is different from a healthy deployment.

## 20. Practical 12 – Create a Kubernetes deployment using Python

Now let's create an Nginx deployment through Python.

First create:

```bash
nano create_deployment.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
apps_v1 = client.AppsV1Api()

deployment = client.V1Deployment(
    metadata=client.V1ObjectMeta(
        name="python-nginx-deployment"
    ),
    spec=client.V1DeploymentSpec(
        replicas=2,
        selector=client.V1LabelSelector(
            match_labels={"app": "python-nginx"}
        ),
        template=client.V1PodTemplateSpec(
            metadata=client.V1ObjectMeta(
                labels={"app": "python-nginx"}
            ),
            spec=client.V1PodSpec(
                containers=[
                    client.V1Container(
                        name="nginx",
                        image="nginx:alpine",
                        ports=[
                            client.V1ContainerPort(
                                container_port=80
                            )
                        ]
                    )
                ]
            )
        )
    )
)

response = apps_v1.create_namespaced_deployment(
    namespace="default",
    body=deployment
)

print("Deployment created:", response.metadata.name)
```

Run:

```bash
python create_deployment.py
```

Check:

```bash
kubectl get deployments
```

Check pods:

```bash
kubectl get pods -l app=python-nginx
```

Expected deployment:

```text
NAME                      READY   UP-TO-DATE   AVAILABLE
python-nginx-deployment   2/2     2            2
```

The exact readiness output depends on the cluster and image availability.

### Understand the deployment code

- `V1Deployment`: creates a Deployment object.
- `replicas=2`: requests two pod replicas.
- `match_labels`: tells the Deployment which pods it manages.
- `V1PodTemplateSpec`: defines the pod template.
- `V1Container`: defines the container.
- `image="nginx:alpine"`: uses the Nginx Alpine image.
- `create_namespaced_deployment()`: submits the Deployment to Kubernetes.

## 21. Practical 13 – Scale Kubernetes deployment

Suppose your application currently has two replicas, but traffic is increasing. You want five replicas.

Create:

```bash
nano scale_deployment.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
apps_v1 = client.AppsV1Api()

deployment_name = "python-nginx-deployment"
namespace = "default"

deployment = apps_v1.read_namespaced_deployment(
    name=deployment_name,
    namespace=namespace
)

deployment.spec.replicas = 5

response = apps_v1.patch_namespaced_deployment(
    name=deployment_name,
    namespace=namespace,
    body=deployment
)

print("Deployment scaled successfully")
print("Desired replicas:", response.spec.replicas)
```

Run:

```bash
python scale_deployment.py
```

Verify:

```bash
kubectl get deployment python-nginx-deployment
```

Expected:

```text
NAME                      READY   UP-TO-DATE   AVAILABLE
python-nginx-deployment   5/5     5            5
```

It may take some time for the new replicas to become ready.

### Scale back to two replicas

Change:

```python
deployment.spec.replicas = 2
```

Run the script again.

**DevOps scenario:** Python can scale Kubernetes deployments as part of an approved automation process. In production, use resource limits, monitoring and appropriate change controls.

## 22. Practical 14 – Retrieve Kubernetes pod logs

Create:

```bash
nano pod_logs.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
v1 = client.CoreV1Api()

pods = v1.list_namespaced_pod(
    namespace="default",
    label_selector="app=python-nginx"
)

for pod in pods.items:
    pod_name = pod.metadata.name
    print("\nPod:", pod_name)

    try:
        logs = v1.read_namespaced_pod_log(
            name=pod_name,
            namespace="default",
            tail_lines=20
        )
        print(logs)
    except client.exceptions.ApiException as error:
        print("Unable to retrieve logs:", error)
```

Run:

```bash
python pod_logs.py
```

This retrieves the last 20 log lines for each matching pod.

Compare with:

```bash
kubectl logs POD_NAME
```

## 23. Practical 15 – Delete a Kubernetes deployment

**Deletes a Kubernetes resource**

Only delete your test deployment.

Create:

```bash
nano delete_deployment.py
```

Code:

```python
from kubernetes import client, config

config.load_kube_config()
apps_v1 = client.AppsV1Api()

deployment_name = "python-nginx-deployment"

response = apps_v1.delete_namespaced_deployment(
    name=deployment_name,
    namespace="default"
)

print("Deletion requested:", deployment_name)
```

Run:

```bash
python delete_deployment.py
```

Verify:

```bash
kubectl get deployments
```

The API request initiates deletion. The resource may take a short time to disappear completely.

## 24. Practical 16 – Kubernetes monitoring project using Python

Now let's build a small monitoring script that retrieves deployments and their pod readiness information.

Create project:

```bash
mkdir -p ~/python-devops/day28/k8s_monitor
cd ~/python-devops/day28/k8s_monitor
```

Create:

```bash
nano k8s_monitor.py
```

Code:

```python
from kubernetes import client, config
from kubernetes.client.exceptions import ApiException


def monitor_deployments():
    config.load_kube_config()
    apps_v1 = client.AppsV1Api()

    deployments = apps_v1.list_deployment_for_all_namespaces()

    print("=" * 65)
    print("KUBERNETES DEPLOYMENT MONITOR")
    print("=" * 65)

    for deployment in deployments.items:
        name = deployment.metadata.name
        namespace = deployment.metadata.namespace
        desired = deployment.spec.replicas or 0
        available = deployment.status.available_replicas or 0
        ready = deployment.status.ready_replicas or 0

        health = "HEALTHY" if ready == desired else "WARNING"

        print("Deployment:", name)
        print("Namespace:", namespace)
        print("Desired replicas:", desired)
        print("Ready replicas:", ready)
        print("Available replicas:", available)
        print("Health:", health)
        print("-" * 65)


if __name__ == "__main__":
    try:
        monitor_deployments()
    except ApiException as error:
        print("Kubernetes API error:", error)
    except Exception as error:
        print("Monitoring failed:", error)
```

Run:

```bash
python k8s_monitor.py
```

Example output:

```text
=================================================================
KUBERNETES DEPLOYMENT MONITOR
=================================================================
Deployment: nginx-deployment
Namespace: default
Desired replicas: 3
Ready replicas: 3
Available replicas: 3
Health: HEALTHY
-----------------------------------------------------------------
Deployment: department-app
Namespace: production
Desired replicas: 2
Ready replicas: 1
Available replicas: 1
Health: WARNING
-----------------------------------------------------------------
```

These are illustrative values.

**Important:** This is a basic readiness check. A production monitoring system should also inspect deployment conditions, pod events, container restart counts, readiness probes and resource consumption.

## 25. Docker vs Kubernetes automation using Python

| Feature | Docker SDK | Kubernetes SDK |
|---|---|---|
| Purpose | Container management | Container orchestration |
| Connection | Docker Engine | Kubernetes API Server |
| Python package | `docker` | `kubernetes` |
| List containers/pods | `containers.list()` | `list_namespaced_pod()` |
| Start/stop | Container methods | Usually manage pods through workloads |
| Deployment | Run/build containers | Manage Deployments |
| Scaling | Create more containers manually | Change replica count |
| Logs | `container.logs()` | `read_namespaced_pod_log()` |

### Important difference

Docker manages containers directly.

Kubernetes manages applications and workloads across a cluster.

In production, Kubernetes normally manages the container lifecycle through Deployments, ReplicaSets and Pods rather than manually starting and stopping individual pods.

## 26. Common errors and troubleshooting

### Docker troubleshooting

| Error | Possible reason | Solution |
|---|---|---|
| Cannot connect to Docker daemon | Docker service stopped | `sudo systemctl start docker` |
| Permission denied | Docker socket permissions | Check Docker group/socket permissions |
| Image not found | Image unavailable locally | Pull or build image |
| Container name already in use | Existing container has same name | Inspect or rename the container |
| Port already allocated | Port is occupied | Choose another host port |
| Container exits immediately | Application process failed | Inspect container logs |

Useful commands:

```bash
sudo systemctl status docker
```

```bash
docker ps -a
```

```bash
docker logs CONTAINER_NAME
```

```bash
docker inspect CONTAINER_NAME
```

### Kubernetes troubleshooting

| Error | Possible reason | Solution |
|---|---|---|
| Connection refused | API server unavailable | Check cluster |
| Forbidden | Insufficient RBAC permissions | Check Role/ClusterRole |
| Unauthorized | Authentication problem | Check kubeconfig |
| ImagePullBackOff | Image pull failed | Check image and registry credentials |
| CrashLoopBackOff | Container repeatedly crashes | Inspect logs and events |
| Pending | Pod cannot be scheduled | Check resources and node status |
| NotFound | Resource doesn't exist | Check name and namespace |

Useful commands:

```bash
kubectl get nodes
```

```bash
kubectl get pods -A
```

```bash
kubectl describe pod POD_NAME
```

```bash
kubectl logs POD_NAME
```

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## 27. Real-time DevOps scenarios

| Scenario | Python automation |
|---|---|
| Check Docker containers | List containers and inspect status |
| Application container failure | Retrieve container logs |
| Start a stopped test container | Call `container.start()` |
| Build a new image | Use `client.images.build()` |
| Kubernetes pod monitoring | List pods and inspect phases |
| Application scaling | Patch deployment replica count |
| Application troubleshooting | Retrieve pod logs |
| Deployment monitoring | Compare desired and ready replicas |

### Example: How a DevOps Engineer uses both SDKs

Imagine your application is deployed in Kubernetes, and you need to monitor the application.

The workflow is:

1. Python connects to Kubernetes API.
2. Python lists application deployments.
3. Python checks desired and available replicas.
4. Python checks pod status.
5. Python retrieves logs for failed pods.
6. Python generates a monitoring report.

This can be scheduled or integrated into Jenkins.

## 28. Exercises with solutions

### Exercise 1 – List Docker containers

Write a Python program to list all containers, including stopped containers.

**Solution:**

```python
import docker

client = docker.from_env()

for container in client.containers.list(all=True):
    print(container.name, container.status)

client.close()
```

### Exercise 2 – Restart a Docker container

Write a Python script to restart `python-nginx-lab`.

**Solution:**

```python
import docker

client = docker.from_env()
container = client.containers.get("python-nginx-lab")
container.restart()

print("Container restarted")
client.close()
```

### Exercise 3 – Retrieve Docker logs

Write a Python program to retrieve the last 20 lines of container logs.

**Solution:**

```python
import docker

client = docker.from_env()
container = client.containers.get("python-nginx-lab")

print(container.logs(tail=20).decode())

client.close()
```

### Exercise 4 – List Kubernetes pods

Write Python code to list all pods in the default namespace.

**Solution:**

```python
from kubernetes import client, config

config.load_kube_config()
v1 = client.CoreV1Api()

pods = v1.list_namespaced_pod("default")

for pod in pods.items:
    print(pod.metadata.name, pod.status.phase)
```

### Exercise 5 – Scale Kubernetes deployment

Change a deployment from two replicas to four.

**Solution:**

```python
from kubernetes import client, config

config.load_kube_config()
apps = client.AppsV1Api()

deployment = apps.read_namespaced_deployment(
    "python-nginx-deployment",
    "default"
)

deployment.spec.replicas = 4

apps.patch_namespaced_deployment(
    "python-nginx-deployment",
    "default",
    deployment
)

print("Deployment scaled to 4 replicas")
```

### Exercise 6 – Identify unhealthy pods

Write a Python script to display pods that are not in the `Running` phase.

**Solution:**

```python
from kubernetes import client, config

config.load_kube_config()
v1 = client.CoreV1Api()

pods = v1.list_pod_for_all_namespaces()

for pod in pods.items:
    status = pod.status.phase

    if status != "Running":
        print(
            "Unhealthy or non-running pod:",
            pod.metadata.name,
            status
        )
```

Note: A pod in `Pending` or `Succeeded` is not necessarily unhealthy. A production health checker should interpret pod phases and container readiness in context.

## 29. Interview questions and answers

**1. What is Docker?**

Docker is a platform used to package and run applications in containers.

**2. What is a Docker container?**

A container is an isolated running or stopped instance of an image.

**3. What is Docker SDK for Python?**

It is a Python library used to communicate with Docker Engine.

**4. How do you connect Python to Docker?**

```python
client = docker.from_env()
```

**5. How do you list all containers?**

```python
client.containers.list(all=True)
```

**6. How do you start a container?**

```python
container.start()
```

**7. How do you stop a container?**

```python
container.stop()
```

**8. How do you retrieve Docker logs?**

```python
container.logs()
```

**9. What is Kubernetes?**

Kubernetes is a container orchestration platform.

**10. What is a Kubernetes pod?**

A pod is the smallest deployable unit in Kubernetes.

**11. What is a Kubernetes Deployment?**

A Deployment manages application replicas and rolling updates.

**12. What is a Kubernetes Service?**

A Service provides a stable way to access a group of pods.

**13. What is the Kubernetes Python SDK?**

It is a Python library used to communicate with the Kubernetes API.

**14. How do you load local Kubernetes configuration?**

```python
config.load_kube_config()
```

**15. How do you list Kubernetes pods?**

```python
v1.list_namespaced_pod("default")
```

**16. How do you list deployments?**

```python
apps_v1.list_namespaced_deployment("default")
```

**17. How do you scale a Kubernetes deployment?**

Update `deployment.spec.replicas` and call `patch_namespaced_deployment()`.

**18. What is the difference between Docker and Kubernetes?**

Docker provides container runtime and management capabilities; Kubernetes orchestrates containerized workloads across a cluster.

**19. What is CrashLoopBackOff?**

It indicates that a container repeatedly starts and crashes, with Kubernetes applying restart backoff.

**20. How can Python help DevOps Engineers?**

Python can automate container management, Kubernetes monitoring, deployments, resource scaling and troubleshooting.

## 30. Knowledge check – Day 28

**Day 28 quiz**

**1. Which Python package is used for Docker automation?**

- A. boto3
- B. docker
- C. requests
- D. paramiko

**2. Which method lists running Docker containers by default?**

- A. `client.images.list()`
- B. `client.containers.list()`
- C. `client.containers.run()`
- D. `client.version()`

**3. What is the smallest deployable Kubernetes unit?**

- A. Node
- B. Cluster
- C. Pod
- D. Deployment

**4. Which Kubernetes API class manages deployments?**

- A. CoreV1Api
- B. AppsV1Api
- C. BatchV1Api
- D. NetworkingV1Api

**5. Which field specifies the desired replica count?**

- A. `deployment.spec.replicas`
- B. `pod.status.phase`
- C. `container.image`
- D. `node.metadata.name`

## 31. Day 28 practical completion checklist

- [ ] Install Docker SDK in virtual environment
- [ ] Connect Python to Docker Engine
- [ ] List Docker containers and images
- [ ] Start, stop and restart containers
- [ ] Retrieve Docker logs
- [ ] Create and remove containers
- [ ] Build a Docker image using Python
- [ ] Run Python-created Docker image
- [ ] Install Kubernetes Python SDK
- [ ] Connect Python to Kubernetes cluster
- [ ] List Kubernetes namespaces, pods and deployments
- [ ] Create Kubernetes deployment
- [ ] Scale Kubernetes deployment
- [ ] Retrieve Kubernetes pod logs
- [ ] Build Kubernetes monitoring project

---

**Day 28 takeaway:** Python SDKs allow DevOps engineers to automate Docker container management and Kubernetes operations. You can use Python to build images, inspect containers, monitor deployments, retrieve logs and scale workloads through APIs.
