# 👥 Lesson 3: ReplicaSets in Kubernetes

In this lesson, you will learn about **ReplicaSets**—the agents responsible for scaling and ensuring the high availability of Pods. You will learn how label selectors bind ReplicaSets to Pods, how self-healing works, and how to scale applications.

---

## 📖 What is a ReplicaSet?

A **ReplicaSet** is a controller whose primary purpose is to maintain a stable set of replica Pods running at any given time. If there are too few Pods, it creates more. If there are too many, it deletes the extras.

### Why do we need ReplicaSets?
If you deploy a raw Pod and the node hosting it fails, the Pod is lost. A ReplicaSet monitors the state of your pods across the cluster. If a Pod goes down (e.g., node crash, out-of-memory kill), the ReplicaSet immediately detects it and schedules a replacement Pod on another healthy node. This is called **Self-Healing**.

---

## 🔗 The Magic of Labels and Selectors

How does a ReplicaSet know which Pods belong to it? It does **not** keep a list of Pod names. Instead, it uses **Labels** and **Selectors**.

*   **Labels**: Key-value pairs attached to Pods (e.g., `app: my-web-app`).
*   **Selectors**: A query defined in the ReplicaSet configuration that tells it to "look for any Pod with the label `app: my-web-app`."

If the ReplicaSet counts fewer than the desired replicas matching that label, it will spin up a new Pod template with that exact label.

---

## 🏗️ ReplicaSet YAML Manifest

Save the following as `nginx-replicaset.yaml`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx-app
spec:
  # 1. Number of replicas we want
  replicas: 3
  # 2. Selector tells the ReplicaSet which pods to manage
  selector:
    matchLabels:
      app: nginx-pod
  # 3. Pod Template used to create new pods if needed
  template:
    metadata:
      labels:
        app: nginx-pod
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
```

> [!IMPORTANT]
> The labels defined in `spec.template.metadata.labels` **must** match the selector in `spec.selector.matchLabels`. If they do not match, Kubernetes will refuse to create the ReplicaSet because it would create Pods that it immediately ignores!

---

## 🛠️ Hands-on Tutorial

### 1. Deploy the ReplicaSet
Apply the manifest to the cluster:
```bash
kubectl apply -f nginx-replicaset.yaml
```

### 2. Verify Replica Count
List your ReplicaSets and the Pods they created:
```bash
kubectl get replicaset
# Shorthand:
kubectl get rs
```
**Output:**
```text
NAME               DESIRED   CURRENT   READY   AGE
nginx-replicaset   3         3         3       15s
```

Check the pods created by the ReplicaSet:
```bash
kubectl get pods -l app=nginx-pod
```
*Notice that the Pod names start with `nginx-replicaset-` followed by a random 5-character suffix.*

### 3. Test Self-Healing (Delete a Pod)
Let's see what happens if a Pod suddenly dies.
```bash
# Delete one of the Pods managed by the ReplicaSet
kubectl delete pod <replace-with-one-of-your-pod-names>
```
Now immediately run:
```bash
kubectl get pods -l app=nginx-pod
```
You will see that the old Pod is terminating, but a brand new Pod was created **instantly** (with a new random suffix) to maintain the replica count of 3!

### 4. Scale the ReplicaSet
You can change the number of running instances in two ways:

#### Method A: Imperative Scaling (Quick)
```bash
kubectl scale rs nginx-replicaset --replicas=5
```
Run `kubectl get pods` to verify that you now have 5 pods running.

#### Method B: Declarative Scaling (Best Practice)
1. Open `nginx-replicaset.yaml` and change `replicas: 3` to `replicas: 2`.
2. Apply the file:
   ```bash
   kubectl apply -f nginx-replicaset.yaml
   ```
Kubernetes will gracefully terminate 3 of the running pods to match the new desired count of 2.

### 5. Orphaning a Pod (Advanced Label Manipulation)
Let's prove that the ReplicaSet only cares about labels.

1. List your pods:
   ```bash
   kubectl get pods -l app=nginx-pod
   ```
2. Modify the labels of one of the pods so that it no longer matches `app=nginx-pod`:
   ```bash
   kubectl label pod <pod-name> app=orphaned --overwrite
   ```
3. List the pods again:
   ```bash
   kubectl get pods
   ```
**What happened?**
- The ReplicaSet saw that only 1 pod remained with `app=nginx-pod`.
- It immediately created a **new pod** to bring the count back to 2.
- The pod you relabeled (`app=orphaned`) is still running, but it is now an **orphan**—it is no longer managed or monitored by the ReplicaSet!

### 6. Clean Up
```bash
kubectl delete rs nginx-replicaset
```
*Note: Deleting the ReplicaSet automatically deletes all Pods managed by it (including any pods matching its selector).*

---

## 🧠 Practice Challenges
1.  Deploy a ReplicaSet named `redis-rs` with 4 replicas running `redis:alpine`.
2.  Scale the replica count down to 1 using the CLI.
3.  Manually run a Pod using `kubectl run my-redis --image=redis:alpine --labels="app=redis-pod"`. What happens if you already have a ReplicaSet running with `replicas: 1` and a selector matching `app=redis-pod`? Test it and observe!
