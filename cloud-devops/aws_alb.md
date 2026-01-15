# AWS ALB Guide (Application Load Balancer)

ALB is a Layer 7 load balancer that routes HTTP/HTTPS traffic to targets (EC2 instances, Containers, IP addresses).

## Core Concepts

### 1. Listeners & Rules
*   **Listener**: Checks for connection requests (e.g., Port 443 HTTPS).
*   **Rules**: "If path is `/api/*`, go to Backend Target Group. If path is `/*`, go to Frontend Target Group."

### 2. Target Groups
A logical grouping of targets (Servers).
*   **Health Checks**: The ALB pings `/health` every 30s. If an instance fails, ALB stops sending traffic to it (Self-Healing).

## Why use it?
1.  **High Availability**: No Single Point of Failure. If Server A crashes, ALB routes to Server B.
2.  **SSL Termination**: You install your SSL Certificate (ACM) on the ALB, not on every single server.
3.  **Auto-Scaling Integration**: When Auto-Scaling adds a new server, it automatically registers it with the ALB.

## How to use it (Terraform snippet)

```hcl
resource "aws_lb" "main" {
  name               = "my-alb"
  internal           = false
  load_balancer_type = "application"
  subnets            = [aws_subnet.public_a.id, aws_subnet.public_b.id]
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```
