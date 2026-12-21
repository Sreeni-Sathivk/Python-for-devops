# Day 27 – AWS Automation Using Python Boto3

**Day:** 27 of 30  
**Training:** Hands-on DevOps training  
**Environment:** Ubuntu 24.04, Python 3, AWS CLI v2, Boto3

---

## 1. Today's learning objectives

Today we will learn how to automate AWS services using Python and Boto3.

By the end of this lesson, you will be able to:

1. Understand Boto3 and the AWS SDK for Python.
2. Configure AWS credentials securely.
3. Connect Python to AWS.
4. Retrieve EC2 instance information.
5. Start, stop and monitor EC2 instances.
6. Create and list S3 buckets.
7. Upload and download files from S3.
8. Understand IAM permissions and AWS automation security.
9. Build a practical AWS automation project.

**Real-time DevOps scenario:** You are managing multiple AWS EC2 instances and S3 buckets. Instead of manually opening the AWS Console, you will use Python scripts to automate common administration tasks.

## 2. What is Boto3?

**Boto3** is the AWS SDK (Software Development Kit) for Python.

It allows Python applications to communicate with AWS services through APIs.

Using Boto3, you can:

- Create and manage EC2 instances.
- Start and stop EC2 instances.
- Create S3 buckets.
- Upload and download files.
- Retrieve IAM information.
- Automate AWS resource monitoring.
- Integrate AWS automation into Jenkins pipelines.

### Without Boto3

You manually open the AWS Console and perform operations.

### With Boto3

You write Python code:

```python
import boto3

ec2 = boto3.client("ec2")
response = ec2.describe_instances()
print(response)
```

This requests EC2 instance information from AWS.

## 3. Understand AWS services used in this lesson

### Amazon EC2

Virtual servers in AWS. You can start, stop, reboot and inspect instances.

### Amazon S3

Object storage for backups, logs, application files and reports.

### AWS IAM

Controls who can access AWS resources and what actions they can perform.

## 4. Boto3 architecture

Understand this simple flow:

1. **Python application** – your automation script.
2. **Boto3 SDK** – sends AWS API requests.
3. **AWS authentication and authorization** – credentials identify the caller; IAM permissions determine allowed actions.
4. **AWS services** – for example, EC2, S3 and IAM.

## 5. Prepare Ubuntu 24.04 environment

Create your Day 27 workspace:

```bash
mkdir -p ~/python-devops/day27
cd ~/python-devops/day27
```

Check Python:

```bash
python3 --version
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

Install Boto3:

```bash
python -m pip install boto3
```

Verify:

```bash
python -c "import boto3; print(boto3.__version__)"
```

Expected output: your installed Boto3 version.

## 6. Configure AWS CLI

Before using Boto3, you need an AWS identity with the required permissions.

### Step 1: Install AWS CLI

For Ubuntu 24.04, you can install AWS CLI using the official AWS CLI v2 installer.

```bash
sudo apt update
sudo apt install curl unzip -y
```

Download the Linux x86_64 installer:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

Extract:

```bash
unzip awscliv2.zip
```

Install:

```bash
sudo ./aws/install
```

Verify:

```bash
aws --version
```

If your machine is ARM64, use the ARM64 installer instead.

### Step 2: Configure AWS credentials

For a learning environment, use an IAM identity with only the required permissions. Prefer temporary credentials through an IAM role or IAM Identity Center where available.

If using an IAM access key for a local lab:

```bash
aws configure
```

It prompts:

```text
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example region:

```text
ap-south-1
```

This is the Mumbai AWS region.

Do not share actual credentials in chat or put them in Python scripts, GitHub repositories or screenshots.

### Step 3: Verify AWS identity

```bash
aws sts get-caller-identity
```

Example response:

```json
{
    "UserId": "EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/devops-user"
}
```

This example is illustrative, not a real account.

### Step 4: Check configured region

```bash
aws configure get region
```

## 7. Understanding AWS credentials in Boto3

Boto3 can obtain credentials from several sources.

Common sources include:

1. Environment variables.
2. Shared AWS credentials file.
3. AWS CLI configuration.
4. IAM role attached to EC2.
5. IAM Identity Center and supported credential providers.

