# 🔌 Lesson 5: Services in Kubernetes

In this lesson, you will learn about **Services**—the mechanism that allows Pods to talk to each other and exposes them to external clients or the internet. You will learn about the main service types: `ClusterIP`, `NodePort`, and `LoadBalancer`.

---

## 📖 Why Do We Need Services?

In Kubernetes, **Pods are ephemeral** (temporary). When a Pod dies, it is replaced with a new Pod that gets a **different IP address**.

If you have a frontend application that needs to talk to a backend database, you cannot hardcode the database Pod's IP. If the database Pod restarts, its IP changes, and the frontend will break.

A **Service** provides a **stable, static IP address and DNS name** that maps to a dynamic set of Pods. Even if the underlying Pods are terminated and replaced with new IPs, the Service IP remains constant, automatically routing traffic to the healthy Pods.

```mermaid
graph TD
    Client[Client/User] -->|Traffic| Service[Service / Stable IP: 10.96.0.10]
    Service -->|Routes to| Pod1[Pod A / IP: 172.17.0.4]
    Service -->|Routes to| Pod2[Pod B / IP: 172.17.0.5]
    Service -->|Routes to| Pod3[Pod C / IP: 172.17.0.6]
```

---

## ⚙️ Service Types

Kubernetes offers three main service types:

### 1. ClusterIP (Default)
Exposes the service on a cluster-internal IP. This service is **only accessible from within the cluster**.
*   *Use Case*: Database, cache, or internal microservices that shouldn't be exposed to the outside world.

### 2. NodePort
Exposes the service on each Node's IP at a static port (typically in the range of `30000-32767`). You can access the service from outside the cluster by requesting `<NodeIP>:<NodePort>`.
*   *Use Case*: Local development, testing, or quick-and-dirty external exposure.

### 3. LoadBalancer
Exposes the service externally using a cloud provider's load balancer (AWS ELB, GCP LB, Azure ALB, etc.). It automatically provisions a load balancer and routes traffic to a `NodePort` and `ClusterIP` under the hood.
*   *Use Case*: Exposing production applications to the internet.

---

## 📐 Understanding Ports: Port vs TargetPort vs NodePort

A common source of confusion is the three port definitions in a Service manifest:

*   **`port`**: The port that the Service itself exposes inside the cluster. Other Pods will access the service on this port.
*   **`targetPort`**: The port that the application inside the container is listening on (e.g., port 80 for Nginx).
*   **`nodePort`**: The port exposed on every Node's physical IP for external access (only used in `NodePort` and `LoadBalancer` services).

---

## 🏗️ Hands-on Tutorial

Let's deploy a web application and expose it internally (ClusterIP) and externally (NodePort).

### Step 1: Deploy a Web Application (The Backend)
Save the following as `web-app-deploy.yaml` and apply it:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello-web-pod
  template:
    metadata:
      labels:
        app: hello-web-pod
    spec:
      containers:
      - name: web
        image: nginxdemos/hello:plain
        ports:
        - containerPort: 80
```
Deploy it:
```bash
kubectl apply -f web-app-deploy.yaml
```

---

### Step 2: Create a ClusterIP Service (Internal Only)
Save the following as `clusterip-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-internal-service
spec:
  type: ClusterIP
  selector:
    # This must match the labels of our target pods
    app: hello-web-pod
  ports:
  - port: 8080        # Port exposed by the Service
    targetPort: 80    # Port the Nginx container listens on
```
Deploy it:
```bash
kubectl apply -f clusterip-service.yaml
```

Check the service:
```bash
kubectl get svc hello-internal-service
```
**Output:**
```text
NAME                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
hello-internal-service   ClusterIP   10.96.220.14    <none>        8080/TCP   10s
```

#### Test Internal Connectivity:
Since this is internal-only, you cannot access `10.96.220.14` from your host terminal. You must test it from *inside* the cluster:

1. Spin up a temporary test pod and run a curl request:
   ```bash
   kubectl run curl-test --rm -it --image=curlimages/curl -- curl http://hello-internal-service:8080
   ```
   *Notice that we used the Service name (`hello-internal-service`) instead of its IP. Kubernetes DNS automatically resolves the service name to the ClusterIP!*

---

### Step 3: Create a NodePort Service (External Access)
Save the following as `nodeport-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-external-service
spec:
  type: NodePort
  selector:
    app: hello-web-pod
  ports:
  - port: 80
    targetPort: 80
    nodePort: 32000  # We can manually set the port (must be between 30000-32767)
```
Deploy it:
```bash
kubectl apply -f nodeport-service.yaml
```

Check the service:
```bash
kubectl get svc hello-external-service
```
**Output:**
```text
NAME                     TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
hello-external-service   NodePort   10.96.111.90    <none>        80:32000/TCP   12s
```

#### Test External Connectivity:
If you are running a local cluster:
*   **Minikube**: You can get the URL automatically using:
    ```bash
    minikube service hello-external-service --url
    ```
*   **Kind**: Kind clusters run inside a Docker container. To access it, you need the node's container IP. You can also curl localhost if you mapped the port when creating the cluster:
    ```bash
    curl localhost:32000
    ```
    *Note: If port mapping is not configured in Kind, you can find the cluster node IP with `kubectl get nodes -o wide` and access `http://<Node-IP>:32000`.*

---

### Step 4: Clean Up
```bash
kubectl delete -f web-app-deploy.yaml
kubectl delete svc hello-internal-service
kubectl delete svc hello-external-service
```

---

## 🧠 Practice Challenges
1.  Deploy a Pod running `redis:alpine` with the label `app=redis-db`.
2.  Create a `ClusterIP` service named `redis-service` that exposes port `6379`.
3.  Deploy a second Pod running `alpine` and use `nc` or `telnet` (or install redis-cli) to verify you can connect to `redis-service:6379`.
