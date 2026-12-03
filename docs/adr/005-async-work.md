# ADR-005: Async Work — BullMQ on Upstash Redis

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly has several async workloads that cannot block HTTP requests:
- Knowledge ingestion (website crawl, file processing, embedding generation)
- Knowledge re-indexing (manual retrain, auto-sync)
- Webhook delivery (Paddle, WhatsApp, custom actions)
- Transactional emails (welcome, billing, notifications)
- Usage rollups (daily credit aggregation)
- Analytics computations (topic detection, sentiment)

MVP deadline: 8 weeks. Team: 2. Budget: $0. Must run on Railway.

## Options Considered

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **BullMQ on Upstash Redis** (Chosen) | Redis-based queue, HTTP API, retries, DLQ, cron, priorities, rate limiting | Serverless-friendly (REST); free tier (10K/day); built-in retry/backoff/DLQ; cron jobs; priorities; metrics | REST latency (~10ms); no long-running job support (max 30s on Railway) |
| **ARQ (asyncio Redis)** | Python-native, Redis, similar features | Native async; good Python ergonomics | Requires TCP Redis (not Upstash REST); self-hosted Redis needed |
| **Celery + Redis/RabbitMQ** | Industry standard, mature | Huge ecosystem; monitoring (Flower) | Needs persistent workers; complex setup; overkill |
| **BackgroundTasks (FastAPI)** | In-process, no external dep | Zero infra | Lost on restart; no retries; no scaling; blocks worker |
| **Upstash QStash** | HTTP-based message queue, serverless | True serverless; retries; schedules; no Redis needed | Separate product; pricing different; less control |
| **Database Job Table (Polling)** | `jobs` table in Postgres, workers poll | No extra infra; ACID; simple | Polling overhead; no priority; no built-in retry/backoff |

## Decision

**Use BullMQ on Upstash Redis for all async work.**

### Architecture

```
┌─────────────┐     ENQUEUE      ┌──────────────┐     DEQUEUE      ┌─────────────┐
│  FastAPI    │ ────────────────▶ │ Upstash Redis │ ◀─────────────── │  Workers    │
│  (API)      │   BullMQ REST    │  (Queue)      │   BullMQ REST    │  (Railway)  │
└─────────────┘                  └──────────────┘                  └─────────────┘
       │                                                         │
       │  Job payload: {kind, workspace_id, payload, priority}   │  Process:
       │                                                         │  - Crawl/index
       │                                                         │  - Webhooks
       │                                                         │  - Emails
       ▼                                                         ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Job Types & Priorities                           │
├──────────────┬──────────────┬──────────────┬────────────────────────────┤
│ Kind         │ Priority     │ Max Retries  │ Timeout                    │
├──────────────┼──────────────┼──────────────┼────────────────────────────┤
│ ingest_website     │ 10 (high)      │ 3            │ 5 min (crawl + embed)      │
│ ingest_file        │ 10             │ 3            │ 2 min (PDF/DOCX + embed)   │
│ retrain_knowledge  │ 5              │ 2            │ 10 min (full re-index)     │
│ send_webhook       │ 20 (critical)  │ 5            │ 30s (Paddle, WhatsApp)     │
│ send_email         │ 5              │ 3            │ 10s (Resend)               │
│ rollup_usage       │ 1 (low)        │ 1            │ 60s (daily cron)           │
│ compute_analytics  │ 1              │ 1            │ 5 min (topic/sentiment)    │
└──────────────┴──────────────┴──────────────┴────────────────────────────┘
```

### Worker Deployment

- **Single Railway service** runs both API (FastAPI) and workers (BullMQ) — shares codebase
- **Process types:** `web` (uvicorn) + `worker` (BullMQ worker) — Railway runs both from same Docker image
- **Concurrency:** 3 workers per job type (configurable via `WORKER_CONCURRENCY` env)
- **Graceful shutdown:** BullMQ handles `SIGTERM` → wait for active jobs (max 30s on Railway)

### Idempotency & Reliability

- **Job ID:** UUID generated at enqueue; stored in `jobs` table (Postgres) for audit
- **Idempotency keys:** For webhooks/emails, use `workspace_id + kind + reference_id` as deduplication key
- **Dead Letter Queue:** Failed jobs (max retries exceeded) → BullMQ DLQ → alert via Sentry → manual retry from dashboard
- **Observability:** BullMQ metrics → Prometheus `/metrics` → PostHog/Sentry

## Consequences

### Positive
- **Zero extra infra:** Uses Upstash Redis (already selected for rate limiting/cache)
- **Serverless-compatible:** REST API works on Railway, Vercel, Cloudflare Workers
- **Production features free:** Retries, backoff, DLQ, cron, priorities, rate limiting built-in
- **Type-safe:** Job payloads defined in `packages/shared` (Zod/Pydantic)

### Negative
- **REST latency:** Each enqueue/dequeue ~10ms (acceptable for async)
- **30s job timeout:** Railway kills processes >30s; long jobs (full re-index) must chunk
- **Upstash limits:** 10K req/day free (MVP: ~5K/day; monitor and upgrade if needed)

## Revisit When

- Job volume exceeds Upstash free tier → upgrade to $25/mo or migrate to Railway Redis + ARQ
- Need long-running jobs (>30s) → chunk work or use QStash (supports 15min)
- Worker scaling needed → separate Railway worker service (same code, different process type)

## References

- TECH_DESIGN.md §3.2 (Knowledge Ingestion Sequence), §5 (External Services), §10.2 (Deployment)
- PRD §5.1 D15-D16 (Knowledge source status, manual retrain), §6.4 (Action execution logs)
- BullMQ Docs: https://docs.bullmq.io/
- Upstash Redis Docs: https://upstash.com/docs/redis