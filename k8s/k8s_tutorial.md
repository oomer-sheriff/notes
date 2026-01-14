# Kubernetes (K8s) Configuration Guide

This guide explains how to define and manage applications in Kubernetes using YAML configuration files (Manifests).

## Part 1: The Core Concept

### "Desired State" Configuration
In Kubernetes, you don't tell the system *what to do* step-by-step (imperative). Instead, you tell it *what you want the result to look like* (declarative), and Kubernetes works continuously to make that happen.

**You write a YAML file (Manifest) describing the destination, not the journey.**

---

## Part 2: Essential Resources

### 1. The Pod
The smallest deployable unit. Usually contains one container (your app).

*   **Why use it?** Containers need a shared environment (IP, volumes) to run. The Pod provides this wrapper.
*   *Note: In production, you rarely create Pods directly. You use higher-level controllers like Deployments.*

### 2. The Deployment
Manages a set of identical Pods.

| Feature | Why use it? |
| :--- | :--- |
| **Replication** | Ensures X number of copies are always running. If one crashes, it starts another. |
| **Self-Healing** | Automatically replaces failed nodes or pods. |
| **Rolling Updates** | Updates pods one by one with zero downtime. |

**Example `deployment.yaml`**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deploy        # Name of this deployment
spec:
  replicas: 3                # WE WANT: 3 copies of the app
  selector:
    matchLabels:
      app: my-python-app     # Identifies which pods belong to this deployment
  template:                  # The blueprint for creating the Pods
    metadata:
      labels:
        app: my-python-app
    spec:
      containers:
      - name: web-container
        image: my-python-app:latest
        ports:
        - containerPort: 8000
```

### 3. The Service
The networking abstraction.

*   **Why use it?** Pods are ephemeral; they get destroyed and recreated with new IP addresses. A Service provides a **stable** IP and DNS name that points to the moving targets (the Pods). it also load balances traffic across them.

**Example `service.yaml`**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service       # The DNS name others will use to reach your app
spec:
  selector:
    app: my-python-app       # Connects to pods with this label
  ports:
    - protocol: TCP
      port: 80               # Port exposed to the cluster
      targetPort: 8000       # Port the container is listening on
  type: ClusterIP            # Default: Only accessible inside the cluster
```

### 4. ConfigMaps & Secrets
Injecting configuration.

*   **ConfigMap**: Stores non-sensitive data (database hostnames, config files).
*   **Secret**: Stores sensitive data (passwords, API keys) encoded in Base64.
*   **Why use them?** To separate your configuration from your application code/image. This lets you re-use the same image across different environments (Dev, Test, Prod).

---

## Part 3: The Workflow

How do you actually use these files?

| Step | Command | Description |
| :--- | :--- | :--- |
| **1. Apply** | `kubectl apply -f deployment.yaml` | Tells K8s to create/update the resources defined in the file. |
| **2. Verify** | `kubectl get pods` | Lists running pods. Check Status (should be `Running`). |
| **3. Inspect** | `kubectl describe pod <name>` | detailed view. Crucial for debugging "CrashLoopBackOff" or "Pending". |
| **4. Logs** | `kubectl logs <name>` | See the standard output (stdout) of the container. |
| **5. Cleanup** | `kubectl delete -f deployment.yaml` | Removes everything defined in that file. |

---

## Summary: The "Why" Chain

1.  **Code** goes into a **Container Image** (via Dockerfile).
2.  **Deployment** ensures the **Image** runs as **Pods** and stays running (Self-healing).
3.  **Service** ensures the **Pods** typically have a stable address so others can talk to them.
4.  **ConfigMap** injects environment variables so the **Pods** know how to behave.
