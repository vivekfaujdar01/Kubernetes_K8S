# 🚀 Lesson 4: Deployments in Kubernetes

In this lesson, you will learn about **Deployments**—the industry-standard way to manage stateless applications in Kubernetes. You will learn how they interact with ReplicaSets, how to perform zero-downtime rolling updates, and how to roll back problematic updates.

---

## 📖 What is a Deployment?

A **Deployment** is a high-level controller that manages ReplicaSets, which in turn manage Pods. It provides **declarative updates** for Pods and ReplicaSets.

While a ReplicaSet ensures high availability by maintaining a set number of Pods, a Deployment adds the power to **change the application version** (the container image) safely and without downtime.

```mermaid
graph TD
    Deployment[Deployment Resource] --> |Manages| RS-V1[ReplicaSet V1]
    Deployment --> |Manages| RS-V2[ReplicaSet V2]
    RS-V1 --> |Runs| Pod1[Pod v1]
    RS-V1 --> |Runs| Pod2[Pod v1]
    RS-V2 --> |Runs| Pod3[Pod v2]
    RS-V2 --> |Runs| Pod4[Pod v2]
```

---

## 🔄 Deployment Update Strategies

When you update a Deployment's template (e.g., change the image version), Kubernetes uses one of two strategies:

1.  **RollingUpdate (Default)**: Gradually replaces old pods with new ones. It spins up a new pod, waits for it to become ready, and then terminates an old pod. This ensures **zero downtime**.
2.  **Recreate**: Kills all existing pods simultaneously before starting new ones. This causes a brief window of downtime but is useful if your application cannot run two different versions at the same time (e.g., database schema changes).

---

## 🏗️ Deployment YAML Manifest

Save the following as `webapp-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deployment
  labels:
    app: webapp
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # How many extra pods can be created during rollout (can be number or %)
      maxUnavailable: 0  # How many pods can be offline during rollout
  selector:
    matchLabels:
      app: webapp-pod
  template:
    metadata:
      labels:
        app: webapp-pod
    spec:
      containers:
      - name: webapp
        image: nginx:1.25.1-alpine
        ports:
        - containerPort: 80
```

---

## 🛠️ Hands-on Tutorial

### 1. Deploy the Deployment
Apply the manifest to the cluster:
```bash
kubectl apply -f webapp-deployment.yaml
```

Verify the deployment status:
```bash
kubectl get deployments
# Shorthand:
kubectl get deploy
```

Check the ReplicaSet created by the Deployment:
```bash
kubectl get rs
```
*Look at the name of the ReplicaSet—it will look like `webapp-deployment-55d8f6d7d6`. The suffix matches the hash of the pod template.*

### 2. Trigger a Rolling Update (Upgrading the App)
Let's update the image version from `nginx:1.25.1-alpine` to `nginx:1.25.3-alpine`.

#### Method A: Edit the YAML (Recommended)
Update the `image` field in `webapp-deployment.yaml` and run:
```bash
kubectl apply -f webapp-deployment.yaml
```

#### Method B: Direct CLI Update (Imperative)
```bash
kubectl set image deployment/webapp-deployment webapp=nginx:1.25.3-alpine
```

### 3. Monitor the Rollout
Watch the progress of the rolling update in real-time:
```bash
kubectl rollout status deployment/webapp-deployment
```

List the ReplicaSets again:
```bash
kubectl get rs
```
You will see **two** ReplicaSets now. The old ReplicaSet is scaled down to 0, and a new ReplicaSet is scaled up to 3. Kubernetes keeps the old ReplicaSet definition so that you can roll back at any time!

### 4. Inspect Rollout History
Check the revisions of your deployment:
```bash
kubectl rollout history deployment/webapp-deployment
```

### 5. Rollback a Failed Update
What if you deploy a broken image version (e.g., typo in image name)?

1. Trigger a broken deployment:
   ```bash
   kubectl set image deployment/webapp-deployment webapp=nginx:does-not-exist
   ```
2. Check the rollout status:
   ```bash
   kubectl rollout status deployment/webapp-deployment
   # It will hang because the new pods cannot pull the invalid image.
   ```
3. Look at the pods:
   ```bash
   kubectl get pods
   # You will see some pods stuck in "ImagePullBackOff" or "ErrImagePull".
   ```
4. Roll back to the previous stable version:
   ```bash
   kubectl rollout undo deployment/webapp-deployment
   ```
5. Check your pods and rollout status again—everything is healthy and back to the stable configuration!

#### Rollback to a Specific Revision
If you want to roll back to a specific revision (e.g., Revision 1):
```bash
kubectl rollout undo deployment/webapp-deployment --to-revision=1
```

### 6. Clean Up
```bash
kubectl delete deploy webapp-deployment
```

---

## 🧠 Practice Challenges
1.  Deploy a deployment named `api-deploy` running 4 replicas of `httpd:alpine` (Apache).
2.  Use the `Recreate` strategy in the deployment. Update the image to `httpd:2.4-alpine` and notice how the pods are terminated all at once before the new ones start.
3.  Check the rollout history of `api-deploy` and explain the difference between the revisions.
