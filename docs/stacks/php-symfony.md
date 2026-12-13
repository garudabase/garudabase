# Stack Blueprint: PHP + Symfony (`backend/php-symfony`)

This is the **first reference implementation** of GarudaBase (`garudabase/backend-php-symfony`). It targets **PHP 8.4+** and **Symfony 8.2** (API-first, stateless JWT + Redis-backed session revocation).

---

## 1. Core Dependencies & Tooling

- **Runtime**: PHP 8.4+, Symfony 8.2 (`symfony/skeleton`), FrankenPHP production target (`compose.prod.yaml`)
- **Database, Cache & Mail**:
  - `doctrine/orm` + `doctrine/doctrine-migrations-bundle` (PostgreSQL 16+)
  - `predis/predis` (Redis 7+ for Sessions, RateLimiter)
  - `symfony/mailer` + Mailpit (dev SMTP on `1025`, Web UI on `8025`)
- **Security, Auth & i18n**:
  - `symfony/security-bundle` (Argon2id, Voters, Firewalls)
  - `lexik/jwt-authentication-bundle` (Asymmetric `RS256` JWTs)
  - `spomky-labs/otphp` + `ext-sodium` (`SecretBox` XChaCha20-Poly1305 encrypted MFA secrets)
  - `symfony/rate-limiter`, `nelmio/cors-bundle`, `symfony/translation` (`en` / `id`)
- **Observability & API Docs**:
  - `symfony/monolog-bundle` (JSON `app`, `security`, `audit` channels + PII redaction)
  - `sentry/sentry-symfony` (optional via `SENTRY_DSN`, with `SentryBeforeSendCallback` PII scrubber)
  - `nelmio/api-doc-bundle` (`/api/doc`, `/api/doc.json` in `dev`/`test`) + `/llms.txt`
  - `league/flysystem-bundle` + `league/flysystem-aws-s3-v3` (`STORAGE_DRIVER=local|s3` via `StorageService`)
- **Quality & Security Gates**:
  - `phpstan/phpstan` (Level `max`), `friendsofphp/php-cs-fixer`, `phpunit/phpunit`, GitHub Actions CI + Trivy CVE scan

---

## 2. Operational Commands

- `php bin/console app:seed-rbac` — Seeds default roles (`ROLE_SUPER_ADMIN`, `ROLE_ADMIN`, `ROLE_USER`) and permissions.
- `php bin/console app:create-admin <email> [--promote]` — Creates a new Super Admin or promotes an existing user.
- `php bin/console app:purge-sessions --days=30` — Purges expired/revoked sessions older than retention period.
- `./scripts/smoke-test.sh` — Runs 33 live `curl` checks across health, OpenAPI, i18n errors, auth, avatar upload, RBAC, MFA setup, and refresh reuse revocation.
- `docs/DEPLOYMENT_CPANEL.md` + `public/.htaccess` — Shared hosting / cPanel / Hostinger Apache guide with `Authorization` header passthrough.

---

## 2. Directory Structure (`backend/php-symfony`)

```text
backend/php-symfony/
├── config/
│   ├── packages/
│   │   ├── security.yaml         # Firewalls, Argon2id, role hierarchy, access_control
│   │   ├── rate_limiter.yaml     # Login, refresh, and global API limiters
│   │   ├── monolog.yaml          # JSON channels: app, security, audit
│   │   └── lexik_jwt_authentication.yaml
│   └── routes/
├── src/
│   ├── Core/
│   │   ├── Http/
│   │   │   ├── ProblemDetailsExceptionListener.php  # RFC 9457 formatter
│   │   │   └── RequestIdContext.php
│   │   └── Security/
│   │       └── PiiMasker.php
│   └── Module/
│       ├── Auth/
│       │   ├── Controller/       # Login, Register, Refresh, Logout, Me, MfaController
│       │   ├── DTO/              # Strict readonly request/response DTOs
│       │   ├── Entity/           # User
│       │   ├── Repository/
│       │   └── Service/          # AuthService, MfaService, LockoutService
│       ├── AccessControl/
│       │   ├── Entity/           # Role, Permission
│       │   ├── Security/
│       │   │   └── PermissionVoter.php  # Evaluates resource:action permissions
│       │   └── Service/          # PermissionResolver (Redis-cached)
│       ├── Session/
│       │   ├── Controller/       # List & Revoke sessions
│       │   ├── Entity/           # UserSession (or Redis-backed DTO + Repository)
│       │   └── Service/          # SessionManager (Rotation + Reuse detection)
│       ├── Middleware/
│       │   └── EventSubscriber/
│       │       ├── CorrelationIdSubscriber.php   # Priority 255
│       │       ├── SecurityHeadersSubscriber.php # Response headers
│       │       ├── RateLimitSubscriber.php       # Enforces rate limits
│       │       └── JwtSessionCheckSubscriber.php # Verifies sid is not revoked in Redis
│       └── AuditLog/
│           ├── Entity/           # AuditLog (optional DB mirror)
│           ├── Monolog/          # PiiRedactionProcessor, TraceIdProcessor
│           └── Service/          # AuditLogger
├── tests/
│   ├── Unit/
│   └── Functional/
│       ├── AuthFlowTest.php
│       ├── RbacAuthorizationTest.php
│       ├── SessionRevocationTest.php
│       └── SecurityHeadersAndRateLimitTest.php
├── compose.yaml
└── Makefile                      # make test, make phpstan, make cs-check
```

---

## 3. Symfony-Specific Security Implementation Notes

1. **Password Hashing (`config/packages/security.yaml`)**:
   ```yaml
   password_hashers:
     Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface:
       algorithm: argon2id
   ```
2. **Deny-by-Default Firewall**:
   - `access_control` sets `{ path: ^/api/v1/auth/(login|register|refresh), roles: PUBLIC_ACCESS }` and `{ path: ^/health/(live|ready), roles: PUBLIC_ACCESS }`.
   - Everything else under `^/api` requires `IS_AUTHENTICATED_FULLY`.
3. **Voter-Based RBAC**:
   - Use `PermissionVoter` so controllers use `#[IsGranted('users:read')]` or `$this->denyAccessUnlessGranted('session:revoke', $session)`.
4. **Stateless JWT + Stateful Revocation**:
   - `JwtSessionCheckSubscriber` listens to `JWTAuthenticatedEvent` (or `KernelEvents::REQUEST` post-auth) and checks Redis key `session:revoked:{sid}` / `session:active:{sid}`. If revoked, reject immediately with `401 Unauthorized`.
5. **Monolog PII Redaction**:
   - Register `PiiRedactionProcessor` globally on `app`, `security`, and `audit` channels.
