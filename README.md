# portfolio-astro

Personal portfolio built with Astro 7 and Tailwind CSS 4. Static output, hosted on AWS S3 behind CloudFront.

## Requirements

- Node from `.nvmrc` (`nvm use`). Astro 7 needs Node >= 22.23.4.
- [Bun](https://bun.sh) as package manager and script runner.

## Development

```sh
nvm use
bun install
bun run dev       # http://localhost:4321
```

| Script | What it does |
| --- | --- |
| `bun run dev` | Dev server with hot reload |
| `bun run build` | `astro check` (types) then static build to `dist/` |
| `bun run preview` | Serve `dist/` locally |

Dependencies are pinned to exact versions; add new ones with `bun add --exact`.

## Project structure

```text
src/
├── components/   # Astro components
├── icons/        # SVG icon components
├── layouts/      # Page layout
├── pages/        # Routes (index.astro)
├── styles/       # global.css: Tailwind entry and @theme tokens
└── constants.js  # Education and volunteering data
public/           # Static files served from the site root (/pin.png, /web.png)
```

Tailwind is wired through `@tailwindcss/vite` in `astro.config.mjs`. Theme customisation (for example the `xs` breakpoint) lives in `src/styles/global.css` under `@theme`; there is no `tailwind.config` file.

## Deploy

Build, then sync `dist/` to the S3 bucket and invalidate the CloudFront cache:

```sh
bun run build
aws s3 sync dist s3://<bucket-name>
aws cloudfront create-invalidation --distribution-id <distribution-id> --paths "/*"
```

The bucket policy is in `policy.json`.