For this course, we will use the credentials configured through AWS CLI.

Boto3 can automatically discover them:

```python
import boto3

session = boto3.Session()
print("Region:", session.region_name)
```

Check the current identity:

```python
import boto3

sts = boto3.client("sts")
response = sts.get_caller_identity()

print("Account:", response["Account"])
print("ARN:", response["Arn"])
```

Save as:

```bash
nano aws_identity.py
```

Run:

```bash
python aws_identity.py
```

Expected output includes the account ID and ARN of your configured AWS identity.

## 8. Boto3 client vs resource

This is a common interview question.

### Client

A client provides a low-level interface closely aligned with AWS API operations.

Example:

```python
import boto3

ec2 = boto3.client("ec2")
response = ec2.describe_instances()
print(response)
```

### Resource

A resource provides a higher-level object-oriented interface for services that support it.

Example:

```python
import boto3

ec2 = boto3.resource("ec2")

for instance in ec2.instances.all():
    print(instance.id, instance.state["Name"])
```

### Difference

| Client | Resource |
|---|---|
| Low-level interface | Higher-level interface |
| API-oriented methods | Object-oriented operations |
| Available for AWS services broadly | Available only for supported services |
| Returns structured API responses | Provides resource objects |

For this course, we will primarily use clients.

## 9. Practical 1 – List all EC2 instances

**Objective:** Retrieve EC2 instance details using Python.

Create:

```bash
nano list_ec2.py
```

Code:

```python
import boto3

ec2 = boto3.client("ec2")
response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        instance_id = instance["InstanceId"]
        state = instance["State"]["Name"]
        instance_type = instance["InstanceType"]

        print("Instance ID:", instance_id)
        print("State:", state)
        print("Instance Type:", instance_type)
        print("-" * 40)
```

Run:

```bash
python list_ec2.py
```

Example output:

```text
Instance ID: i-0123456789abcdef0
State: running
Instance Type: t3.micro
----------------------------------------
Instance ID: i-0abcdef1234567890
State: stopped
Instance Type: t3.small
----------------------------------------
```

These are sample values.

### Explanation

- `boto3.client("ec2")`: creates an EC2 client.
- `describe_instances()`: requests instance information.
- `Reservations`: contains EC2 reservation groups.
- `Instances`: contains the individual instances.
- `InstanceId`: unique EC2 instance ID.
- `State`: current instance state.
- `InstanceType`: EC2 machine type.

**Important:** `describe_instances()` is paginated. For a small lab it may return everything in one response, but production code should use a paginator.

### Improved version using paginator

```python
import boto3

ec2 = boto3.client("ec2")
paginator = ec2.get_paginator("describe_instances")

for page in paginator.paginate():
    for reservation in page["Reservations"]:
        for instance in reservation["Instances"]:
            print(
                instance["InstanceId"],
                instance["State"]["Name"]
            )
```

## 10. Practical 2 – Filter running EC2 instances

Create:

```bash
nano running_instances.py
```

Code:

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances(
    Filters=[
        {
            "Name": "instance-state-name",
            "Values": ["running"]
        }
    ]
)

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(
            "Running Instance:",
            instance["InstanceId"]
        )
```

Run:

```bash
python running_instances.py
```

### Other useful filters

| Filter | Purpose |
|---|---|
| `instance-state-name` | Filter by instance state |
| `instance-type` | Filter by EC2 type |
| `tag:Name` | Filter by Name tag |
| `availability-zone` | Filter by Availability Zone |

Example: filter instances by tag:

```python
response = ec2.describe_instances(
    Filters=[
        {
            "Name": "tag:Environment",
            "Values": ["Production"]
        }
    ]
)
```

## 11. Practical 3 – Start an EC2 instance

> **Changes AWS resources:** Starting an instance changes its state and may incur AWS charges. Use only an instance you own or are explicitly authorized to manage.

Create:

```bash
nano start_ec2.py
```

Code:

```python
import boto3

ec2 = boto3.client("ec2")
INSTANCE_ID = "i-xxxxxxxxxxxxxxxxx"

response = ec2.start_instances(
    InstanceIds=[INSTANCE_ID]
)

