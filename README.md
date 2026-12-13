# Kubernetes Deployment Using Docker

## Project Overview

This project demonstrates deploying a containerized Django Todo application using Docker and Kubernetes.

The application is packaged into a Docker image and deployed to a Kubernetes cluster using a Kubernetes Deployment and Service configuration.

Both Kubernetes resources (Deployment and Service) are defined in a single YAML file (`deploy.yml`).

The Kubernetes Deployment manages application replicas, while the Service exposes the application so that users can access it.

## Technologies Used

- Docker
- Kubernetes
- Minikube
- Docker Hub
- YAML
- kubectl
- Linux

## Project Architecture

Developer → Application Code → Docker Build → Docker Image → Docker Hub → Kubernetes Deployment → Kubernetes Service → Application Access

## Project Structure

```text
kubernetes-docker-project/
│
├── Dockerfile
├── deploy.yml
└── README.md
```

## Project Implementation

### 1. Build Docker Image

Build the Docker image:

```bash
docker build -t ajay2929/todo-app:01 .
```

### 2. Push Image to Docker Hub

Login to Docker Hub:

```bash
docker login
```

Push the image:

```bash
docker push ajay2929/todo-app:01
```

### 3. Create Kubernetes Configuration

Created a single `deploy.yml` file containing:

**Deployment:**
- Deploys the Docker container.
- Maintains 3 application replicas.
- Uses the Docker Hub image.
- Exposes container port 8000.

**Service:**
- Exposes the application.
- Provides network access to application pods.
- Allows users to access the application.

### 4. Apply Kubernetes Configuration

Deploy the application:

```bash
kubectl apply -f deploy.yml
```

### 5. Verify Kubernetes Resources

Check deployments:

```bash
kubectl get deployments
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get services
```

### 6. Access the Application

For Minikube:

```bash
minikube service todo-service
```

For an AWS EC2-based Kubernetes cluster, configure the appropriate Service type and network access.

## Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl apply -f deploy.yml` | Apply configuration |
| `kubectl get deployments` | View deployments |
| `kubectl get pods` | View running pods |
| `kubectl get services` | View services |
| `kubectl describe pod POD_NAME` | Inspect a pod |
| `kubectl logs POD_NAME` | View application logs |
| `kubectl delete -f deploy.yml` | Delete resources |

## Key Learnings

- Containerizing applications using Docker.
- Building and pushing Docker images to Docker Hub.
- Deploying applications using Kubernetes.
- Creating Kubernetes Deployment and Service resources.
- Managing multiple application replicas.
- Using kubectl to manage Kubernetes resources.
- Exposing applications through Kubernetes Services.

## Conclusion

Successfully deployed a Dockerized application using Kubernetes by defining Deployment and Service resources in a single YAML file. This project provided hands-on experience with container orchestration, application deployment, scaling, and service exposure.
