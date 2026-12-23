# Deploying a FastAPI Application on AWS EKS using ECR and Kubernetes

Estructure:
create docker file
create sh file
run docker  locally
run ecr script and show the repo in aws
run eks comands, show api at browser
delete everything you created to prevent any costs
make coments about the impact on data field, deploying  machine learning and data delivery with API endpoints


# Deploying a FastAPI Application on AWS EKS using ECR and Kubernetes
This technical blog walks you through configuring the CLI, setting up a Docker image on AWS ECR, and running it on a Kubernetes cluster in AWS EKS. Follow these steps to deploy your FastAPI application seamlessly.

## Prerequisites

1. AWS Account
2. AWS CLI installed
3. Docker installed
4. `kubectl` installed
5. `eksctl` installed

## Step-by-Step Guide

### 1. Configuring AWS CLI

Ensure your AWS CLI is configured. You can do this by running the following command and entering your AWS credentials:

```bash
aws configure
```

### 2. Set Up FastAPI Application

Make sure you have a FastAPI application with a `Dockerfile` and Kubernetes deployment/service YAML files. Here's the file structure:

```plaintext

20240613_fast_api

	├── Dockerfile
	
	├── README.md
	
	├── __pycache__
	
	├── deployment.yaml
	
	├── main.py
	
	├── requirements.txt
	
	├── service.yaml

```

### 3. Install `kubectl`

First, install `kubectl` by running the following commands:

```bash

curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x ./kubectl

sudo mv ./kubectl /usr/local/bin/kubectl

```

### 4. Install `eksctl`

Next, install `eksctl`:

```bash

curl --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin

```

### 5. Verify AWS Access

Ensure that your AWS CLI is correctly set up by checking your identity:

```bash

aws sts get-caller-identity

```

this should return something like:

```json
{
    "UserId": "AIDA4FKXCHKDAH65RFWCR",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/AdminUser"
}
```


### 6. Create an EKS Cluster

Create an EKS cluster using `eksctl`:

```bash

eksctl create cluster --name=minimal-cluster --region=us-east-1 --nodegroup-name=minimal-nodes --node-type=t3.micro --nodes=1 --nodes-min=1 --nodes-max=2 --node-volume-size=10 --managed

```


![[Pasted image 20240621215451.png]]
![[Pasted image 20240621215412.png]]
You can follow in the console of cloudformation, eksctl creates 2 stacks, wich has many assets to be build. This may take 10 minutes. time to take a breath :) :

![[Pasted image 20240621215701.png]]
### 7. Create ECR Repository

Create a repository in Amazon ECR to store your Docker image:

```bash

aws ecr create-repository --repository-name my-fastapi-app --region us-east-1

```

You should receive something like:

```json
{
    "repository": {
        "repositoryArn": "arn:aws:ecr:us-east-1:123456789012:repository/my-fastapi-app",
        "registryId": "123456789012",
        "repositoryName": "my-fastapi-app",
        "repositoryUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-fastapi-app",
        "createdAt": "2024-06-21T22:13:32.533000-03:00",
        "imageTagMutability": "MUTABLE",
        "imageScanningConfiguration": {
            "scanOnPush": false
        },
        "encryptionConfiguration": {
            "encryptionType": "AES256"
        }
    }
}
```
### 8. Build and Push Docker Image

Build the Docker image:

```bash

docker build -t my-fastapi-app .

```

![[Pasted image 20240621221457.png]]

Tag the Docker image:

```bash

docker tag my-fastapi-app:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-fastapi-app:latest

```

Log in to the ECR registry:

```bash

aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

```
(you should receive a warning, but if in the end say's "Login Suceeded" it went good.)

Push the Docker image to ECR:

```bash

docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-fastapi-app:latest

```

![[Pasted image 20240621221619.png]]

### 9. Configure `kubectl` to Use EKS

Update your `kubectl` configuration to use the EKS cluster:

```bash

aws eks update-kubeconfig --name minimal-cluster --region us-east-1

```

### 10. Correcting Kubernetes Config - Deployment YAML

Ensure your `deployment.yaml` has the correct configuration. Here’s a sample deployment YAML file:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

name: fastapi-app

spec:

replicas: 2

selector:

matchLabels:

app: fastapi-app

template:

metadata:

labels:

app: fastapi-app

spec:

containers:

- name: fastapi-app

image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-fastapi-app:latest

ports:

- containerPort: 80

```

### 11. Correcting Kubernetes Config - Service YAML

Ensure your `service.yaml` has the correct configuration. Here’s a sample service YAML file:

```yaml

apiVersion: v1

kind: Service

metadata:

name: fastapi-app-service

spec:

type: LoadBalancer

selector:

app: fastapi-app

ports:

- protocol: TCP

port: 80

targetPort: 80

```

### 12. Deploy to Kubernetes

Apply the deployment and service YAML files to your Kubernetes cluster:

```bash

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

```

### 13. Verify the Deployment

Check the status of your deployments and services:

```bash

kubectl get deployments

kubectl get services

```
![[Pasted image 20240621222220.png]]
### 14. Time to test it online

Pick the external IP and open it in your browser:

![[Pasted image 20240621222304.png]]

Sounds familiar? The API that we built in the previous post is exposed in our cluster through the internet \\o/ (But given that I used a dummy database, it only retrieve the last data inputed)

Now you can take your tests, and deploy some fun stuff.

Don't forget to clean all the resources created in your tests (Ec2, ebs volume, load balancer, elastic ip, resource groups, ecr repo, eks cluster, nodegroup,  cloudformation stack, vpc, subnet, NAT gateway, network interfaces)
	- nodegroups
	- cluster
	- ecr
	- security groups
	- load balancer
	- DHCP option sets
	- NAT gateways
You can delete everything easier using aw-nuke, but given the risk if you apply the method in the wrong way, you could delete some important resources. So I listed to you to do it by hand. 


For better understanding, I recommend to take a look at cloudtrail, it will show every command that was ran by eks in its building


### Conclusion

You have successfully configured the CLI, pushed a Docker image to ECR, and deployed it on EKS. This demonstrates the power and flexibility of modern cloud-native application deployment using AWS services.