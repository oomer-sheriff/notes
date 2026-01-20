# Security Glossary

A dictionary of terms used in the Security (OAuth, OIDC, JWT, TLS) guides.

## Authentication & Authorization
*   **ABAC (Attribute-Based Access Control)**: An authorization model that evaluates attributes (User, Resource, Action, Environment) using boolean logic rules to grant access. High flexibility, high complexity.
*   **Access Token**: A credential (usually short-lived) used by an application to access an API. It proves the authorization.
*   **ID Token**: A JWT that contains information *about* the authenticated user (Identity). Intended for the Client (Frontend), not the API.
*   **JWT (JSON Web Token)**: A compact, URL-safe means of representing claims to be transferred between two parties. It is digitally signed and therefore tamper-proof.
*   **OAuth 2.0**: The industry-standard protocol for authorization. It allows third-party applications to access user data without sharing passwords.
*   **OIDC (OpenID Connect)**: An identity layer on top of OAuth 2.0. It adds specific standards for Authentication (logging users in) and getting User Profiles.
*   **PKCE (Proof Key for Code Exchange)**: An extension to OAuth 2.0 that prevents interception attacks on public clients (mobile apps, SPAs) by requiring a cryptographic challenge/verifier exchange.
*   **RBAC (Role-Based Access Control)**: An authorization model where permissions are assigned to immutable Roles (e.g., Admin, Editor) and Users are assigned to Roles.
*   **Refresh Token**: A long-lived credential used to obtain new Access Tokens when the old one expires. Must be stored securely.

## Cryptography & Networking
*   **CA (Certificate Authority)**: A trusted entity that signs Digital Certificates (SSL/TLS), verifying that a public key belongs to a specific domain.
*   **Cipher Suite**: A named combination of authentication, encryption, message authentication code (MAC), and key exchange algorithms used to negotiate a security setting for a TLS connection.
*   **CSRF (Cross-Site Request Forgery)**: An attack that tricks a logged-in user into performing unwanted actions on a web application (e.g., "Change Password") without their knowledge.
*   **Handshake (TLS)**: The process of negotiation between a client (browser) and server to establish trust and agree on encryption keys before sending data.
*   **HSM (Hardware Security Module)**: A physical computing device that safeguards and manages digital keys for strong authentication and provides crypto-processing.
*   **Public/Private Key**: Asymmetric encryption. Public Key encrypts (anyone can lock), Private Key decrypts (only owner can unlock). Used in SSH, TLS, and JWT signatures.
*   **XSS (Cross-Site Scripting)**: An attack where malicious scripts are injected into trusted websites. If a JWT is stored in `localStorage`, XSS can steal it.

## Secrets Management
*   **Encryption at Rest**: Encrypting data stored on disk (Database, S3) so that physical theft of the drive does not expose data.
*   **Encryption in Transit**: Encrypting data while it travels over the network (HTTPS) to prevent eavesdropping.
*   **Vault**: A tool (like HashiCorp Vault) for securely accessing secrets. It can generate dynamic secrets (e.g., a database password that waits for 1 hour) and handle revocation.
