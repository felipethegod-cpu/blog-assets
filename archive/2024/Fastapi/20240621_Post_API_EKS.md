2024-06-2114:22
Status:
Tags:


# References

### Step-by-Step Instructions using AWS CLI

1. **Create the IAM User**:

```sh

aws iam create-user --user-name AdminUser

```

2. **Attach the IAM Policy to the User**:

Attach the managed policy `AdministratorAccess` to the user. This policy grants full access to all AWS resources.

```sh

aws iam attach-user-policy --user-name AdminUser --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

```

3. **Create Access Keys for the User**:

This will generate an Access Key ID and Secret Access Key, which you can use to programmatically access AWS.

```sh

aws iam create-access-key --user-name AdminUser

```

The output will be in JSON format, containing the `AccessKeyId`, `SecretAccessKey`, `UserName`, and other metadata. Store these credentials securely, as the Secret Access Key will not be shown again.

### Example Output

```json
{

"UserName": "AdminUser",

"AccessKeyId": "AKIAExampleAccessKeyId",

"Status": "Active",

"SecretAccessKey": "ExampleSecretAccessKeyWillNotBeShownAgain",

"CreateDate": "2023-07-24T00:00:00Z"

}
```

### Important Steps After Creation

1. **Store Credentials Securely**:

- Make sure to store the `AccessKeyId` and `SecretAccessKey` securely. You can use AWS Secrets Manager, AWS Systems Manager Parameter Store, or another secure storage mechanism.

2. **Configure AWS CLI with New Credentials**:

If you want to use the new credentials with the AWS CLI, you can configure them:

```sh

aws configure

```

You will be prompted to enter the `Access Key ID`, `Secret Access Key`, and the default region.

3. **Test the Configuration**:

To verify that everything is set up correctly, you can run a simple AWS CLI command:

```sh

aws sts get-caller-identity

```

This command should return the AWS account details associated with the credentials you configured.
```json
{
    "UserId": "AIDA4FKXCHKDAH65RFWCR",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/AdminUser"
}
```



Creating an Amazon EKS (Elastic Kubernetes Service) cluster and deploying a Docker image to it involves several steps. Below is a comprehensive guide to help you through the process:

### Prerequisites

1. **AWS CLI**: Ensure the AWS Command Line Interface is installed and configured.

2. **kubectl**: Ensure you have the Kubernetes command-line tool installed.

3. **eksctl**: A CLI tool for creating EKS clusters.

### Step 1: Install Necessary Tools

If you don’t have these tools installed, you can do so with the following commands:

**AWS CLI**:

```sh

# Install AWS CLI

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install

```

**kubectl**:

```sh

# Install kubectl

curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"

chmod +x ./kubectl

sudo mv ./kubectl /usr/local/bin/kubectl

```

**eksctl**:

```sh

# Install eksctl

curl --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin

```

### Step 2: Create the EKS Cluster

Run the following command to create an EKS cluster with minimal resources (`t3.micro` instance type):

```sh

eksctl create cluster \

--name minimal-cluster \

--region us-east-1 \

--nodegroup-name minimal-nodes \

--node-type t3.micro \

--nodes 1 \

--nodes-min 1 \

--nodes-max 2 \

--managed

```

This command creates an EKS cluster named `minimal-cluster` in the `us-east-1 region with a managed node group using `t3.micro` instances. It starts with 1 node, which can scale up to a maximum of 2 nodes if needed.

### Step 3: Configure kubectl

Once the cluster is created, configure `kubectl` to connect to the new EKS cluster:

```sh

aws eks --region us-east-1 update-kubeconfig --name minimal-cluster

```

### Step 4: Create a Deployment for Your Docker


1. **Create a Deployment YAML file**: Create a simple Kubernetes Deployment YAML file to deploy your Docker image. Replace `your-docker-image` with the path to your Docker image.

```yaml

apiVersion: apps/v1

kind: Deployment

metadata:

name: minimal-deployment

spec:

replicas: 1

selector:

matchLabels:

app: minimal-app

template:

metadata:

labels:

app: minimal-app

spec:

containers:

- name: minimal-container

image: your-docker-image

ports:

- containerPort: 80

```

2. **Save the YAML file**: Save this file as `deployment.yaml`.

### Step 4: Apply the Deployment

Apply the deployment using `kubectl`:

```sh

kubectl apply -f deployment.yaml

```

### Step 5: Expose Your Deployment

To make your application accessible, expose your deployment by creating a Service. Here is a simple Service configuration:



```yaml

type: LoadBalancer

selector:

app: minimal-app

ports:

- protocol: TCP

port: 80

targetPort: 80

```

1. **Save the Service YAML**: Save this file as `service.yaml`.

### Step 6: Apply the Service

Apply the service using `kubectl`:

```sh

kubectl apply -f service.yaml

```

### Step 7: Verify the Deployment

You can verify that your deployment is running and your service is exposed:

```sh

kubectl get deployments

kubectl get services

```
