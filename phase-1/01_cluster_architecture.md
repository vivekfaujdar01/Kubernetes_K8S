# Kubernetes Cluster Architecture

A Kubernetes cluster is a set of node machines for running containerized applications. If you're running Kubernetes, you're running a cluster.

At its core, a Kubernetes cluster consists of two main components:
1. **The Control Plane (Master Nodes)**
2. **Compute Machines (Worker Nodes)**

---

## 1. The Control Plane
The Control Plane manages the worker nodes and the Pods in the cluster. It makes global decisions about the cluster (for example, scheduling), as well as detecting and responding to cluster events (for example, starting up a new pod when a deployment's replicas field is unsatisfied).

The main components of the Control Plane include:

### **kube-apiserver**
The API server is the front end for the Kubernetes control plane. It exposes the Kubernetes API. All communication between components and external users (like `kubectl`) goes through the API server.

### **etcd**
Consistent and highly-available key value store used as Kubernetes' backing store for all cluster data. If your Kubernetes cluster uses etcd as its backing store, make sure you have a back up plan for those data.

### **kube-scheduler**
Control plane component that watches for newly created Pods with no assigned node, and selects a node for them to run on. Factors taken into account for scheduling decisions include:
- Individual and collective resource requirements
- Hardware/Software/Policy constraints
- Affinity and anti-affinity specifications
- Data locality
- Inter-workload interference
- Deadlines

### **kube-controller-manager**
Control plane component that runs controller processes. Logically, each controller is a separate process, but to reduce complexity, they are all compiled into a single binary and run in a single process.
Types of controllers include:
- **Node controller:** Responsible for noticing and responding when nodes go down.
- **Job controller:** Watches for Job objects that represent one-off tasks, then creates Pods to run those tasks to completion.
- **EndpointSlice controller:** Populates EndpointSlice objects (to provide a link between Services and Pods).
- **ServiceAccount controller:** Create default ServiceAccounts for new namespaces.

### **cloud-controller-manager**
A Kubernetes control plane component that embeds cloud-specific control logic. The cloud controller manager lets you link your cluster into your cloud provider's API, and separates out the components that interact with that cloud platform from components that only interact with your cluster.

---

## 2. Worker Nodes
Worker nodes are the machines (VMs, physical servers, etc.) that run your applications (in Pods). The control plane manages each node. Every cluster has at least one worker node.

*(We will cover nodes in more detail in the next section: `02_nodes.md`)*

---

## How It All Fits Together
1. **User/Admin** interacts with the **kube-apiserver** using `kubectl` (or the dashboard/API).
2. The **kube-apiserver** authenticates the request and updates the state in **etcd**.
3. Other Control Plane components (like **kube-scheduler** and **kube-controller-manager**) continuously watch the API server for changes.
4. If a new deployment is requested, the **kube-scheduler** finds a suitable **Worker Node** and assigns the workload to it.
5. The **kubelet** on that specific worker node receives the instruction and starts the containers via the Container Runtime.
6. The **kube-proxy** on the node updates network rules to allow communication to the new containers.
