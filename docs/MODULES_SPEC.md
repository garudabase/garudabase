# Core Modules Specification

Every GarudaBase backend template must implement these **5 foundational modules** before any domain/business logic is added.

---

## Module 1: `Auth` (Authentication)

### Responsibilities
- User identity verification (email/username + password, extensible to OIDC/SSO).
- Password hashing using **Argon2id**.
- Brute-force protection (IP + identifier rate limiting & temporary account lock).
- Account status checks (`active`, `suspended`, `locked`, `unverified`).
- MFA (TOTP) challenge & verification flow.
- Secure password reset flow (short-lived single-use hashed token).

### Key Domain Entities / Models
- `User`: `id` (UUIDv7), `email`, `password_hash`, `status`, `mfa_enabled`, `mfa_secret_encrypted`, `failed_login_attempts`, `locked_until`, `created_at`, `updated_at`.

### Security Events to Emit
- `auth.login.success`
- `auth.login.failure` (reason: `invalid_credentials` | `account_locked` | `mfa_required`)
- `auth.logout`
- `auth.password.changed`
- `auth.mfa.enabled` / `auth.mfa.failed`

---

## Module 2: `Role & Permission` (Access Control / RBAC)

### Responsibilities
- Manage roles (`ROLE_SUPER_ADMIN`, `ROLE_ADMIN`, `ROLE_USER`, custom roles) and granular permissions (`resource:action`, e.g., `users:read`, `users:write`, `roles:manage`, `audit:read`).
- Enforce **deny-by-default** on all protected routes.
- Support both:
  1. **Route/Endpoint-level permission checks** (e.g., `#[IsGranted('users:read')]` or middleware guard).
  2. **Object-level authorization (Policy/Voter)** (e.g., user can only revoke their *own* session unless they have `sessions:revoke_any`).

### Key Domain Entities
- `Role`: `id`, `name` (unique uppercase slug), `description`, `is_system`.
- `Permission`: `id`, `code` (`resource:action`), `description`.
- `UserRole` / `RolePermission` pivot tables.

### Rules
- Permission evaluation must be cached per user/role (e.g., in Redis with cache invalidation when roles/permissions change).
- Privilege escalation guard: A user cannot assign a role or permission they do not possess (unless `ROLE_SUPER_ADMIN`).

---

## Module 3: `Session` (Session & Token Lifecycle)

### Responsibilities
- Create a tracked server-side session on every successful login.
- Store session state in **Redis** (fast lookup/revocation) with optional PostgreSQL persistence for auditability.
- Issue short-lived Access Token (JWT, 5–15 min) bound to `sid` (Session ID) + opaque Refresh Token (7–30 days).
- **Refresh Token Rotation**:
  - Each `/auth/refresh` call issues a new refresh token and invalidates the old one.
  - Reuse of an invalidated refresh token triggers **full session family revocation** and logs a `CRITICAL` security alert.
- Allow users to list active sessions (device, user-agent, masked IP, last active) and revoke one or all sessions.

### Session Record Fields
- `session_id` (UUIDv7)
- `user_id`
- `refresh_token_hash` (SHA-256)
- `ip_address`
- `user_agent`
- `expires_at`
- `revoked_at` (nullable)
- `last_seen_at`

---

## Module 4: `Middleware` (HTTP Security & Observability Pipeline)

### Mandatory Execution Order
1. **Correlation / Request ID**: Read `X-Request-Id` (validate format) or generate UUIDv7; attach to response header and logger context.
2. **Trusted Proxy Resolution**: Resolve real client IP only from configured trusted proxies.
3. **Security Headers**: Apply `HSTS`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `CSP`, `Permissions-Policy`.
4. **CORS**: Strict origin allowlist.
5. **Rate Limiter**: Global IP limit + strict per-route limits (`/auth/login`, `/auth/refresh`, `/auth/password-reset`). Return `429 Too Many Requests` with `Retry-After`.
6. **Authentication**: Extract Bearer JWT (or HttpOnly session cookie), verify signature, `exp`, `iss`, `aud`, and confirm `sid` is **not revoked** in Redis.
7. **Authorization (RBAC / Policy)**: Verify required permissions before controller execution.
8. **Exception Normalizer**: Convert all uncaught exceptions into RFC 9457 `application/problem+json` without leaking internals.

---

## Module 5: `Logs` (Structured Logging & Audit Trail)

### Three Distinct Log Channels
1. **Application Log (`app`)**: Operational diagnostics, performance timings, external service calls.
2. **Security Log (`security`)**: Failed logins, rate limit triggers, token reuse detection, invalid signatures, permission denials (`403`).
3. **Audit Log (`audit`)**: Immutable business/compliance trail of state-changing actions (role changes, user creation, session revocation, sensitive data exports).

### Mandatory JSON Log Schema
```json
{
  "timestamp": "2026-12-13T12:00:00.000Z",
  "level": "INFO",
  "channel": "audit",
  "service": "garudabase-php-symfony",
  "env": "production",
  "trace_id": "01JEXAMP1E9X4Z7W8Q2R3T5Y6U",
  "actor_id": "01JUSER...",
  "session_id": "01JSESS...",
  "ip": "203.0.113.10",
  "event": "role.assigned",
  "target_type": "user",
  "target_id": "01JTARGET...",
  "outcome": "success",
  "context": {}
}
```

### Redaction Rule
A log processor/sanitizer must run on **every** log record to mask sensitive keys (`password`, `token`, `secret`, `authorization`, `cookie`, `otp`, `mfa_secret`) before output.
