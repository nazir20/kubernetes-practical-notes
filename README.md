# Kubernetes & Docker – Practical Notes

<img src="https://skillicons.dev/icons?i=kubernetes,docker,aws,spring" />

## 1. What is Kubernetes?

**Kubernetes (K8s)** is an open-source container orchestration platform. It automates the deployment, scaling, networking, and management of containerized applications.

Imagine you have several Spring Boot microservices:
- Eureka Server
- Food Service
- Order Service
- User Service
- Restaurant Service

Each service runs inside a Docker container. Kubernetes manages these containers across one or more machines (called **Nodes**).

### Why do we need Kubernetes?

Without Kubernetes, you would have to manage containers manually:
- Start and stop containers.
- Restart crashed applications.
- Manage communication between services.
- Scale applications when traffic increases.
- Manage configuration and secrets.

Kubernetes automates these responsibilities.

### Important Kubernetes concepts

| Concept | Description |
|---|---|
| **Cluster** | The complete Kubernetes environment. |
| **Node** | A machine (VM or physical server) running workloads. |
| **Pod** | The smallest deployable unit. Usually contains one application container. |
| **Deployment** | Manages Pods, replicas, updates, and replacements. |
| **StatefulSet** | Manages applications that need stable identities or persistent storage. |
| **Service** | Provides a stable network endpoint for accessing Pods. |
| **ConfigMap** | Stores non-sensitive configuration. |
| **Secret** | Stores sensitive configuration, such as passwords and credentials. |
| **Namespace** | Logically separates resources inside a cluster. |
| **Ingress** | Manages external HTTP/HTTPS access to services. |
| **PersistentVolume (PV)** | Represents storage available to the cluster. |
| **PersistentVolumeClaim (PVC)** | Requests storage for an application. |

### How the components work together

A typical application deployment looks like this:

1. Build a Spring Boot application into a JAR.
2. Create a Docker image containing the JAR.
3. Push the image to Docker Hub or another container registry.
4. Kubernetes pulls the image.
5. A Deployment creates Pods.
6. A Service provides a stable endpoint to access those Pods.
7. ConfigMaps and Secrets provide configuration.

**Example architecture:**

```text
              Kubernetes Cluster
                      |
              +-------+-------+
              |               |
            Node 1          Node 2
              |               |
          +---+---+       +---+---+
          |       |       |       |
        Food    Order   User   Restaurant
         Pod     Pod    Pod       Pod
          |       |       |       |
          +-------+-------+-------+
                      |
                Kubernetes
                   Services
```

---

## 2. What is kubectl?

**kubectl** (pronounced cube-control) is the command-line tool used to communicate with and manage a Kubernetes cluster.

Think of it this way:

- **Kubernetes** = The platform managing your applications.
- **kubectl** = The tool you use to give instructions to Kubernetes.

For example:

```bash
kubectl get pods
```

This asks Kubernetes to list the Pods in your current namespace.

### Basic kubectl structure

```bash
kubectl <command> <resource> <name> <options>
```

Examples:

```bash
kubectl get pods
kubectl describe pod food-app-123
kubectl delete pod food-app-123
```

---

# 3. Useful Kubernetes Commands

## Cluster information

```bash
# Check cluster connection
kubectl cluster-info

# Display cluster nodes
kubectl get nodes

# Detailed node information
kubectl describe nodes

# Show current context
kubectl config current-context

# List available contexts
kubectl config get-contexts
```

## Pods

```bash
# List all Pods
kubectl get pods

# List Pods with more information (IP and Node)
kubectl get pods -o wide

# Continuously watch Pod status
kubectl get pods -w

# Get detailed information about a Pod
kubectl describe pod <pod-name>

# View application logs
kubectl logs <pod-name>

# Follow logs in real time
kubectl logs -f <pod-name>

# View logs from the previous crashed container
kubectl logs <pod-name> --previous

# Access a running container's terminal
kubectl exec -it <pod-name> -- sh

# Delete a Pod
kubectl delete pod <pod-name>
```

**Tip:** If a Pod is managed by a Deployment, Kubernetes normally creates a replacement after you delete it.

## Deployments

```bash
# List Deployments
kubectl get deployments

# Get detailed Deployment information
kubectl describe deployment <deployment-name>

# Restart a Deployment
kubectl rollout restart deployment/<deployment-name>

# Check rollout status
kubectl rollout status deployment/<deployment-name>

# View rollout history
kubectl rollout history deployment/<deployment-name>

# Undo the latest rollout
kubectl rollout undo deployment/<deployment-name>

# Scale a Deployment
kubectl scale deployment/<deployment-name> --replicas=3

# Update the container image
kubectl set image deployment/<deployment-name> <container-name>=<image>:<tag>
```

## Services

```bash
# List Services
kubectl get services

# Short version
kubectl get svc

# Detailed Service information
kubectl describe service <service-name>

# List Services with endpoints
kubectl get endpoints
```

## ConfigMaps and Secrets

```bash
# List ConfigMaps
kubectl get configmaps

# View ConfigMap details
kubectl describe configmap <configmap-name>

# List Secrets
kubectl get secrets

# View Secret metadata
kubectl describe secret <secret-name>
```

Avoid printing Secret values in shared terminals or logs.

## Apply and delete YAML files

```bash
# Apply all YAML files in the current directory
kubectl apply -f .

# Apply one YAML file
kubectl apply -f deployment.yaml

# Delete resources defined in a YAML file
kubectl delete -f deployment.yaml

# Delete all resources defined in the current directory
kubectl delete -f .
```

## Events and troubleshooting