for instance in response["StartingInstances"]:
    print("Instance:", instance["InstanceId"])
    print(
        "Previous state:",
        instance["PreviousState"]["Name"]
    )
    print(
        "Current state:",
        instance["CurrentState"]["Name"]
    )
```

Replace the placeholder with your actual instance ID.

Run:

```bash
python start_ec2.py
```

Possible initial output:

```text
Instance: i-xxxxxxxxxxxxxxxxx
Previous state: stopped
Current state: pending
```

The API response may show `pending`, because starting an EC2 instance is asynchronous. Use `describe_instances()` or a waiter to check when it becomes running.

### Wait until running

```python
ec2.get_waiter("instance_running").wait(
    InstanceIds=[INSTANCE_ID],
    WaiterConfig={
        "Delay": 5,
        "MaxAttempts": 30
    }
)

print("Instance is running")
```

## 12. Practical 4 – Stop an EC2 instance

> **Changes AWS resources:** Stopping an instance can interrupt applications. Never stop production instances without approval.

Create:

```bash
nano stop_ec2.py
```

Code:

```python
import boto3

ec2 = boto3.client("ec2")
INSTANCE_ID = "i-xxxxxxxxxxxxxxxxx"

response = ec2.stop_instances(
    InstanceIds=[INSTANCE_ID]
)

for instance in response["StoppingInstances"]:
    print("Instance:", instance["InstanceId"])
    print(
        "Previous state:",
        instance["PreviousState"]["Name"]
    )
    print(
        "Current state:",
        instance["CurrentState"]["Name"]
    )
```

Wait until stopped:

```python
ec2.get_waiter("instance_stopped").wait(
    InstanceIds=[INSTANCE_ID],
    WaiterConfig={
        "Delay": 5,
        "MaxAttempts": 30
    }
)

print("Instance stopped successfully")
```

**Important:** Stopping an instance generally stops compute charges for that instance, but EBS volumes, snapshots, Elastic IPs and other resources may continue to incur charges.

## 13. Practical 5 – Create an S3 bucket

S3 is commonly used for backups, logs and deployment artifacts.

Before creating a bucket, remember that S3 bucket names must be globally unique within the AWS partition.

Create:

```bash
nano create_s3_bucket.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

BUCKET_NAME = "my-python-devops-learning-bucket-unique"
REGION = "ap-south-1"

if REGION == "us-east-1":
    s3.create_bucket(
        Bucket=BUCKET_NAME
    )
else:
    s3.create_bucket(
        Bucket=BUCKET_NAME,
        CreateBucketConfiguration={
            "LocationConstraint": REGION
        }
    )

print("Bucket creation request completed")
```

Replace the example bucket name with a globally unique name you are allowed to use.

Run:

```bash
python create_s3_bucket.py
```

### Verify bucket creation

```bash
aws s3 ls
```

**Note:** S3 bucket creation is a real AWS operation. Do not create unnecessary buckets in production accounts.

## 14. Practical 6 – List S3 buckets

Create:

```bash
nano list_s3_buckets.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")
response = s3.list_buckets()

for bucket in response["Buckets"]:
    print("Bucket Name:", bucket["Name"])
    print("Created:", bucket["CreationDate"])
    print("-" * 40)
```

Run:

```bash
python list_s3_buckets.py
```

## 15. Practical 7 – Upload a file to S3

Create a test file:

```bash
echo "Python AWS automation Day 27" > deployment.txt
```

Create:

```bash
nano upload_s3.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

BUCKET_NAME = "YOUR_BUCKET_NAME"
LOCAL_FILE = "deployment.txt"
S3_FILE = "deployment/deployment.txt"

s3.upload_file(
    LOCAL_FILE,
    BUCKET_NAME,
    S3_FILE
)

print("File uploaded successfully")
```

Replace `YOUR_BUCKET_NAME` with your bucket name.

Run:

```bash
python upload_s3.py
```

Verify:

```bash
aws s3 ls s3://YOUR_BUCKET_NAME/deployment/
```

### Explanation

- `upload_file()` uploads a local file.
- First argument: local file path.
- Second argument: S3 bucket name.
- Third argument: destination object key.

In S3, `deployment/deployment.txt` is an object key. The slash-separated appearance is a logical folder-like prefix.

## 16. Practical 8 – Download a file from S3

Create:

```bash
nano download_s3.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

