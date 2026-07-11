# Security and RBAC in Kubernetes

Securing a Kubernetes cluster involves multiple layers, from infrastructure security to pod security. One of the most fundamental mechanisms for authorization within the cluster is Role-Based Access Control (RBAC).

## 1. Authentication vs Authorization

- **Authentication (AuthN)**: Validating WHO the user or process is (e.g., TLS certificates, Bearer Tokens, OIDC). Kubernetes delegates authentication to external modules.
- **Authorization (AuthZ)**: Validating WHAT the user or process is allowed to do. RBAC is the primary authorization mechanism.

## 2. Core RBAC Concepts

RBAC uses the `rbac.authorization.k8s.io` API group to drive authorization decisions, allowing you to dynamically configure policies through the Kubernetes API.

The four main RBAC objects are:

1. **Role**: Contains rules that represent a set of permissions within a specific **namespace**.
2. **ClusterRole**: Similar to a Role, but for cluster-wide resources (like Nodes), non-resource endpoints (like `/healthz`), or across all namespaces.
3. **RoleBinding**: Grants the permissions defined in a Role to a user or set of users within a specific namespace.
4. **ClusterRoleBinding**: Grants the permissions defined in a ClusterRole cluster-wide.

### Subjects
A RoleBinding or ClusterRoleBinding binds a Role to "Subjects". Subjects can be:
- **User Accounts**: Humans or external processes.
- **ServiceAccounts**: Managed by Kubernetes, used by Pods to talk to the API server.
- **Groups**: A collection of users.

## 3. RBAC Examples

### Example 1: Read-Only Role in a Namespace

**Create the Role:**
This Role allows reading Pods in the `default` namespace.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods", "pods/log"]
  verbs: ["get", "watch", "list"]
```

**Create the RoleBinding:**
This binds the `pod-reader` Role to the user `jane`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Example 2: Service Accounts and Pod Permissions

Often, your Pods need to interact with the Kubernetes API (e.g., a CI/CD pipeline worker, a monitoring tool). You should assign them a specific ServiceAccount rather than using the default one.

**1. Create a ServiceAccount:**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cicd-worker
  namespace: my-namespace
```

**2. Create a Role:** (e.g., allow creating Deployments)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: my-namespace
  name: deployment-manager
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["create", "update", "patch", "delete", "get", "list"]
```

**3. Bind the Role to the ServiceAccount:**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: cicd-deployment-manager
  namespace: my-namespace
subjects:
- kind: ServiceAccount
  name: cicd-worker
  namespace: my-namespace
roleRef:
  kind: Role
  name: deployment-manager
  apiGroup: rbac.authorization.k8s.io
```

**4. Use the ServiceAccount in a Pod:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cicd-pod
  namespace: my-namespace
spec:
  serviceAccountName: cicd-worker # Attach the custom service account
  containers:
  - name: worker
    image: my-cicd-worker-image
```

## Security Context

Beyond RBAC, you can secure Pods and Containers at runtime using `SecurityContext`. This allows you to set:
- Linux Capabilities
- Run as non-root user
- Read-only root filesystem
- Privilege escalation prevention

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: sec-ctx-demo
    image: busybox
    command: [ "sh", "-c", "sleep 1h" ]
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
```
