# Enterprise Security Standards

GarudaBase templates target **OWASP ASVS Level 2** (with select Level 3 controls for authentication, session management, and audit logging).

---

## 1. Authentication & Credentials

- **Password Hashing**:
  - Algorithm: **Argon2id** (`memory_cost >= 65536 KiB`, `time_cost >= 3`, `threads >= 1`) or framework-native `PASSWORD_ARGON2ID`.
  - Minimum password length: 12 characters (no arbitrary max < 64; allow passphrases).
  - Check against compromised password lists where supported.
- **Brute-Force & Credential Stuffing Protection**:
  - Rate limit login endpoints per IP + per account identifier (e.g., 5 failed attempts -> progressive backoff / temporary lockout).
  - Always return generic error messages on login failure (`"Invalid credentials"`) to prevent user enumeration.
  - Constant-time comparison for tokens, hashes, and MFA codes.
- **Multi-Factor Authentication (MFA)**:
  - TOTP (RFC 6238) support built into the Auth module architecture, with encrypted secret storage and single-use recovery codes.

---

## 2. Token & Session Security

- **Access Tokens (JWT)**:
  - Short-lived: **5 to 15 minutes** max.
  - Signed asymmetrically using **EdDSA (Ed25519)** or **RS256** (2048+ bit RSA).
  - Never store sensitive PII inside JWT claims; include only `sub`, `jti`, `sid` (session ID), `iat`, `exp`, `iss`, `aud`, and minimal role/scope references.
- **Refresh Tokens / Sessions**:
  - Opaque, cryptographically random (`>= 256 bits` of entropy), stored as a SHA-256 hash in Redis/DB (never plaintext).
  - **Mandatory Refresh Token Rotation**: Every refresh invalidates the previous refresh token.
  - **Reuse Detection**: If an already-used refresh token is presented, immediately revoke the entire session family (`sid`) and emit a `CRITICAL` security event.
- **Cookie-Based / BFF Mode**:
  - `HttpOnly`, `Secure` (HTTPS only in prod), `SameSite=Lax` or `Strict`, `__Host-` prefix when applicable.

---

## 3. Authorization (Access Control)

- **Deny by Default**: Global firewall / middleware denies all routes unless explicitly permitted.
- **RBAC + Granular Permissions**:
  - Roles group permissions (e.g., `ROLE_AUDITOR` -> `audit:read`, `users:read`).
  - Authorization checks in code must check **permissions or policies/voters**, not hardcoded role names.
- **Object-Level Authorization (BOLA/IDOR Prevention)**:
  - Every resource fetch (`GET /sessions/{id}`, `GET /users/{id}`) must verify ownership or explicit administrative permission via a Policy/Voter.

---

## 4. HTTP & Transport Security

Every response must include hardened security headers:
- `Strict-Transport-Security: max-age=31536000; includeSubDomains` (when served over HTTPS)
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: geolocation=(), microphone=(), camera=()`
- `Content-Security-Policy` (strict policy for HTML/Frontend; `default-src 'none'; frame-ancestors 'none'` for pure JSON APIs).
- **CORS**: Explicit allowlist of origins, methods, and headers. Never use `Access-Control-Allow-Origin: *` with `Allow-Credentials: true`.

---

## 5. Logging, Auditability & Privacy

- **Tamper-Evident Audit Trail**: Record who did what, when, from where (`ip`, `user_agent`, `trace_id`), and the outcome (`success` / `failure`).
- **PII & Secret Redaction**: Automatically scrub keys matching `password`, `secret`, `token`, `authorization`, `cookie`, `api_key`, `otp`, `ssn`, `credit_card`.
- **Log Injection Prevention**: Always serialize logs as structured JSON; never concatenate raw user input into plain-text log lines.

---

## 6. Secrets & Configuration

- Secrets must come from environment variables, Docker/K8s secrets, or a Vault/KMS — never committed to Git.
- Fail fast on startup if required security keys (e.g., JWT private/public key, app secret) are missing or use known weak defaults in `prod` environment.
