# ADR-001: Deployable Shape — Monorepo with Three Independent Deployables

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly needs to deliver three distinct user-facing surfaces:
1. **Dashboard** — Next.js app for workspace owners/agents (authenticated, complex UI)
2. **AI Backend** — FastAPI service for LLM orchestration, actions, knowledge, billing (internal API)
3. **Chat Widget** — Embeddable JavaScript snippet for customer websites (public, <20KB gzipped, edge-delivered)

Each has different scaling characteristics, deployment targets, and tech stacks.

## Options Considered

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **1. Single Deployable (Monolith)** | One Next.js app with API routes + widget served from `/public` | Simple deploy, shared code | Widget bloats dashboard bundle; can't edge-deploy widget; Railway/Vercel conflict |
| **2. Three Separate Repos** | `brainly-frontend`, `brainly-backend`, `brainly-widget` | Total isolation, independent CI/CD | Code sharing hard (types, schemas); 3x CI setup; version sync pain |
| **3. Monorepo with Three Apps** (Chosen) | `apps/frontend`, `apps/backend`, `apps/widget` + shared packages | Shared types/schemas (`packages/shared`); single CI; independent deploys; code reuse | Slightly more complex tooling (pnpm workspaces) |

## Decision

**Use a monorepo (pnpm workspaces) with three independently deployable apps:**

```
brainly/
├── apps/
│   ├── frontend/   → Next.js 14 on Vercel
│   ├── backend/    → FastAPI on Railway
│   └── widget/     → Vite + TS (IIFE) on Cloudflare Workers + R2
├── packages/
│   ├── shared/     # Types, Zod/Pydantic schemas, constants
│   ├── ui/         # Shared React components
│   └── config/     # ESLint, Prettier, TS, Tailwind configs
```

Each app has its own `Dockerfile`, deploy config (`vercel.json`, `railway.toml`, `wrangler.toml`), and CI pipeline. Shared packages are published internally via `pnpm` workspace protocol.

## Consequences

### Positive
- **Type-safe contracts:** `packages/shared` exports Zod schemas consumed by both frontend (API client) and backend (request validation)
- **Single source of truth** for API contracts, error codes, plan limits, widget config shape
- **Independent scaling:** Dashboard traffic ≠ widget traffic ≠ API traffic
- **Edge-optimized widget:** Cloudflare Workers delivers widget globally <50ms; no Vercel/Next.js overhead
- **Team autonomy:** Frontend/Backend/Widget can be worked on in parallel

### Negative
- **Tooling complexity:** Requires `pnpm`, `turbo`/`nx` for build orchestration
- **Version coordination:** Shared package changes need backward compatibility
- **CI matrix:** Three deploy pipelines to maintain

## Revisit When

- Team grows beyond 2 founders → consider splitting repos for ownership clarity
- Widget needs to run on customer infrastructure (self-hosted) → separate repo for distribution
- Dashboard and backend coupling becomes a bottleneck (unlikely with REST + OpenAPI contract)

## References

- TECH_DESIGN.md §1 (Stack), §7.1 (Folder Structure), §10.2 (Deployment Targets)
- PRD §15 (Summary): "Next.js (Vercel) + FastAPI (Railway) + Neon pgvector + OpenRouter/Groq/NVIDIA NIM + LlamaIndex + LangGraph + Instructor + LiteLLM"