# Configuration Management in Kubernetes

Welcome to Phase 2! In this phase, we learn how to manage **State** and **Configuration**. 

Let's start with a common problem: **Hardcoding**. 
Imagine you build a web app that connects to a database. If you put the database password and URL directly inside your app's code, you have to rebuild your entire Docker image every time the password changes! This is bad practice.

**The Solution:** Decoupling (separating) configuration from the code. Kubernetes gives us two amazing tools for this: **ConfigMaps** (for safe data) and **Secrets** (for sensitive data).

---

## 1. ConfigMaps: The Sticky Notes of Kubernetes

A **ConfigMap** is simply a dictionary of key-value pairs (like `color=blue` or `port=8080`). Think of it as a sticky note of settings that Kubernetes hands to your container right as it boots up.

### Creating a ConfigMap

Let's look at a simple ConfigMap YAML:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-settings           # The name of our sticky note
data:                          # This is the actual data we are storing
  database_host: "mysql-prod"  # Key 1
  database_port: "3306"        # Key 2
```

### How do Pods read ConfigMaps?
Pods can read these sticky notes in two main ways:
1. **Environment Variables:** The values become variables inside the container (e.g., `$database_host`).
2. **Mounted Files:** Kubernetes turns the ConfigMap into a real file (like `config.json`) and places it inside the container's folder.

---

### 🛠️ Hands-on Exercise: ConfigMap as Environment Variables

**Goal:** Create a ConfigMap with database connection settings and inject them as environment variables into a Pod.

**Step 1: Create the ConfigMap**
Save the YAML below as `configmap.yaml` and apply it:
```bash
# Command to tell Kubernetes to create this object
kubectl apply -f configmap.yaml
```

**Step 2: Create a Pod that uses the ConfigMap**
Save the following as `pod-configmap.yaml`. Look closely at the `envFrom` section—this tells the Pod to suck in all the data from `app-settings`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-configmap-pod
spec:
  containers:
    - name: test-container
      image: busybox
      # The command just prints environment variables (env) and then sleeps so the pod stays alive
      command: [ "sh", "-c", "env && sleep 3600" ]
      envFrom:
        - configMapRef:
            name: app-settings
```
Apply it:
```bash
kubectl apply -f pod-configmap.yaml
```

**Step 3: Verify it worked!**
Let's ask Kubernetes to run a command *inside* our running container to check the variables:
```bash
kubectl exec test-configmap-pod -- env | grep database
```
*🎉 Success! You should see `database_host` and `database_port` printed on your screen.*

---

## 2. Secrets: The Locked Box

**Secrets** are exactly like ConfigMaps, but they are designed to hold confidential data: passwords, API keys, and SSH keys.

> ⚠️ **Beginner Warning - Base64 is NOT encryption!**
> By default, Kubernetes Secrets use `Base64` encoding. This just scrambles the text so it's not immediately readable over your shoulder, but anyone can decode it instantly. In a real company, administrators configure Kubernetes to encrypt these Secrets properly behind the scenes.

### Creating a Secret

Because Kubernetes expects Secret data to be Base64 encoded, we have to encode our password first.

Run this in your terminal to encode "my-secret-password":
```bash
echo -n 'my-secret-password' | base64
# Output: bXktc2VjcmV0LXBhc3N3b3Jk
```

Now, let's put that scrambled text into a YAML file:

**Example YAML (`secret.yaml`):**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-password
type: Opaque   # Opaque just means it's a standard, custom secret
data:
  password.txt: bXktc2VjcmV0LXBhc3N3b3Jk  # Our encoded password
```

---

### 🛠️ Hands-on Exercise: Secret as a Mounted File

**Goal:** Create a Secret and mount it as a physical file inside the container. This is very common for SSL certificates or config files full of passwords.

**Step 1: Create the Secret**
Save the YAML above as `secret.yaml` and apply it:
```bash
kubectl apply -f secret.yaml
```

**Step 2: Create a Pod that mounts the Secret**
Save this as `pod-secret.yaml`. Notice the `volumes` and `volumeMounts` sections. We are telling Kubernetes: "Take the secret, turn it into a volume, and plug it into the `/etc/secret-volume` folder."

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-secret-pod
spec:
  containers:
    - name: test-container
      image: busybox
      # We will print the contents of the file to prove it's there
      command: [ "sh", "-c", "cat /etc/secret-volume/password.txt && sleep 3600" ]
      volumeMounts:
      - name: secret-volume
        mountPath: "/etc/secret-volume"
        readOnly: true
  volumes:
    - name: secret-volume
      secret:
        secretName: db-password
```
Apply it:
```bash
kubectl apply -f pod-secret.yaml
```

**Step 3: Verify the Secret file!**
Let's check the logs of the pod (since our command printed the file using `cat`):
```bash
kubectl logs test-secret-pod
```
*🎉 Success! You should see `my-secret-password` printed in plain text in the logs. Kubernetes decoded it for the pod automatically when it mounted the file!*
