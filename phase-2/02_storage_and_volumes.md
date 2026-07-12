# Storage and Volumes in Kubernetes

Welcome to Storage! To understand Kubernetes storage, you have to understand one scary fact: **Containers have amnesia.**

When a container crashes, the `kubelet` (the node manager) will happily restart it. However, the container wakes up with a completely blank slate. Any files it created or downloaded are gone forever. 

If you are running a stateless web server, this is fine! But if you are running a database like MySQL or MongoDB, losing all your user data on a crash is a disaster. 

We solve this using **Volumes**.

---

## 1. The Basic Concept: Volumes
Think of a **Volume** as a USB flash drive. When a container starts, Kubernetes "plugs in" this USB drive into a specific folder inside the container. 

Even if the container crashes and restarts, the USB drive stays plugged in, so the new container can access the old files. 
*(Note: Basic volumes are tied to the **Pod**. If the entire Pod gets deleted, the basic volume is destroyed too.)*

## 2. The Production Solution: PV and PVC

If we delete a database Pod, we *still* don't want to lose our data! We need storage that lives completely independent of our Pods. For this, we use a two-part system: **PersistentVolumes (PV)** and **PersistentVolumeClaims (PVC)**.

### The Analogy: The Parking Lot
- **PersistentVolume (PV):** Imagine an administrator buys a massive parking lot (1000 GB of cloud storage, like AWS EBS). The PV represents a specific parking space (e.g., 10 GB) that is available for rent. It is an actual piece of hardware storage.
- **PersistentVolumeClaim (PVC):** Imagine a developer (you) needs a parking space. You create a PVC, which is a "Request Ticket." You say: "I need 10 GB of storage!" 
- **The Magic (Binding):** Kubernetes looks at your PVC ticket, searches the parking lot for an empty PV that is at least 10 GB, and "Binds" them together. Now, your Pod can use the PVC to save data permanently!

---

## 🛠️ Hands-on Exercise: The Unkillable MySQL Database

**Goal:** We will create a permanent storage space (PV), claim it (PVC), attach it to a MySQL database, write some data, delete the database entirely, and prove our data survived!

### Step 1: Create the PersistentVolume (PV)
We will use `hostPath`, which means we are using a folder directly on your local computer/Minikube node. *(In production, this would be an AWS/GCP cloud drive).*

Save as `mysql-pv.yaml` and apply:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv-volume
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 2Gi                  # We are offering a 2GB hard drive
  accessModes:
    - ReadWriteOnce               # Only one node can write to this at a time
  hostPath:
    path: "/mnt/data"             # The physical folder on the host machine
```
```bash
kubectl apply -f mysql-pv.yaml
```

### Step 2: Create the PersistentVolumeClaim (PVC) (The Ticket)
Save as `mysql-pvc.yaml` and apply:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi                # We are requesting 2GB of storage
```
```bash
kubectl apply -f mysql-pvc.yaml
# Check the status. It should say "Bound", meaning Kubernetes paired our PVC with the PV!
kubectl get pvc 
```

### Step 3: Deploy MySQL Pod
Save as `mysql-pod.yaml` and apply. Notice how we reference `mysql-pv-claim` under the volumes section, and mount it to `/var/lib/mysql` (the folder where MySQL naturally saves its data).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-pod
spec:
  containers:
  - name: mysql
    image: mysql:5.7
    env:
    - name: MYSQL_ROOT_PASSWORD
      value: "rootpassword"
    volumeMounts:
    - name: mysql-persistent-storage
      mountPath: /var/lib/mysql   # Plug the USB drive into this specific folder!
  volumes:
  - name: mysql-persistent-storage
    persistentVolumeClaim:
      claimName: mysql-pv-claim   # Hand over our ticket
```
```bash
kubectl apply -f mysql-pod.yaml
```

### Step 4: Write Data to the Database
Let's log into the running database:
```bash
# Give it a minute to start up, check with `kubectl get pods`
kubectl exec -it mysql-pod -- mysql -u root -prootpassword
```
Once you see the `mysql>` prompt, run this to create a database:
```sql
CREATE DATABASE persist_test;
SHOW DATABASES;
exit;
```
*You should see `persist_test` in the list.*

### Step 5: Test the Persistence! (The Fun Part)
Let's simulate a massive failure. Delete the Pod!
```bash
kubectl delete pod mysql-pod
```

Oh no! Our database is gone. But wait, the data was written to our PVC. Let's bring the pod back to life using the exact same file.
```bash
kubectl apply -f mysql-pod.yaml
```

Wait for it to say `Running` again (`kubectl get pods`), then connect:
```bash
kubectl exec -it mysql-pod -- mysql -u root -prootpassword
```

Inside the MySQL prompt, check your databases:
```sql
SHOW DATABASES;
```
**🎉 MAGIC! `persist_test` is still there!** 
Even though the container was completely destroyed and recreated from scratch, because it plugged back into the same PVC, it found all its old data waiting for it. You have just mastered stateful applications in Kubernetes!
