# ADR-004: Data Store — Neon Postgres + pgvector, Upstash Redis, Cloudflare R2

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly needs: primary database with vector search, job queue + rate limiting + caching, file storage + widget CDN. All on free tiers for MVP (500 workspaces, 100 paying). Team of 2, no DevOps.

## Options Considered

### Primary Database + Vector Search

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Neon Postgres + pgvector** (Chosen) | Serverless Postgres, pgvector extension, branching, autoscaling, scale-to-zero | Free 0.5 GB; branching for previews; pgvector HNSW; hybrid search; no separate vector DB | Cold starts (mitigated by Railway keep-warm); 0.5 GB limit |
| **Supabase** | Postgres + pgvector + auth + realtime | All-in-one | Auth conflicts with Clerk; no branching for previews; less generous free tier |
| **Railway Postgres + pgvector** | Managed Postgres on Railway | Simple, same platform | No branching; no scale-to-zero; no PITR |
| **Separate Vector DB (Pinecone/Weaviate)** | Dedicated vector index | Better performance at scale | Extra cost ($70+/mo); extra infra; overkill for <10M vectors |

### Queue + Cache + Rate Limiting

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Upstash Redis** (Chosen) | Serverless Redis, REST API, 10K req/day free | HTTP-based (works on Vercel/Railway edge); no connection pooling; cron; pub/sub | 10K req/day limit (MVP: ~5K/day); higher latency than TCP |
| **Railway Redis** | Managed Redis on Railway | TCP, low latency | No free tier after $5 credit; connection management |
| **BullMQ + Self-Hosted Redis** | Full control | Advanced features | Operational burden; no free tier |
| **In-Memory (Python dict)** | No external dependency | Zero cost | Doesn't work across workers; lost on restart |

### File Storage + Widget CDN

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **Cloudflare R2 + Workers** (Chosen) | S3-compatible, zero egress, 10 GB free, Workers for edge logic | No egress fees; presigned URLs; Workers for widget config/A/B; generous free tier | Slightly higher latency than local; eventual consistency |
| **AWS S3 + CloudFront** | Industry standard | Mature | Egress fees kill margins ($0.09/GB); CloudFront costs |
| **Vercel Blob** | Integrated with Vercel | Simple | 5 GB free; egress costs; tied to Vercel |
| **Supabase Storage** | If using Supabase | Integrated | Conflicts with Neon choice |

## Decision

| Layer | Technology | Free Tier | MVP Est. Usage |
|-------|------------|-----------|----------------|
| **Primary DB + Vectors** | Neon Postgres + pgvector (HNSW) | 0.5 GB storage, 190 hr compute/mo | ~200 MB, ~100 hr |
| **Queue / Cache / Rate Limit** | Upstash Redis (REST) | 10K req/day | ~5K req/day |
| **File Storage + Widget CDN** | Cloudflare R2 + Workers | 10 GB storage, 1M req/mo | ~2 GB, 200K req |

All three services have generous free tiers that cover MVP with room to grow.

## Consequences

### Positive
- **$0 infrastructure cost at MVP:** All free tiers sufficient for 100 paying workspaces
- **Serverless-native:** No connection pooling, no cold-start surprises (Railway keeps backend warm)
- **Neon branching:** Perfect for preview deploys — each PR gets isolated DB branch
- **Zero egress fees:** R2 eliminates bandwidth costs for widget delivery and file downloads
- **Unified vector + relational:** Hybrid search (keyword + semantic) in single query via pgvector

### Negative
- **Upstash REST latency:** ~10-20ms per request vs <1ms TCP (mitigated: batch operations, local caching)
- **Neon cold starts:** First query after idle ~500ms (mitigated: Railway keeps service warm; pgvector HNSW fast)
- **R2 eventual consistency:** Rare stale reads on upload (mitigated: presigned URLs, client-side confirmation)

## Revisit When

- Neon storage exceeds 0.5 GB (Year 1 projection: ~200 MB) → upgrade to $19/mo Pro
- Upstash requests exceed 10K/day → upgrade to $25/mo (or move to Railway Redis)
- Vector count exceeds 10M → evaluate partitioned indexes or dedicated vector DB
- Widget CDN traffic exceeds 1M req/mo → R2 still free; Workers may need paid plan

## References

- TECH_DESIGN.md §1 (Stack), §4.1 (Core Tables), §5 (External Services), §9 (Database)
- PRD §8 (External Services List): Neon, Upstash, Cloudflare R2
- Neon Docs: https://neon.tech/docs
- Upstash Docs: https://upstash.com/docs
- Cloudflare R2 Docs: https://developers.cloudflare.com/r2/