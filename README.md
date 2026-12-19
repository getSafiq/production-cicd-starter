# Production Node.js CI + Hardened Distroless Dockerfile (Free Starter)

Two drop-in, linter-validated DevOps files you can copy straight into any Node.js / TypeScript repository:

1. **`.github/workflows/ci-node-trivy.yml`** — GitHub Actions CI with npm caching, lint/typecheck/test/build, **Gitleaks** secret scanning, and **Trivy** vulnerability scanning (validated with `actionlint`).
2. **`docker/node/Dockerfile` + `.dockerignore`** — Multi-stage Node 22 build running on `gcr.io/distroless/nodejs22-debian12:nonroot` with zero shell attack surface and a built-in Node `HEALTHCHECK` (validated with `hadolint`).

## Quick Usage
```bash
mkdir -p .github/workflows
cp .github/workflows/ci-node-trivy.yml /path/to/your-repo/.github/workflows/
cp docker/node/Dockerfile docker/node/.dockerignore /path/to/your-repo/
```

Make sure your app exposes `GET /healthz` returning HTTP `200`.

---

## Want the Complete Multi-Stack Kit?

These 2 files are a free MIT-licensed sample from the **[Production CI/CD & Deploy Kit](https://safiqster07.gumroad.com/l/production-cicd-deploy-kit)** — built for solo developers, startups, and DevOps engineers who don't want to spend a week wiring pipelines from scratch.

The full kit includes:
- **14 GitHub Actions workflows** (9 reusable + 5 callers) for **Node.js, Python, Go, and Next.js/Static**
- **Zero-secrets OIDC deploys** to **AWS ECS Fargate, AWS S3 + CloudFront, Cloudflare Pages, Vercel, and Fly.io**
- **4 hardened multi-stage Dockerfiles** (Node, Python, Go distroless, Next.js standalone) + **Production Docker Compose** (Caddy auto-TLS, Postgres 16, Redis 7, log rotation, resource limits)
- **4 modular Terraform stacks** (AWS ECS OIDC, AWS S3+CloudFront OIDC, Cloudflare Pages + DNS, Hetzner Hardened Docker VPS)
- **4 production ops scripts** (`env-check.sh`, `preflight.sh`, `zero-downtime-deploy.sh`, `backup-postgres.sh`) with `--dry-run`
- **100% automated validation report** (`actionlint`, `hadolint`, `shellcheck`, `terraform fmt`)

**[Get the Production CI/CD & Deploy Kit on Gumroad](https://safiqster07.gumroad.com/l/production-cicd-deploy-kit)**

## License
MIT — free to use in personal and commercial projects.
