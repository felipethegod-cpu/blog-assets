2024-06-1422:21
Status:
Tags:


# References



Running a local Kubernetes cluster using Docker is a convenient way to learn and develop with Kubernetes. One of the most popular tools for this purpose is Minikube, which can create a local Kubernetes cluster inside a single-node VM. Below is a step-by-step guide for setting up Minikube on a Linux system.

### Step 1: Install Docker

First, ensure Docker is installed. If Docker isn't installed, you can follow these instructions:

1. **Update your package list**:

```sh

sudo apt-get update

```

2. **Install dependencies**:

```sh

sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common

```

3. **Add Docker’s official GPG key**:

```sh

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

```

4. **Add Docker's repository**:

```sh

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

```

5. **Install Docker CE**:

```sh

sudo apt-get update

sudo apt-get install -y docker-ce

```

6. **Verify Docker installation**:

```sh

sudo systemctl status docker

docker --version

```

### Step 2: Install kubectl

kubectl is the command-line tool for interacting with your Kubernetes cluster. Installing it involves:

1. **Download the latest release**:

```sh

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

```

2. **Make the binary executable**:

```sh

chmod +x ./kubectl

```

3. **Move the binary to your PATH**:

```sh

sudo mv ./kubectl /usr/local/bin/kubectl

```

4. **Verify the installation**:

```sh

kubectl version --client

```

### Step 3: Install Minikube

Minikube creates a local Kubernetes cluster in a VM, which is useful for development and testing.

1. **Download the latest release**:

```sh

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

```

2. **Install the Minikube binary**:

```sh

sudo install minikube-linux-amd64 /usr/local/bin/minikube

```

3. **Verify the installation**:

```sh

minikube version

```

### Step 4: Start Minikube with Docker Driver

Start Minikube using the Docker driver:

1. **Start Minikube**:

```sh

minikube start --driver=docker

```

By default, Minikube will download the necessary Kubernetes images and start a single-node cluster.

2. **Verify the cluster**:

```sh

kubectl cluster-info

```

This command will display information about your Kubernetes cluster, including the API server URL.

### Step 5: Deploying a FastAPI Application

#### 1. Create Your FastAPI Application

First, create a simple FastAPI application. If you haven't already, create a project directory and create a FastAPI script (e.g., `main.py`):

```python

# main.py

from fastapi import FastAPI

app = FastAPI()

@app.get("/")

async def read_root():

return {"Hello": "World"}

@app.get("/items/{item_id}")

async def read_item(item_id: int, q: str = None):

return {"item_id": item_id, "q": q}

```

#### 2. Create a Dockerfile

Next, create a `Dockerfile` for your FastAPI application. This file will define the environment in which the FastAPI app will run.

```dockerfile

# Dockerfile

FROM tiangolo/uvicorn-gunicorn-fastapi:python3.8

COPY ./main.py /app/main.py

# If you have requirements.txt

# COPY ./requirements.txt /app/requirements.txt

# RUN pip install --no-cache-dir -r /app/requirements.txt

```

#### 3. Build Docker Image

Build the Docker image for your FastAPI application.

```sh

docker build -t my-fastapi-app .

```

#### 4. Create Deployment and Service YAML files

Create a Kubernetes `Deployment` YAML file (`deployment.yaml`):

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

name: fastapi-deployment

spec:

replicas: 2

selector:

matchLabels:

app: fastapi

template:

metadata:

labels:

app: fastapi

spec:

containers:

- name: fastapi

image: my-fastapi-app:latest

ports:

- containerPort: 80

```

Create a Kubernetes `Service` YAML file (`service.yaml`):

```yaml

apiVersion: v1

kind: Service

metadata:

name: fastapi-service

spec:

selector:

app: fastapi

ports:

- protocol: TCP

port: 80

targetPort: 80

type: NodePort # For local cluster access

```

#### 5. Apply Deployment and Service

Apply the deployment and service to Kubernetes:

```sh

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

```

#### 6. Verify Deployment and Service

Ensure everything is running correctly:

- Check Deployments:

```sh

kubectl get deployments

```

- Check Pods:

```sh

kubectl get pods

```

- Check Services:

```sh

kubectl get services

```

#### 7. Access FastAPI Service

Since we used `NodePort` for the service, you can expose the FastAPI service through Minikube:

```sh

minikube service fastapi-service

```

This command will open a browser window with the URL of the FastAPI service.

### Conclusion

You can now run your FastAPI application locally on Kubernetes using Minikube and Docker. This setup will allow you to develop, test, and deploy your FastAPI application in a Kubernetes environment. If you encounter any issues, please provide the error messages, and we can troubleshoot further.