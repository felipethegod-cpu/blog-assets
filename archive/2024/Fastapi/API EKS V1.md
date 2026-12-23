2024-06-2211:13
Status:
Tags:


# References

In the second part of this blog post, we'll walk through the process of containerizing a FastAPI application and deploying it using Kubernetes. FastAPI is an excellent choice for building APIs due to its high performance and ease of use, which can be particularly beneficial for data engineers and data scientists working with data-centric services and applications.

## Prerequisites

1. Basic knowledge of FastAPI.
2. Docker installed on your system.
3. A Kubernetes cluster set up (Minikube, EKS, GKE, etc.).
4. `kubectl` configured to interact with your Kubernetes cluster.

## Step 1: Dockerize Your FastAPI Application

### Creating the FastAPI Application

First, let's assume you have a simple FastAPI application named `main.py`:

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Welcome to FastAPI - from Data Engineer/Scientist!"}
```

### Creating the Dockerfile

Next, you'll create a Dockerfile to define how to package your FastAPI application into a Docker container.

```Dockerfile
# Dockerfile
# Use the official Python image from the Docker Hub
FROM python:3.9-slim

# Set the working directory inside the Docker container
WORKDIR /app

# Copy the requirements.txt file into the Docker image
COPY requirements.txt .

# Install the dependencies specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of your FastAPI code into the Docker image
COPY . .

# Expose the port your FastAPI app runs on (default is 8000)
EXPOSE 8000

# Command to run the FastAPI application using Uvicorn
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Creating requirements.txt

You'll also need a `requirements.txt` file specifying the dependencies for your FastAPI application:

```txt
fastapi
uvicorn
```

### Building and Running the Docker Image

Build your Docker image with a tag, e.g., `fastapi-app`:

```sh
docker build -t fastapi-app .
```

Run the Docker container to test locally:

```sh
docker run -d -p 8000:8000 fastapi-app
```

Navigate to `http://localhost:8000` in your browser to see your FastAPI app in action.

## Step 2: Deploying the Docker Container on Kubernetes

### Creating Kubernetes Deployment and Service Manifests

Next, we'll create the necessary Kubernetes manifests to deploy the FastAPI application.

1. **Deployment Manifest** (`deployment.yaml`):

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
          image: fastapi-app:latest   # Make sure this matches your Docker image
          ports:
            - containerPort: 8000
```

2. **Service Manifest** (`service.yaml`):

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
      targetPort: 8000
  type: LoadBalancer
```

### Apply the Manifests

Apply the manifests to your Kubernetes cluster:

```sh
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Verify the Deployment

Verify that your pods are running:

```sh
kubectl get pods
```

And get the external IP of the service:

```sh
kubectl get service fastapi-service
```

Access your FastAPI app using the external IP from the above command.

(If you find errors running the kubectl commands, please try to install minikube, this may help you.)

## Conclusion

In this post, we've demonstrated how to containerize a FastAPI application and deploy it on a Kubernetes cluster. This setup is particularly useful for data engineers and data scientists who need robust, scalable, and high-performance APIs for their data workflows. 

With the basics covered, you can now extend this setup with additional services, integrate it with other parts of your data pipeline, or add CI/CD workflows to automate deployments.

Stay tuned for more tutorials on leveraging containerization and orchestration for data-centric applications!