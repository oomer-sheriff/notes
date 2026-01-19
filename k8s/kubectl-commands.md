# Kubectl Command Reference (Deep Dive)

The CLI tool for Kubernetes.

## 1. Context & Configuration

| Command | Description |
| :--- | :--- |
| `kubectl config get-contexts` | List available clusters. |
| `kubectl config use-context microk8s` | Switch active cluster. |
| `kubectl config set-context --current --namespace=dev` | Set default namespace (saving typing). |

## 2. Viewing Resources (Get)

| Command | Description |
| :--- | :--- |
| `kubectl get pods -o wide` | Show Pods + IPs + Node assignment. |
| `kubectl get all` | Show Pods, Services, Deployments, ReplicaSets. |
| `kubectl get deploy -n kube-system` | List deployments in a specific namespace. |
| `kubectl get pod my-pod -o yaml` | Export current state as YAML. |

## 3. Debugging (The Daily Grind)

| Command | Description |
| :--- | :--- |
| `kubectl describe pod <name>` | **#1 Debug command**. Shows Events (ImagePullBackOff, Scheduler errors). |
| `kubectl logs <name>` | Show stdout logs. |
| `kubectl logs <name> -c sidecar` | Show logs of a specific container in a multi-container pod. |
| `kubectl logs -p <name>` | Show **Previous** logs (Why did it crash 5 seconds ago?). |
| `kubectl top pod` | Show CPU/RAM usage (Requires Metrics Server). |
| `kubectl exec -it <name> -- bash` | SSH into the Pod. |

## 4. Modifying & Applying

| Command | Description |
| :--- | :--- |
| `kubectl apply -f folder/` | Apply all YAMLs in a folder. |
| `kubectl delete -f file.yaml` | Delete resources defined in file. |
| `kubectl delete pod <name>` | Delete pod (Controller will auto-restart it instantly). |
| `kubectl edit svc <name>` | Open YAML in vim/nano live. |

## 5. Rollouts & Updates

| Command | Description |
| :--- | :--- |
| `kubectl rollout status deploy/app` | Watch the upgrade progress. |
| `kubectl rollout history deploy/app` | See revisions. |
| `kubectl rollout undo deploy/app` | Emergency Rollback to previous version. |
| `kubectl scale deploy/app --replicas=5` | Manual Scaling. |

## 6. Accessing Services

| Command | Description |
| :--- | :--- |
| `kubectl port-forward svc/my-service 8080:80` | Forward localhost:8080 to Cluster:80. (Access internal app). |
| `kubectl proxy` | Access API Server via localhost. |
