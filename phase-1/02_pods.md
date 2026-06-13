# 📦 Lesson 2: Pods in Kubernetes

In this lesson, you will learn about **Pods**—the fundamental runtime unit in Kubernetes. You will understand how they work, how to define them in YAML, and how to inspect, log, and troubleshoot them.

---

## 📖 What is a Pod?

A **Pod** is the smallest and simplest deployable unit in Kubernetes. It represents a single instance of a running process in your cluster.

### Key Characteristics of a Pod:
*   **One or More Containers**: A Pod typically runs a single container (like a Docker container). However, in advanced cases, it can run multiple tightly coupled containers that need to share resources (this is known as the **Sidecar Pattern**).
*   **Shared Network**: All containers in a Pod share the same network namespace, meaning they share the same IP address and port space. They can communicate with each other using `localhost`.
*   **Shared Storage**: You can define shared storage volumes that all containers in the Pod can mount and access.
*   **Ephemeral Nature**: Pods are temporary. They do not self-heal. If a Pod dies, it is gone forever unless managed by a controller (like a ReplicaSet or Deployment).

---

## 🏗️ Pod YAML Manifest Explained

Create a file named `nginx-pod.yaml` and paste the following content:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: default
  labels:
    app: webserver
    tier: frontend
spec:
  containers:
  - name: web-container
    image: nginx:1.25.3
    ports:
    - containerPort: 80
      name: http
    resources:
      limits:
        memory: "128Mi"
        cpu: "500m"
      requests:
        memory: "64Mi"
        cpu: "250m"
```

### Manifest Breakdown:
*   **`apiVersion`**: Defines the Kubernetes API version used (v1 for Pods).
*   **`kind`**: The type of resource we are creating (`Pod`).
*   **`metadata`**: Data that uniquely identifies the object, including its `name`, namespace, and `labels` (key-value pairs used to organize resources).
*   **`spec`**: The desired state of the Pod. Here, we specify the containers we want to run, their image (`nginx:1.25.3`), ports, and resource limits (limiting the container to 128 Megabytes of RAM and 0.5 CPU cores).

---

## 🛠️ Hands-on Tutorial

Let's interact with Pods using `kubectl`.

### 1. Deploy the Pod
Apply the YAML file to your cluster:
```bash
kubectl apply -f nginx-pod.yaml
```

*Tip: You can also create a Pod directly without YAML using `kubectl run`:*
```bash
kubectl run nginx-quick --image=nginx
```

### 2. View Active Pods
List all Pods in the current namespace:
```bash
kubectl get pods
# Get more details (like IP address and Node it is running on):
kubectl get pods -o wide
```

### 3. Inspect Pod Details
To see the internal configuration, state, events, and lifecycle history of a Pod:
```bash
kubectl describe pod nginx-pod
```
*Look at the **Events** section at the bottom of the output—it is extremely useful for finding out why a Pod failed to start (e.g., ImagePullBackOff or CrashLoopBackOff).*

### 4. Fetch Logs from Container
Read the output (stdout/stderr) of the container running inside the Pod:
```bash
kubectl logs nginx-pod
# Follow logs in real-time (similar to tail -f):
kubectl logs -f nginx-pod
```

### 5. Execute Commands Inside Pod (Debugging)
Start an interactive shell inside the container of the Pod:
```bash
kubectl exec -it nginx-pod -- /bin/bash
# (Once inside, you can run commands like `curl localhost`, then type `exit` to leave)
```

### 6. Forward Ports Locally
You can connect to your pod from your host machine without exposing it to the internet:
```bash
kubectl port-forward nginx-pod 8080:80
```
Open a browser and navigate to `http://localhost:8080` (or run `curl localhost:8080` in another terminal). You will see the default Nginx welcome page! Press `Ctrl + C` in the terminal to stop forwarding.

### 7. Delete the Pod
```bash
kubectl delete pod nginx-pod
# Or delete using the YAML file:
kubectl delete -f nginx-pod.yaml
```

---

## 🤝 Multi-Container Pods (Sidecar Pattern)

Sometimes you want a second container to help the main container. For example, a log shipping container or a proxy.

Here is an example YAML (`multi-container-pod.yaml`) showing how two containers share the same directory:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  volumes:
  - name: shared-data
    emptyDir: {}
  containers:
  - name: writer-container
    image: alpine
    command: ["/bin/sh", "-c", "while true; do echo 'Hello from writer' >> /usr/share/nginx/html/index.html; sleep 5; done"]
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html
  - name: reader-container
    image: nginx:alpine
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html
```
*In this setup, `writer-container` constantly writes to `index.html` in a shared volume, and `reader-container` (Nginx) serves that file. Both share the exact same filesystem storage for that path.*

To fetch logs from a specific container in a multi-container pod:
```bash
kubectl logs multi-container-pod -c reader-container
```

---

## 🧠 Practice Challenges
1.  Deploy a Pod named `alpine-sleeper` using the `alpine` image that runs the command `sleep 3600`.
2.  Use `kubectl exec` to enter `alpine-sleeper` and install curl (`apk add curl`).
3.  Write a Pod YAML that runs `redis:alpine` and limits memory usage to `64Mi`. Deploy it and verify the limits using `kubectl describe`.
