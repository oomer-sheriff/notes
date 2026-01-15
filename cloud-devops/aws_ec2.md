# AWS EC2 Guide (Elastic Compute Cloud)

EC2 is the backbone of AWS. It provides resizable compute capacity (Virtual Machines) in the cloud.

## Core Concepts

### 1. Instances
These are the Virtual Machines.
*   **Families**: Optimized for different tasks.
    *   **T-Series (T3)**: Burstable, General purpose, Cheap. (Good for web servers).
    *   **C-Series (C6g)**: Compute Optimized. (Good for batch processing).
    *   **G-Series (G4dn)**: GPU Instances. (Good for AI Inference, VTON).

### 2. AMI (Amazon Machine Image)
The "DVD" you install the OS from. You can use standard Ubuntu AMIs, or create your own "Golden Image" with your app pre-installed.

### 3. Pricing Models
*   **On-Demand**: Pay by the second. Most expensive.
*   **Reserved**: Commit to 1 or 3 years. ~40-60% discount.
*   **Spot Instances**: Bid on unused AWS capacity. ~90% discount. **Risk**: AWS can terminate your instance with a 2-minute warning. (Excellent for Stateless Workers / Celery).

## How to use it (Python / Boto3)

Library: `boto3`

```python
import boto3

ec2 = boto3.client('ec2', region_name='us-east-1')

# Launch an instance
instances = ec2.run_instances(
    ImageId='ami-0c55b159cbfafe1f0', # Ubuntu 20.04
    InstanceType='t2.micro',
    MinCount=1,
    MaxCount=1
)

instance_id = instances['Instances'][0]['InstanceId']
print(f"Launched {instance_id}")
```
