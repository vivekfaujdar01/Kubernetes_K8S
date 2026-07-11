# Storage and Volumes in Kubernetes

Containers in Kubernetes are ephemeral; when a container crashes, the kubelet will restart it, but the files will be lost - the container starts with a clean state. Furthermore, when running multiple containers in a Pod it is often necessary to share files between those containers. Kubernetes volume abstractions solve these problems.

## 1. Volumes

A Volume is essentially a directory, possibly with some data in it, which is accessible to the containers in a pod. How that directory comes to be, the medium that backs it, and the contents of it are determined by the particular volume type used.

### Common Volume Types:
- **emptyDir**: Created when a Pod is assigned to a Node, and exists as long as that Pod is running on that node. It is initially empty. Useful for sharing scratch space between containers in the same Pod.
- **hostPath**: Mounts a file or directory from the host node's filesystem into your Pod. (Rarely used in production due to security and portability issues).
- **Cloud Provider Volumes**: (e.g., `awsElasticBlockStore`, `gcePersistentDisk`, `azureDisk`).

### Example: emptyDir

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-pod
spec:
  containers:
  - name: writer
    image: busybox
    command: ['sh', '-c', 'echo "Hello from writer" > /data/message.txt; sleep 3600']
    volumeMounts:
    - mountPath: /data
      name: shared-data
  - name: reader
    image: busybox
    command: ['sh', '-c', 'cat /data/message.txt; sleep 3600']
    volumeMounts:
    - mountPath: /data
      name: shared-data
  volumes:
  - name: shared-data
    emptyDir: {}
```

## 2. PersistentVolumes (PV) and PersistentVolumeClaims (PVC)

For production workloads, storage needs to outlive the lifecycle of a single Pod. Kubernetes provides the `PersistentVolume` API for this.

- **PersistentVolume (PV)**: A piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using Storage Classes. It is a resource in the cluster just like a node is a cluster resource.
- **PersistentVolumeClaim (PVC)**: A request for storage by a user. It is similar to a Pod. Pods consume node resources and PVCs consume PV resources. Pods can request specific levels of resources (CPU and Memory). Claims can request specific size and access modes.

### The Lifecycle

1. **Provisioning**: A PV is created (either statically by an admin or dynamically).
2. **Binding**: A PVC is created. Kubernetes finds a matching PV and binds them together.
3. **Using**: A Pod uses the PVC as a volume.
4. **Reclaiming**: When the PVC is deleted, the PV dictates what happens to the underlying storage (Retain, Delete, Recycle).

### Example: Static Provisioning

**1. Create the PersistentVolume (Admin)**

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce # Can be mounted by a single node
  persistentVolumeReclaimPolicy: Retain
  hostPath: # Example using hostPath for local testing
    path: "/mnt/data"
```

**2. Create the PersistentVolumeClaim (User)**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi # The cluster will find a PV with AT LEAST 3Gi
```

**3. Use the PVC in a Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-storage-pod
spec:
  containers:
    - name: my-frontend
      image: nginx
      volumeMounts:
      - mountPath: "/var/www/html"
        name: my-storage
  volumes:
    - name: my-storage
      persistentVolumeClaim:
        claimName: my-pvc
```

## 3. StorageClasses

StorageClasses provide a way for administrators to describe the "classes" of storage they offer. Different classes might map to quality-of-service levels, or to backup policies, or to arbitrary policies determined by the cluster administrators. 

When a PVC specifies a StorageClass, if a matching PV doesn't exist, Kubernetes will *dynamically provision* a PV based on the StorageClass parameters.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp2
```

By adding `storageClassName: standard` to a PVC, a new EBS volume will be automatically created on AWS!
