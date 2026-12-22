# Viral Engine architecture (foundation)

## Product boundary
A multi-creator, multi-niche YouTube content intelligence platform. Public research and private creator analytics are separate data classes and must never be mixed across workspaces.

## Modules
1. Demand Research: first-party YouTube Studio Trends import (user-assisted), licensed/authorized demand signals, Google Trends (Google Search interest only), Google Ads Keyword Planner (Google Search volume only).
2. Supply Intelligence: YouTube Data API public video/channel discovery and metadata, with quota-aware caching and policy review.
3. Web Intelligence: Tavily Search/Extract for qualitative web evidence. Never label it YouTube search volume.
4. Gap Detection: demand-versus-supply only when compatible, time-bounded evidence exists; otherwise show an evidence gap.
5. Opportunity Engine: explainable score with separate confidence; no guaranteed view/viral forecasts.
6. SEO Studio: keyword clusters, titles, descriptions, hashtags and tags grounded in collected evidence.
7. Learning: authorized channel analytics, time-based backtests, calibration and outcome tracking.

## Proposed production stack
- Web: Next.js + TypeScript.
- API: Fastify + TypeScript.
- Data: PostgreSQL+ Redis/BullMQ for background jobs.
- Deployment: Docker Compose for local development, hardened Docker deployment on user-controlled VPS.

## Data rules
Every evidence record must include source, collected_at, geography/language when known, period when relevant, evidence kind, and limitations. Distinguish direct metrics, proxies, qualitative signals and editorial judgments. Do not fabricate missing values.

## Security / tenancy
- Google OAuth tokens encrypted at rest; never commit credentials.
- Workspace-scoped authorization on every private analytics query.
- Separate public research cache from private creator analytics.
- Rate-limit provider calls; apply retention and deletion controls.
- Audit OAuth connection, disconnect, refresh and data export actions.

## API compliance gates
- YouTube Data API search results are not monthly search volume.
- YouTube Analytics is only for channels the user authorizes.
- YouTube Studio Trends does not have a generally available public API for all Studio research features; support user-assisted import until access is verified.
- Google Trends and Google Ads keyword metrics describe Google Search, not YouTube search.
- Review YouTube API Services policies before storing, aggregating or deriving competitor metrics.

## Current foundation endpoints
- `GET /health`
- `POST /v1/research/web` — Tavily qualitative web research. Requires `TAVILY_API_KEY`.

## Not implemented yet
Authentication, OAuth callback/token vault, database persistence/migrations, queue workers, YouTube API routes, Google Ads/Trends connectors, scoring and validation pipelines, SEO generation, billing, production deployment and automated integration tests.
