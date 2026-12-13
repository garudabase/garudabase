# Architecture & Polyglot Standards

GarudaBase ([github.com/garudabase](https://github.com/garudabase)) uses a **Multi-Repo + Umbrella Repository** architecture:

- **Dedicated Per-Stack Repositories** (e.g., `garudabase/backend-php-symfony`, `garudabase/backend-go-chi`, `garudabase/frontend-ts-nextjs`): Each template is an independent GitHub Template repository with its own CI/CD, Docker Compose, and dependencies.
- **Umbrella Repository (`garudabase/garudabase`)**: Centralizes cross-stack specifications, security standards, ADRs, and AI agent rules (`AGENTS.md`), and can optionally aggregate child repositories via **Git Submodules** under `backend/` and `frontend/`.

Every template adheres to the same API contracts and security guarantees.

---

## 1. Umbrella & Child Repository Layout

```text
garudabase/                           # Umbrella repo (github.com/garudabase/garudabase)
├── backend/                          # Optional Git Submodules pointing to child repos
│   ├── php-symfony/                  # -> github.com/garudabase/backend-php-symfony
│   ├── go-chi/                       # -> github.com/garudabase/backend-go-chi
│   ├── ts-nestjs/                    # -> github.com/garudabase/backend-ts-nestjs
│   ├── java-spring/                  # -> github.com/garudabase/backend-java-spring
│   ├── rust-axum/                    # -> github.com/garudabase/backend-rust-axum
│   └── python-fastapi/               # -> github.com/garudabase/backend-python-fastapi
├── frontend/
│   ├── ts-nextjs/                    # -> github.com/garudabase/frontend-ts-nextjs
│   ├── ts-nuxt/                      # -> github.com/garudabase/frontend-ts-nuxt
│   └── ts-angular/                   # -> github.com/garudabase/frontend-ts-angular
└── docs/
    ├── adr/                          # Architecture Decision Records
    └── stacks/                       # Per-stack implementation guides
```

---

## 2. Internal Module Architecture (Backend)

Each backend template follows **Modular Clean / Hexagonal Architecture** (pragmatic, not over-engineered):

```text
src/
├── Core/                     # Shared kernel (Exceptions, ValueObjects, Clock, CorrelationId)
├── Module/
│   ├── Auth/                 # Login, Register, MFA, Password Reset
│   ├── AccessControl/        # Roles, Permissions, Voters/Policies
│   ├── Session/              # Session store, Refresh token rotation, Device tracking
│   ├── Middleware/           # HTTP pipeline (Security headers, CORS, RateLimit, Trace)
│   └── AuditLog/             # Structured application, security, and audit logging
└── Health/                   # Liveness (/health/live) & Readiness (/health/ready)
```

---

## 3. Standard API Contracts

All backend templates expose consistent endpoints and response structures so any GarudaBase frontend template can connect to any GarudaBase backend template seamlessly.

### 3.1. Base URL & Versioning
- Prefix: `/api/v1`
- Health endpoints (unversioned): `/health/live`, `/health/ready`

### 3.2. Standard Core Endpoints

| Module | Method & Path | Description |
| :--- | :--- | :--- |
| **Auth** | `POST /api/v1/auth/login` | Authenticate user, issue access + refresh token (or HttpOnly cookie) |
| **Auth** | `POST /api/v1/auth/register` | Register account (if self-registration is enabled) |
| **Auth** | `POST /api/v1/auth/logout` | Revoke current session & refresh token |
| **Auth** | `POST /api/v1/auth/refresh` | Rotate refresh token & issue new access token |
| **Auth** | `GET /api/v1/auth/me` | Return authenticated user profile, roles, and effective permissions |
| **Auth** | `PATCH /api/v1/auth/me` | Update user profile (`fullName`) |
| **Auth** | `POST /api/v1/auth/me/avatar` | Upload profile avatar (JPEG/PNG/WebP, max 2MB, Local or S3) |
| **Auth** | `GET /api/v1/auth/me/avatar` | Stream authenticated user avatar |
| **Auth** | `POST /api/v1/auth/change-password` | Change password (verifies current password) |
| **Auth** | `DELETE /api/v1/auth/me` | Anonymize and deactivate user account (ISO 27701 / UU PDP) |
| **Admin** | `GET /api/v1/admin/users` | List users (requires `users:read`) |
| **Admin** | `POST /api/v1/admin/users/{id}/reset-mfa` | Disable MFA & revoke sessions (requires `users:write`) |
| **Admin** | `POST /api/v1/admin/users/{id}/force-password-reset` | Randomize password & email reset token (requires `users:write`) |
| **Auth** | `POST /api/v1/auth/verify-email` | Verify email using hashed token |
| **Auth** | `POST /api/v1/auth/password-reset/request` | Request password reset email (`202 Accepted`) |
| **Auth** | `POST /api/v1/auth/password-reset/confirm` | Reset password & revoke all active sessions |
| **Auth** | `POST /api/v1/auth/mfa/verify` | Verify TOTP/MFA challenge |
| **Session** | `GET /api/v1/sessions` | List active sessions for current user |
| **Session** | `DELETE /api/v1/sessions/{id}` | Revoke a specific session |
| **Session** | `DELETE /api/v1/sessions` | Revoke all sessions (logout everywhere) |
| **RBAC** | `GET /api/v1/roles` | List roles & permissions (requires `roles:read`) |
| **RBAC** | `POST /api/v1/roles` | Create role (requires `roles:write`) |
| **Audit** | `GET /api/v1/audit-logs` | Query audit logs (requires `audit:read`) |

### 3.3. Standard Error Format (RFC 9457 Problem Details)

All errors **must** return `Content-Type: application/problem+json`:

```json
{
  "type": "https://garudabase.dev/errors/unauthorized",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Invalid or expired access token.",
  "instance": "/api/v1/auth/me",
  "trace_id": "01JEXAMP1E9X4Z7W8Q2R3T5Y6U",
  "errors": []
}
```

- Validation errors (`422 Unprocessable Entity`) include field-level details in `errors`:
  ```json
  "errors": [
    { "field": "email", "code": "invalid_format", "message": "Must be a valid email address." }
  ]
  ```

---

## 4. Infrastructure Baseline

Every template should include a local `compose.yaml` with:
- **PostgreSQL 16+** (primary relational store)
- **Redis 7+ / Valkey** (session store, rate limiter, cache, token revocation list)
- **OpenTelemetry Collector / Mailpit** (optional dev profiles)
