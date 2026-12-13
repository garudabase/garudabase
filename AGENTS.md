# AGENTS.md — AI Coding Agent Instructions for GarudaBase

This file defines the mandatory rules, architecture conventions, and security guardrails for any AI coding assistant working in **GarudaBase**.

---

## 1. Project Mission & Multi-Repo Model

GarudaBase ([github.com/garudabase](https://github.com/garudabase)) provides production-ready, enterprise-grade, security-first starter templates across multiple backend and frontend languages/frameworks.

- **Umbrella Repository (`garudabase/garudabase`)**: Holds shared architecture, security standards, module specs, ADRs, and optional Git submodules under `backend/<stack>` and `frontend/<stack>`.
- **Per-Stack Repositories (`garudabase/backend-<stack>`, `garudabase/frontend-<stack>`)**: Each template lives in its own standalone GitHub Template repository so consumers only clone the stack they need.
- **First Implementation Target:** `garudabase/backend-php-symfony` (mounted under `backend/php-symfony` if using submodules) — PHP 8.3+/8.4+ with Symfony LTS.

---

## 2. Required Reading Before Coding

Before generating or modifying code in any template, read:
1. [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — Directory layout, API contracts, error format.
2. [docs/SECURITY_STANDARDS.md](./docs/SECURITY_STANDARDS.md) — Non-negotiable security controls.
3. [docs/MODULES_SPEC.md](./docs/MODULES_SPEC.md) — Exact requirements for `auth`, `role-permission`, `session`, `middleware`, and `logs`.
4. The stack-specific blueprint in `docs/stacks/<stack>.md` (e.g., [docs/stacks/php-symfony.md](./docs/stacks/php-symfony.md)).

---

## 3. Non-Negotiable Security Rules

1. **Deny by Default**: Every endpoint, route, and resource must require authentication and explicit permission checks unless explicitly marked public (e.g., `/health`, `/auth/login`, `/auth/refresh`).
2. **No Hardcoded Secrets**: Never commit API keys, JWT secrets, database passwords, or private keys. Always use environment variables (`.env.example` with dummy placeholders only).
3. **Strong Cryptography Only**:
   - Password hashing: `Argon2id` (preferred) or `bcrypt` (cost >= 12). Never MD5/SHA1/SHA256 for passwords.
   - Asymmetric JWT signing: `RS256` or `EdDSA` (preferred over HS256 for enterprise key rotation).
4. **Input Validation & Output Encoding**: Validate all inputs at the boundary using strict DTOs/schemas. Never trust client-supplied user IDs, roles, or tenant IDs.
5. **No PII in Logs**: Mask or omit passwords, tokens, authorization headers, cookies, national IDs, and sensitive fields before writing logs.
6. **Fail Securely**: Never expose stack traces, SQL queries, or internal paths in production API responses. Use RFC 9457 Problem Details (`application/problem+json`).

---

## 4. The 5 Core Modules Checklist

Every backend template **must** implement these 5 modules before adding business features:

- [ ] **Auth**: Register/User provisioning, Login, Logout, Password Reset, Email/Account verification, MFA (TOTP) hook, Brute-force lockout.
- [ ] **Role & Permission**: RBAC + granular permission strings (`resource:action`, e.g., `users:read`, `audit:export`), policy/voter enforcement, super-admin safeguard.
- [ ] **Session**: Server-side session/refresh-token store (Redis), refresh token rotation with reuse detection, active session listing, single & global revocation.
- [ ] **Middleware**: Strict pipeline order — Correlation ID -> Security Headers -> CORS -> Rate Limiter -> Auth -> RBAC/Policy -> Controller.
- [ ] **Logs**: Structured JSON logs separated into `app`, `security`, and `audit` channels, all carrying `request_id` / `trace_id` and PII redaction.

---

## 5. Code Quality & Testing Standards

- **Static Analysis**: Must pass strictest level configured for the stack (e.g., PHPStan level `max` / Psalm for PHP, `golangci-lint` for Go, TypeScript `strict: true`).
- **Automated Tests**: Every core module must have:
  - Unit tests for domain/service logic.
  - Integration/Functional tests for auth flows, permission denial (`403`), unauthenticated access (`401`), rate limiting (`429`), and token revocation.
- **Documentation**: Update the stack's `README.md` and `docs/stacks/<stack>.md` whenever environment variables, endpoints, or security behaviors change.

---

## 6. Agent Behavior Guidelines

- Keep changes scoped to the requested stack (`backend/<stack>` or `frontend/<stack>`).
- Do not introduce unapproved third-party dependencies when the framework already provides a battle-tested native component (e.g., use Symfony Security, Symfony RateLimiter, Monolog in Symfony).
- When unsure about an architectural trade-off (e.g., JWT vs Opaque cookie session, multi-tenancy strategy), ask or document the decision clearly in an ADR under `docs/adr/`.
