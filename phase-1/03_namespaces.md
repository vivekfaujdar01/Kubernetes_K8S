# 🌐 Lesson 1: Namespaces in Kubernetes

In this lesson, you will learn about **Namespaces** in Kubernetes—what they are, why they are used, how they isolate resources, and how to work with them using `kubectl`.

---

## 📖 What is a Namespace?

A **Namespace** is a way to divide cluster resources between multiple users, teams, or environments. You can think of a Namespace as a **virtual cluster** inside your physical Kubernetes cluster.

By default, Kubernetes starts with a few out-of-the-box namespaces:
*   **`default`**: The default namespace for resources created without specifying one.
*   **`kube-system`**: The namespace for objects created by the Kubernetes control plane itself (e.g., DNS, API server, proxy).
*   **`kube-public`**: A namespace that is readable by all users (including unauthenticated ones), typically used for public cluster bootstrap information.
*   **`kube-node-lease`**: Holds lease objects associated with each node to help determine node availability (heartbeats).

---

## 🎯 Why Use Namespaces?

1.  **Isolation & Organization**: Separate different environments (e.g., `dev`, `staging`, `prod`) or different teams (e.g., `marketing`, `billing`) so they don't accidentally interfere with each other's resources.
2.  **Naming Collisions**: Two different teams can create a service called `frontend-db` as long as they are in different namespaces.
3.  **Resource Limits**: You can set resource quotas (CPU/Memory limits) per namespace to prevent a single team or application from hogging the entire cluster.
4.  **Access Control**: Secure your cluster by restricting permissions (using RBAC) so users can only access resources in their specific namespace.

---

## 🛠️ Hands-on Tutorial

Let's learn how to manage and use namespaces in practice.

### 1. List Existing Namespaces
To see the active namespaces in your cluster, run:
```bash
kubectl get namespaces
# Or use the shorthand:
kubectl get ns
```

**Example Output:**
```text
NAME              STATUS   AGE
default           Active   2d
kube-node-lease   Active   2d
kube-system       Active   2d
kube-public       Active   2d
```

### 2. Create a New Namespace
There are two ways to create a namespace: declaratively (with YAML) or imperatively (directly via CLI).

#### Method A: Imperative (Fastest)
```bash
kubectl create namespace phase1-learning
```

#### Method B: Declarative (Best Practice for Production)
Save the following as `namespace.yaml`:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: phase1-learning
  labels:
    environment: learning
```
Apply it to the cluster:
```bash
kubectl apply -f namespace.yaml
```

### 3. Deploying Resources to a Specific Namespace
By default, commands run in the `default` namespace. To target your new namespace, append the `--namespace` or `-n` flag:

```bash
# Deploy a temporary pod to our new namespace
kubectl run test-pod --image=nginx -n phase1-learning
```

If you try to view this pod without the namespace flag, it won't show up:
```bash
# This searches the "default" namespace
kubectl get pods
# Output: No resources found in default namespace.

# This searches our target namespace
kubectl get pods -n phase1-learning
# Output: test-pod   1/1     Running   0          10s
```

### 4. Switch the Default Namespace (Context Hook)
Typing `-n phase1-learning` every time is tedious. You can change your active `kubectl` context to default to your new namespace:

```bash
kubectl config set-context --current --namespace=phase1-learning
```
Now, any command you run (e.g., `kubectl get pods` or `kubectl apply`) will automatically target `phase1-learning` unless specified otherwise!

To switch back to `default`:
```bash
kubectl config set-context --current --namespace=default
```

### 5. Cleaning Up (Delete Namespace)
Deleting a namespace deletes **everything** inside it (Pods, Services, Deployments, etc.).
```bash
kubectl delete namespace phase1-learning
```
*Note: This command might take a minute as Kubernetes systematically terminates all active resources within the namespace before removing it.*

---

## 🧠 Practice Challenges
1.  Create a namespace called `playground`.
2.  Set your active context to `playground`.
3.  Deploy a pod named `my-test-web` with the image `httpd` (Apache web server) without specifying the `-n` flag.
4.  Switch back to the `default` namespace and verify that `my-test-web` is NOT in the `default` namespace but IS in the `playground` namespace.
5.  Delete the `playground` namespace to clean up.
