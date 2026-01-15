# Cloud Services (AWS & Azure)

Notes on the cloud technologies mentioned in your experience.

## 1. AWS (Amazon Web Services)

### EC2 (Elastic Compute Cloud)
*   **What**: Virtual Servers in the cloud.
*   **Use Case**: Hosting your backend applications, workers, or databases.

### ALB (Application Load Balancer)
*   **What**: Distributes incoming application traffic across multiple targets (EC2 instances).
*   **Layer 7**: Works at the Application layer (HTTP/HTTPS). Can route based on path (`/api` vs `/static`).
*   **Why**: High Availability. If one EC2 crashes, ALB stops sending traffic to it.

### Auto-Scaling Groups (ASG)
*   **What**: Automatically adds or removes EC2 instances based on demand.
*   **Policy**: "If CPU > 70% for 5 mins, add 2 instances."
*   **Benefit**: Handle traffic spikes (3x traffic) without crashing, and save money at night by scaling down.

## 2. Microsoft Azure

### Azure Document Intelligence (formerly Form Recognizer)
*   **What**: AI service to extract text, key-value pairs, tables, and structures from documents (PDFs, Images).
*   **Use Case**: Parsing financial releases and invoices.
*   **Why**: Generic OCR (Tesseract) is dumb. it just gives text soup. Document Intelligence understands *structure* ("This text is inside a table column named 'Total'").

### Migration (Azure to AWS)
*   **Strategy**: "Lift and Shift" vs "Re-architecting".
*   **Why move?**: Cost savings (Spot instances), better service availability, or ecosystem preference.
*   **Challenge**: Data Transfer Latency and rewriting IAC (Infrastructure as Code) scripts (ARM Templates -> Terraform/CloudFormation).
