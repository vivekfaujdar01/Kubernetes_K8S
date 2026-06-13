# ☸️ Kubernetes (K8S) Learning Roadmap

Welcome to your Kubernetes learning journey! Since you already have a solid understanding of **Docker** and have it installed on your machine, you are in a perfect position to learn Kubernetes. K8S acts as the orchestrator that manages those Docker containers at scale.

This roadmap is designed to take you from a K8S beginner to a confident practitioner using structured, hands-on learning phases.

---

## 🗺️ Path Overview

```mermaid
graph TD
    A[Prerequisites & Local Cluster] --> B[Phase 1: Core Objects & kubectl]
    B --> C[Phase 2: Configuration & Storage]
    C --> D[Phase 3: Networking & Ingress]
    D --> E[Phase 4: Advanced Workloads & Scaling]
    E --> F[Phase 5: Ecosystem Helm, GitOps]
    F --> G[Real-world Capstone Projects]
```

---

## 🛠️ Phase 0: Prerequisites & Local Cluster Setup
Before deploying anything, you need a local environment to practice. Since you have **Docker** installed, setting up a local cluster is simple.

### 1. Choose & Install a Local Kubernetes Tool
Choose **one** of the following tools to run a single-node cluster inside Docker:
*   **[kind (Kubernetes in Docker)](https://kind.sigs.k8s.io/)** (Highly Recommended for Docker users): Runs Kubernetes clusters using Docker container "nodes".
    *   *Start command:* `kind create cluster`
*   **[Minikube](https://minikube.sigs.k8s.io/docs/start/)**: The traditional tool for local K8S. Can run using Docker driver.
    *   *Start command:* `minikube start --driver=docker`
*   **Docker Desktop**: If using Docker Desktop GUI, you can enable Kubernetes directly in Settings -> Kubernetes.

### 2. Install kubectl (The CLI)
`kubectl` is the command-line tool you will use to interact with your Kubernetes cluster.
*   **Linux Installation:**
    ```bash
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    ```
*   Verify your connection to the cluster:
    ```bash
    kubectl cluster-info
    ```

---

## 📦 Phase 1: Core Kubernetes Objects & kubectl
Learn the fundamental building blocks of K8S. Every application in Kubernetes is composed of these basic declarations.

### 📔 Key Concepts to Learn
1.  **Pods**: The smallest deployable units in K8S. Understand that a Pod can run one or more containers (usually one) sharing network and storage.
2.  **ReplicaSets**: Ensure that a specified number of Pod replicas are running at any given time.
3.  **Deployments**: Declarative updates for Pods and ReplicaSets. This is how you run stateless applications (web servers, APIs) and roll out updates without downtime.
4.  **Services**: An abstract way to expose an application running on a set of Pods as a network service.
    *   *ClusterIP* (Internal only)
    *   *NodePort* (Exposes port on each Node's IP)
    *   *LoadBalancer* (Uses external load balancer)
5.  **Namespaces**: Virtual clusters within your physical cluster to isolate resources (e.g., `dev`, `staging`, `prod`).

### 🛠️ Hands-on Exercises
*   [ ] Write a YAML definition for a single Pod running `nginx`.
*   [ ] Create a Deployment with 3 replicas of your `nginx` pod.
*   [ ] Expose your deployment internally and externally using a Service.
*   [ ] Perform a rolling update (change the nginx image version) and watch how K8S replaces pods sequentially without downtime (`kubectl rollout status`).
*   [ ] Roll back the deployment to the previous version (`kubectl rollout undo`).

---

## ⚙️ Phase 2: Configuration & Storage (State Management)
Applications need configurations (environment variables, files) and persistent databases. Here is how K8S handles them.

### 📔 Key Concepts to Learn
1.  **ConfigMaps**: Store non-confidential data in key-value pairs (configs, environment variables, settings files).
2.  **Secrets**: Store sensitive data (passwords, OAuth tokens, SSH keys) using Base64 encoding.
3.  **Volumes**: Directories accessible to containers in a Pod.
4.  **PersistentVolumes (PV)**: Cluster-level storage resources provisioned by an administrator or dynamically.
5.  **PersistentVolumeClaims (PVC)**: A request for storage by a user/Pod.

### 🛠️ Hands-on Exercises
*   [ ] Create a ConfigMap with database connection strings and mount it as environment variables inside a Pod.
*   [ ] Create a Secret with a database password and mount it as a file inside a Pod.
*   [ ] Create a PV and PVC using local storage, mount it to a MySQL Pod, write some data, delete the Pod, and verify that the data persists when a new Pod spins up.

---

## 🌐 Phase 3: Networking & Ingress
How do pods talk to each other, and how do users from the internet access your cluster?

### 📔 Key Concepts to Learn
1.  **K8S DNS**: Every service gets a DNS entry (e.g., `http://my-service.my-namespace.svc.cluster.local`).
2.  **Ingress**: An API object that manages external access to services, typically HTTP/HTTPS, providing routing rules, TLS termination, and name-based virtual hosting.
3.  **Ingress Controllers**: The actual implementation of Ingress (usually NGINX Ingress Controller, Traefik, or Kong).
4.  **NetworkPolicies**: Rules that control the network traffic flow between Pods (K8S firewall).

### 🛠️ Hands-on Exercises
*   [ ] Install the Nginx Ingress Controller on your local cluster.
*   [ ] Deploy two different web services (`service-a` and `service-b`).
*   [ ] Write an Ingress resource to route `my-app.local/service-a` to the first service and `my-app.local/service-b` to the second.
*   [ ] Write a NetworkPolicy to block all traffic to a backend database Pod except from a frontend API Pod.

---

## 🚀 Phase 4: Advanced Workloads & Cluster Operations
Running production clusters requires managing life cycles, scaling, and system visibility.

### 📔 Key Concepts to Learn
1.  **StatefulSets**: For stateful applications (like databases or Kafka) that require unique identities and stable storage.
2.  **DaemonSets**: Ensure all (or some) Nodes run a copy of a Pod (e.g., log collectors like Fluentd, monitoring agents like Prometheus).
3.  **Jobs & CronJobs**: Run finite tasks to completion (either once or on a schedule).
4.  **Probes (Health Checks)**:
    *   *Liveness Probe:* Tells K8S when to restart a container.
    *   *Readiness Probe:* Tells K8S when a container is ready to accept traffic.
    *   *Startup Probe:* Checks if the application has started up.
5.  **Resource Quotas & Limits**: Prevent containers from hogging all CPU/Memory on a Node.
6.  **Horizontal Pod Autoscaler (HPA)**: Automatically scales the number of pods based on CPU/Memory usage.

### 🛠️ Hands-on Exercises
*   [ ] Implement Liveness and Readiness probes in a Deployment.
*   [ ] Deploy a CPU-intensive service, set CPU limits, and configure a Horizontal Pod Autoscaler. Run a load test to watch K8S dynamically spin up new replicas.
*   [ ] Schedule a CronJob that backs up a simulated database every 5 minutes.

---

## 📦 Phase 5: The K8S Ecosystem & Production Readiness
Modern Kubernetes usage extends beyond raw YAML files.

### 📔 Key Concepts to Learn
1.  **Helm (The Package Manager)**: Allows you to package, share, and deploy complex applications with pre-configured templates.
2.  **GitOps (ArgoCD or Flux)**: Defining infrastructure and application state in Git, making Git the single source of truth.
3.  **Observability**:
    *   *Metrics:* Prometheus & Grafana.
    *   *Logging:* EFK (Elasticsearch, Fluentd, Kibana) or LGTM (Loki, Grafana, Tempo, Mimir) stack.

### 🛠️ Hands-on Exercises
*   [ ] Install **Helm** and use it to deploy **Prometheus and Grafana** to monitor your cluster.
*   [ ] Set up **ArgoCD** locally and deploy an application by pushing YAMLs to a Git repository.

---

## 🏆 Real-World Capstone Projects
Apply what you've learned to build real projects.

### 1. The Multi-Tier Web Application
*   **Goal:** Deploy a Python Flask / Node.js web app that talks to a Redis cache and PostgreSQL database.
*   **Requirements:**
    *   Flask/Node.js app as a **Deployment** with 3 replicas.
    *   Redis and PostgreSQL as **StatefulSets** with persistent volumes.
    *   Secrets for passwords, ConfigMaps for configuration.
    *   Access the front end via an **Ingress** route.

### 2. Zero-Downtime Deployment Pipeline
*   **Goal:** Set up a mini CI/CD system.
*   **Requirements:**
    *   Push code to GitHub -> Trigger GitHub Actions to build a Docker image and push to Docker Hub.
    *   Update the image tag in your GitOps repo.
    *   **ArgoCD** automatically syncs and triggers a rolling update on your cluster.

---

## 📚 Recommended Free Resources
*   **Official K8S Docs**: [kubernetes.io/docs/home](https://kubernetes.io/docs/home/) (The best source, very searchable).
*   **Interactive Learning**: [Killercoda](https://killercoda.com/) or [Play with Kubernetes](https://labs.play-with-k8s.com/) (Browser-based free playgrounds).
*   **YouTube Channels**:
    *   *TechWorld with Nana* (Excellent beginner friendly explanations).
    *   *KubeSimplify* (Great tutorials).
    *   *KodeKloud* (Visual breakdowns).
