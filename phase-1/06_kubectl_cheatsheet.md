# 🛠️ Lesson 6: kubectl CLI Cheat Sheet & Reference

This cheat sheet serves as a quick reference guide for command-line interactions during Phase 1. Bookmark or save this file to reference it while running exercises!

---

## 🏃 Creating & Applying Resources

Use these commands to deploy resources defined in YAML files or create them imperatively.

| Command | Description |
| :--- | :--- |
| `kubectl apply -f <filename>.yaml` | Create or update resources declared in a YAML file. |
| `kubectl apply -f <directory>/` | Apply all YAML configurations in a specific directory. |
| `kubectl run <pod-name> --image=<image-name>` | Start a single Pod running the specified container image. |
| `kubectl create namespace <ns-name>` | Create a new namespace imperatively. |
| `kubectl create deployment <name> --image=<image>` | Create a deployment imperatively (good for quick testing). |

---

## 🔍 Viewing & Getting Resources

List, watch, and search for objects in the cluster.

| Command | Description |
| :--- | :--- |
| `kubectl get pods` | List all pods in the current namespace. |
| `kubectl get pods -A` | List all pods across **all** namespaces. |
| `kubectl get pods -n <namespace>` | List all pods in a specific namespace. |
| `kubectl get pods -o wide` | List pods with extended information (IP, node name). |
| `kubectl get pods -w` | Watch pod status updates in real-time (press Ctrl+C to exit). |
| `kubectl get rs` | List all active ReplicaSets. |
| `kubectl get deploy` | List all active Deployments. |
| `kubectl get svc` | List all active Services. |
| `kubectl get ns` | List all Namespaces in the cluster. |
| `kubectl get all` | List all Pods, Services, Deployments, ReplicaSets in the current namespace. |

---

## 🔎 Describing & Inspecting Resources

Deep-dive into details or retrieve the source code/manifest of objects.

| Command | Description |
| :--- | :--- |
| `kubectl describe pod <pod-name>` | View detailed configuration, state, and event history of a Pod. |
| `kubectl describe node <node-name>` | View resource usage, capacity, limits, and state of a Node. |
| `kubectl get pod <pod-name> -o yaml` | Export the live configuration of a running Pod as a YAML file. |
| `kubectl explain pod.spec` | Retrieve documentation/definitions for any schema field. |

---

## 🛠️ Interacting & Troubleshooting

Interact directly with container filesystems, logs, and network traffic.

| Command | Description |
| :--- | :--- |
| `kubectl logs <pod-name>` | Fetch and display logs (stdout/stderr) from a Pod. |
| `kubectl logs -f <pod-name>` | Stream container logs in real-time. |
| `kubectl logs <pod-name> -c <container-name>` | Fetch logs for a specific container in a multi-container Pod. |
| `kubectl exec -it <pod-name> -- /bin/sh` | Start an interactive shell inside a container. |
| `kubectl port-forward <pod-name> <local-port>:<pod-port>` | Tunnel traffic from a local port to a port inside a Pod. |
| `kubectl port-forward svc/<service-name> <local-port>:<svc-port>` | Tunnel traffic to a Service. |

---

## 🔄 Updating & Scaling Workloads

Modify live resources in-place.

| Command | Description |
| :--- | :--- |
| `kubectl scale deployment/<name> --replicas=<count>` | Scale a deployment to a new number of replicas. |
| `kubectl scale rs/<name> --replicas=<count>` | Scale a ReplicaSet directly. |
| `kubectl set image deployment/<name> <container>=<new-image>` | Update the image version of a deployment (triggers rolling update). |
| `kubectl rollout status deployment/<name>` | Watch the progress of a deployment update. |
| `kubectl rollout history deployment/<name>` | View the revision history of a deployment. |
| `kubectl rollout undo deployment/<name>` | Roll back the deployment to the previous revision. |
| `kubectl rollout undo deployment/<name> --to-revision=<num>` | Roll back to a specific revision. |

---

## 🧹 Deleting Resources

Delete objects to clean up resources.

| Command | Description |
| :--- | :--- |
| `kubectl delete pod <pod-name>` | Delete a specific Pod. |
| `kubectl delete -f <filename>.yaml` | Delete resources declared in a YAML file. |
| `kubectl delete ns <namespace>` | Delete a namespace and **all** resources inside it. |
| `kubectl delete deploy <deploy-name>` | Delete a deployment (terminates its ReplicaSet and Pods). |
| `kubectl delete svc <service-name>` | Delete a service. |

---

## 💡 Pro Tips

### 1. Set Shorthand Aliases
Tired of typing `kubectl`? Add this to your local `~/.bashrc` or `~/.zshrc`:
```bash
alias k=kubectl
complete -o default -F __start_kubectl k # Enables autocomplete for the alias "k"
```
Now you can simply type `k get pods` or `k describe node`!

### 2. Check Context and Namespaces
```bash
# View active context settings
kubectl config view
# Switch active namespace
kubectl config set-context --current --namespace=<namespace-name>
```

### 3. Dry-Run Flag (Generate YAML without deploying)
You can generate YAML manifests instantly from the command line using `--dry-run=client -o yaml`:
```bash
# Generate a Pod YAML for Nginx
kubectl run my-pod --image=nginx --dry-run=client -o yaml > pod-template.yaml

# Generate a Deployment YAML
kubectl create deployment my-deploy --image=nginx --replicas=3 --dry-run=client -o yaml > deploy-template.yaml
```
