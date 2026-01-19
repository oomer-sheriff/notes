# OWASP Top 10 (Critical Security Risks)

The Open Web Application Security Project (OWASP) publishes the 10 most critical security risks. Every engineer must know these.

## 1. Broken Access Control
*   **What**: User A can access User B's data just by changing the URL ID (`/orders/123` -> `/orders/124`).
*   **Fix**: Check ownership on *every* request. `if order.user_id != current_user.id: raise 403`.

## 2. Cryptographic Failures
*   **What**: Storing passwords in plain text, using weak hash (MD5), or sending data over HTTP.
*   **Fix**: Use `bcrypt` for passwords. Enforce HTTPS everywhere.

## 3. Injection (SQL / Command)
*   **What**: Untrusted data is sent to an interpreter.
    *   `SELECT * FROM users WHERE name = '` + user_input + `'`
    *   Input: `Oomer'; DROP TABLE users; --`
*   **Fix**: Use **Parameterized Queries** (Prepared Statements). NEVER concatenate strings for SQL.

## 4. Insecure Design
*   **What**: Flaws in the logic/architecture (e.g., allow buying unlimited items for $0).
*   **Fix**: Threat Modeling during design phase. Rate limiting.

## 5. Security Misconfiguration
*   **What**: Default passwords (`admin/admin`), open cloud storage (S3 buckets), verbose error messages showing stack traces.
*   **Fix**: Hardening guides, disable default accounts, generic error pages.

## 6. Vulnerable and Outdated Components
*   **What**: Using `library-v1.0` which has a known hole (Log4j).
*   **Fix**: Software Composition Analysis (SCA) tools like Dependabot or Snyk. Update dependencies.

## 7. Identification and Authentication Failures
*   **What**: Weak passwords allowed, No MFA (Multi-Factor Auth), Session allows Brute Force.
*   **Fix**: Enforce complexity, implement Rate Limiting on login, use MFA.

## 8. Software and Data Integrity Failures
*   **What**: Code/Updates installed without verifying signatures (Supply Chain Attack).
*   **Fix**: Verify digital signatures, use lockfiles (`poetry.lock`).

## 9. Security Logging and Monitoring Failures
*   **What**: Breaches happen, but nobody knows because there are no logs.
*   **Fix**: Log all login failures and sensitive access. Alert on spikes.

## 10. Server-Side Request Forgery (SSRF)
*   **What**: Attacker makes the Server fetch a URL.
    *   User sends image URL: `http://localhost/admin/delete`
    *   Server fetches it, effectively attacking itself from the inside.
*   **Fix**: Whitelist allowed domains. Do not allow fetching local/internal IPs.