```bash
# List recent cluster events
kubectl get events

# Sort events by time
kubectl get events --sort-by=.metadata.creationTimestamp

# Show all resources
kubectl get all

# Check resource usage (requires Metrics Server)
kubectl top nodes
kubectl top pods

# Show resources across all namespaces
kubectl get pods -A
```

## Namespaces

```bash
# List namespaces
kubectl get namespaces

# List Pods in a specific namespace
kubectl get pods -n <namespace>

# Create a namespace
kubectl create namespace <namespace>

# Set the current context's default namespace
kubectl config set-context --current --namespace=<namespace>
```

---

# 4. Useful Docker Commands

Docker is a platform for building, packaging, and running applications in containers.

## Images

```bash
# List local images
docker images

# Build an image from the Dockerfile
docker build -t <image-name>:<tag> .

# Remove an image
docker rmi <image-name>:<tag>

# Remove unused images
docker image prune

# Inspect an image
docker inspect <image-name>
```

## Containers

```bash
# List running containers
docker ps

# List all containers, including stopped ones
docker ps -a

# Start a container
docker start <container-name>

# Stop a container
docker stop <container-name>

# Restart a container
docker restart <container-name>

# Remove a container
docker rm <container-name>

# View container logs
docker logs <container-name>

# Follow logs
docker logs -f <container-name>

# Access container terminal
docker exec -it <container-name> sh

# Inspect a container
docker inspect <container-name>
```

## Running containers

```bash
# Run a container in the background
docker run -d --name my-app <image-name>

# Map container port 8080 to host port 8080
docker run -d -p 8080:8080 <image-name>

# Pass environment variables
docker run -d -e SPRING_PROFILES_ACTIVE=prod <image-name>

# Run with a restart policy
docker run -d --restart unless-stopped <image-name>
```

## Docker Hub

```bash
# Log in to Docker Hub
docker login

# Tag an image
docker tag my-app:latest username/my-app:latest

# Push an image
docker push username/my-app:latest

# Pull an image
docker pull username/my-app:latest

# Log out
docker logout
```

## Docker Compose

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# Rebuild and start services
docker compose up -d --build

# View running services
docker compose ps

# View logs
docker compose logs

# Follow logs for one service
docker compose logs -f <service-name>

# Stop services and remove volumes
docker compose down -v
```

**Warning:** `docker compose down -v` deletes the Compose-managed volumes and can remove database data.

---

# 5. Deploying a Spring Boot Microservice to Kubernetes

A typical workflow for your project:

### Step 1 – Build the JAR

```bash
mvn clean package -DskipTests
```

### Step 2 – Build the Docker image

```bash
docker build -t cihanalbora/food-service:latest .
```

### Step 3 – Push to Docker Hub

```bash
docker push cihanalbora/food-service:latest
```

### Step 4 – Restart the Kubernetes Deployment

```bash
kubectl rollout restart deployment/food-app
```

### Step 5 – Check the Pods

```bash
kubectl get pods
```

### Step 6 – Check application logs

```bash
kubectl logs -f <pod-name>
```

### Step 7 – Check rollout status

```bash
kubectl rollout status deployment/food-app
```

---

# 6. Common Kubernetes Pod Statuses

| Status | Meaning |
|---|---|
| `Pending` | Pod is waiting to be scheduled or resources are unavailable. |
| `ContainerCreating` | Kubernetes is preparing the container. |
| `Running` | Pod is running. |
| `Completed` | Container finished successfully. |
| `CrashLoopBackOff` | Container repeatedly crashes and Kubernetes waits before restarting it. |
| `ImagePullBackOff` | Kubernetes cannot pull the container image. |
| `ErrImagePull` | Image download failed. |
| `Error` | Container terminated with an error. |

### Troubleshooting workflow

When an application fails:

```bash
# 1. Check Pod status
kubectl get pods

# 2. Get detailed information
kubectl describe pod <pod-name>

# 3. Check current logs
kubectl logs <pod-name>

# 4. Check previous container logs
kubectl logs <pod-name> --previous

# 5. Check recent cluster events
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Important:** `kubectl describe pod` shows Kubernetes-level information and events. `kubectl logs` shows what your application printed.

---

# 7. Quick Reference – Commands I Use Most

| Task | Command |
|---|---|
| List Pods | `kubectl get pods` |
| Watch Pods | `kubectl get pods -w` |
| List Deployments | `kubectl get deployments` |
| List Services | `kubectl get svc` |
| Inspect Pod | `kubectl describe pod <name>` |
| Application logs | `kubectl logs <name>` |
| Previous crash logs | `kubectl logs <name> --previous` |
| Restart application | `kubectl rollout restart deployment/<name>` |
| Check deployment | `kubectl rollout status deployment/<name>` |
| Apply YAML | `kubectl apply -f .` |
| Build Docker image | `docker build -t <name>:<tag> .` |
| Push image | `docker push <name>:<tag>` |
| List Docker images | `docker images` |
| List containers | `docker ps -a` |
| Container logs | `docker logs <name>` |

## 8. Important Difference

| Docker | Kubernetes |
|---|---|
| Builds container images | Orchestrates containers |
| Runs containers | Manages Pods |
| Uses Dockerfiles | Uses YAML manifests |
| Manages individual containers | Manages deployments and replicas |
| Docker Compose manages multi-container applications on a host | Kubernetes manages workloads across a cluster |

**Remember:**

- Docker packages your application into an image.
- Kubernetes runs and manages your application.
- kubectl lets you communicate with Kubernetes.
- Docker Hub stores and distributes your images.
- AWS EKS provides a managed Kubernetes cluster.
