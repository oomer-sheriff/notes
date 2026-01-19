# Cloud DevOps & Migration (Deep Dive)

Strategies for Cloud Management, Migration, and Infrastructure as Code (IaC).

## 1. The Migration Strangler Pattern
How to move from Monolith (On-Prem) to Microservices (Cloud) without stopping business.

1.  **Identify**: Find an "Edge" service (e.g., Email Notifications).
2.  **Redirect**: Setup a Load Balancer (ALB). Route ` /email` to the New Cloud Service. Route `/*` to the Old Legacy System.
3.  **Verify**: Ensure Cloud Service works.
4.  **Strangle**: Repeat for "Billing", "Users", etc.
5.  **Kill**: When the Legacy System does nothing, shut it down.

## 2. Infrastructure as Code (Terraform)
Never click in the Console. Code is reproducible.

### State Management
*   **The State File (`.tfstate`)**: Terraform's memory of what it created (`ID: i-12345`).
*   **Remote State**: Store this in **S3 + DynamoDB (Locking)**.
    *   *Why?* If Oomer and Alice run deploy at the same time, DynamoDB locks the state so they don't corrupt it.

### Module Structure (Best Practice)
Don't write one giant `main.tf`.

```text
/modules
  /vpc       # Generic VPC logic
  /ec2       # Generic EC2 logic
/env
  /dev
    main.tf  # Uses modules with "small" variables
  /prod
    main.tf  # Uses modules with "large" variables
```

### Example: Terraform "Count" vs "For_Each"
*   **Count**: `count = 3`. Creates `instance[0], instance[1]`.
    *   *Risk*: If you delete `instance[0]`, Terraform might destroy *everything* to shift indices.
*   **For_Each**: `for_each = output_of_set`. Creates `instance["web"]`.
    *   *Benefit*: Safer. Use `for_each` whenever possible.

## 3. High Availability (HA) & Disaster Recovery (DR)

### HA (Active-Active)
System is always running in 2+ zones.
*   **Multi-AZ**: Database Master in Zone A, Slave in Zone B.
*   **Auto-Scaling**: Minimum 2 servers, spread across zones.

### DR (Active-Passive)
What if the *entire region* (us-east-1) burns down?
*   **Pilot Light**: Database data is replicated to `us-west-2`. Servers are OFF. In emergency, turn servers ON. (Cheap, slower recovery).
*   **Warm Standby**: Database and minimal servers are running in `us-west-2`. (Expensive, fast recovery).

## 4. Azure vs AWS Terminology Mapping

| Concept | AWS | Azure |
| :--- | :--- | :--- |
| **VM** | EC2 | Virtual Machine |
| **Serverless** | Lambda | Azure Functions |
| **Object Storage** | S3 | Blob Storage |
| **VPC** | VPC | VNet |
| **Managed DB** | RDS | Azure SQL / Database for PostgreSQL |
| **IaC** | CloudFormation | ARM Templates / Bicep |