BUCKET_NAME = "YOUR_BUCKET_NAME"
S3_FILE = "deployment/deployment.txt"
LOCAL_FILE = "downloaded_deployment.txt"

s3.download_file(
    BUCKET_NAME,
    S3_FILE,
    LOCAL_FILE
)

print("File downloaded successfully")
```

Run:

```bash
python download_s3.py
```

Verify:

```bash
cat downloaded_deployment.txt
```

## 17. Practical 9 – Handle AWS exceptions

In real automation, AWS operations can fail due to missing permissions, invalid resource IDs, network problems or service errors.

Boto3 provides exceptions through `botocore.exceptions`.

Create:

```bash
nano aws_exception.py
```

Code:

```python
import boto3

from botocore.exceptions import (
    ClientError,
    BotoCoreError
)

ec2 = boto3.client("ec2")

try:
    response = ec2.describe_instances()
    print("EC2 information retrieved")

except ClientError as error:
    print("AWS service error:")
    print(error.response["Error"]["Code"])
    print(error.response["Error"]["Message"])

except BotoCoreError as error:
    print("Boto3 or AWS client error:", error)

except Exception as error:
    print("Unexpected error:", error)
```

Run:

```bash
python aws_exception.py
```

### Common AWS errors

| Error | Meaning |
|---|---|
| `AccessDenied` | IAM permissions insufficient |
| `InvalidInstanceID.NotFound` | Instance ID does not exist or is unavailable to the caller |
| `InvalidBucketName` | Invalid bucket name |
| `BucketAlreadyExists` | Bucket name is already taken |
| `NoCredentialsError` | Credentials unavailable |
| `EndpointConnectionError` | Could not connect to AWS endpoint |
| `RequestLimitExceeded` | API request throttling |

## 18. IAM permissions required for Boto3

Your Python program needs permission to call AWS APIs.

For example, if you want to list EC2 instances, the IAM identity needs:

```text
ec2:DescribeInstances
```

If you want to start and stop instances:

```text
ec2:StartInstances
ec2:StopInstances
ec2:DescribeInstances
```

For S3 operations:

```text
s3:ListAllMyBuckets
s3:ListBucket
s3:GetObject
s3:PutObject
```

### Example IAM policy for EC2 read-only access

This is a sample policy for learning. Attach it only to an appropriate IAM identity after reviewing your organization's access requirements.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances"
            ],
            "Resource": "*"
        }
    ]
}
```

### Example IAM policy for S3 file operations

Replace the bucket name with your actual bucket.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
        }
    ]
}
```

**Important:** Do not give administrator permissions simply to make a script work. Use least privilege and separate permissions for read-only operations and resource changes.

## 19. Practical 10 – Complete AWS EC2 monitoring project

Now let's build a small real-world DevOps project.

**Project name:** AWS EC2 Instance Monitoring

### Project requirements

Our Python script should:

1. Connect to AWS.
2. Retrieve EC2 instance details.
3. Display instance ID.
4. Display instance type.
5. Display instance state.
6. Display private IP.
7. Display Name tag.
8. Generate a monitoring report.

### Step 1: Create project directory

```bash
mkdir -p ~/python-devops/day27/aws_monitor
cd ~/python-devops/day27/aws_monitor
```

### Step 2: Create Python file

```bash
nano ec2_monitor.py
```

The supplied source code ends after the report heading setup:

```python
import boto3

from datetime import datetime

from botocore.exceptions import (
    ClientError,
    BotoCoreError
)

def get_instance_name(instance):
    tags = instance.get("Tags", [])
    for tag in tags:
        if tag["Key"] == "Name":
            return tag["Value"]
    return "No Name Tag"

def monitor_ec2():
    ec2 = boto3.client("ec2")
    paginator = ec2.get_paginator(
        "describe_instances"
    )

    print("=" * 65)
    print("AWS EC2 MONITORING REPORT")
    print("=" * 65)
