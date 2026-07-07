# Kubernetes Nodes

A Node is a worker machine in Kubernetes and may be either a virtual or a physical machine, depending on the cluster. Each Node is managed by the Control Plane. A Node can have multiple Pods, and the Kubernetes control plane automatically handles scheduling the Pods across the Nodes in the cluster.

To run pods, each Node requires specific components to be installed and running.

---

## Node Components

Node components run on every node, maintaining running pods and providing the Kubernetes runtime environment.

### 1. kubelet
The `kubelet` is the primary "node agent" that runs on each node. It can register the node with the apiserver using one of: the hostname; a flag to override the hostname; or specific logic for a cloud provider.

The `kubelet` works in terms of a PodSpec (a YAML or JSON object that describes a pod). The kubelet takes a set of PodSpecs that are provided through various mechanisms (primarily through the API server) and ensures that the containers described in those PodSpecs are running and healthy.
*Note: The kubelet doesn't manage containers which were not created by Kubernetes.*

### 2. kube-proxy
`kube-proxy` is a network proxy that runs on each node in your cluster, implementing part of the Kubernetes Service concept.
- `kube-proxy` maintains network rules on nodes.
- These network rules allow network communication to your Pods from network sessions inside or outside of your cluster.
- `kube-proxy` uses the operating system packet filtering layer if there is one and it's available. Otherwise, `kube-proxy` forwards the traffic itself.

### 3. Container Runtime
The container runtime is the software that is responsible for running containers.
Kubernetes supports several container runtimes:
- **containerd**
- **CRI-O**
- And any other implementation of the Kubernetes CRI (Container Runtime Interface).
*(Note: Docker Engine is no longer supported directly as a container runtime out of the box in newer Kubernetes versions, but its underlying technology, containerd, is).*

---

## Node Status and Management

A node's status contains the following information:
- **Addresses:** HostName, ExternalIP, InternalIP.
- **Conditions:** Describes the status of all `Running` nodes (e.g., `Ready`, `MemoryPressure`, `DiskPressure`, `PIDPressure`, `NetworkUnavailable`).
- **Capacity and Allocatable:** Describes the resources available on the node: CPU, memory, and the maximum number of pods that can be scheduled onto the node.
- **Info:** General information about the node, such as kernel version, Kubernetes version (kubelet and kube-proxy version), Container Runtime details, and the OS name.

### Interacting with Nodes

You can view the nodes in your cluster using `kubectl`:

```bash
# List all nodes
kubectl get nodes

# Get detailed information about a specific node
kubectl describe node <node-name>
```

When a node goes down or becomes unresponsive, the Node Controller (part of the Control Plane) notices the timeout and will eventually evict the Pods from the unavailable node and reschedule them on other available, healthy nodes.
