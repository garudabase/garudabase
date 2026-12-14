# Stack Blueprint: TypeScript + Astro SSR + Vue 3 (`frontend/ts-astro-vue`)

This is the **first reference frontend implementation** of GarudaBase (`garudabase/frontend-ts-astro-vue`). It uses **Astro SSR** (`@astrojs/node`) + **Vue 3 Islands** + **Tailwind CSS v4** + `shadcn-vue` primitives, implementing a strict **Backend-for-Frontend (BFF)** session pattern so JWTs are never exposed to browser JavaScript.

---

## 1. Core Dependencies & Tooling

- **Runtime & Framework**: Node 24+, Astro 7 (`output: "server"` via `@astrojs/node`), Vue 3 (`@astrojs/vue`), TypeScript (`strict: true`, `@/` alias)
- **Styling & UI Components**:
  - Tailwind CSS v4 (`@tailwindcss/vite`)
  - `reka-ui` + `@lucide/vue` + `class-variance-authority` + `clsx` + `tailwind-merge` (`src/components/ui/*`)
  - GarudaBase **Merah-Gold-Putih** brand palette (`src/styles/global.css`), Logo 7 SVG, and multi-size `favicon.ico` / `favicon.svg`
  - Dark & Light theme switching persisted in `localStorage`
- **Security & BFF Pattern**:
  - `HttpOnly`, `SameSite=Lax` cookies (`gb_access_token`, `gb_refresh_token`) managed exclusively by Astro server endpoints (`src/lib/bff.ts`)
  - Transparent server-side access-token refresh & retry (`authenticatedProxy`)
  - Security response headers & correlation ID propagation (`src/middleware.ts`)
  - Permission-aware navigation & SSR route guards (`src/lib/rbac.ts`, `src/layouts/AppShell.astro`)
  - Two-step login with TOTP MFA prompt (`LoginForm.vue`, `MfaSetupCard.vue`, `qrcode`)
  - i18n (`en` / `id`) via `gb_locale` cookie and `Accept-Language` forwarding (`src/lib/i18n.ts`)
- **Quality, Testing & Container**:
  - `astro check`, `vitest`, `@playwright/test`, `Dockerfile` + `/api/health`, GitHub Actions CI + Trivy CVE scan

---

## 2. Directory Structure (`frontend/ts-astro-vue`)

```text
frontend/ts-astro-vue/
├── src/
│   ├── components/
│   │   ├── ui/                   # Reusable shadcn-vue primitives (Alert, Badge, Button, Card, Dialog, Input, Skeleton)
│   │   ├── LoginForm.vue         # Sign-in / Register + 2-step MFA challenge
│   │   ├── PasswordResetForm.vue # Request & confirm password reset
│   │   ├── VerifyEmailForm.vue   # Email verification form
│   │   ├── ProfileSettingsCard.vue # Full name update, password change, Local/S3 avatar upload
│   │   ├── MfaSetupCard.vue      # TOTP QR provisioning + 6-digit verification
│   │   ├── SessionManager.vue    # Active sessions list + single/all revocation
│   │   ├── AccountDangerZone.vue # GDPR / UU PDP account anonymization confirmation
│   │   ├── AdminUsersTable.vue   # User list + Admin Reset MFA & Force Password Reset
│   │   ├── RolesManager.vue      # RBAC role & permission viewer/creator
│   │   └── AuditLogsTable.vue    # Paginated security/audit trail viewer
│   ├── layouts/
│   │   ├── BaseLayout.astro      # HTML shell, dark/light script, typography & styles
│   │   └── AppShell.astro        # Permission-aware sidebar, header, locale/theme toggles
│   ├── lib/
│   │   ├── bff.ts                # HttpOnly cookies, backendFetch, refreshSessionIfNeeded, authenticatedProxy
│   │   ├── rbac.ts               # hasPermission() + role/permission types
│   │   ├── i18n.ts               # en / id dictionary & cookie resolver
│   │   └── utils.ts              # cn() Tailwind class merger
│   ├── middleware.ts             # CSP/Security headers, X-Request-Id, locale extraction
│   └── pages/
│       ├── api/                  # Astro server BFF proxy endpoints (auth, sessions, roles, admin, audit-logs, health)
│       ├── app/                  # Protected SSR workspace (/app, /app/users, /app/roles, /app/audit-logs)
│       ├── index.astro           # Landing / redirect
│       ├── login.astro           # Public Sign-In & Register page
│       ├── forgot-password.astro # Password reset request & confirmation page
│       └── verify-email.astro    # Email verification page
├── tests/
│   ├── i18n.test.ts              # Localization dictionary tests
│   ├── rbac.test.ts              # Permission & super-admin checks
│   ├── bff.test.ts               # Cookie & token-refresh BFF proxy unit tests
│   └── e2e/                      # Playwright end-to-end UI flow specs
├── playwright.config.ts
├── Dockerfile
└── package.json
```

---

## 3. Security Architecture Notes

1. **Zero Tokens in Browser Storage**:
   - Client-side Vue components call only same-origin `/api/*` BFF endpoints. `localStorage` never stores JWT access or refresh tokens (only non-sensitive UI theme preference).
2. **SSR RBAC & Sidebar Enforcement**:
   - Protected pages under `src/pages/app/` resolve the authenticated user server-side (`getCurrentUser` -> `/api/v1/auth/me`), hide unauthorized menu items in `AppShell.astro`, and redirect unauthorized users before rendering protected markup.
3. **Multipart Avatar Proxy (`src/pages/api/auth/avatar.ts`)**:
   - Preserves `FormData` upload streams to backend `/api/v1/auth/me/avatar` and streams image responses back under strict same-origin authentication without leaking Bearer tokens.
4. **Testing**:
   - Unit & BFF tests: `npm test` (Vitest)
   - Static checks & build: `npm run check && npm run build`
   - End-to-End UI tests: `npm run test:e2e` (Playwright)
