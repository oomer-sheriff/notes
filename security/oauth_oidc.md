# OAuth 2.0 & OIDC (Deep Dive & Analogy)

The definitive guide to handling Logins (Authentication) and Permissions (Authorization).

## 1. The Core Concept (The Hotel Analogy)

Understanding the difference is critical.

### Authentication (OIDC = Who are you?)
*   **Analogy**: Your **Passport** or **ID Card**.
*   **Purpose**: Proves your identity to the hotel receptionist.
*   **Protocol**: **OIDC (OpenID Connect)**.
*   **Artifact**: **ID Token**.

### Authorization (OAuth 2.0 = What can you do?)
*   **Analogy**: The **Hotel Key Card**.
*   **Purpose**: The Key Card doesn't say "This is Oomer". It says "Bearer of this card can access Room 202 and the Gym".
*   **Protocol**: **OAuth 2.0**.
*   **Artifact**: **Access Token**.

---

## 2. The Golden Rule
> **NEVER** use an Access Token to identify a user. Use the ID Token.
> **NEVER** send an ID Token to an API. Send the Access Token.

---

## 3. The Grand OAuth Flow (Authorization Code)
"How do I Log in with Google?"

### The Actors
1.  **User**: You.
2.  **Client**: Your Web App (e.g., "CoolApp").
3.  **Authorization Server**: Google (`accounts.google.com`).
4.  **Resource Server**: Google Drive API.

### The Flow (Step-by-Step)
1.  **Click Login**: User clicks "Login with Google".
2.  **Redirect**: CoolApp redirects Browser to Google.
    *   `GET https://accounts.google.com/o/oauth2/auth?client_id=xyz&response_type=code&scope=openid email`
3.  **Consent**: Google asks User: "Allow CoolApp to see your Email?" -> User clicks "Yes".
4.  **The Code**: Google redirects Browser *back* to CoolApp with a temporary **Code**.
    *   `GET https://coolapp.com/callback?code=AUTH_CODE_123`
5.  **Exchange**: CoolApp (Backend) talks to Google (Backend) directly.
    *   "Here is `AUTH_CODE_123` and my `client_secret`. Give me tokens."
6.  **The Tokens**: Google validates the code and Secret, then returns:
    *   **ID Token**: `{"name": "Oomer", "email": "..."}` (Signed JWT).
    *   **Access Token**: `ya29.a0Af...` (Opaque Key to access Drive).
    *   **Refresh Token**: Long-lived key to get new Access Tokens later.

---

## 4. Grant Types (Which Flow to use?)

| App Type | Flow Name | Why? |
| :--- | :--- | :--- |
| **Web App (Server-Side)** | **Authorization Code** | Safest. Tokens never touch the browser. |
| **Mobile / SPA (React)** | **Auth Code + PKCE** | Browser/Phone cannot keep secrets. PKCE ("Pixy") adds a cryptographic check to prevent code theft. |
| **Machine-to-Machine** | **Client Credentials** | No user involved. Service A needs to talk to Service B. (Uses Client ID/Secret only). |
| **Legacy Apps** | **Implicit** | **DEPRECATED**. Do not use. Sends tokens in URL. Vulnerable. |

---

## 5. Token Anatomy

### ID Token (The Identity)
A JWT meant for **Your App**.
```json
// ID Token Payload
{
  "iss": "google.com",
  "sub": "10023456789",  // Unique User ID
  "email": "oomer@gmail.com",
  "name": "Oomer",
  "aud": "your_client_id"
}
```

### Access Token (The Keys)
A String meant for **The API**. Opaque to you.
```json
// Conceptually (often just a random string)
{
  "scope": "drive.read calendar.write",
  "exp": 3600
}
```

---

## 6. Python Example (FastAPI + Authlib)

```python
from authlib.integrations.starlette_client import OAuth

# 1. Config
oauth = OAuth()
oauth.register(
    name='google',
    client_id='YOUR_ID',
    client_secret='YOUR_SECRET',
    server_metadata_url='https://accounts.google.com/.well-known/openid-configuration',
    client_kwargs={'scope': 'openid email profile'}
)

# 2. Login Route (Step 1 & 2)
@app.get('/login')
async def login(request: Request):
    redirect_uri = request.url_for('auth')
    return await oauth.google.authorize_redirect(request, redirect_uri)

# 3. Callback Route (Step 4, 5 & 6)
@app.get('/auth')
async def auth(request: Request):
    # This function handles the Code Exchange automatically
    token = await oauth.google.authorize_access_token(request)
    
    # ID Token -> Who they are
    user_info = token['userinfo'] 
    print(f"Hello, {user_info['name']}")
    
    # Access Token -> What they can do
    access_token = token['access_token']
    # requests.get('https://www.googleapis.com/drive/v3/files', headers={'Authorization': f'Bearer {access_token}'})
```

## Glossary

*   **ABAC (Attribute-Based Access Control)**: An authorization model that evaluates attributes (User, Resource, Action, Environment) using boolean logic rules to grant access. High flexibility, high complexity.
*   **Access Token**: A credential (usually short-lived) used by an application to access an API. It proves the authorization.
*   **ID Token**: A JWT that contains information *about* the authenticated user (Identity). Intended for the Client (Frontend), not the API.
*   **JWT (JSON Web Token)**: A compact, URL-safe means of representing claims to be transferred between two parties. It is digitally signed and therefore tamper-proof.
*   **OAuth 2.0**: The industry-standard protocol for authorization. It allows third-party applications to access user data without sharing passwords.
*   **OIDC (OpenID Connect)**: An identity layer on top of OAuth 2.0. It adds specific standards for Authentication (logging users in) and getting User Profiles.
*   **PKCE (Proof Key for Code Exchange)**: An extension to OAuth 2.0 that prevents interception attacks on public clients (mobile apps, SPAs) by requiring a cryptographic challenge/verifier exchange.
*   **RBAC (Role-Based Access Control)**: An authorization model where permissions are assigned to immutable Roles (e.g., Admin, Editor) and Users are assigned to Roles.
*   **Refresh Token**: A long-lived credential used to obtain new Access Tokens when the old one expires. Must be stored securely.
