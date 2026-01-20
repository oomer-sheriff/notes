# Cloud & DevOps Glossary

A dictionary of terms used in the Cloud (AWS/Azure), DevOps, and Terraform guides.

## Cloud Infrastructure (AWS/Azure)
*   **Availability Zone (AZ)**: A distinct physical location (data center) within a Region. Multi-AZ deployments ensure High Availability.
*   **EC2 (Elastic Compute Cloud)**: AWS Virtual Machines.
*   **IAS (Infrastructure as Code)**: Managing and provisioning computer data centers through machine-readable definition files (like Terraform) rather than physical hardware configuration or interactive configuration tools.
*   **Instance Store**: Ephemeral storage physically attached to the host server. Very fast, but data is lost if the instance stops.
*   **Load Balancer (ALB/ELB)**: A device (or service) that distributes network or application traffic across a number of servers to increase capacity and reliability.
*   **Region**: A separate geographic area (e.g., `us-east-1` N. Virginia) containing multiple Availability Zones.
*   **S3 (Simple Storage Service)**: AWS Object Storage. Infinite scale, accessible via HTTP API.
*   **Spot Instance**: Unused EC2 capacity available at up to 90% discount. Can be terminated by AWS with 2 minutes warning.
*   **VPC (Virtual Private Cloud)**: A logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define.

## Disaster Recovery Strategies
*   **Active-Active**: A configuration where multiple instances of a service are running simultaneously and serve traffic.
*   **Pilot Light**: A DR strategy where the core elements (usually DB) are replicated to a secondary region, but the compute resources are off until needed.
*   **Warm Standby**: A scaled-down version of a fully functional environment is always running in a secondary region.

## Terraform & Tools
*   **State File (`.tfstate`)**: A file where Terraform stores mappings between your resource configuration and real-world resources.
*   **Strangler Pattern**: A migration strategy where a legacy system is gradually replaced by a new system by routing traffic to the new system piece by piece.
