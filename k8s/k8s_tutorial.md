# Kubernetes (K8s) Master Guide

A deep dive into K8s internals, YAML anatomy, and core components.

## 1. Anatomy of a K8s YAML
Every Kubernetes object follows the same schema. It is a **Declarative API** ("I want 3 replicas", not "Start 3 servers").

### The 4 Pillars
```yaml
# 1. API Version: Which scope does this object belong to?
apiVersion: apps/v1  # 'v1' (Pod, Service), 'apps/v1' (Deployment), 'batch/v1' (Job)

# 2. Kind: What is this?
kind: Deployment

# 3. Metadata: Identity
metadata:
  name: backend-api      # Unique Name in Namespace
  namespace: prod        # Logically isolated zone
  labels:                # "Stickers" for organization
    app: backend
    env: prod
    tier: platinum

# 4. Spec: The Desired State (The "What")
spec:
  replicas: 3            # "I want 3 copies"
  selector:              # "How do I find my pods?"
    matchLabels:
      app: backend       # "I manage any pod with this label"
  template:              # "The Blueprint for creating new Pods"
    metadata:
      labels:
        app: backend     # MUST match the selector above!
    spec:
      containers:
      - name: api
        image: my-app:v1
        ports:
        - containerPort: 80
```

### Why Labels & Selectors match?
*   The Deployment doesn't "own" the Pods instantly. It queries K8s: "Find me all pods with `app: backend`".
*   If you manually create a Pod with `app: backend`, the Deployment will "adopt" it (or kill it if there are too many).

## 2. Networking Components (Deep Dive)

### A. Service (The Stable Internal IP)
Pods die. IPs change. A Service provides a **Static IP** that sends traffic to dynamic Pods.

| Type | YAML | Usage | Traffic Flow |
| :--- | :--- | :--- | :--- |
| **ClusterIP** | `type: ClusterIP` | **Default**. Internal only. | `App` -> `Service (10.96.x.x)` -> `Pod` |
| **NodePort** | `type: NodePort` | Dev/Testing. Opens port on Host. | `User` -> `NodeIP:30007` -> `Service` -> `Pod` |
| **LoadBalancer**| `type: LoadBalancer`| Public Cloud (AWS/Azure). | `User` -> `AWS ALB` -> `NodePort` -> `Service` -> `Pod` |
| **ExternalName**| `type: ExternalName`| Aliasing external DB. | `Service (db-prod)` -> `DNS CNAME (rds.aws.amazon.com)` |

### B. Ingress (The HTTP Router)
A "Smart Router" that sits *in front* of Services.
*   **Without Ingress**: You need 1 LoadBalancer ($$) for every microservice.
*   **With Ingress**: 1 LoadBalancer handles everything using Rules.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend-service # Forwards to 'backend-service'
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

## 3. Storage (Persistent Data)
Pods are ephemeral. When they crash, files inside are lost.

### The 3 Layers of Storage
1.  **PersistentVolume (PV)**: The physical hard drive (e.g., AWS EBS Volume ID: vol-123). Admin creates this.
2.  **PersistentVolumeClaim (PVC)**: A "Request" ticket. Developer says: "I need 10GB of Fast Storage".
3.  **StorageClass**: The "Menu". (e.g., `standard` = HDD, `fast` = SSD). Dynamic Provisioning uses this to *automatically* create PVs from PVC requests.

## 4. Configuration Management

### ConfigMap (Environment Variables)
Don't hardcode `DB_HOST` in your Docker image.
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: "postgres-svc"
  DEBUG: "false"
```
*   **Usage in Pod**:
    ```yaml
    envFrom:
      - configMapRef:
          name: app-config
    ```

### Secret (Sensitive Data)
Same as ConfigMap, but values are Base64 encoded (and encrypted in etcd if configured).
*   `echo -n "password" | base64` -> `cGFzc3dvcmQ=`

## 5. Workload Controllers (Recap)
*   **Deployment**: Stateless (Web Servers).
*   **StatefulSet**: Stateful (Databases). Sticky Names (`db-0`), Sticky Storage.
*   **DaemonSet**: Background Agents. 1 per Node (Logs, Monitoring).
*   **Job**: Run once and stop (Database Migration).
