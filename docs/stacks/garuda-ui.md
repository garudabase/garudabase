# Stack Blueprint: Garuda UI (`packages/garuda-ui`)

This is the official **Design System & Component Library** of GarudaBase (`garudabase/garuda-ui`, `@garudabase/ui`). It pairs **framework-agnostic CSS/JSON design tokens** (Merah-Gold-Putih / Obsidian) with **15 accessible Vue 3 + Reka UI primitives** and an **SEO-optimized Astro SSG documentation site**.

---

## 1. Brand Identity & Color System (WCAG AA)

- **Logo**: Dev Brackets Winged Core ([docs/assets/logo.svg](../assets/logo.svg)) — Crimson Left Wing (`#DC2626` / `#EF4444`), Garuda Gold Right Wing (`#F59E0B`), and adaptive White/Obsidian Core Diamond (`currentColor`), exported alongside multi-size `favicon.ico` (`16×16`, `32×32`, `48×48`) and `favicon.svg`.
- **Semantic Tokens** (`src/styles/tokens.css` & `src/tokens.json`):
  - **Light Theme**: Background `#FAFAFA`, Card `#FFFFFF`, Foreground `#09090B`, Primary Crimson `#DC2626` (`4.83:1` with `#FFFFFF`), Accent Gold `#D97706`, Border `#E4E4E7`.
  - **Dark Theme**: Background `#09090B`, Card `#111114`, Foreground `#FAFAFA`, Primary Crimson `#DC2626`, Accent Gold `#F59E0B`, Border `#27272A`.
- **Motion & Accessibility**:
  - `scroll-behavior: smooth` guarded by `@media (prefers-reduced-motion: no-preference)`.
  - Keyframe animations (`gb-fade-in`, `gb-pop-in`) for `Dialog` & `Toast`, tactile `active:scale-[0.98]` on `Button`, and `IntersectionObserver` scroll-reveal (`[data-reveal]`) disabled under `prefers-reduced-motion: reduce`.

---

## 2. Included Primitives (15 Components)

| Category | Components |
| :--- | :--- |
| **Primitives** | `Button` (`default`, `gold`, `outline`, `ghost`, `destructive`), `Card`, `Tabs` |
| **Forms** | `Input`, `OtpInput` (6-digit TOTP/MFA), `Select`, `Switch` |
| **Data Display** | `Avatar` (initials fallback + status dot), `Badge` (`default`, `gold`, `success`, `warning`, `secondary`, `destructive`), `Table` |
| **Feedback** | `Alert`, `Toast`, `Skeleton` |
| **Overlay** | `Dialog` (focus-trapped Reka UI modal) |
| **Brand** | `Logo` (`GbLogo` adaptive SVG) |

---

## 3. Astro SSG Documentation Site (`packages/garuda-ui/docs/`)

- `/` — Landing page with interactive `HeroConsolePreview` and Bento feature grid.
- `/components/[slug]` — 15 static SEO component pages with `Preview | Code` switcher and static Props & API tables.
- `/blocks` — 4 copy-paste enterprise blocks (2-Step MFA Login, RBAC User Table, Active Sessions + Toast, Profile & Storage Settings).
- `/showcase` — Full interactive GarudaBase Enterprise Console mockup combining sidebar, KPI cards, Tabs, Switch, Select, Table, Toast, and Dialog.
- `/tokens` — Light & Dark color swatches with click-to-copy hex values.
- `/sitemap.xml` & `/robots.txt` — Generated automatically during `npm run docs:build`.
