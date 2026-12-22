# GitHub insertion plan — Viral Engine

Target: `elite-coder01/Viral-Engine-`
Current verified branch: `main`
Current verified contents: only `README.md` (15 bytes)

## Safety strategy
1. Do not write directly to `main`.
2. Create `feature/foundation-v0.1` from the verified `main` head.
3. Add the foundation files in logical commits: (a) workspace/config/docs, (b) shared types and API, (c) web dashboard and infrastructure.
4. Re-fetch the branch tree and inspect the diff.
5. Run CI checks in GitHub Actions: install, typecheck, build, unit tests, dependency audit.
6. Open a draft pull request to `main`; merge only after review and successful CI.

## Proposed file map
- Root: `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`, `.gitignore`, `.env.example`, `README.md`
- API: `apps/api/**` (Fastify server, health endpoint, Tavily research endpoint, YouTube Data API adapter boundary)
- Web: `apps/web/**` (Next.js dashboard shell)
- Shared types: `packages/core/**`
- Infrastructure: `infra/docker-compose.yml`
- Docs: `docs/ARCHITECTURE.md`, `INSERTION-PLAN.md`

## Commit plan
1. `chore: add pnpm monorepo foundation and project docs`
2. `feat(api): add Fastify API and Tavily web research adapter 
3. `feat(web): add Viral Engine intelligence dashboard shell`
4. `chore: add local PostgreSQL and Redis services`

## Required before production
- Add database schema, migrations and repository layer.
- Implement authentication, workspace membership and encrypted OAuth token storage.
- Implement YouTube Analytics OAuth and user-authorized channel reporting.
- Add provider quota controls, cache, retries, idempotency and background workers.
- Add policy review for YouTube API data retention, aggregation and derived metrics.
- Add automated tests and CI; run security/dependency scans.
- Add deployment secrets, backups, monitoring and restore drills on the VPS.

## Validation note
The source tree is generated, but dependency installation and runtime tests have not been executed in this environment because `pnpm` is unavailable. The current code is a foundation/MVP scaffold, not a production-ready complete platform. Do not represent it as passing CI until CI has actually passed.
