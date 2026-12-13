# ADR-0002: Crypto-Agility & Post-Quantum Readiness

- **Status**: Accepted
- **Date**: 2026-12-13

---

## Context

1. **AI-Accelerated Vulnerability Discovery**: Automated vulnerability discovery and exploit generation dramatically reduce the window between CVE disclosure and active exploitation.
2. **Quantum Threat ("Harvest Now, Decrypt Later")**: Large-scale quantum computers threaten classical asymmetric cryptography (RSA, ECDSA/Ed25519) via Shor's algorithm, whereas symmetric 256-bit ciphers and 256-bit cryptographic hashes remain resilient (~128-bit post-quantum security against Grover's algorithm).

---

## Decision

All GarudaBase templates must enforce **Rapid Patching + Crypto-Agility**:

1. **Automated CVE Patching & Gates**:
   - Every stack repository must enable **Dependabot** (`.github/dependabot.yml`), dependency security audits (`composer audit`, `govulncheck`, `npm audit`, `cargo audit`), and **Trivy** scanning in CI.
2. **Symmetric & Hashing Baseline (Already Quantum-Resilient)**:
   - Password hashing: **Argon2id**.
   - Application-level encryption at rest: **256-bit AEAD** (`XChaCha20-Poly1305` via `SecretBox` or `AES-256-GCM`).
   - Opaque token / session hashing: **SHA-256** (with >= 256-bit CSPRNG token entropy).
3. **Asymmetric & Transport Mitigation (Crypto-Agility)**:
   - Keep Access Token JWT TTL short (**5–15 minutes**), omit sensitive PII from JWT claims, and bind every JWT to a revocable server-side session (`sid` in Redis).
   - Enable **Hybrid Post-Quantum TLS (`X25519MLKEM768` / NIST FIPS 203 ML-KEM)** at the reverse proxy / CDN / ingress layer (Cloudflare, Nginx + OpenSSL 3.5+, Caddy/Envoy).
   - Isolate asymmetric signing behind a dedicated adapter/service so templates can upgrade to **NIST FIPS 204 (`ML-DSA`)** once language/JOSE libraries standardize support.
