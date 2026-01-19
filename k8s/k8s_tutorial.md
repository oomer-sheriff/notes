# Kubernetes (K8s) Tutorial & Architecture (Deep Dive)

Kubernetes is a container orchestration platform. It manages the lifecycle of containers across a cluster of machines.

## 1. Architecture: The Control Plane & Workers

### The Control Plane (The Brain)
*   **API Server**: The only entry point (REST API). All tools (`kubectl`) talk to this.
*   **etcd**: The database. Key-Value store holding the *entire state* of the cluster.
*   **Scheduler**: Decides *where* to run a Pod (based on CPU/RAM availability).
*   **Controller Manager**: The continuous loop checking "Are there 3 replicas running?".

### The Worker Node (The Muscle)
*   **Kubelet**: The agent running on the node. Talks to API Server and starts/stops containers.
*   **Kube Proxy**: Handles networking rules (IP tables).
*   **Container Runtime**: Docker / containerd / CRI-O.

## 2. Core Workloads

### Pod (The Atom)
*   Smallest deployable unit.
*   Can contain **one or more containers** (Sidecar pattern).
*   Ephemeral: If it dies, it's gone. No resurrection.

### Deployment (Stateless Apps)
*   Manages **ReplicaSets**.
*   Ensures N copies of a Pod are running.
*   Handles **Rolling Updates** (Update v1 to v2 without downtime).

### StatefulSet (Databases)
*   Like Deployment, but with **Sticky Identity**.
*   Pods are named `db-0`, `db-1`, `db-2`.
*   Order matters: `db-0` starts first.
*   Persistent Volumes stick to the specific Pod ID. (Required for Kafka, Postgres).

### DaemonSet (System Agents)
*   Runs **one copy** on **every single node**.
*   Use Case: Log collectors (Fluentd), Monitoring agents (Prometheus Node Exporter).

### Job / CronJob
*   **Job**: Run to completion (Batch processing).
*   **CronJob**: Scheduled Job (`*/5 * * * *`).

## 3. Networking

### Service (Internal Load Balancer)
*   **ClusterIP**: Internal only. Fixed IP.
*   **NodePort**: Opens a port (30000-32767) on *every node*. External access.
*   **LoadBalancer**: Asks the Cloud Provider (AWS) for a real LB.

### Ingress (The Router)
*   Layer 7 (HTTP/HTTPS).
*   Routes based on Host/Path (`api.example.com` -> Service A, `example.com` -> Service B).
*   Requires an **Ingress Controller** (Nginx, Traefik).

## 4. Configuration

### ConfigMap (Plain Text)
*   Non-sensitive data (URLs, flags).
*   Inject as Env Vars or Files.

### Secret (Base64 Encoded)
*   Sensitive data (Passwords, Keys).
*   Mount as volume (tmpfs) or Env Var.

## 5. Sample Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: api
        image: my-api:v2
        ports:
        - containerPort: 80
        envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secrets
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 3
```

## 6. Helm (The Package Manager)
Instead of writing 10 YAML files, use Helm.
*   **Chart**: A package (e.g., `redis`, `postgres`).
*   `helm install my-redis bitnami/redis`
