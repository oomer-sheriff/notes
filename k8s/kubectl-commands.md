# Essential kubectl Commands

`kubectl` is the command-line tool for interacting with Kubernetes clusters. It communicates with the Kubernetes API server to manage cluster resources.

---

## Cluster Information

| Command | Description |
|---------|-------------|
| `kubectl cluster-info` | Display cluster endpoint information (API server, DNS). Useful to verify connectivity. |
| `kubectl get nodes` | List all nodes in the cluster with their status, roles, age, and version. |
| `kubectl get nodes -o wide` | Extended node info including internal/external IPs and OS details. |
| `kubectl version` | Show kubectl client and server versions. Helps identify version mismatches. |
| `kubectl api-resources` | List all available resource types the cluster supports (pods, services, etc.). |
| `kubectl config view` | Display the current kubeconfig file settings (clusters, contexts, users). |
| `kubectl config current-context` | Show which cluster/context you're currently connected to. |
| `kubectl config use-context <name>` | Switch to a different cluster context. |

---

## Working with Pods

| Command | Description |
|---------|-------------|
| `kubectl get pods` | List all pods in the current namespace. |
| `kubectl get pods -A` | List pods across ALL namespaces. Essential for cluster-wide visibility. |
| `kubectl get pods -o wide` | Extended pod info including node placement and IP addresses. |
| `kubectl get pods -w` | Watch pods in real-time (live updates). Great for monitoring deployments. |
| `kubectl describe pod <name>` | Detailed pod info including events, conditions, and container states. First stop for debugging. |
| `kubectl logs <pod>` | View logs from a pod's container. |
| `kubectl logs <pod> -f` | Follow logs in real-time (like `tail -f`). |
| `kubectl logs <pod> -c <container>` | View logs from a specific container in a multi-container pod. |
| `kubectl logs <pod> --previous` | View logs from the previous container instance (useful after crashes). |
| `kubectl exec -it <pod> -- bash` | Open an interactive shell inside a pod. Use `sh` if bash isn't available. |
| `kubectl exec <pod> -- <command>` | Run a single command inside a pod without entering it. |
| `kubectl port-forward <pod> 8080:80` | Forward local port 8080 to pod's port 80. Great for local testing. |
| `kubectl cp <pod>:/path /local/path` | Copy files from a pod to your local machine. |
| `kubectl delete pod <name>` | Delete a pod (it will be recreated if managed by a controller). |

---

## Deployments

| Command | Description |
|---------|-------------|
| `kubectl get deployments` | List all deployments in the current namespace. |
| `kubectl describe deployment <name>` | Detailed deployment info including strategy, replicas, and events. |
| `kubectl create deployment <name> --image=<image>` | Create a new deployment with the specified image. |
| `kubectl scale deployment <name> --replicas=3` | Scale deployment to 3 replicas. Increases/decreases pod count. |
| `kubectl rollout status deployment/<name>` | Watch the rollout progress of a deployment. |
| `kubectl rollout history deployment/<name>` | View deployment revision history. |
| `kubectl rollout undo deployment/<name>` | Rollback to the previous deployment version. |
| `kubectl rollout undo deployment/<name> --to-revision=2` | Rollback to a specific revision number. |
| `kubectl set image deployment/<name> <container>=<image>` | Update the image for a container in a deployment. |
| `kubectl rollout restart deployment/<name>` | Restart all pods in a deployment (useful after config changes). |

---

## Services

| Command | Description |
|---------|-------------|
| `kubectl get services` | List all services. Shows type, cluster IP, external IP, and ports. |
| `kubectl get svc` | Shorthand for `get services`. |
| `kubectl describe service <name>` | Detailed service info including endpoints and selectors. |
| `kubectl expose deployment <name> --port=80 --type=LoadBalancer` | Create a service to expose a deployment. |
| `kubectl port-forward service/<name> 8080:80` | Forward local port to a service (useful for testing). |

---

## ConfigMaps & Secrets

| Command | Description |
|---------|-------------|
| `kubectl get configmaps` | List all ConfigMaps in the namespace. |
| `kubectl get secrets` | List all Secrets in the namespace. |
| `kubectl describe configmap <name>` | View ConfigMap details and data. |
| `kubectl describe secret <name>` | View Secret metadata (data is base64 encoded). |
| `kubectl create configmap <name> --from-file=<path>` | Create ConfigMap from a file or directory. |
| `kubectl create secret generic <name> --from-literal=key=value` | Create a Secret with literal key-value pairs. |
| `kubectl get secret <name> -o jsonpath='{.data.key}' \| base64 -d` | Decode and view a specific secret value. |

---

## Namespaces

| Command | Description |
|---------|-------------|
| `kubectl get namespaces` | List all namespaces in the cluster. |
| `kubectl create namespace <name>` | Create a new namespace for resource isolation. |
| `kubectl config set-context --current --namespace=<name>` | Set default namespace for all subsequent commands. |
| `kubectl get all -n <namespace>` | List all resources in a specific namespace. |
| `kubectl delete namespace <name>` | Delete a namespace and ALL resources within it. **Use with caution!** |

---

## Apply & Delete Resources

| Command | Description |
|---------|-------------|
| `kubectl apply -f <file.yaml>` | Create or update resources from a YAML file. Declarative and idempotent. |
| `kubectl apply -f <directory>/` | Apply all YAML files in a directory. |
| `kubectl apply -f <url>` | Apply resources from a URL (e.g., GitHub raw file). |
| `kubectl delete -f <file.yaml>` | Delete resources defined in a YAML file. |
| `kubectl delete <resource> <name>` | Delete a specific resource by type and name. |
| `kubectl delete pods --all` | Delete all pods in the current namespace. |
| `kubectl create -f <file.yaml>` | Create resources (fails if they already exist, unlike apply). |

---

## Debugging & Troubleshooting

| Command | Description |
|---------|-------------|
| `kubectl describe <resource> <name>` | THE go-to command for debugging. Shows events and conditions. |
| `kubectl get events` | List recent events in the namespace. Shows scheduling, pulling, errors. |
| `kubectl get events --sort-by='.lastTimestamp'` | Events sorted by time (most recent last). |
| `kubectl top nodes` | Show CPU/memory usage of nodes (requires metrics-server). |
| `kubectl top pods` | Show CPU/memory usage of pods (requires metrics-server). |
| `kubectl run debug --image=busybox -it --rm -- sh` | Start a temporary debug pod with shell access. |
| `kubectl auth can-i <verb> <resource>` | Check if you have permission to perform an action. |

---

## Output Formatting

| Flag | Description |
|------|-------------|
| `-o wide` | Extended output with additional columns. |
| `-o yaml` | Output in YAML format. Great for exporting existing resources. |
| `-o json` | Output in JSON format. |
| `-o jsonpath='{.items[*].metadata.name}'` | Extract specific fields using JSONPath. |
| `-o name` | Output just the resource names. |
| `--dry-run=client -o yaml` | Generate YAML without creating the resource. Perfect for creating templates. |

---

## Useful Shortcuts

```bash
# Aliases you should add to your shell
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get services'
alias kgd='kubectl get deployments'
alias kga='kubectl get all'
alias kd='kubectl describe'
alias kl='kubectl logs'
alias kex='kubectl exec -it'

# Generate a deployment YAML template
kubectl create deployment myapp --image=nginx --dry-run=client -o yaml > deployment.yaml

# Quick debug: run a pod and delete it when done
kubectl run test --image=busybox -it --rm -- sh

# Get all resources in all namespaces
kubectl get all -A
```