```

**Source limitation:** The original lesson does not include the remainder of `monitor_ec2()` or the call that starts the project. The code above is preserved up to the supplied ending; it is not a complete runnable monitoring script.

### Step 3: Run the project

The original lesson gives this command:

```bash
python ec2_monitor.py
```

The command will not produce the illustrated report until the missing implementation is added.

Example output from the lesson (illustrative only):

```text
=================================================================
AWS EC2 MONITORING REPORT
=================================================================
Report Time: 2026-12-21 14:30:00
-----------------------------------------------------------------
Instance Name: Jenkins-Server
Instance ID: i-0123456789abcdef0
Instance Type: t3.micro
State: running
Private IP: 10.0.1.10
-----------------------------------------------------------------
Instance Name: Tomcat-Server
Instance ID: i-0abcdef1234567890
Instance Type: t3.small
State: stopped
Private IP: 10.0.1.20
-----------------------------------------------------------------
Total EC2 Instances: 2
```

The instance values above are illustrative, not live AWS results.

### Step 4: Save monitoring output into a report

Modify the script to save output to a file, or add this simple reporting example:

```python
from datetime import datetime
import json
import boto3

ec2 = boto3.client("ec2")
response = ec2.describe_instances()

report = []

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        report.append({
            "instance_id": instance["InstanceId"],
            "instance_type": instance["InstanceType"],
            "state": instance["State"]["Name"],
            "private_ip": instance.get("PrivateIpAddress")
        })

filename = (
    "ec2_report_"
    + datetime.now().strftime("%Y%m%d_%H%M%S")
    + ".json"
)

with open(filename, "w", encoding="utf-8") as file:
    json.dump(report, file, indent=4)

