# Stack Blueprint: Go + Chi (`backend/go-chi`)

This is the **second backend reference implementation** of GarudaBase (`garudabase/backend-go-chi`). It targets **Go 1.24+** with **Chi v5** (`net/http`-native), **`pgx/v5`** (PostgreSQL 16+), and **`go-redis/v9`** (Redis 7+), implementing the exact same API contract and 5 core security modules as `backend-php-symfony`.

---

## 1. Core Dependencies & Tooling

- **HTTP & Middleware**: `github.com/go-chi/chi/v5`, `github.com/go-chi/cors`
- **Database & Cache**: `github.com/jackc/pgx/v5/pgxpool` (PostgreSQL 16+), `github.com/redis/go-redis/v9` (Redis 7+)
- **Security & Cryptography**:
  - `golang.org/x/crypto/argon2` (Argon2id password hashing)
  - `golang.org/x/crypto/chacha20poly1305` (`SecretBox` XChaCha20-Poly1305 for MFA secrets at rest)
  - `github.com/golang-jwt/jwt/v5` (Asymmetric `RS256` JWTs with `sid` session binding)
  - `github.com/pquerna/otp` (TOTP MFA provisioning & verification)
  - `github.com/google/uuid` (UUIDv7 IDs & `trace_id`)
- **Storage**: Local filesystem or S3-compatible object storage (`STORAGE_DRIVER=local|s3`) with strict magic-byte validation
- **Quality & Security Gates**: `go test`, `go vet`, `golangci-lint`, `govulncheck`, Trivy CVE scan, multi-stage static `Dockerfile`

---

## 2. Operational Commands (`cmd/cli`)

- `go run ./cmd/cli migrate` — Applies SQL migrations idempotently
- `go run ./cmd/cli seed-rbac` — Seeds `ROLE_SUPER_ADMIN`, `ROLE_ADMIN`, `ROLE_USER` and granular permissions
- `go run ./cmd/cli create-admin <email> <password>` — Creates or promotes a `ROLE_SUPER_ADMIN`
- `go run ./cmd/cli purge-sessions --days=30` — Purges expired/revoked sessions older than retention period

---

## 3. Directory Structure (`backend/go-chi`)

```text
backend/go-chi/
├── cmd/
│   ├── api/main.go             # API server & graceful shutdown
│   └── cli/main.go             # Operational CLI commands
├── internal/
│   ├── config/                 # Env loader & production secret guard
│   ├── core/
│   │   ├── crypto/             # Argon2id, SecretBox (XChaCha20-Poly1305), RS256 JWT
│   │   ├── http/               # RFC 9457 Problem Details & boundary validation
│   │   ├── i18n/               # en / id localized error messages
│   │   └── storage/            # Local / S3 avatar storage + magic-byte checks
│   ├── health/                 # /health/live & /health/ready
│   ├── module/
│   │   ├── access/             # RBAC Roles, Permissions & guard resolver
│   │   ├── audit/              # Structured JSON logs (app, security, audit) + PiiMasker
│   │   ├── auth/               # Register, Login (+2-step MFA), Refresh, Logout, Me, Admin
│   │   ├── middleware/         # CorrelationID, SecurityHeaders, RateLimiter, Auth, RBAC
│   │   └── session/            # Session store, rotation & reuse revocation
│   └── server/router.go        # Strict Chi middleware pipeline
├── migrations/
│   └── 001_init.sql
├── scripts/smoke-test.sh
├── Dockerfile
├── compose.yaml
└── Makefile
```
