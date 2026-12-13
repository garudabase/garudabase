# ADR-0001: Multi-Repo Per Stack with Umbrella Governance Repository

- **Status**: Accepted
- **Date**: 2026-12-13
- **Organization**: `https://github.com/orgs/garudabase`

---

## Context

GarudaBase aims to provide enterprise-grade, security-first starter templates across many backend and frontend languages (PHP/Symfony, Go, TypeScript, Java, Rust, Next.js, etc.).

Putting all language implementations directly in a single monorepo creates friction for end users who want to click **"Use this template"** on GitHub or `git clone` a single stack (e.g., only PHP Symfony) without downloading unrelated Node/Go/Rust/Java toolchains and CI configs. Conversely, having completely disconnected repositories risks diverging security standards, API contracts, and AI agent instructions.

---

## Decision

Adopt a **Multi-Repo + Umbrella Repository** model under the `garudabase` GitHub organization:

1. **Umbrella Repository (`garudabase/garudabase`)**:
   - Owns the canonical specifications (`AGENTS.md`, `ARCHITECTURE.md`, `SECURITY_STANDARDS.md`, `MODULES_SPEC.md`, `STACK_RECOMMENDATIONS.md`, and `docs/stacks/*.md`).
   - Optionally aggregates child repositories via **Git Submodules** under `backend/<stack>` and `frontend/<stack>` for unified workspace management and cross-repo auditing.
2. **Per-Stack Repositories (`garudabase/backend-<stack>`, `garudabase/frontend-<stack>`)**:
   - Each stack lives in its own standalone GitHub Template repository (starting with `garudabase/backend-php-symfony`).
   - Each child repo includes a local `AGENTS.md` (with stack-specific commands and a reference to `garudabase/garudabase` standards), its own `compose.yaml`, CI workflow, and automated tests.

---

## Consequences

- **Pros**:
  - Clean GitHub "Use this template" experience per language/framework.
  - Independent release cycles, CI/CD pipelines, and Dependabot/security advisories per stack.
  - Single source of truth for security & API contracts in `garudabase/garudabase`.
- **Cons / Mitigations**:
  - Cross-repo spec updates require syncing child `AGENTS.md` / contract tests; mitigated by keeping `garudabase/garudabase` as the canonical reference and using Git Submodules when working across multiple stacks locally.
