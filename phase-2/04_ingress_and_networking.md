# Ingress and Advanced Networking

While Services provide basic Layer 4 load balancing and routing, modern web applications often require Layer 7 (HTTP/HTTPS) routing, SSL termination, and more complex traffic management.

## 1. Ingress

An Ingress is an API object that manages external access to the services in a cluster, typically HTTP. Ingress may provide load balancing, SSL termination, and name-based virtual hosting.

### Prerequisites: Ingress Controller
You must have an Ingress controller to satisfy an Ingress. Only creating an Ingress resource has no effect. Popular controllers include:
- NGINX Ingress Controller
- Traefik
- HAProxy
- AWS ALB Ingress Controller

### Example: Basic Ingress

This example routes traffic from `foo.bar.com` to `service1`, and `bar.foo.com` to `service2`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: foo.bar.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service1
            port:
              number: 80
  - host: bar.foo.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service2
            port:
              number: 80
```

### Path Based Routing

You can route traffic to different services based on the URL path.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-based-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /billing
        pathType: Prefix
        backend:
          service:
            name: billing-service
            port:
              number: 8080
      - path: /auth
        pathType: Prefix
        backend:
          service:
            name: auth-service
            port:
              number: 8080
```

## 2. Network Policies

By default, pods are non-isolated; they accept traffic from any source. NetworkPolicies allow you to control the traffic flow between Pods at the IP address or port level (OSI layer 3 or 4).

> **Note**: Network policies are implemented by the network plugin (CNI). To use network policies, you must be using a networking solution that supports NetworkPolicy (e.g., Calico, Cilium, Weave Net).

### Example: Default Deny All

It is a best practice to create a "default deny" policy in each namespace.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: my-namespace
spec:
  podSelector: {} # Selects ALL pods in the namespace
  policyTypes:
  - Ingress
```

### Example: Allow Specific Traffic

This policy allows traffic to Pods with the label `role=db` ONLY from Pods with the label `role=frontend` on TCP port 3306.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - protocol: TCP
      port: 3306
```

### Why use Network Policies?
- **Zero Trust Architecture**: Limit the blast radius if an application is compromised.
- **Compliance**: Meet regulatory requirements by enforcing traffic isolation.
- **Multi-tenancy**: Securely isolate workloads from different teams in the same cluster.
