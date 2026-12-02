# Architecture

Current state of the site. Decisions behind it live in `docs/decisions/ADR.md`.

## Overview
A single-page static site. Astro renders everything at build time; no JavaScript ships to the browser and there is no backend.

```text
src/ (Astro + Tailwind) --bun run build--> dist/ (HTML, CSS, images)
     --GitHub Actions--> S3 bucket --> CloudFront --> visitor
```

## Stack
| Layer | Choice |
| --- | --- |
| Framework | Astro 7, static output |
| Styling | Tailwind CSS 4 via `@tailwindcss/vite` |
| Types | TypeScript 6, checked by `astro check` during build |
| Package manager | Bun, locally and in CI |
| Hosting | AWS S3 + CloudFront |

## Source layout
| Path | Role |
| --- | --- |
| `src/pages/index.astro` | The only route. Composes the sections and holds the summary text |
| `src/layouts/Layout.astro` | HTML shell, header, footer, global CSS import |
| `src/components/` | Section and UI components (Experience, Education, Header, Footer, pills) |
| `src/icons/` | SVG icons as Astro components |
| `src/constants.js` | Education and volunteering data, plus tag styles |
| `src/styles/global.css` | Tailwind entry point and `@theme` tokens |
| `public/` | Static files served from the site root |

Content is split today: experience entries live in `Experience.astro`, education and volunteering in `constants.js`, and the summary in `index.astro`.

Images imported in components go through `astro:assets` and are emitted as optimised WebP in `dist/_astro/`.

## Build and deploy
- `bun run build` runs `astro check` and then `astro build` into `dist/`.
- `.github/workflows/build-and-deploy.yml` builds every PR to `main` without deploying. On push to `main` it also loads the AWS keys, runs `aws s3 sync --delete` into the bucket, and invalidates CloudFront. Install uses `bun install --frozen-lockfile`; actions are pinned to commit SHAs.
- `policy.json` is the S3 bucket policy (public read).
- Known gaps in the pipeline are tracked in #11 and listed in `SECURITY.md`.

## Planned changes
- React islands for interactive parts, depending on the design system choice (#21, #12).
- An agentic panel would need a backend, which the static host does not have (#13, #16).
- CI quality gates for Lighthouse and accessibility (#18).
