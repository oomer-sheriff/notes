# Secrets Management Guide

Hardcoding passwords in source code ("Secrets Sprawl") is the #1 way companies get hacked.

## Levels of Maturity

### Level 0: Hardcoded (BAD)
```python
# DO NOT DO THIS
DB_PASSWORD = "my-secret-password"
```

### Level 1: Environment Variables (.env)
*   **Concept**: Store secrets in a file (`.env`) that is **gitignored**.
*   **Tool**: `python-dotenv`.
*   **Pros**: Simple, Standard.
*   **Cons**: No auditing, hard to rotate secrets.

### Level 2: Cloud Secret Managers (AWS/Azure)
*   **Concept**: Store secrets in AWS Secrets Manager or Azure Key Vault. App fetches them at runtime.
*   **Pros**: Encrypted at rest, Centralized, Audited Access Logs.

### Level 3: HashiCorp Vault (Enterprise)
*   **Concept**: Dynamic Secrets.
*   **How**: App asks Vault for DB access. Vault creates a temporary `username/password` on the DB valid for 1 hour, gives it to App.
*   **Pros**: Even if stolen, the secret expires.

## How to use it (Python / Dotenv)

### 1. The .env file
```bash
# .env
DB_PASS=supersecret123
API_KEY=xyz
```

### 2. The Code
```python
import os
from dotenv import load_dotenv

# Load .env file
load_dotenv()

# Access
db_pass = os.getenv("DB_PASS")

if not db_pass:
    raise ValueError("DB_PASS not set!")
```

## Best Practices
1.  **Gitignore**: Add `.env` to `.gitignore` immediately.
2.  **Least Privilege**: App should only have access to the specific secrets it needs.
3.  **Rotation**: Change keys regularly (automated by Cloud Managers).
