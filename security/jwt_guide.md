# JWT Guide (Deep Dive & Security Patterns)

JSON Web Tokens (JWT) are the standard for stateless authentication.

## 1. What is a JWT?
A **JWT** (pronounced "jot") is a compact, URL-safe container for transferring data between two parties.
*   **Format**: `aaaaa.bbbbb.ccccc` (3 strings separated by dots).
*   **Purpose**: To prove identity ("I am Oomer") without the server checking a database every time.

### Stateless Authentication (The "Why")
*   **Session Auth (Traditional)**:
    1.  User logs in.
    2.  Server stores "Session ID 123 = Oomer" in RAM/Redis.
    3.  Server gives User "Cookie: 123".
    4.  *Problem*: If you have 50 servers, you need a central Redis to share sessions.
*   **JWT Auth (Stateless)**:
    1.  User logs in.
    2.  Server signs a JSON: `{"id": "Oomer", "admin": true}` with a Secret Key.
    3.  Server gives User "Token: xyz".
    4.  Next Request: Server reads Token, verifies signature using Secret. **No Database lookup needed.**

## 2. The Structure (Header.Payload.Signature)
The 3 parts separated by dots:

### A. Header (Algorithm)
Describes *how* the token is signed.
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### B. Payload (Data/Claims)
The actual content. Readable by anyone (Base64 only), so **NO SECRETS**.
```json
{
  "sub": "1234567890",  // Subject (User ID)
  "name": "John Doe",
  "admin": true,
  "iat": 1516239022,    // Issued At (Timestamp)
  "exp": 1516244022     // Expiry (Timestamp)
}
```

### C. Signature (Verification)
Prevents tampering.
`HMACSHA256( base64(Header) + "." + base64(Payload), SECRET_KEY )`
*   If User changes `"admin": false` to `true`, the mathematical signature won't match.

## 3. Critical Vulnerabilities
1.  **None Algorithm**: Attacker changes Header to `{"alg": "None"}` and removes Signature. If backend code `jwt.decode(token)` without specifying `algorithms=["HS256"]`, it might accept it. **Fix**: Explicitly define allowed algorithms.
2.  **Weak Secret**: If using HS256 with a short secret ("secret123"), attackers can offline brute-force it in minutes. **Fix**: Use true random 32+ char secrets.
3.  **Information Leak**: Storing PII (SSN, Email) in Payload. It is readable by anyone using `jwt.io`. **Fix**: Only store opaque IDs.

## 4. Token Storage (Cookie vs localStorage)

| Storage | XSS Risk | CSRF Risk | Verdict |
| :--- | :--- | :--- | :--- |
| **localStorage** | **HIGH**. JS can read it. | None. | **Unsafe**. If site has 1 XSS bug, token is stolen. |
| **Cookie (HttpOnly)** | Zero. JS cannot read it. | High. | **Secure** (if SameSite=Strict + CSRF protection). |

**Best Practice**: Store Refresh Token in **HttpOnly Cookie**. Store Access Token in **Memory** (Variable) or HttpOnly Cookie.

## 5. Revocation Strategies (The "Logout" Problem)
"I logout on my laptop, but my phone still has a valid JWT. How to kill it?"

1.  **Short Expiration**: Access Token lives 5 mins. Worst case, attacker has 5 mins.
2.  **Blacklist (Redis)**: When user logs out, add `jti` (Token ID) to Redis with TTL=Expiration. Middleware checks Redis on every request. (Adds state, defeating the purpose of stateless JWT).
3.  **Version Number**: User table has `token_version=1`. JWT has `v=1`. Logout increments DB to 2. Middleware checks `DB.v == JWT.v`. (Requires DB lookup).

## 6. JWE (Encrypted JWT)
*   **JWS (Signed)**: Integrity only. (Standard). Everyone can read it, no one can change it.
*   **JWE (Encrypted)**: Confidentiality + Integrity. Payload is encrypted. Use when you MUST pass sensitive data in token.

## 7. Python Example (PyJWT)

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

## Glossary

*   **Claim**: A piece of information asserted about a subject (e.g., "admin": true).
*   **HS256 (HMAC with SHA-256)**: Symmetric signing algorithm. Server uses `Secret` to Sign and Verify.
*   **RS256 (RSA Signature)**: Asymmetric signing. Auth Server uses `Private Key` to Sign. API uses `Public Key` to Verify. Good for microservices.
*   **Stateless Auth**: Authentication where the server does not store active session data, relying entirely on the validity of the token signature.
