# Viral Engine

Evidence-led YouTube content intelligence: demand research, supply analysis, content gaps and SEO recommendations. The platform must distinguish measured metrics from proxies and qualitative web research; it must not invent search volumes or promise virality.

## Foundation status
This repository contains an initial monorepo foundation with a Fastify API, a Next.js dashboard shell, shared evidence types, Tavily web research integration, a YouTube Data API adapter boundary, and local PostgreSQL/Redis services.

## Requirements
- Node.js 22+
- pnpm 9+
- Docker Engine / Docker Desktop

## Local setup
```bash
cp .env.example .env
# Add TAVILY_API_KEY to .env for web research
pnpm install
docker compose -f infra/docker-compose.yml up -d
pnpm dev
```

Web: http://localhost:3000  
API health: http://localhost:4000/health

## Tavily endpoint
`POST http://localhost:4000/v1/research/web`

```json
{
  "niche": "Indian personal finance education",
  "country": "India",
  "language": "Hindi",
  "seedKeywords": ["budgeting", "saving money"]
}
```

The endpoint returns qualitative web findings and explicit caveats. Tavily results are not YouTube search-volume data.

## Environment variables
See `.env.example`. Never commit `.env` or OAuth credentials.

## Roadmap
See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). This is a foundation build, not a production-complete product. Authentication, persistence, OAuth, queue processing, policy review, test coverage and operational hardening remain required.
