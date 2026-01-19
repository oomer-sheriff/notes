# JWT Guide (Deep Dive & Security Patterns)

JSON Web Tokens are dangerous if mishandled. Here is how to use them safely.

## 1. The Structure (Header.Payload.Signature)

*   **Header**: `{"alg": "HS256", "typ": "JWT"}`
*   **Payload**: `{"sub": "123", "role": "admin", "iat": 160000}`
*   **Signature**: `HMACSHA256(base64Ui(head) + "." + base64Url(pay), secret)`

### Critical Vulnerabilities
1.  **None Algorithm**: Attacker changes Header to `{"alg": "None"}` and removes Signature. If backend code `jwt.decode(token)` without specifying `algorithms=["HS256"]`, it might accept it. **Fix**: Explicitly define allowed algorithms.
2.  **Weak Secret**: If using HS256 with a short secret ("secret123"), attackers can offline brute-force it in minutes. **Fix**: Use true random 32+ char secrets.
3.  **Information Leak**: Storing PII (SSN, Email) in Payload. It is readable by anyone. **Fix**: Only store opaque IDs.

## 2. Token Storage (Cookie vs localStorage)

| Storage | XSS Risk | CSRF Risk | Verdict |
| :--- | :--- | :--- | :--- |
| **localStorage** | **HIGH**. JS can read it. | None. | **Unsafe**. If site has 1 XSS bug, token is stolen. |
| **Cookie (HttpOnly)** | Zero. JS cannot read it. | High. | **Secure** (if SameSite=Strict + CSRF protection). |

**Best Practice**: Store Refresh Token in **HttpOnly Cookie**. Store Access Token in **Memory** (Variable) or HttpOnly Cookie.

## 3. Revocation Strategies (The "Logout" Problem)
"I logout on my laptop, but my phone still has a valid JWT. How to kill it?"

1.  **Short Expiration**: Access Token lives 5 mins. Worst case, attacker has 5 mins.
2.  **Blacklist (Redis)**: When user logs out, add `jti` (Token ID) to Redis with TTL=Expiration. Middleware checks Redis on every request. (Adds state, defeating the purpose of stateless JWT).
3.  **Version Number**: User table has `token_version=1`. JWT has `v=1`. Logout increments DB to 2. Middleware checks `DB.v == JWT.v`. (Requires DB lookup).

## 4. JWE (Encrypted JWT)
*   **JWS (Signed)**: Integrity only. (Standard).
*   **JWE (Encrypted)**: Confidentiality + Integrity. Payload is encrypted. Use when you MUST pass sensitive data in token.

## 5. Python Example (PyJWT)

```python
import jwt
from datetime import datetime, timedelta, timezone

SECRET = "complex_random_secret_string_32_chars"

def create_token(user_id: str):
    return jwt.encode({
        "sub": user_id,
        "exp": datetime.now(timezone.utc) + timedelta(minutes=15),
        "iat": datetime.now(timezone.utc)
    }, SECRET, algorithm="HS256")

def verify(token: str):
    try:
        return jwt.decode(token, SECRET, algorithms=["HS256"])
    except jwt.ExpiredSignatureError:
        raise AuthError("Expired")
    except jwt.InvalidTokenError:
        raise AuthError("Invalid")
```
