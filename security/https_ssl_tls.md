# HTTPS, SSL, & TLS Guide

How secure communication works on the internet.

## Core Concepts

### 1. The Acronyms
*   **HTTP**: HyperText Transfer Protocol (Plain Text). Any hacker on the Wifi can read your password.
*   **SSL** (Secure Sockets Layer): The old encryption standard (Deprecated).
*   **TLS** (Transport Layer Security): The new standard (v1.2, v1.3).
*   **HTTPS**: HTTP inside a TLS tunnel.

### 2. The Handshake (Simplified)
How do two strangers agree on a secret code without meeting?
1.  **Client Hello**: "I can speak TLS 1.2 and 1.3."
2.  **Server Hello**: "Let's use 1.3. Here is my **Certificate** (Public Key)."
3.  **Authentication**: Client checks the Certificate with a Certificate Authority (Is this really google.com?).
4.  **Key Exchange**: Client generates a Session Key, encrypts it with Server's Public Key, and sends it.
5.  **Encrypted Tunnel**: Now both have the Session Key. All future data is encrypted.

### 3. Certificates (PKI)
*   **Private Key**: The Server keeps this secret.
*   **Public Key (Certificate)**: The Server gives this to everyone.
*   **Certificate Authority (CA)**: Trusted companies (Let's Encrypt, DigiCert) that sign certificates proving "This Public Key belongs to google.com".

## How to use it (Python / Certbot)

### 1. Obtaining a Certificate (Let's Encrypt)
The standard way for free SSL.
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com
```

### 2. Enforcing in Python (FastAPI/Uvicorn)
While Nginx usually handles SSL (Termination Proxy), you can do it in Python directly using `ssl` module.

```python
import uvicorn

if __name__ == "__main__":
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=443,
        ssl_keyfile="/etc/letsencrypt/live/example.com/privkey.pem",
        ssl_certfile="/etc/letsencrypt/live/example.com/fullchain.pem"
    )
```

## Why use it?
*   **Privacy**: Encrypts data (Passwords, Credit Cards).
*   **Integrity**: Prevents ISP/Hackers from injecting ads or malware into the page.
*   **Identity**: Proves you are who you say you are.
