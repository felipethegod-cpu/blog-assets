### Deploying the FastAPI Application from GitHub to Amazon EKS from WSL Ubuntu Environment

In this guide, we'll go through the steps to deploy a FastAPI application from your GitHub repository (`felipe-de-godoy/FastAPI-for-Data-Delivery`) to Amazon EKS using an Ubuntu environment on Windows Subsystem for Linux (WSL). We'll use Docker to containerize the application and Kubernetes to orchestrate the deployment.

### Prerequisites

1. **WSL with Ubuntu**: Ensure WSL is set up with Ubuntu on your Windows 10 machine.

2. **AWS CLI**: Installed and configured with your AWS credentials.

3. **kubectl**: Installed to manage Kubernetes clusters.

4. **eksctl**: Installed for creating and managing EKS clusters.

5. **Docker**: Installed to build and manage container images.

6. **Git**: Installed for cloning and updating your repository.

### Step 1: Setting Up the Local Environment

1. **Install WSL and Ubuntu**: If not already set up, follow the [official documentation](https://docs.microsoft.com/en-us/windows/wsl/install) to install WSL and Ubuntu.

2. **Install AWS CLI**:

```bash

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install

aws configure

```

3. **Install kubectl**:

```bash

curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.21.2/2021-07-05/bin/linux/amd64/kubectl

chmod +x ./kubectl

sudo mv ./kubectl /usr/local/bin/kubectl

```

4. **Install eksctl**:

```bash

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin

```

5. **Install Docker**: Follow the [Docker installation guide](https://docs.docker.com/engine/install/ubuntu/).

6. **Clone FastAPI Application**:

```bash

git clone https://github.com/felipe-de-godoy/FastAPI-for-Data-Delivery.git

cd FastAPI-for-Data-Delivery

```

### Step 2: Dockerizing the FastAPI Application

1. **Create Dockerfile**: In the root of your cloned project, create a `Dockerfile`:

```dockerfile

FROM tiangolo/uvicorn-gunicorn-fastapi:python3.8

COPY ./ /app

WORKDIR /app

RUN pip install -r requirements.txt

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]

```

2. **Build and Push Docker Image**:

```bash

docker build -t bigodoy2/fastapi-demo:latest .

docker push bigodoy2/fastapi-demo:latest

```

### Step 3: Setting Up Amazon EKS

1. **Create EKS Cluster**:

```bash

eksctl create cluster --name fastapi-cluster --region us-west-2 --nodes 3

```

2. **Verify the Cluster**:

```bash

eksctl get cluster --name fastapi-cluster --region us-west-2

```

### Step 4: Deploying to Kubernetes

1. **Create Kubernetes Deployment and Service Configuration Files**:

Create a `deployment.yaml` file:

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

name: fastapi-deployment

spec:

replicas: 3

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

image: bigodoy2/fastapi-demo:latest

ports:

- containerPort: 80

```

Create a `service.yaml` file:

```yaml

apiVersion: v1

kind: Service

metadata:

name: fastapi-service

spec:

type: LoadBalancer

selector:

app: fastapi

ports:

- protocol: TCP

port: 80

targetPort: 80

```

2. **Apply Kubernetes Configurations**:

```bash

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

```

3. **Verify Deployment**:

```bash

kubectl get deployments

kubectl get services

```

4. **Access Your Application**:

After a few minutes, your LoadBalancer will get a public IP. You can access your FastAPI application using this IP.

```bash

kubectl get svc fastapi-service

```

You should see an external IP address under the `EXTERNAL-IP` column. Open this IP in your web browser to access your FastAPI application.

### Wrapping Up

Deploying a FastAPI application via GitHub to Amazon EKS from a WSL Ubuntu environment may seem daunting initially, but by following the steps above, you can achieve a scalable and robust deployment. Using Docker allows for easy image management, and Kubernetes, backed by EKS, provides an excellent orchestration service capable of handling extensive workloads.

With these tools, you're well-equipped to deploy, manage, and scale your FastAPI applications effectively. This setup not only ensures portability but also prepares your infrastructure for future scaling needs. Happy coding and deploying! 🚀