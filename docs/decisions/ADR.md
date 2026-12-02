# Architecture Decision Records

One entry per decision, newest first. Superseded entries stay, marked with the ADR that replaced them.
Statuses: Proposed, Accepted, Superseded.

---

## ADR-003: Upgrade to Astro 7, Tailwind 4 and TypeScript 6
- **Date:** 2026-12-01
- **Status:** Accepted (#20, PR #23)
- **Context:** The site was on Astro 4.10 and Tailwind 3 with `^` ranges. `@astrojs/tailwind` is deprecated for Tailwind 4.
- **Decision:** Astro 7.4.14, Tailwind 4.3.5 through `@tailwindcss/vite`, and TypeScript 6.0.3, because `@astrojs/check` 0.9.12 does not support TS 7. Exact versions, Node 24.22.3 in `.nvmrc`.
- **Consequences:** Node >= 22.23.4 is required. Theme tokens move to `@theme` in CSS. Move to TS 7 once `@astrojs/check` supports it.

## ADR-002: Static hosting on S3 + CloudFront
- **Date:** 2024-06 (recorded retroactively)
- **Status:** Accepted
- **Context:** The portfolio is static content with no server-side logic.
- **Decision:** Build to static files and serve them from an S3 bucket behind CloudFront, deployed by GitHub Actions on push to `main`.
- **Consequences:** No backend. Any server feature, such as an agentic chat (#13), needs a separate decision.

## ADR-001: Astro as the site framework
- **Date:** 2024-06 (recorded retroactively)
- **Status:** Accepted
- **Context:** A content-first personal site that should ship as little JavaScript as possible.
- **Decision:** Astro with static output.
- **Consequences:** Interactive parts would need framework islands (React for both design system candidates in #21).

---

## Open
- Design system: shadcn/ui vs Astryx (#21).
- Backend for an agentic panel (#13), depending on whether the on-site chat is worth it (#16).
