# Configuration Management in Kubernetes

Configuration management in Kubernetes allows you to decouple configuration artifacts from image content to keep containerized applications portable. The primary resources for this are **ConfigMaps** and **Secrets**.

## 1. ConfigMaps

A ConfigMap is an API object used to store non-confidential data in key-value pairs. Pods can consume ConfigMaps as environment variables, command-line arguments, or as configuration files in a volume.

### Creating a ConfigMap

You can create a ConfigMap using `kubectl create configmap` or from a YAML manifest.

**Example: `configmap.yaml`**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
  namespace: default
data:
  # property-like keys; each key maps to a simple value
  database_url: "mysql://db.example.com:3306"
  log_level: "INFO"
  
  # file-like keys
  app.properties: |
    color.good=purple
    color.bad=yellow
    allow.textmode=true
```

### Using a ConfigMap in a Pod

You can inject ConfigMap data into a Pod in several ways.

#### A. As Environment Variables

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-env-pod
spec:
  containers:
    - name: test-container
      image: busybox
      command: [ "/bin/sh", "-c", "env" ]
      env:
        - name: DATABASE_URL
          valueFrom:
            configMapKeyRef:
              name: my-app-config
              key: database_url
```

#### B. As a Volume Mount (Files)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-volume-pod
spec:
  containers:
    - name: test-container
      image: busybox
      command: [ "/bin/sh", "-c", "cat /etc/config/app.properties" ]
      volumeMounts:
      - name: config-volume
        mountPath: /etc/config
  volumes:
    - name: config-volume
      configMap:
        name: my-app-config
```

---

## 2. Secrets

Secrets are similar to ConfigMaps but are specifically intended to hold confidential data, such as passwords, OAuth tokens, and SSH keys. Storing confidential data in a Secret is safer and more flexible than putting it verbatim in a Pod definition or in a container image.

> **Note**: By default, Secrets are stored as unencrypted base64-encoded strings in etcd. For production environments, it's crucial to enable encryption at rest for etcd and consider integrating with external secret management systems like HashiCorp Vault or AWS Secrets Manager.

### Creating a Secret

**Example: `secret.yaml`**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data: # Data values must be base64 encoded
  username: YWRtaW4= # base64 for "admin"
  password: cGFzc3dvcmQxMjM= # base64 for "password123"
```
*(You can encode strings using `echo -n "admin" | base64`)*

Alternatively, using stringData (Kubernetes handles the base64 encoding during creation):
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials-string
type: Opaque
stringData:
  username: admin
  password: password123
```

### Using a Secret in a Pod

Like ConfigMaps, Secrets can be exposed as environment variables or mounted as volumes.

#### As Environment Variables

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-env-pod
spec:
  containers:
    - name: test-container
      image: busybox
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username
        - name: DB_PASS
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

### Best Practices for Secrets
- Do not check Secrets into version control (unless using GitOps tools like Sealed Secrets or SOPS).
- Apply RBAC to restrict which users and service accounts can read Secrets.
- Consider short-lived credentials where possible.
