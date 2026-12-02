# Security

## Reporting a vulnerability
Report it privately through GitHub: **Security → Report a vulnerability** on this repository.
Do not open a public issue for security problems.

## Scope
This is a static site with no backend, no user accounts and no forms. The parts that matter are:
- the deploy pipeline (`.github/workflows/build-and-deploy.yml`) and its AWS credentials;
- the S3 bucket and its policy (`policy.json`);
- third-party dependencies pulled in at build time.

## Rules for contributors and agents
- Never commit secrets, AWS keys, `.env` files or credentials. Deploy credentials live only in GitHub Actions secrets.
- Pin dependencies to exact versions (`bun add --exact`).
- Changes to the workflow or the bucket policy need an issue and a reviewed PR.

## Known gaps
Tracked in #11:
- The deploy uses long-lived AWS access keys instead of a GitHub OIDC role.
- `aws-actions/configure-aws-credentials` is on v1, which is deprecated.
- The workflow also deploys from the `feat/github-actions` branch, not only from `main`.
- CI runs `npm install` without a lockfile, so transitive dependencies are not pinned in the deploy build.
- The bucket policy allows public `s3:GetObject`. CloudFront Origin Access Control would keep the bucket private.
