# AGENTS.md

Instructions for coding agents working in this repo. Humans: see `README.md`.

## Project
Personal portfolio, being redesigned into an AI-native consulting portfolio.
Static Astro site, deployed to S3 + CloudFront. See `docs/architecture.md`.

GitHub issues are the plan: epic #3 (redesign) and epic #4 (AI-native portfolio).
Check the issue before starting work and link it in the PR.

## Commands
```sh
nvm use              # Node from .nvmrc
bun install
bun run dev          # http://localhost:4321
bun run build        # astro check + static build; must pass with 0 errors
bun run preview      # serve dist/
```

## Conventions
- Use `bun run <script>`, not `npm run`.
- Pin exact dependency versions: `bun add --exact`. No `^` or `~`.
- Tailwind 4 via `@tailwindcss/vite`. Theme tokens go in `@theme` in `src/styles/global.css`; there is no `tailwind.config`.
- Files served from the site root go in `public/` and are referenced as `/file.png`, never `../../public/file.png`.
- Issues, PRs, commits and code are in English.
- Every PR states its breaking-change answer, even when it is "none".

## Content rules
- Never invent experience, achievements, clients or metrics. Content changes come from the owner.
- Do not add personal data (email, phone, addresses) beyond what the site already shows.

## Verifying a change
1. `bun run build` passes.
2. For UI changes, compare against the current production look at 1440px and 390px, in light and dark color schemes.
3. Check that no request returns 404 in the built site (`bun run preview`).

## Boundaries
- Do not edit `.github/workflows/` or `policy.json` without an issue that asks for it. They control the production deploy.
- Never commit secrets, AWS keys or `.env` files. See `SECURITY.md`.
- Record architecture decisions in `docs/decisions/ADR.md`.
