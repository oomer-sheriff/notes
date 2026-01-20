# Kubernetes Glossary

A dictionary of terms used in the Kubernetes (K8s) ecosystem.

## Core Concepts
*   **Cluster**: A set of node machines for running containerized applications.
*   **Container Runtime**: The software that is responsible for running containers (e.g., Docker, containerd, CRI-O).
*   **Control Plane**: The container orchestration layer that exposes the API and interfaces to define, deploy, and manage the lifecycle of containers.
*   **Node**: A worker machine in Kubernetes, which may be a VM or physical machine.
*   **Pod**: The smallest and simplest Kubernetes object. A Pod represents a set of running containers on your cluster.

## Workloads
*   **DaemonSet**: A workload that ensures that all (or some) Nodes run a copy of a Pod. Useful for system daemons like log collectors.
*   **Deployment**: A higher-level object that manages ReplicaSets and provides declarative updates to Pods (e.g., Rolling Updates).
*   **Job**: A workload that creates one or more Pods and ensures that a specified number of them successfully terminate.
*   **ReplicaSet**: Ensues that a specified number of pod replicas are running at any given time.
*   **StatefulSet**: A workload API object used to manage stateful applications. It provides guarantees about the ordering and uniqueness of these Pods (sticky identity).

## Networking
*   **ClusterIP**: A Service type that exposes the Service on a cluster-internal IP. This maintains isolation so only other pods in the cluster can access it.
*   **Ingress**: An API object that manages external access to the services in a cluster, typically HTTP. It can provide load balancing and SSL termination.
*   **LoadBalancer**: A Service type that exposes the Service externally using a cloud provider's load balancer.
*   **NodePort**: A Service type that exposes the Service on each Node's IP at a static port (the NodePort).
*   **Service**: An abstract way to expose an application running on a set of Pods as a network service.

## Storage
*   **PersistentVolume (PV)**: A piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using Storage Classes.
*   **PersistentVolumeClaim (PVC)**: A request for storage by a user. It is similar to a Pod. Pods consume node resources and PVCs consume PV resources.
*   **StorageClass**: Provides a way for administrators to describe the "classes" of storage they offer (e.g., slow HDD vs fast SSD).

## Configuration
*   **ConfigMap**: An API object used to store non-confidential data in key-value pairs. Pods can consume ConfigMaps as environment variables or volume mounts.
*   **Secret**: An object that contains a small amount of sensitive data such as a password, a token, or a key.
*   **Namespace**: A way to divide cluster resources between multiple users (virtual clusters backed by the same physical cluster).
