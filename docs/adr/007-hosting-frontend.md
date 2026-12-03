# ADR-007: Hosting & Frontend Delivery — Vercel + Railway + Cloudflare

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Three deployables need hosting:
1. **Dashboard (Next.js)** — Authenticated, SSR/ISR, complex UI, preview deploys per PR
2. **Backend (FastAPI + LiteLLM)** — Long-running, streaming SSE, background workers, WebSocket for agent inbox
3. **Widget (Vanilla JS/TS)** — Public, <20KB gzipped, global edge delivery, A/B config, zero runtime

Budget: $0 upfront, free tiers only. Team: 2, no DevOps.

## Options Considered

### Frontend (Next.js)

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Vercel** (Chosen) | Native Next.js, edge functions, preview deploys, 100 GB free bandwidth | Zero-config; best Next.js support; preview URLs auto; edge middleware; analytics | Vendor lock-in; Pro $20/mo after limits |
| **Netlify** | Similar to Vercel | Good free tier | Edge functions limited on free; Next.js optimization worse |
| **Railway** | Same as backend | Single platform | No edge; no preview deploys; cold starts |
| **Cloudflare Pages** | Edge delivery, Workers integration | Free generous; Workers | Next.js support less mature; no ISR |

### Backend (FastAPI)

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Railway** (Chosen) | Docker, native Postgres/Redis add-ons, GitHub deploy, no cold starts | $5 credit/mo; keeps service warm; simple; good DX | Limited free compute; no edge |
| **Render** | Similar to Railway | Free tier | Spins down free services (cold starts); slower deploys |
| **Fly.io** | Global, Docker, generous free | Edge locations | More complex; CLI-heavy |
| **Vercel Edge Functions** | Same as frontend | Unified platform | 10s timeout; no background workers; limited Python |

### Widget (Static JS + Edge Config)

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Cloudflare Workers + R2** (Chosen) | Edge delivery, Workers for config/A/B, R2 for assets, free tier generous | Global <50ms; A/B testing via Workers; zero egress; custom headers | Workers script size limit (1MB); KV for config |
| **Vercel Edge** | Same as frontend | Unified | Limited free edge functions; no R2 equivalent |
| **Netlify Edge** | Similar | Good free tier | Less mature Workers API |
| **Self-hosted CDN (nginx + Cloudflare)** | Full control | Cheap at scale | Operational burden; no A/B config |

## Decision

| Component | Platform | Why |
|-----------|----------|-----|
| **Dashboard** | Vercel (Production: `app.brainly.ai`, Preview: `pr-<num>.brainly.ai`) | Native Next.js, preview deploys, edge middleware for auth, 100 GB free bandwidth |
| **Backend API + Workers + LiteLLM** | Railway (Production: `api.brainly.ai`, Preview: `pr-<num>.api.brainly.ai`) | Keeps services warm (no cold starts), native Docker, $5 credit/mo, simple GitHub deploy |
| **Widget JS + Config API** | Cloudflare Workers + R2 (CDN: `widget.brainly.ai`) | Edge delivery globally, Workers for dynamic config/A/B, R2 for assets, zero egress fees |

### Deployment Pipeline

```
GitHub Push (main or PR)
    │
    ├─▶ Vercel: Detects `apps/frontend` → Build Next.js → Deploy (Preview/Production)
    │
    ├─▶ Railway: Detects `apps/backend` → Docker build → Deploy (Preview/Production)
    │    └─▶ Runs `scripts/migrate.py` (alembic) on deploy
    │    └─▶ Starts `web` (uvicorn) + `worker` (BullMQ) processes
    │
    └─▶ Cloudflare: Detects `apps/widget` → Vite build → Wrangler deploy → Workers + R2
```

### Secrets Management

- **No secrets in repo** — `.env.example` documents required vars
- **Vercel:** Project Settings → Environment Variables (per environment: Production/Preview/Development)
- **Railway:** Service → Variables → Raw Editor (per environment)
- **Cloudflare:** Wrangler secrets (`wrangler secret put`) or Dashboard → Workers → Variables

### Custom Domains

| Domain | Target | DNS |
|--------|--------|-----|
| `app.brainly.ai` | Vercel (Dashboard) | CNAME → `cname.vercel-dns.com` |
| `api.brainly.ai` | Railway (Backend) | CNAME → `<project>.up.railway.app` |
| `widget.brainly.ai` | Cloudflare Workers | CNAME → `<worker>.<subdomain>.workers.dev` |
| `brainly.ai` | Vercel (Marketing) | A → Vercel IPs |

### Preview Deployments

- **Every PR** gets: `pr-<num>.brainly.ai` (Dashboard), `pr-<num>.api.brainly.ai` (Backend), unique Neon branch `preview-<num>`
- **Neon branching:** CI creates branch on PR open, runs migrations, seeds test data, destroys on PR close
- **Widget preview:** Cloudflare Workers preview URLs (unique per deploy)

## Consequences

### Positive
- **Best-in-class for each:** Vercel for Next.js, Railway for long-running Python, Cloudflare for edge JS
- **Free tiers cover MVP:** All three free tiers sufficient for 100 paying workspaces
- **Independent scaling:** Dashboard traffic spikes don't affect API; widget served from edge globally
- **Preview parity:** Every PR gets full stack preview with isolated DB

### Negative
- **Three platforms:** Three dashboards, three CLI tools, three billing accounts
- **Cross-platform secrets:** Must sync env vars across Vercel/Railway/Cloudflare
- **Debugging distributed:** Request flows across platforms (mitigated: request IDs propagated via headers)

## Revisit When

- Team grows → consolidate to single platform (Railway or Fly.io) for operational simplicity
- Widget needs self-hosted option → package as standalone JS + config JSON
- Backend needs GPU (local LLM) → Fly.io or Railway GPU instances
- Cost optimization at scale → negotiate enterprise or move to AWS/GCP

## References

- TECH_DESIGN.md §1 (Stack), §7.1 (Folder Structure), §10.2 (Deployment Targets)
- PRD §11.1 (Constraints: Vercel, Neon, Railway, Cloudflare accounts)
- Vercel Docs: https://vercel.com/docs
- Railway Docs: https://docs.railway.app/
- Cloudflare Workers Docs: https://developers.cloudflare.com/workers/