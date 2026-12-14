<p align="left">
  <img src="./docs/assets/logo.svg" alt="GarudaBase" width="56" />
</p>

# GarudaBase

**GarudaBase** ([github.com/garudabase](https://github.com/garudabase)) is an enterprise-grade, security-first polyglot template ecosystem for **Backend** and **Frontend** applications.

Every template in GarudaBase lives in its **own dedicated GitHub repository** (so teams can clone or use it directly as a GitHub Template), while **this umbrella repository (`garudabase/garudabase`)** serves as the central source of truth for architecture, security standards, core module specifications, and AI agent guardrails.

Every backend template implements the same **5 core foundational modules** consistently across languages:

1. **Auth** — Secure authentication, password hashing (Argon2id), MFA-ready, brute-force protection.
2. **Role & Permission** — Granular RBAC/PBAC with deny-by-default authorization policies/voters.
3. **Session** — Secure session & token lifecycle (Redis-backed state, refresh token rotation, device/IP metadata, instant revocation).
4. **Middleware** — Standardized request/response pipeline (Correlation ID, Security Headers, CORS, Rate Limiting, Auth/RBAC guards).
5. **Logs** — Structured JSON logging (Application, Security, and immutable Audit logs with PII masking).

---

## Umbrella Repository Structure

```text
garudabase/                         # Umbrella repo (github.com/garudabase/garudabase)
├── AGENTS.md                       # Primary AI agent instructions & coding guardrails
├── AGENT.md                        # Pointer to AGENTS.md
├── README.md                       # Ecosystem overview & repository registry
├── docs/
│   ├── ARCHITECTURE.md             # Multi-repo architecture & API contract standards
│   ├── SECURITY_STANDARDS.md       # Enterprise security baseline (OWASP ASVS)
│   ├── MODULES_SPEC.md             # Language-agnostic spec for the 5 core modules
│   ├── STACK_RECOMMENDATIONS.md    # Recommended enterprise frameworks (Backend & Frontend)
│   ├── adr/                        # Architecture Decision Records
│   └── stacks/
│       ├── php-symfony.md          # First backend target: PHP + Symfony blueprint
│       ├── go-chi.md               # Second backend target: Go + Chi blueprint
│       ├── ts-astro-vue.md         # First frontend target: Astro SSR + Vue 3 blueprint
│       └── garuda-ui.md            # Design system & Vue 3 UI kit blueprint
├── backend/                        # Optional Git Submodules for backend stack repos
│   ├── php-symfony/                # -> github.com/garudabase/backend-php-symfony
│   └── go-chi/                     # -> github.com/garudabase/backend-go-chi
└── frontend/                       # Optional Git Submodules for frontend stack repos
    └── ts-astro-vue/               # -> github.com/garudabase/frontend-ts-astro-vue
└── packages/                       # Shared ecosystem packages
    └── garuda-ui/                  # -> github.com/garudabase/garuda-ui
└── examples/                       # Reference sample applications
    ├── helpdesk/                   # -> github.com/garudabase/sample-helpdesk
    └── approval/                   # -> github.com/garudabase/sample-approval
```

---

## Repository Registry & Roadmap

| Type | Repository | Stack | Status |
| :--- | :--- | :--- | :--- |
| **Umbrella** | `garudabase/garudabase` | Docs, Specs, AI Guardrails & Submodules | Active |
| **Backend #1** | `garudabase/backend-php-symfony` | **PHP 8.4 + Symfony 8.2** | Active |
| **Backend #2** | `garudabase/backend-go-chi` | **Go 1.24 + Chi v5** | Active |
| **Backend #3** | `garudabase/backend-ts-nestjs` | TypeScript (NestJS + Fastify) | Planned |
| **Frontend #1** | `garudabase/frontend-ts-astro-vue` | **Astro SSR + Vue 3 + TypeScript (BFF)** | Active |
| **Design System** | `garudabase/garuda-ui` | **Garuda UI (`@garudabase/ui`: Tokens + Vue 3 / Reka UI)** | Active |
| **Sample #1** | `garudabase/sample-helpdesk` | **B2B Internal SaaS Helpdesk (Symfony 8.2 + Astro/Vue)** | Active |
| **Sample #2** | `garudabase/sample-approval` | **3-Stage Approval Workflow / Maker–Checker (Symfony 8.2 + Astro/Vue)** | Active |

---

## Documentation Index

- **AI Agent Instructions**: [AGENTS.md](./AGENTS.md)
- **Architecture & Contracts**: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
- **Security Baseline**: [docs/SECURITY_STANDARDS.md](./docs/SECURITY_STANDARDS.md)
- **Core Modules Specification**: [docs/MODULES_SPEC.md](./docs/MODULES_SPEC.md)
- **Framework Recommendations**: [docs/STACK_RECOMMENDATIONS.md](./docs/STACK_RECOMMENDATIONS.md)
- **PHP Symfony Blueprint**: [docs/stacks/php-symfony.md](./docs/stacks/php-symfony.md)
- **Go + Chi Blueprint**: [docs/stacks/go-chi.md](./docs/stacks/go-chi.md)
- **Astro + Vue Blueprint**: [docs/stacks/ts-astro-vue.md](./docs/stacks/ts-astro-vue.md)
- **Garuda UI Blueprint**: [docs/stacks/garuda-ui.md](./docs/stacks/garuda-ui.md)
