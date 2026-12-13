# Stack Blueprint: PHP + Symfony (`backend/php-symfony`)

This is the **first reference implementation** of GarudaBase. It targets **PHP 8.3+ / 8.4+** and **Symfony 7.x LTS** (API-first, stateless/hybrid Redis-backed security).

---

## 1. Core Dependencies & Tooling

- **Runtime**: PHP 8.3+ / 8.4+, Symfony 7.x (`symfony/skeleton` + `webapp` security/orm packs)
- **Database & Cache**:
  - `doctrine/orm` + `doctrine/doctrine-migrations-bundle` (PostgreSQL 16+)
  - `predis/predis` or `ext-redis` (Redis 7+ for Sessions, RateLimiter, Permission Cache)
- **Security & Auth**:
  - `symfony/security-bundle` (Password Hasher `argon2id`, Firewalls, Voters, Access Control)
  - `lexik/jwt-authentication-bundle` (Asymmetric `RS256` / `EdDSA` JWTs)
  - `spomky-labs/otphp` (TOTP MFA support)
  - `symfony/rate-limiter` + `symfony/lock` (Brute-force & endpoint throttling)
- **Logging & Observability**:
  - `symfony/monolog-bundle` (JSON formatter, dedicated `security` & `audit` channels, custom PII redaction processor)
  - `symfony/uid` (UUIDv7 for IDs and `trace_id`)
- **Quality & Security Gates**:
  - `phpstan/phpstan` (Level `max`) + `phpstan/phpstan-symfony` + `phpstan/phpstan-doctrine`
  - `friendsofphp/php-cs-fixer` (PSR-12 / Symfony coding standard)
  - `phpunit/phpunit` (Unit + Functional Security Tests)
  - `roave/security-advisories` (Blocks known vulnerable Composer packages)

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
