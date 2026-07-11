# Advanced Workloads in Kubernetes

While Deployments and ReplicaSets are suitable for most stateless applications, Kubernetes provides specialized workload resources for other use cases.

## 1. DaemonSets

A DaemonSet ensures that all (or some) Nodes run a copy of a Pod. As nodes are added to the cluster, Pods are added to them. As nodes are removed from the cluster, those Pods are garbage collected. Deleting a DaemonSet will clean up the Pods it created.

**Typical Use Cases:**
- Running a cluster storage daemon on every node (e.g., `glusterd`, `ceph`).
- Running a logs collection daemon on every node (e.g., `fluentd` or `filebeat`).
- Running a node monitoring daemon on every node (e.g., Prometheus Node Exporter).

### Example: Fluentd DaemonSet

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd-elasticsearch
  namespace: kube-system
  labels:
    k8s-app: fluentd-logging
spec:
  selector:
    matchLabels:
      name: fluentd-elasticsearch
  template:
    metadata:
      labels:
        name: fluentd-elasticsearch
    spec:
      containers:
      - name: fluentd-elasticsearch
        image: quay.io/fluentd_elasticsearch/fluentd:v2.5.2
```

## 2. StatefulSets

StatefulSets are the workload API object used to manage stateful applications.
Like a Deployment, a StatefulSet manages Pods that are based on an identical container spec. Unlike a Deployment, a StatefulSet maintains a sticky identity for each of its Pods. These pods are created from the same spec, but are not interchangeable: each has a persistent identifier that it maintains across any rescheduling.

**Key Features:**
- **Stable, unique network identifiers**: Pods are named `web-0`, `web-1`, `web-2`, etc.
- **Stable, persistent storage**: Each Pod gets its own PVC based on a volumeClaimTemplate.
- **Ordered, graceful deployment and scaling**: Pods are created sequentially (0 to N-1) and terminated in reverse order (N-1 to 0).

**Typical Use Cases:**
- Databases (MySQL, PostgreSQL, MongoDB, Cassandra).
- Message Queues (Kafka, RabbitMQ).

### Example: Web StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: nginx
  serviceName: "nginx" # Headless service name
  replicas: 3
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

## 3. Jobs

A Job creates one or more Pods and ensures that a specified number of them successfully terminate. As pods successfully complete, the Job tracks the successful completions. When a specified number of successful completions is reached, the task (ie, Job) is complete.

**Typical Use Cases:**
- Batch processing tasks.
- Database migrations.
- Data transformations.

### Example: PI Calculation Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl
        command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4 # Number of retries before marking Job as failed
```

## 4. CronJobs

A CronJob creates Jobs on a repeating schedule. One CronJob object is like one line of a crontab (cron table) file on a Unix system.

**Typical Use Cases:**
- Nightly backups.
- Periodic cleanup tasks.
- Sending regular reports.

### Example: Hello World CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  schedule: "*/1 * * * *" # Every minute
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: hello
            image: busybox
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - date; echo Hello from the Kubernetes cluster
          restartPolicy: OnFailure
```
