# AWS ALB Guide (Deep Dive)

The Application Load Balancer (ALB) operates at Layer 7 (HTTP/HTTPS) to route traffic to targets (EC2, Lambda, Containers).

## 1. Routing Algorithms

*   **Round Robin**: Default. Distributes requests evenly.
*   **Least Outstanding Requests**: Routes to the target with fewest pending requests. Best for workloads where processing time varies (e.g., Image processing).

## 2. Listeners & Rules (The Logic)

A Listener checks connection requests (e.g., HTTPS on 443). Rules decide where to send them.

| Rule Type | Logic | Example |
| :--- | :--- | :--- |
| **Path-Based** | `IF Path is /api/*` | Route to `Backend-TG`. |
| **Host-Based** | `IF Host is admin.site.com` | Route to `Admin-TG`. |
| **Query String** | `IF Query param debug=true` | Route to `Debug-TG`. |
| **Weight** | `50% to v1, 50% to v2` | **Blue/Green Deployment** or Canary testing. |
| **Redirect** | `IF Port is 80` | Redirect to `HTTPS://#{host}:443` (HTTP to HTTPS). |
| **Fixed Response** | `IF Path is /maintenance` | Return `503 Service Unavailable` with JSON body. (Maintenance mode without a server). |

## 3. SSL/TLS Termination (ACM)
Don't install certificates on your servers. Install them on the ALB.
*   **ACM (AWS Certificate Manager)**: Free public certificates. Auto-renewed.
*   **Termination**: ALB decrypts HTTPS -> Inspects Request -> Re-encrypts (or sends plain HTTP) to backend. Saves CPU on backend.

## 4. Sticky Sessions (Session Affinity)
*   **Problem**: User logs in on Server A. Next request goes to Server B (who doesn't know they are logged in).
*   **Solution**: Enable Stickiness. ALB sets a cookie (`AWSALB`). Future requests with that cookie go to the *same* server.
*   **Duration**: Configurable (e.g., 1 hour).

## 5. Terraform Example (Complete)

```hcl
resource "aws_lb_listener_rule" "api_rule" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 100

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.backend.arn
  }

  condition {
    path_pattern {
      values = ["/api/*"]
    }
  }
}
```
