# Enterprise & Security-First Stack Recommendations

This guide outlines the recommended languages and frameworks for **GarudaBase** templates, selected specifically for **enterprise maturity, type safety, security ecosystem, and long-term maintainability**.

---

## 1. Backend Recommendations

### Tier 1 — Primary Enterprise Priorities

| Language | Recommended Framework | Why It Excels for Enterprise & Security |
| :--- | :--- | :--- |
| **PHP** *(First Target)* | **Symfony (7.x / 8.x LTS)** | Unmatched enterprise architecture in PHP: built-in **Security Bundle** (Argon2id, Voters, Firewalls), **RateLimiter**, **Monolog**, **Messenger**, strict DI container, and **PHPStan level max**. Superior to Laravel for strict enterprise/DDD boundaries. |
| **Go** | **Chi** or **Echo** (+ `sqlc` / `pgx`) | Compile-time safety, minimal attack surface (tiny static binaries/distroless containers), explicit middleware chaining, high throughput, and battle-tested `golang.org/x/crypto` + OpenTelemetry support. |
| **TypeScript (Node/Bun)** | **NestJS (with Fastify)** | Enforces modular architecture (Guards, Interceptors, Pipes, DI) familiar to enterprise teams, strong `class-validator` / `zod` boundary validation, Helmet/CSRF/Throttler built-in. |
| **Java / Kotlin** | **Spring Boot 3.x + Spring Security 6** | The gold standard for regulated enterprise (banking/gov): OAuth2/OIDC resource server, method-level security (`@PreAuthorize`), Actuator, Micrometer/OTel, and strict CSRF/CORS defaults. |

### Tier 2 — Specialized / High-Assurance

| Language | Recommended Framework | Why It Excels for Enterprise & Security |
| :--- | :--- | :--- |
| **Rust** | **Axum** (+ `tower`, `sqlx`) | Memory safety guarantees at compile time, zero-cost tower middleware layers, compile-time checked SQL (`sqlx`), ideal for security-critical gateways and high-throughput services. |
| **C# / .NET** | **ASP.NET Core 8/9 LTS** | Built-in Identity, Data Protection API, Policy-based Authorization, native Rate Limiting, and first-class OpenTelemetry. |
| **Python** | **FastAPI** (or **Django** for monolith/admin) | **FastAPI**: Pydantic v2 strict validation, async performance, OpenAPI-first. **Django**: Best-in-class built-in security (CSRF, ORM SQLi protection, Auth/Admin) for rapid enterprise portals. |

---

## 2. Frontend Recommendations (Enterprise & Security-First)

For enterprise frontends, security centers on **eliminating token exposure in `localStorage`** (preferring **BFF / HttpOnly cookies**), strict **CSP (Content Security Policy)**, **CSRF protection**, and **TypeScript strict mode**.

| Stack | Recommended Use Case | Enterprise & Security Strengths |
| :--- | :--- | :--- |
| **Next.js (TypeScript, App Router)** | Full-stack / BFF Web Apps | Server Components & Route Handlers act naturally as a **Backend-for-Frontend (BFF)** so JWTs/refresh tokens never touch browser JS (`HttpOnly` cookies). Built-in middleware for auth/CSP headers. |
| **Nuxt 3/4 (TypeScript)** | Vue-based Enterprise Apps | Nitro server engine enables clean BFF proxy patterns, route rules, and SSR security headers out of the box. |
| **Angular (TypeScript)** | Large Enterprise Internal Portals / ERP | Built-in `HttpClient` XSRF/CSRF protection, strict DomSanitizer (XSS protection), Route Guards, and opinionated enterprise structure. |
| **SvelteKit (TypeScript)** | High-performance Web Apps | Server hooks (`hooks.server.ts`) make centralized auth, session validation, and CSP/CSRF enforcement clean and hard to bypass. |

---

## 3. Recommended Build Order

1. **`backend/php-symfony`** — Establish the reference architecture and all 5 core modules.
2. **`backend/go-chi`** — High-performance microservice counterpart using the exact same API contract.
3. **`backend/ts-nestjs`** — TypeScript backend counterpart.
4. **`frontend/ts-nextjs`** — Enterprise BFF frontend consuming any of the above backends via `HttpOnly` sessions.
