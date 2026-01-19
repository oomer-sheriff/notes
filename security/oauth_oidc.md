# OAuth 2.0 & OIDC Deep Dive

The definitive guide to Authentication (OIDC) vs Authorization (OAuth).

## 1. The Grant Types (Flows)

How does the App get the Token? It depends on the App type.

### Authorization Code Flow (Standard)
*   **For**: Server-Side Apps (Django, Node.js), Mobile Apps (PKCE).
*   **Security**: High. Access Token is never exposed in URL/Browser History.
*   **Steps**:
    1.  Browser -> Auth Server (`response_type=code`).
    2.  Auth Server -> Browser (`Location: /callback?code=123`).
    3.  Browser -> Server (`GET /callback?code=123`).
    4.  Server -> Auth Server (Backchannel exchange `code` for `token`).

### Authorization Code + PKCE (Proof Key for Code Exchange)
*   **For**: Mobile / Native Apps / SPAs (Single Page Apps).
*   **Why**: A malicious app could intercept the `code` on a phone.
*   **How**:
    1.  App generates random secret `verifier`. Hashes it to create `challenge`.
    2.  Sends `challenge` in Step 1.
    3.  Sends `verifier` in Step 4.
    4.  Auth Server verifies `Hash(verifier) == challenge`. Proves the app that started the flow is the one finishing it.

### Client Credentials Flow
*   **For**: Machine-to-Machine (Cron Job -> API). No Human involved.
*   **Steps**:
    1.  Service -> Auth Server (POST `client_id` + `client_secret`).
    2.  Auth Server -> Service (Access Token).

### Implicit Flow (Deprecated)
*   **Do Not Use**. Returns token directly in URL fragment (`#access_token=...`). Vulnerable to XSS.

## 2. Token Anatomy (OIDC)

### ID Token (JWT)
*   **Audience**: The Client App ("Hello App, this user is Oomer").
*   **Contents**: `sub` (User ID), `name`, `email`, `iat` (Issued At).
*   **Use**: Display "Welcome Oomer" in UI. **DO NOT send to Backend API.**

### Access Token (JWT or Opaque)
*   **Audience**: The Resource Server (API).
*   **Contents**: `scope` (Permissions), `sub`.
*   **Use**: `Authorization: Bearer <token>`. API uses it to allow access.

### Refresh Token
*   **Long-lived** (e.g., 30 days).
*   **Use**: When Access Token (short-lived, 1hr) expires, use Refresh Token to get a new one without asking user for password again.
*   **Storage**: Secure HttpOnly Cookie (Browser) or Keychain (Mobile).

## 3. Python Implementation (Authlib)

```python
# FastAPI + Authlib for Google Login
from authlib.integrations.starlette_client import OAuth

oauth = OAuth()
oauth.register(
    name='google',
    client_id='...',
    client_secret='...',
    server_metadata_url='https://accounts.google.com/.well-known/openid-configuration',
    client_kwargs={'scope': 'openid email profile'}
)

# Login
@app.get('/login')
async def login(request: Request):
    redirect_uri = request.url_for('auth')
    return await oauth.google.authorize_redirect(request, redirect_uri)

# Callback
@app.get('/auth')
async def auth(request: Request):
    token = await oauth.google.authorize_access_token(request)
    # user = token['userinfo']  <-- ID Token data
    # request.session['user'] = user
```
