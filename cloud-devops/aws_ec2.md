# AWS EC2 Guide (Deep Dive)

Amazon Elastic Compute Cloud (EC2) is the fundamental building block of AWS.

## 1. Instance Families (Choosing the right tool)

| Family | Name | Use Case | Example |
| :--- | :--- | :--- | :--- |
| **General Purpose** | **T3, M5** | Web Servers, Microservices, Dev environments. | `t3.micro` (Free tier), `m5.large`. |
| **Compute Optimized** | **C6g, C7i** | Batch processing, Video encoding, High Performance Computing (HPC). | `c7g.xlarge` (Graviton ARM). |
| **Memory Optimized** | **R6i, X2** | Databases (Redis, Postgres), Spark clusters. | `r6i.2xlarge`. |
| **Accelerated** | **G5, P5** | AI Inference (G5), AI Training (P5/H100). | `g5.2xlarge` (A10G). |

### T-Series "Burstable" Credit System
*   **Concept**: T3 instances earn "CPU Credits" when idle. They spend credits when bursting to 100% CPU.
*   **Risk**: If you run out of credits, CPU is throttled to baseline (e.g., 10%). **Do not use T-series for sustained heavy loads.**

## 2. Pricing Models (Cost Optimization)

| Model | Discount | Commitment | Flexibility | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand** | 0% | None | Max | Spiky / Unpredictable workloads. |
| **Spot Instances** | **~90%** | None | Low | Stateless workers, CI/CD, Batch jobs. **Can be interrupted with 2 mins notice.** |
| **Savings Plans** | ~66% | 1 or 3 Years | Med | Committed steady usage ($10/hr commit) across *any* family. |
| **Reserved Instances** | ~72% | 1 or 3 Years | Low | Specific Instance Type + Region lock-in. (Less popular now vs Savings Plans). |

## 3. Storage (EBS vs Instance Store)

*   **EBS (Elastic Block Store)**: Network Drive. Persists after stop/start. Slower.
*   **Instance Store (NVMe)**: Physically attached SSD. **Ephemeral** (Data lost on stop). Extremely Fast (millions of IOPS). Good for caches.

## 4. User Data (Bootstrapping)
Shell script that runs **once** on first boot.

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
echo "<h1>Hello from User Data</h1>" > /var/www/html/index.html
```
*   **Cloud-Init**: The standard multi-distro tool that executes this script.

## 5. Metadata Service (IMDSv2)
How an instance knows about itself.
*   `curl http://169.254.169.254/latest/meta-data/instance-id`
*   **Security Risk**: SSRF attacks can steal IAM credentials via this URL. **Always enforce IMDSv2** (Session Token required).