print("Report saved:", filename)
```

This generates a timestamped JSON report locally.

## 20. Practical 11 – AWS automation with Jenkins

This is how Python Boto3 can be integrated into your DevOps CI/CD workflow.

**Workflow:**

1. **GitHub** – stores Python source code.
2. **Jenkins pipeline** – checks out and runs the automation script.
3. **Python + Boto3** – sends AWS API requests.
4. **AWS EC2 / AWS S3** – AWS services being managed or monitored.

### Example Jenkinsfile

```groovy
pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                git branch: 'main',
                    url: 'YOUR_GITHUB_REPOSITORY_URL'
            }
        }

        stage('Install Dependencies') {

            steps {

                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install boto3
                '''
            }
        }

        stage('AWS Identity Check') {

            steps {

                sh '''
                    .venv/bin/python aws_identity.py
                '''
            }
        }

        stage('EC2 Monitoring') {

            steps {

                sh '''
                    .venv/bin/python ec2_monitor.py
                '''
            }
        }
    }
}
```

### Important Jenkins AWS credential setup

Do not commit AWS access keys to GitHub or write them directly into your Jenkinsfile.

For a real Jenkins environment, use an approved credential provider or an IAM role attached to the Jenkins agent where supported.

For a local lab, you can configure AWS CLI credentials under the Jenkins agent's own operating-system account, but protect the credentials and restrict access to that account.

## 21. Common Boto3 troubleshooting

| Problem | What to check |
|---|---|
| No credentials found | AWS CLI configuration or IAM role |
| Access denied | IAM policy and resource permissions |
| Wrong region | AWS region configuration |
| Instance not found | Instance ID and region |
| Bucket name error | Global uniqueness and naming rules |
| API throttling | Request rate, retries and backoff |
| Endpoint connection error | Internet access, DNS, proxy and AWS endpoint |
| Python import error | Correct virtual environment and Boto3 installation |

Useful commands:

```bash
aws sts get-caller-identity
```

```bash
aws configure list
```

```bash
aws ec2 describe-instances --region ap-south-1
```

```bash
aws s3 ls
```

**Remember:** AWS resources are region-specific in many services. An EC2 instance in one region will not appear in an EC2 listing for another region.

## 22. AWS automation best practices

1. Use IAM roles or temporary credentials whenever possible.
2. Apply least-privilege IAM policies.
3. Never hardcode access keys and secret keys.
4. Use Boto3 paginators for large resource lists.
5. Handle `ClientError` and network exceptions.
6. Use the correct AWS region.
7. Add logging rather than relying only on print statements.
8. Avoid unnecessary EC2 start/stop operations.
9. Monitor AWS costs and clean up lab resources.
10. Add approval gates for production resource changes.

## 23. Day 27 interview questions and answers

### 1. What is Boto3?

Boto3 is the AWS SDK for Python. It allows Python programs to interact with AWS services.

### 2. How do you install Boto3?

```bash
python -m pip install boto3
```

### 3. How do you create an EC2 client?

```python
ec2 = boto3.client("ec2")
```

### 4. What is the difference between client and resource?

Client is a low-level API interface; resource is a higher-level object-oriented interface for supported AWS services.

### 5. Which method lists EC2 instances?

```python
ec2.describe_instances()
```

### 6. Which method starts an EC2 instance?

```python
ec2.start_instances(InstanceIds=["i-xxxxxxxx"])
```

### 7. Which method stops an EC2 instance?

```python
ec2.stop_instances(InstanceIds=["i-xxxxxxxx"])
```

### 8. What is S3?

Amazon Simple Storage Service is AWS object storage.

### 9. How do you create an S3 client?

```python
s3 = boto3.client("s3")
```

### 10. How do you list S3 buckets?

```python
s3.list_buckets()
```

### 11. How do you upload a file to S3?

```python
s3.upload_file("local.txt", "bucket-name", "remote.txt")
```

### 12. How do you download a file from S3?

```python
s3.download_file("bucket-name", "remote.txt", "local.txt")
```

### 13. What is IAM?

Identity and Access Management controls authentication and authorization for AWS resources.

### 14. What is an AWS region?

A geographical area containing AWS infrastructure locations.

### 15. What is an Availability Zone?

An isolated infrastructure location within an AWS region.

### 16. What is `describe_instances()`?

It retrieves information about EC2 instances.

### 17. What is `ClientError`?

An exception raised when an AWS service returns an error response.

### 18. Why do we use paginators?

To retrieve large result sets across multiple API responses.

### 19. How can Boto3 be integrated with Jenkins?

Jenkins can execute Python scripts that use Boto3 to automate AWS operations during a pipeline.

### 20. How do you secure AWS credentials?

Use IAM roles, temporary credentials, approved credential providers and least-privilege permissions. Never expose credentials in source code.

## 24. Knowledge check – Day 27

**Test your knowledge**

1. Which Python library is used to automate AWS?
   - A. Paramiko
   - B. Boto3
   - C. Flask
   - D. NumPy

2. Which method retrieves EC2 instance information?
   - A. `list_buckets()`
   - B. `describe_instances()`
   - C. `upload_file()`
   - D. `start_instances()`

3. Which method uploads a file to S3?
   - A. `download_file()`
   - B. `get_object()`
   - C. `upload_file()`
   - D. `list_buckets()`

4. Which AWS service controls permissions?
   - A. EC2
   - B. S3
   - C. IAM
   - D. EBS

5. What is the purpose of an EC2 paginator?
   - A. Delete instances
   - B. Retrieve multiple pages of results
   - C. Create buckets
   - D. Change passwords

## 25. Practical completion checklist

- [ ] Install Boto3 in Python virtual environment.
- [ ] Install and configure AWS CLI.
- [ ] Verify AWS identity using STS.
- [ ] Understand Boto3 client and resource.
- [ ] List EC2 instances.
- [ ] Filter running EC2 instances.
- [ ] Start and stop an authorized EC2 instance.
- [ ] Create and list S3 buckets.
- [ ] Upload and download S3 files.
- [ ] Handle AWS exceptions.
- [ ] Build EC2 monitoring project.
- [ ] Understand Jenkins and Boto3 integration.

## 26. Day 28 preview – Docker and Kubernetes automation using Python

**Python Docker and Kubernetes automation**

Container management and orchestration.

Topics planned:

- Docker SDK for Python.
- List and inspect containers.
- Start and stop containers.
- Build Docker images.
- Connect Python to Kubernetes.
- List pods and deployments.
- Scale Kubernetes deployments.
- Build a container monitoring automation project.

**Day 27 takeaway:** Boto3 allows you to automate AWS services such as EC2 and S3 directly from Python. This is an important skill for DevOps engineers working with cloud infrastructure.
