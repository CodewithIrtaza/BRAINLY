# Brainly — Technical Design Document

> **Version:** 1.0  
> **Status:** Draft — Ready for Review  
> **Last Updated:** 2026-11-23  
> **Owner:** Founder (Technical) + Co-founder (AI)

---

## Assumptions (Decisions Made Where PRD Was Unclear)

| # | Assumption | Rationale |
|---|------------|-----------|
| 1 | **LiteLLM as unified LLM gateway** routing to OpenRouter (primary), Groq (fast fallback), NVIDIA NIM (embeddings). Single abstraction, built-in fallback, cost tracking. | User confirmed; reduces vendor lock-in, simplifies retry/fallback logic. |
| 2 | **Meta WhatsApp Cloud API direct (REST + webhooks)** — no wrapper library. Official, zero cost, full template/session control. | "Pick best per budget" — direct API has no licensing cost and avoids wrapper drift. |
| 3 | **Procedures as Python LangGraph code** deployed with backend (not DB-stored JSON). Type-safe, testable, version-controlled. | User confirmed; visual builder in Phase 2 can generate Python code. |
| 4 | **Frontend: Next.js 14 (App Router) on Vercel**. Backend: FastAPI on Railway. Widget: Vanilla TS (IIFE) built by Vite, served via Cloudflare Workers/R2. | Boring, well-documented, free tiers sufficient for MVP. |
| 5 | **Database: Neon Postgres + pgvector** (project `brainly-main`). Branching for preview deploys. Production never connected to MCP. | PRD specifies Neon; pgvector handles embeddings; branching matches PR preview workflow. |
| 6 | **Auth: Clerk** (email/password + Google OAuth + 2FA). Workspace-scoped sessions via JWT. | Battle-tested, free tier 10K MAU, handles MFA, orgs, webhooks. Better than rolling own. |
| 7 | **Queue/Cache: Upstash Redis** (REST API, serverless-friendly). Rate limiting, job queue, session cache. | Free 10K req/day; HTTP-based works on Railway/Vercel edge. |
| 8 | **File storage: Cloudflare R2** (S3-compatible). 10 GB free, $0.015/GB after. Uploads, attachments, widget assets. | No egress fees; works with presigned URLs for direct client upload. |
| 9 | **Email: Resend** (3K free/mo). Transactional: magic links, invites, billing receipts. | Simple API, React Email templates, generous free tier. |
| 10 | **Observability: Sentry (errors) + PostHog (product analytics)**. Both free tiers cover MVP. | PRD lists both; PostHog covers funnels, retention, feature flags. |
| 11 | **Payments: Paddle Billing** (global, MoR). Webhooks for subscription events. Phase 2: JazzCash/Easypaisa for PKR. | PRD specifies Paddle; handles VAT/GST globally; no merchant account needed. |
| 12 | **Credit system**: 1 msg = 1 credit, 1 action = 5 credits. Tracked in `workspace_usage` table, enforced at API gateway. | PRD credit costs table; simple integer math, auditable. |
| 13 | **Streaming responses via SSE** from FastAPI to widget. First token <500ms target. | PRD S3 requires streaming; SSE simpler than WebSocket, works over HTTP/2. |
| 14 | **RLS (Row-Level Security) on every table** keyed by `workspace_id`. No server-side filter fallback. | PRD L13/L14: data isolation enforced at DB layer; zero-trust. |
| 15 | **Widget domain whitelist** enforced via `widget_config.allowed_domains` checked at widget init + API proxy. | PRD L22/L23; prevents widget embedding on unauthorized sites. |

---

## 1. Stack (with Justification & Rejected Alternatives)

| Layer | Choice | Justification (1 line) | Rejected Alternative | Why Rejected |
|-------|--------|------------------------|----------------------|--------------|
| **Frontend Framework** | Next.js 14 (App Router, TypeScript) | React Server Components, edge runtime, Vercel native, huge ecosystem | Remix | Smaller community, Vercel coupling similar but less mature RSC |
| **Frontend Hosting** | Vercel (Free → $20/mo Pro) | Zero-config Next.js, edge functions, preview deploys, 100 GB bandwidth free | Netlify | Edge functions limited on free; Next.js optimization better on Vercel |
| **Backend Framework** | FastAPI (Python 3.11+, async) | Automatic OpenAPI, Pydantic validation, async native, great for LLM streaming | Node.js/Express | No native streaming SSE ergonomics; Pydantic >> Zod for structured output |
| **Backend Hosting** | Railway (Free $5 credit → $5-20/mo) | Native Docker, Postgres/Redis add-ons, GitHub deploy, no cold starts | Render | Render free tier spins down; Railway keeps service warm |
| **Database** | Neon Postgres + pgvector (Free 0.5 GB → $19/mo) | Serverless, branching, pgvector, autoscaling, scale-to-zero | Supabase | Supabase auth conflicts with Clerk; Neon branching better for previews |
| **Vector Search** | pgvector (HNSW index) on Neon | No separate vector DB; hybrid search (keyword + semantic) in one query | Pinecone / Weaviate | Extra cost, extra infra, pgvector sufficient for <10M vectors |
| **LLM Gateway** | LiteLLM (self-hosted on Railway) | Unified interface, fallbacks, cost tracking, budget alerts, 100+ providers | Direct OpenRouter SDK | No fallback, no cost tracking, vendor lock-in |
| **Embeddings** | NVIDIA NIM (NV-Embed-QA) via LiteLLM | Free tier, SOTA retrieval quality, multilingual (Urdu/English) | OpenAI text-embedding-3-small | Cost at scale; NVIDIA free tier generous |
| **Orchestration** | LlamaIndex (RAG) + LangGraph (procedures) | LlamaIndex: best-in-class ingestion/query; LangGraph: stateful procedures | LangChain only | LangChain RAG weaker; LangGraph procedures need LangGraph anyway |
| **Structured Output** | Instructor (Pydantic) + LiteLLM | Type-safe tool calls, retries, validation, works with any LLM | JSON mode + manual parse | Fragile, no retries, hallucinated fields |
| **Queue/Jobs** | Upstash Redis + BullMQ (Redis) | Serverless queue, HTTP API, cron, retries, dead-letter | Celery + Redis | Celery needs persistent workers; BullMQ works on Railway |
| **Auth** | Clerk (Free 10K MAU → $25/mo) | Email/password, Google OAuth, 2FA, orgs, webhooks, session mgmt | NextAuth + own DB | Rolling auth is risky; Clerk handles MFA, device tracking, SCIM |
| **Payments** | Paddle Billing (5-7% + $0.50/txn) | Merchant of Record, global tax, subscriptions, webhooks, no Stripe Atlas needed | Stripe | Stripe needs US entity for Atlas; Paddle handles global MoR |
| **File Storage** | Cloudflare R2 (10 GB free → $0.015/GB) | S3-compatible, zero egress, presigned URLs, Workers integration | AWS S3 | Egress fees kill margins; R2 free tier generous |
| **Email** | Resend (3K free/mo → $20/mo) | React Email, webhooks, deliverability, simple API | SendGrid | SendGrid free tier 100/day; Resend 3K/mo better for MVP |
| **WhatsApp** | Meta Cloud API (REST + Webhooks) | Official, free tier, template management, no 3rd-party cost | Twilio WhatsApp | Twilio markup > Meta direct; Twilio $0.005/msg + Meta fee |
| **Error Tracking** | Sentry (Free 5K errors/mo) | Source maps, release tracking, performance, replay | LogRocket | LogRocket session replay expensive; Sentry free tier sufficient |
| **Product Analytics** | PostHog (Free 1M events/mo) | Funnels, retention, feature flags, session replay, self-hostable | Mixpanel | Mixpanel free tier 100K MTU; PostHog 1M events + flags |
| **Widget Build** | Vite + TypeScript (IIFE, ~15 KB gzipped) | Tree-shaking, modern bundling, small output, no React dependency | Webpack | Slower, larger bundle, config-heavy |
| **Widget CDN** | Cloudflare Workers + R2 | Edge delivery, A/B config, cache rules, free tier generous | Vercel Edge | Vercel edge functions limited on free; Workers more flexible |

**Free-Tier Budget Check (MVP — 100 paying workspaces):**

| Service | Free Tier | Est. MVP Usage | Within Free? |
|---------|-----------|----------------|--------------|
| Neon Postgres | 0.5 GB storage, 190 hr compute/mo | ~200 MB, ~100 hr | ✅ |
| Upstash Redis | 10K req/day | ~5K req/day | ✅ |
| Cloudflare R2 | 10 GB storage, 1M req/mo | ~2 GB, 200K req | ✅ |
| Resend | 3K emails/mo | ~1K/mo | ✅ |
| Clerk | 10K MAU | ~2K MAU | ✅ |
| Paddle | No free tier (pay per txn) | ~100 txn/mo | N/A (revenue-based) |
| Vercel | 100 GB bandwidth, unlimited personal | ~20 GB | ✅ |
| Railway | $5 credit/mo | ~$8/mo (backend + LiteLLM) | ⚠️ Slight overage |
| Sentry | 5K errors/mo | ~500/mo | ✅ |
| PostHog | 1M events/mo | ~200K/mo | ✅ |
| OpenRouter/Groq/NVIDIA | Various free tiers | Within limits (blended $0.002/msg) | ✅ |
| Meta WhatsApp | 1K free conversations/mo | ~500/mo | ✅ |

**Total estimated monthly infra cost at 100 workspaces: ~$150-300/mo** (PRD §8). Railway overage ~$3/mo acceptable.

---

## 2. Tenancy & Auth

### 2.1 Tenancy Model
- **Account** = Clerk User (email/password + Google OAuth + 2FA). One login.
- **Workspace** = Isolated container in Neon. Each workspace has `workspace_id` (UUID).
- **Membership** = `workspace_members` table linking `user_id` (Clerk) → `workspace_id` with `role` (Owner, Admin, Editor, Viewer, Agent).
- **Agency/Franchise** = One Clerk user → multiple `workspace_members` rows (multi-workspace per account).

### 2.2 Authentication Flow
1. User signs in via Clerk (hosted pages or embedded).
2. Clerk issues JWT (`session_token`) with `sub` = Clerk user ID, `org_id` = workspace ID (if org selected).
3. Frontend sends `Authorization: Bearer <session_token>` to FastAPI.
4. FastAPI middleware verifies JWT via Clerk JWKS, extracts `user_id` and `workspace_id`.
5. **Critical**: Every DB query runs with `SET LOCAL app.current_workspace_id = '<workspace_id>';` — RLS policies enforce `workspace_id = current_setting('app.current_workspace_id')::uuid`.

### 2.3 Data Isolation (RLS)
```sql
-- Example: conversations table
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;

CREATE POLICY conversations_isolation ON conversations
  USING (workspace_id = current_setting('app.current_workspace_id')::uuid)
  WITH CHECK (workspace_id = current_setting('app.current_workspace_id')::uuid);

-- All tables with workspace_id follow this pattern.
-- No server-side filter fallback; RLS is the single source of truth.
```

### 2.4 Role-Based Access Control (RBAC)
| Role | Workspace Settings | Knowledge | Agents | Channels | Billing | Team | Analytics | Playground |
|------|-------------------|-----------|--------|----------|---------|------|-----------|------------|
| Owner | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Editor | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Viewer | ❌ | 👁️ | 👁️ | 👁️ | ❌ | ❌ | 👁️ | 👁️ |
| Agent | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | (Team inbox only)

Enforced in FastAPI via `require_role(workspace_id, user_id, allowed_roles)`.

### 2.5 Widget Authentication (Public Chat)
- Widget loads config via `GET /api/v1/widget/config?widget_id=<id>` (no auth, public).
- Chat messages: `POST /api/v1/widget/chat` with `widget_id` + optional `session_id` (cookie) + `visitor_id` (fingerprint).
- Rate limited per IP + per visitor_id (Upstash Redis).
- No workspace context leaked; `widget_id` → `workspace_id` lookup is internal.

---

## 3. C4 Diagrams (Mermaid)

### 3.1 C4 Context Diagram

```mermaid
flowchart LR
    subgraph Users["👥 Users"]
        Customer["🌐 Website Visitor /\n📱 WhatsApp User\nEnd customer seeking support"]
        Owner["🏢 Business Owner /\n🎧 Support Agent\nManages workspace, analytics, escalations"]
        Developer["👨‍💻 Developer\nBuilds custom actions,\nintegrates via API (Phase 2)"]
    end

    subgraph Brainly["🧠 Brainly Platform"]
        Widget["💬 Chat Widget\nVanilla JS + Preact\n<20KB gzipped, edge-delivered"]
        Dashboard["📊 Dashboard (Next.js 14)\nWorkspace mgmt, analytics, playground"]
        Backend["⚙️ AI Backend (FastAPI)\nLLM orchestration, actions,\nknowledge, billing"]
        DB[("🗄️ Neon Postgres + pgvector\nConversations, knowledge,\nvectors, billing, jobs")]
        Redis[("⚡ Upstash Redis\nQueue, rate limiting,\ncache, session state")]
        R2[("☁️ Cloudflare R2\nFile uploads, attachments,\nwidget assets")]
    end

    subgraph External["🔗 External Services"]
        LLM["🤖 OpenRouter / Groq /\nNVIDIA NIM\nLLM + Embedding APIs"]
        Paddle["💳 Paddle\nSubscriptions, payments, tax"]
        WhatsApp["💚 WhatsApp Cloud API (Meta)\nWhatsApp Business messaging"]
        Calendly["📅 Calendly API\nBooking integration"]
        Shopify["🛍️ Shopify / WooCommerce API\nOrder lookup, catalog"]
        Resend["📧 Resend\nTransactional email"]
        Sentry["🐛 Sentry\nError tracking"]
        PostHog["📈 PostHog\nProduct analytics"]
    end

    Customer -->|HTTPS / SSE| Widget
    Customer -->|HTTPS| WhatsApp
    Widget -->|HTTPS / SSE| Backend
    WhatsApp -->|HTTPS Webhooks| Backend
    Owner -->|HTTPS| Dashboard
    Dashboard -->|HTTPS| Backend
    Backend -->|HTTPS| LLM
    Backend -->|PostgreSQL| DB
    Backend -->|Redis| Redis
    Backend -->|S3 API| R2
    Backend -->|HTTPS| Paddle
    Backend -->|HTTPS| WhatsApp
    Backend -->|HTTPS| Calendly
    Backend -->|HTTPS| Shopify
    Backend -->|HTTPS| Resend
    Backend -->|HTTPS| Sentry
    Dashboard -->|HTTPS| PostHog
    Developer -.->|HTTPS (Phase 2)| Backend

    classDef user fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#ffffff;
    classDef brainly fill:#4c1d95,stroke:#a855f7,stroke-width:2px,color:#ffffff;
    classDef data fill:#14532d,stroke:#22c55e,stroke-width:2px,color:#ffffff;
    classDef external fill:#7c2d12,stroke:#f97316,stroke-width:2px,color:#ffffff;
    class Customer,Owner,Developer user;
    class Widget,Dashboard,Backend brainly;
    class DB,Redis,R2 data;
    class LLM,Paddle,WhatsApp,Calendly,Shopify,Resend,Sentry,PostHog external;
```

### 3.2 C4 Container Diagram

```mermaid
flowchart LR
    subgraph Vercel["🔵 Frontend (Vercel)"]
        Widget["💬 Chat Widget\nVanilla JS + Preact\nEmbedded on customer sites;\nSSE streaming; <200KB gzipped"]
        Dashboard["📊 Dashboard\nNext.js 14 (App Router)\nWorkspace admin, analytics,\nplayground, settings"]
        VercelEdge["🌐 Vercel Edge/Workers\nTypeScript\nWidget CDN, brand detection,\nA/B testing (Phase 2)"]
    end

    subgraph Railway["🟣 Backend (Railway)"]
        API["⚙️ FastAPI API\nPython 3.11\nREST + SSE; auth, workspaces,\nknowledge, actions, billing"]
        Worker["👷 Background Workers\nPython 3.11 (BullMQ)\nCrawling, indexing, retraining,\nwebhooks, emails"]
        AIEngine["🧠 AI Engine\nLlamaIndex + LangGraph + Instructor\nRAG, agents, guardrails,\nstreaming, actions"]
        LiteLLM["🔀 LiteLLM Proxy\nPython\nUnified LLM gateway, fallbacks,\nbudgets, cost tracking"]
    end

    subgraph Data["🟢 Data Layer"]
        PG[("🗄️ Neon Postgres\nPostgreSQL 16 + pgvector\nPrimary: workspaces, conversations,\nvectors, jobs, billing")]
        Redis[("⚡ Upstash Redis\nRedis 7\nQueue (BullMQ), rate limits,\nsession cache, idempotency keys")]
        R2[("☁️ Cloudflare R2\nS3-compatible\nUploaded files, widget assets, exports")]
    end

    subgraph External["🟠 External Services"]
        LLM["🤖 OpenRouter / Groq /\nNVIDIA NIM\nLLM + Embedding APIs"]
        Paddle["💳 Paddle\nSubscriptions, payments, tax"]
        WhatsApp["💚 WhatsApp Cloud API (Meta)\nWhatsApp Business messaging"]
        Calendly["📅 Calendly API\nBooking integration"]
        Shopify["🛍️ Shopify / WooCommerce API\nOrder lookup, catalog"]
        Resend["📧 Resend\nTransactional email"]
        Sentry["🐛 Sentry\nError tracking"]
    end

    Widget -->|HTTPS / SSE| API
    Widget -->|HTTPS| VercelEdge
    Dashboard -->|HTTPS| API
    API -->|asyncpg / SQLAlchemy| PG
    API -->|redis-py| Redis
    API -->|boto3| R2
    Worker -->|asyncpg / SQLAlchemy| PG
    Worker -->|BullMQ| Redis
    Worker -->|Python| AIEngine
    AIEngine -->|HTTPS| LLM
    AIEngine -->|asyncpg| PG
    API -->|HTTPS| Paddle
    API -->|HTTPS| WhatsApp
    API -->|HTTPS| Calendly
    API -->|HTTPS| Shopify
    API -->|HTTPS| Resend
    API -->|HTTPS| Sentry

    classDef vercel fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#ffffff;
    classDef railway fill:#4c1d95,stroke:#a855f7,stroke-width:2px,color:#ffffff;
    classDef data fill:#14532d,stroke:#22c55e,stroke-width:2px,color:#ffffff;
    classDef external fill:#7c2d12,stroke:#f97316,stroke-width:2px,color:#ffffff;
    classDef ai fill:#7c2d12,stroke:#f97316,stroke-width:2px,color:#ffffff;
    class Widget,Dashboard,VercelEdge vercel;
    class API,Worker railway;
    class AIEngine,LiteLLM ai;
    class PG,Redis,R2 data;
    class LLM,Paddle,WhatsApp,Calendly,Shopify,Resend,Sentry external;
```

---

## 4. Sequence Diagrams (Mermaid)

### 4.1 Sign-Up / Login → Workspace Creation

```mermaid
sequenceDiagram
    autonumber
    box "👤 User" #1e3a5f
    actor User
    end
    box "🔵 Frontend (Vercel)" #1e3a5f
    participant Frontend as Next.js (Vercel)
    end
    box "🟠 External Auth" #7c2d12
    participant Clerk as Clerk Auth
    end
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI (Railway)
    end
    box "🟢 Data Layer" #14532d
    participant DB as Neon Postgres
    participant Redis as Upstash Redis
    end
    box "🟠 External" #7c2d12
    participant Email as Resend
    end

    User->>Frontend: Clicks "Sign Up"
    Frontend->>Clerk: Redirect to Clerk hosted signup
    Clerk-->>User: Email/password + Google OAuth + 2FA
    Clerk->>Frontend: Redirect with session token
    Frontend->>API: POST /api/v1/auth/sync-user {clerk_user_id, email}
    API->>DB: INSERT INTO users (clerk_id, email) ON CONFLICT DO NOTHING
    API->>DB: INSERT INTO workspaces (name, owner_id) RETURNING id
    API->>DB: INSERT INTO workspace_members (workspace_id, user_id, role='owner')
    API->>Redis: SET workspace:<id>:plan 'free' EX 2592000
    API-->>Frontend: {workspace_id, plan: 'free', credits: 500}
    Frontend->>Email: Send welcome email (async)
    Email-->>User: Welcome + onboarding link
    Note right of User: User lands on onboarding: paste website URL → crawl
```

### 4.2 Knowledge Ingestion (Website Crawl + File Upload)

```mermaid
sequenceDiagram
    autonumber
    box "👤 User" #1e3a5f
    actor Owner
    end
    box "🔵 Frontend (Vercel)" #1e3a5f
    participant Frontend as Next.js
    end
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI
    participant Queue as BullMQ (Upstash)
    participant Worker as Ingestion Worker
    participant LlamaIdx as LlamaIndex
    end
    box "🟢 Data Layer" #14532d
    participant DB as Neon Postgres
    participant VectorDB as Neon pgvector
    participant R2 as Cloudflare R2
    end
    box "🟠 External" #7c2d12
    participant OpenRouter as LiteLLM → OpenRouter
    participant NVIDIA as LiteLLM → NVIDIA NIM
    end

    Owner->>Frontend: Paste URL / Upload PDF
    Frontend->>API: POST /api/v1/knowledge/sources {type: 'website', url: '...'}
    API->>DB: INSERT INTO knowledge_sources (workspace_id, type, status='processing', config) RETURNING id
    API->>Queue: ENQUEUE ingest_knowledge {source_id, workspace_id}
    API-->>Frontend: {source_id, status: 'processing'}

    par Website Crawl
        Worker->>Queue: DEQUEUE ingest_knowledge
        Worker->>LlamaIdx: SimpleWebPageReader(url).load_data()
        LlamaIdx-->>Worker: Documents[]
    and File Upload
        Owner->>Frontend: Select PDF/DOCX/CSV
        Frontend->>R2: PUT presigned URL (direct upload)
        R2-->>Frontend: Upload complete
        Frontend->>API: POST /api/v1/knowledge/sources {type: 'file', r2_key, mime_type}
        API->>DB: INSERT knowledge_source (status='processing')
        API->>Queue: ENQUEUE ingest_knowledge
        Worker->>Queue: DEQUEUE
        Worker->>R2: GET object
        Worker->>LlamaIdx: PDFReader/DocxReader/CSVReader
        LlamaIdx-->>Worker: Documents[]
    end

    Worker->>LlamaIdx: SentenceSplitter(chunk_size=512, overlap=50).get_nodes_from_documents()
    LlamaIdx-->>Worker: Nodes[text, metadata]
    Worker->>NVIDIA: embed(nodes.text) via LiteLLM
    NVIDIA-->>Worker: embeddings[float[]]
    Worker->>VectorDB: INSERT INTO knowledge_chunks (workspace_id, source_id, content, embedding, metadata)
    Worker->>DB: UPDATE knowledge_sources SET status='ready', chunk_count=N, char_count=M WHERE id=source_id
    Worker->>Frontend: (via SSE/poll) status='ready'
    Note right of Frontend: Owner sees "Ready" badge, can test in playground
```

### 4.3 Website Chat Widget — User Message → AI Response (Streaming)

```mermaid
sequenceDiagram
    autonumber
    box "👤 Visitor" #1e3a5f
    actor Visitor
    end
    box "🔵 Widget (Cloudflare Workers)" #1e3a5f
    participant Widget as Brainly Widget
    end
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI
    participant LiteLLM as LiteLLM Proxy
    participant Guardrails as Guardrail Engine
    end
    box "🟢 Data Layer" #14532d
    participant Redis as Upstash Redis
    participant DB as Neon Postgres
    participant VectorDB as Neon pgvector
    end
    box "🟠 External LLM" #7c2d12
    participant OpenRouter as OpenRouter / Groq
    end

    Visitor->>Widget: Types message, hits Enter
    Widget->>API: POST /api/v1/widget/chat {widget_id, message, session_id?, visitor_id?}
    API->>Redis: CHECK rate_limit:widget:{widget_id}:ip:{ip} (10/min)
    alt Rate Limited
        API-->>Widget: 429 {error: 'rate_limited', retry_after: 30}
        Widget-->>Visitor: Show "Too many messages, wait..."
    else OK
        API->>DB: GET or CREATE conversation (workspace_id, visitor_id, session_id) → conversation_id
        API->>DB: INSERT conversation_message (workspace_id, conversation_id, role='user', content)
        API->>VectorDB: SELECT * FROM knowledge_chunks WHERE workspace_id=? ORDER BY embedding <#> query_embedding LIMIT 5
        VectorDB-->>API: Top-K chunks with scores
        API->>Guardrails: check_input(message, workspace_id)
        alt Guardrail Blocked (input)
            API->>DB: INSERT guardrail_log (triggered=true, action='block', reason)
            API-->>Widget: SSE: "I can't help with that." (fallback message)
            API->>DB: INSERT conversation_message (role='assistant', content=fallback, citations=[])
        else Pass
            API->>LiteLLM: chat.completion.stream(model='gpt-4o-mini', messages=[system, context_chunks, history, user], tools=action_schemas)
            LiteLLM->>OpenRouter: Primary request
            alt OpenRouter Fails
                LiteLLM->>OpenRouter: Fallback request (Groq - auto)
            end
            OpenRouter-->>LiteLLM: Stream tokens
            LiteLLM-->>API: Stream tokens
            API->>Guardrails: check_output(streaming_chunk)
            alt Guardrail Blocked (output)
                API-->>Widget: SSE: "[Content filtered]" + stop
                API->>DB: INSERT conversation_message (role='assistant', content=filtered, guardrail_log_id=...)
            else Pass
                API-->>Widget: SSE tokens (text/event-stream)
                Widget-->>Visitor: Render token-by-token
                API->>DB: INSERT conversation_message (role='assistant', content=full_response, citations=chunk_ids, tool_calls=[])
            end
        end
    end
    Note right of Visitor: First token <500ms. Citations returned in final 'done' event. Conversation auto-created for new visitors.
```

### 4.4 Action Execution (Order Lookup / Booking / Custom API)

```mermaid
sequenceDiagram
    autonumber
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI
    participant LiteLLM as LiteLLM + Instructor
    end
    box "🟢 Data Layer" #14532d
    participant DB as Neon Postgres
    participant Redis as Upstash Redis
    end
    box "🟠 External APIs" #7c2d12
    participant Shopify as Shopify API
    participant Calendly as Calendly API
    participant CustomAPI as Custom REST API
    end
    box "🟣 Action Executor" #4c1d95
    participant ActionExec as Action Executor
    end

    API->>LiteLLM: chat.completion(model, messages, tools=[OrderLookup, BookAppointment, CustomAction], response_model=ToolCalls)
    Note right of LiteLLM: Instructor wraps LiteLLM call. Validates tool args against Pydantic schemas. Retries once on validation error.
    LiteLLM-->>API: ToolCalls(tool_calls=[OrderLookupParams(order_id='1234')])
    alt Validation Failed (after retry)
        API->>LiteLLM: Follow-up: "Invalid parameters for order_lookup"
    else Valid
        API->>Redis: CHECK credits: workspace:{id} >= 5
        alt Insufficient Credits
            API-->>LiteLLM: Follow-up: "Credit limit reached. Upgrade to continue."
        else OK
            API->>ActionExec: execute(action='order_lookup', params={order_id: '1234'}, workspace_id)
            ActionExec->>DB: SELECT shopify_config FROM workspace_integrations WHERE workspace_id=? AND type='shopify'
            DB-->>ActionExec: {store_url, access_token}
            ActionExec->>Shopify: GET /orders/1234.json (Bearer token)
            alt Shopify Error / Not Found
                ActionExec-->>API: ActionResult(success=false, error='Order not found')
                API->>LiteLLM: Follow-up with tool result → "Order #1234 not found. Want me to check another?"
            else Success
                ActionExec-->>API: ActionResult(success=true, data={status: 'shipped', tracking_url: '...', items: [...]})
                API->>DB: INSERT action_logs (workspace_id, conversation_id, action, params, result, credits=5, latency_ms)
                API->>Redis: INCRBY workspace:{id}:credits_used 5
                API->>LiteLLM: Follow-up with tool result → final response
            end
        end
    end
    Note right of API: All actions cost 5 credits. Logged for audit trail (S9). Instructor ensures type-safe tool calls.
```

### 4.5 Human Handoff (AI → Agent)

```mermaid
sequenceDiagram
    autonumber
    box "👤 Visitor" #1e3a5f
    actor Visitor
    end
    box "🔵 Widget (Cloudflare Workers)" #1e3a5f
    participant Widget as Widget
    end
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI
    end
    box "🔵 Frontend (Vercel)" #1e3a5f
    participant Inbox as Team Inbox (Next.js + SSE)
    participant Agent as Support Agent (Browser)
    end
    box "🟢 Data Layer" #14532d
    participant DB as Neon Postgres
    participant Redis as Upstash Redis
    end
    box "🟠 External" #7c2d12
    participant Email as Resend
    end

    Visitor->>Widget: Clicks "Talk to Human"
    Widget->>API: POST /api/v1/widget/escalate {conversation_id, reason}
    API->>DB: UPDATE conversations SET status='escalated', escalated_at=NOW() WHERE id=?
    API->>DB: INSERT INTO conversation_messages (workspace_id, conversation_id, role='system', content='Conversation escalated to human agent')
    API->>Redis: PUBLISH inbox:workspace:{workspace_id} {conversation_id, type: 'escalation', visitor_id}
    API-->>Widget: {success: true, estimated_wait: '2 min'}
    Widget-->>Visitor: "Connecting you to an agent..."

    par Agent Notification (via SSE from API)
        Inbox->>API: GET /api/v1/agent/events?workspace_id={id} (SSE connection)
        API->>Redis: SUBSCRIBE inbox:workspace:{workspace_id}
        Redis-->>API: Escalation event
        API-->>Inbox: SSE: {type: 'escalation', conversation_id, visitor_id}
        Inbox->>Agent: Real-time toast + conversation appears in "Escalated" queue
    and After-Hours Fallback
        API->>DB: SELECT business_hours FROM workspace_settings WHERE workspace_id=?
        alt Outside Hours
            API->>Email: Send notification to owner(s)
            Email-->>Visitor: (next day) "We'll reply within 4 hours"
        end
    end

    Agent->>Inbox: Clicks conversation → opens transcript
    Inbox->>API: GET /api/v1/conversations/{id}/transcript
    API->>DB: SELECT * FROM conversation_messages WHERE conversation_id=? ORDER BY created_at
    API-->>Inbox: Full transcript + AI summary (S11) + visitor profile (S4)
    Agent->>Inbox: Types reply in inbox
    Inbox->>API: POST /api/v1/agent/reply {conversation_id, message}
    API->>DB: INSERT conversation_message (workspace_id, conversation_id, role='agent', content)
    API->>Redis: PUBLISH widget:conversation:{conversation_id} {role: 'agent', content: message}
    API-->>Inbox: {success: true}
    Widget->>API: GET /api/v1/widget/events?conversation_id={id} (SSE connection)
    API->>Redis: SUBSCRIBE widget:conversation:{conversation_id}
    Redis-->>API: Agent message
    API-->>Widget: SSE: {role: 'agent', content: message}
    Widget-->>Visitor: Agent message appears in chat
    Note right of Agent: Agent sees full context + summary + profile. Takeover <10 sec (PRD US17). SSE used for real-time (not raw Redis SUBSCRIBE from browser).
```

### 4.6 Billing — Paddle Webhook → Provision Credits

```mermaid
sequenceDiagram
    autonumber
    box "🟠 External" #7c2d12
    participant Paddle as Paddle Billing
    participant Email as Resend
    end
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI
    end
    box "🟢 Data Layer" #14532d
    participant DB as Neon Postgres
    participant Redis as Upstash Redis
    end

    Paddle->>API: POST /api/v1/webhooks/paddle (subscription_created)
    API->>API: Verify Paddle signature (PADDLE_WEBHOOK_SECRET)
    alt Invalid Signature
        API-->>Paddle: 400 Bad Request
    else Valid
        API->>DB: SELECT workspace_id FROM paddle_subscriptions WHERE paddle_subscription_id=?
        alt Not Found (First Time)
            API->>DB: INSERT INTO paddle_subscriptions (workspace_id, paddle_customer_id, paddle_subscription_id, plan_id, status='active')
            API->>DB: UPDATE workspaces SET plan='starter', monthly_credits=5000 WHERE id=workspace_id
            API->>Redis: SET workspace:{id}:credits_balance 5000
            API->>Email: Send "Subscription confirmed" email
        else Exists (Renewal/Upgrade)
            API->>DB: UPDATE paddle_subscriptions SET status='active', plan_id=new_plan WHERE id=?
            API->>DB: UPDATE workspaces SET plan=new_plan, monthly_credits=credits_for_plan(new_plan) WHERE id=workspace_id
            API->>Redis: SET workspace:{id}:credits_balance new_credits
            API->>Email: Send "Plan changed" email
        end
    end
    API-->>Paddle: 200 OK
    Note right of API: Idempotent. Paddle sends same event twice → same result.
```

**Failed Payment Handling:**
```mermaid
sequenceDiagram
    autonumber
    box "🟠 External" #7c2d12
    participant Paddle as Paddle Billing
    participant Email as Resend
    end
    box "🟣 Backend (Railway)" #4c1d95
    participant API as FastAPI
    end
    box "🟢 Data Layer" #14532d
    participant DB as Neon Postgres
    participant Redis as Upstash Redis
    end

    Paddle->>API: POST /webhooks/paddle (subscription_payment_failed)
    API->>DB: UPDATE paddle_subscriptions SET status='past_due' WHERE paddle_subscription_id=?
    API->>DB: UPDATE workspaces SET plan='free', monthly_credits=500 WHERE id=workspace_id
    API->>Redis: SET workspace:{id}:credits_balance 500
    API->>Email: Send "Payment failed — downgraded to Free" + Paddle retry link
    Note right of API: Grace period: 7 days before hard downgrade (configurable).
```
```

---

## 5. Data Model & API Contract

### 5.1 Core Tables (All Have `workspace_id` + RLS)

```sql
-- Users (synced from Clerk)
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  clerk_id TEXT UNIQUE NOT NULL,
  email TEXT NOT NULL,
  name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Workspaces
CREATE TABLE workspaces (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  owner_id UUID REFERENCES users(id),
  plan TEXT DEFAULT 'free', -- free, starter, growth, business
  monthly_credits INT DEFAULT 500,
  credits_used INT DEFAULT 0,
  billing_cycle_anchor DATE DEFAULT CURRENT_DATE,
  settings JSONB DEFAULT '{}', -- branding, business_hours, guardrails, etc.
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Workspace Members (RBAC)
CREATE TABLE workspace_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('owner','admin','editor','viewer','agent')),
  invited_by UUID REFERENCES users(id),
  accepted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (workspace_id, user_id)
);

-- Knowledge Sources
CREATE TABLE knowledge_sources (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('website','sitemap','pdf','docx','txt','csv','faq','catalog','policy')),
  name TEXT NOT NULL,
  config JSONB NOT NULL, -- {url, sitemap_url, r2_key, mime_type, etc.}
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending','processing','ready','failed')),
  chunk_count INT DEFAULT 0,
  char_count INT DEFAULT 0,
  error_message TEXT,
  last_synced_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Knowledge Chunks (pgvector)
CREATE TABLE knowledge_chunks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  source_id UUID REFERENCES knowledge_sources(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  embedding VECTOR(1024), -- NV-Embed-QA dimension
  metadata JSONB DEFAULT '{}', -- {page_title, url, section, page_num, etc.}
  created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX ON knowledge_chunks USING hnsw (embedding vector_cosine_ops)
  WITH (m=16, ef_construction=64);

-- Conversations
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  channel TEXT NOT NULL CHECK (channel IN ('website','whatsapp')),
  visitor_id TEXT NOT NULL, -- fingerprint or WhatsApp wa_id
  visitor_name TEXT,
  visitor_email TEXT,
  visitor_phone TEXT,
  visitor_metadata JSONB DEFAULT '{}', -- language, profile (S4), tags
  status TEXT DEFAULT 'ongoing' CHECK (status IN ('ongoing','ended','escalated')),
  assigned_agent_id UUID REFERENCES users(id),
  escalated_at TIMESTAMPTZ,
  ended_at TIMESTAMPTZ,
  summary TEXT, -- AI summary (S5, S11)
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Conversation Messages
CREATE TABLE conversation_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE,
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE, -- denormalized for RLS
  role TEXT NOT NULL CHECK (role IN ('user','assistant','agent','system','tool')),
  content TEXT NOT NULL,
  citations UUID[], -- knowledge_chunk ids
  tool_calls JSONB, -- [{name, args, result, credits}]
  token_count INT,
  credits_used INT DEFAULT 0,
  confidence FLOAT, -- AI confidence score (C13)
  guardrail_log_id UUID, -- FK to guardrail_logs
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Widget Config (Public)
CREATE TABLE widget_configs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  widget_id TEXT UNIQUE NOT NULL, -- public identifier
  name TEXT,
  branding JSONB DEFAULT '{}', -- colors, logo, font, position, welcome_msg, quick_replies
  allowed_domains TEXT[], -- domain whitelist (L22/L23)
  channels TEXT[] DEFAULT '{"website"}', -- website, whatsapp
  escalation_rules JSONB DEFAULT '{}', -- after_hours, keywords, sentiment
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Integrations (Shopify, Calendly, WhatsApp, Custom API)
CREATE TABLE workspace_integrations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  type TEXT NOT NULL CHECK (type IN ('shopify','woocommerce','calendly','whatsapp','custom_api','stripe')),
  config JSONB NOT NULL, -- encrypted credentials, webhook URLs
  status TEXT DEFAULT 'connected' CHECK (status IN ('connected','disconnected','error')),
  last_synced_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Custom Actions (User-defined API actions)
CREATE TABLE custom_actions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT, -- for LLM function calling
  endpoint TEXT NOT NULL,
  method TEXT DEFAULT 'POST',
  headers JSONB DEFAULT '{}',
  auth_type TEXT CHECK (auth_type IN ('none','bearer','api_key','basic')),
  auth_config JSONB, -- encrypted
  request_schema JSONB NOT NULL, -- JSON Schema for Instructor validation
  response_schema JSONB, -- optional, for output validation
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Action Logs (Audit Trail S9)
CREATE TABLE action_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  conversation_id UUID REFERENCES conversations(id) ON DELETE SET NULL,
  action_type TEXT NOT NULL, -- order_lookup, book_appointment, custom_api, etc.
  action_name TEXT, -- custom action name
  params JSONB NOT NULL,
  result JSONB,
  success BOOLEAN NOT NULL,
  error_message TEXT,
  credits_used INT DEFAULT 5,
  latency_ms INT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Guardrail Logs (S2, S9)
CREATE TABLE guardrail_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  conversation_id UUID REFERENCES conversations(id) ON DELETE SET NULL,
  message_id UUID REFERENCES conversation_messages(id) ON DELETE SET NULL,
  trigger_type TEXT NOT NULL CHECK (trigger_type IN ('input','output','topic','keyword','injection','pii')),
  triggered BOOLEAN NOT NULL,
  matched_rule TEXT,
  action_taken TEXT CHECK (action_taken IN ('block','warn','redact','fallback')),
  details JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Usage Tracking (Credits)
CREATE TABLE workspace_usage (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  messages_count INT DEFAULT 0,
  actions_count INT DEFAULT 0,
  tokens_used BIGINT DEFAULT 0,
  credits_used INT DEFAULT 0,
  whatsapp_conversations INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (workspace_id, date)
);

-- Paddle Subscriptions
CREATE TABLE paddle_subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  paddle_customer_id TEXT NOT NULL,
  paddle_subscription_id TEXT UNIQUE NOT NULL,
  plan_id TEXT NOT NULL, -- paddle price ID
  status TEXT NOT NULL CHECK (status IN ('active','trialing','past_due','canceled','paused')),
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Leads (Captured via Chat)
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  conversation_id UUID REFERENCES conversations(id) ON DELETE SET NULL,
  name TEXT,
  email TEXT,
  phone TEXT,
  metadata JSONB DEFAULT '{}', -- custom fields, qualification score
  source TEXT DEFAULT 'chat', -- chat, widget_form, whatsapp
  status TEXT DEFAULT 'new' CHECK (status IN ('new','contacted','qualified','converted','lost')),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tickets (Support Escalation)
CREATE TABLE tickets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  conversation_id UUID REFERENCES conversations(id) ON DELETE SET NULL,
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'open' CHECK (status IN ('open','in_progress','waiting_customer','resolved','closed')),
  priority TEXT DEFAULT 'medium' CHECK (priority IN ('low','medium','high','urgent')),
  assignee_id UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  resolved_at TIMESTAMPTZ
);
```

### 5.2 API Contract (OpenAPI 3.1 — Key Endpoints)

**Base URL:** `https://api.brainly.ai/v1` (FastAPI on Railway)  
**Auth:** `Authorization: Bearer <clerk_session_token>` (all except widget endpoints)  
**Error Format:** `{ "error": { "code": "string", "message": "string", "details": {} } }`  
**Rate Limits:** 100 req/min per workspace (API), 10 req/min per IP (widget)

#### Auth & Workspace
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| POST | `/auth/sync-user` | Sync Clerk user → create workspace if first login | — |
| GET | `/workspaces` | List user's workspaces | — |
| POST | `/workspaces` | Create new workspace (agency) | Owner |
| GET | `/workspaces/{id}` | Get workspace details + plan/credits | Member |
| PATCH | `/workspaces/{id}` | Update settings (branding, hours, guardrails) | Admin+ |
| GET | `/workspaces/{id}/members` | List members | Admin+ |
| POST | `/workspaces/{id}/invite` | Invite member (email + role) | Admin+ |
| PATCH | `/workspaces/{id}/members/{user_id}` | Change role / remove | Owner |
| GET | `/workspaces/{id}/usage` | Current credits, daily breakdown | Member |

#### Knowledge Sources
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| GET | `/workspaces/{id}/knowledge` | List sources with status | Member |
| POST | `/workspaces/{id}/knowledge` | Create source (website/file/faq) | Editor+ |
| GET | `/workspaces/{id}/knowledge/{source_id}` | Get source details | Member |
| PATCH | `/workspaces/{id}/knowledge/{source_id}` | Update config / retrain | Editor+ |
| DELETE | `/workspaces/{id}/knowledge/{source_id}` | Delete source + chunks | Editor+ |
| POST | `/workspaces/{id}/knowledge/{source_id}/retrain` | Manual re-index | Editor+ |
| POST | `/workspaces/{id}/knowledge/generate-faq` | AI FAQ from website/docs | Editor+ |

#### Chat Widget (Public — No Auth, `widget_id` Required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/widget/config?widget_id={id}` | Widget branding, allowed_domains, welcome message |
| POST | `/widget/chat` | Send message → streaming SSE response |
| POST | `/widget/escalate` | Request human handoff |
| POST | `/widget/lead` | Submit lead form (name, email, phone) |
| POST | `/widget/feedback` | CSAT rating (1-5) + optional comment |
| GET | `/widget/history?session_id={id}` | Load previous messages for returning visitor |

#### Conversations (Team Inbox)
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| GET | `/workspaces/{id}/conversations` | List (filter: status, channel, assignee, date) | Agent+ |
| GET | `/workspaces/{id}/conversations/{conv_id}` | Full transcript + summary + visitor profile | Agent+ |
| POST | `/workspaces/{id}/conversations/{conv_id}/assign` | Assign to agent | Admin+ |
| POST | `/workspaces/{id}/conversations/{conv_id}/reply` | Agent sends message | Agent+ |
| PATCH | `/workspaces/{id}/conversations/{conv_id}` | Update status (end, escalate) | Agent+ |
| POST | `/workspaces/{id}/conversations/{conv_id}/notes` | Internal note (agent only) | Agent+ |

#### Actions & Integrations
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| GET | `/workspaces/{id}/integrations` | List connected integrations | Member |
| POST | `/workspaces/{id}/integrations` | Connect (OAuth redirect or credentials) | Admin+ |
| DELETE | `/workspaces/{id}/integrations/{int_id}` | Disconnect | Admin+ |
| GET | `/workspaces/{id}/actions` | List custom actions | Member |
| POST | `/workspaces/{id}/actions` | Create custom action (endpoint, schema) | Editor+ |
| PATCH | `/workspaces/{id}/actions/{action_id}` | Update action | Editor+ |
| DELETE | `/workspaces/{id}/actions/{action_id}` | Delete action | Editor+ |
| POST | `/workspaces/{id}/actions/test` | Test action in playground | Editor+ |

#### Analytics
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| GET | `/workspaces/{id}/analytics/overview` | Conversations, automation rate, resolution, CSAT | Member |
| GET | `/workspaces/{id}/analytics/topics` | Topic detection, FAQ gaps | Member |
| GET | `/workspaces/{id}/analytics/usage` | Credit usage, token breakdown | Member |
| GET | `/workspaces/{id}/analytics/leads` | Lead report (export CSV) | Member |
| GET | `/workspaces/{id}/analytics/conversations` | Search/filter conversations | Member |

#### Billing (Paddle)
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| GET | `/workspaces/{id}/billing/portal` | Paddle customer portal URL (self-serve) | Owner |
| GET | `/workspaces/{id}/billing/invoices` | List invoices | Owner |
| POST | `/webhooks/paddle` | Paddle webhook (subscription events) | — (verified by signature) |

#### Playground (Testing)
| Method | Endpoint | Description | Roles |
|--------|----------|-------------|-------|
| POST | `/workspaces/{id}/playground/chat` | Test message (mirrors widget, shows citations, confidence, tools) | Editor+ |
| POST | `/workspaces/{id}/playground/test-suite` | Run saved test cases | Editor+ |
| GET | `/workspaces/{id}/playground/test-cases` | List saved test cases | Editor+ |
| POST | `/workspaces/{id}/playground/test-cases` | Save test case | Editor+ |

---

### 5.3 Request/Response Shapes (Key Examples)

**Widget Chat Request:**
```json
POST /v1/widget/chat
{
  "widget_id": "wgt_abc123",
  "message": "Where is my order #1234?",
  "session_id": "sess_xyz789",        // optional, cookie-based
  "visitor_id": "vis_fingerprint123", // optional, fingerprint
  "locale": "ur"                       // optional, auto-detected
}
```

**Widget Chat Response (SSE — text/event-stream):**
```text
event: token
data: {"token": "Your", "citations": null}

event: token
data: {"token": " order", "citations": null}

event: token
data: {"token": " #1234", "citations": null}

event: token
data: {"token": " is", "citations": null}

event: token
data: {"token": " currently", "citations": null}

event: token
data: {"token": " shipped", "citations": [{"id": "chunk_1", "title": "Order #1234 - Shipped", "url": "https://shop.mystore.com/orders/1234"}]}

event: tool_call
data: {"name": "order_lookup", "arguments": {"order_id": "1234"}, "result": {"status": "shipped", "tracking_url": "https://track.shipper.com/1234"}}

event: done
data: {"message_id": "msg_abc", "credits_used": 6, "conversation_id": "conv_123"}
```

**Error Response (All Endpoints):**
```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Try again in 30 seconds.",
    "details": { "retry_after": 30, "limit": 10, "window": "1m" }
  }
}
```

**Error Codes:** `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`, `RATE_LIMITED`, `CREDITS_EXHAUSTED`, `GUARDRAIL_BLOCKED`, `INTEGRATION_ERROR`, `LLM_UNAVAILABLE`, `INTERNAL_ERROR`

---

## 6. External Services

| Service | Why | Limits (Free Tier) | Wrapper Module | Fast Test Fake | LIVE CHECK (One Real Call) |
|---------|-----|-------------------|----------------|----------------|----------------------------|
| **Neon Postgres + pgvector** | Primary DB, vector search, branching | 0.5 GB storage, 190 hr compute/mo, 1 project | `asyncpg` + `pgvector` Python | `sqlite3` + `sqlite-vec` (local) | `SELECT 1; SELECT extversion FROM pg_extension WHERE extname='vector';` |
| **Clerk** | Auth, orgs, MFA, session mgmt | 10K MAU, 100 orgs, unlimited SSO | `clerk-sdk-python` | `tests/mocks/clerk.py` (JWT minting) | `GET https://api.clerk.com/v1/users?limit=1` (200 OK) |
| **LiteLLM (Self-Hosted)** | Unified LLM gateway, fallbacks, budgets | Self-hosted (Railway), no external limit | `litellm` Python SDK | `tests/mocks/litellm.py` (returns canned stream) | `POST /chat/completions` with `model=gpt-4o-mini` → stream tokens |
| **OpenRouter** | Primary LLM (GPT-4o-mini, Claude, Gemini) | Free tier: 50 req/min, 1M tokens/day | Via LiteLLM | Via LiteLLM mock | `curl -H "Authorization: Bearer $OPENROUTER_KEY" https://openrouter.ai/api/v1/models` |
| **Groq** | Fast fallback (Llama 3, Mixtral) | Free: 30 req/min, 6K tokens/min | Via LiteLLM | Via LiteLLM mock | Same as OpenRouter (LiteLLM routes) |
| **NVIDIA NIM** | Embeddings (NV-Embed-QA, 1024-dim) | Free tier: generous | Via LiteLLM | Via LiteLLM mock | `POST /embeddings` with `model=nvidia/nv-embed-qa` → 1024-dim vector |
| **Paddle Billing** | Global payments, subscriptions, tax | No free tier (pay per txn) | `paddle-python-sdk` | `tests/mocks/paddle.py` (signature verification) | `GET https://api.paddle.com/subscriptions?limit=1` (200 OK) |
| **Meta WhatsApp Cloud API** | WhatsApp Business channel | 1K free conversations/mo | `httpx` direct (no wrapper) | `tests/mocks/whatsapp.py` (webhook signature) | `GET https://graph.facebook.com/v20.0/me?fields=id` (200 OK) |
| **Resend** | Transactional email | 3K emails/mo free | `resend-python` | `tests/mocks/resend.py` (captures calls) | `POST https://api.resend.com/emails` with test payload → 200 OK |
| **Cloudflare R2** | File storage, widget assets | 10 GB, 1M req/mo free | `boto3` (S3-compatible) | `tests/mocks/r2.py` (local minio or fs) | `HEAD https://<account>.r2.cloudflarestorage.com/brainly-uploads` (200 OK) |
| **Upstash Redis** | Queue, rate limiting, cache | 10K req/day free | `upstash-redis` (HTTP) | `fakeredis` (in-memory) | `GET https://<endpoint>.upstash.io/redis/ping` → PONG |
| **Railway** | Backend + LiteLLM hosting | $5 credit/mo free | N/A (infra) | N/A (local Docker) | `curl https://<app>.railway.app/health` → 200 OK |
| **Vercel** | Frontend + Widget hosting | 100 GB bandwidth free | N/A (infra) | N/A (local `next dev`) | `curl https://<app>.vercel.app/api/health` → 200 OK |
| **Sentry** | Error tracking | 5K errors/mo free | `sentry-sdk` | `tests/mocks/sentry.py` (no-op) | `GET https://sentry.io/api/0/organizations/<slug>/` (200 OK) |
| **PostHog** | Product analytics, flags | 1M events/mo free | `posthog-python` | `tests/mocks/posthog.py` (captures) | `POST https://app.posthog.com/capture/` → 200 OK |
| **Calendly API** | Booking integration | Free tier (OAuth) | `httpx` + OAuth flow | `tests/mocks/calendly.py` | `GET https://api.calendly.com/users/me` (200 OK) |
| **Shopify API** | Order lookup, catalog | Free (merchant apps) | `httpx` + GraphQL | `tests/mocks/shopify.py` | `GET https://<store>.myshopify.com/admin/api/2024-01/shop.json` (200 OK) |

**LIVE CHECK** = A single script (`scripts/live_check.py`) that runs all checks sequentially and exits 0 only if all pass. Used in CI and `scripts/doctor.py`.

---

## 7. Billing Design

### 7.1 Provider-Agnostic Interface
```python
# brainly/billing/interface.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum

class PlanTier(str, Enum):
    FREE = "free"
    STARTER = "starter"
    GROWTH = "growth"
    BUSINESS = "business"

@dataclass
class PlanLimits:
    monthly_credits: int
    max_workspaces: int
    max_agents: int
    max_team_members: int
    channels: list[str]
    knowledge_sources: int
    knowledge_chars: int
    actions_per_month: int
    custom_api_actions: int
    whitelabel: bool
    api_access: bool
    data_retention_days: int

PLAN_LIMITS: dict[PlanTier, PlanLimits] = {
    PlanTier.FREE: PlanLimits(500, 1, 1, 1, ["website"], 10, 500_000, 50, 0, False, False, 90),
    PlanTier.STARTER: PlanLimits(5_000, 1, 3, 3, ["website", "whatsapp"], 50, 2_000_000, 500, 3, False, False, 365),
    PlanTier.GROWTH: PlanLimits(25_000, 3, 10, 10, ["website", "whatsapp"], 200, 10_000_000, 2_500, 10, False, True, 1095),
    PlanTier.BUSINESS: PlanLimits(100_000, 10, -1, 25, ["website", "whatsapp"], 500, 50_000_000, 10_000, -1, True, True, 2555),
}

class BillingProvider(ABC):
    @abstractmethod
    async def create_checkout(self, workspace_id: str, plan: PlanTier, success_url: str, cancel_url: str) -> str:
        """Return checkout URL."""
    
    @abstractmethod
    async def create_portal_session(self, workspace_id: str, return_url: str) -> str:
        """Return customer portal URL."""
    
    @abstractmethod
    async def handle_webhook(self, payload: bytes, headers: dict) -> WebhookResult:
        """Process provider webhook, return normalized result."""
    
    @abstractmethod
    async def get_subscription_status(self, workspace_id: str) -> SubscriptionStatus:
        """Current plan, status, period end."""

@dataclass
class WebhookResult:
    event_type: str  # subscription_created, subscription_updated, payment_failed, canceled
    workspace_id: str
    plan: PlanTier | None
    status: str  # active, past_due, canceled, trialing
    period_end: datetime | None

@dataclass
class SubscriptionStatus:
    plan: PlanTier
    status: str
    current_period_end: datetime | None
    cancel_at_period_end: bool
```

### 7.2 Paddle Implementation (MVP)
- **Module:** `brainly/billing/paddle_provider.py`
- **Webhook Events Handled:**
  - `subscription_created` → Provision plan, reset credits
  - `subscription_updated` (plan change) → Update limits, prorate credits
  - `subscription_payment_failed` → Grace period (7 days), then downgrade to Free
  - `subscription_canceled` → Downgrade at period end
  - `transaction_completed` → Invoice generated, email sent
- **Idempotency:** `paddle_subscriptions.paddle_subscription_id` unique; webhook processed once per event ID (store processed event IDs in `paddle_webhook_events` table).

### 7.3 Failed Payment Flow
1. Paddle sends `subscription_payment_failed` webhook.
2. API marks subscription `past_due`, sends email with Paddle retry link.
3. **Grace period:** 7 days (configurable). Workspace stays on current plan.
4. If payment succeeds within grace: `subscription_updated` → `active`, no change.
5. If grace expires: Downgrade to Free (500 credits), email owner.
6. **No provider verified for Pakistan-based seller:** Paddle acts as Merchant of Record globally; supports PKR pricing but payouts to Pakistan require valid bank account. Phase 2 adds JazzCash/Easypaisa for local PKR collection (payouts to local accounts).

### 7.4 Credit Enforcement
- Every widget chat message: `credits_used += 1` (checked before LLM call).
- Every action execution: `credits_used += 5` (checked before action).
- Daily rollup in `workspace_usage` (cron job at 00:00 UTC).
- Hard limit: If `credits_used >= monthly_credits` → `CREDITS_EXHAUSTED` error, upgrade prompt.
- Soft alerts: Email at 80% and 95% usage (Resend, cron job).

---

## 8. Folder Structure & Package List

### 8.1 Repository Layout (Monorepo — 3 Packages)

```
brainly/
├── apps/
│   ├── frontend/          # Next.js 14 (Vercel) — Dashboard, Onboarding, Inbox, Settings
│   ├── backend/           # FastAPI (Railway) — API, Workers, LiteLLM Proxy
│   └── widget/            # Vite + TS (IIFE) — Embeddable Chat Widget (Cloudflare Workers)
├── packages/
│   ├── shared/            # Shared types, Zod/Pydantic schemas, constants
│   ├── ui/                # Shared React components (Tailwind + Radix)
│   └── config/            # ESLint, Prettier, TypeScript, Tailwind configs
├── scripts/
│   ├── doctor.py          # Environment + live checks (CI gate)
│   ├── live_check.py      # All external service LIVE CHECKs
│   ├── migrate.py         # Alembic wrapper
│   └── seed.py            # Dev seed data
├── infra/
│   ├── docker/            # Dockerfiles (backend, worker, litellm)
│   ├── railway/           # railway.toml, nixpacks.toml
│   ├── vercel/            # vercel.json
│   └── cloudflare/        # wrangler.toml (widget)
├── tests/
│   ├── unit/              # Fast, faked (pytest + vitest)
│   ├── integration/       # Testcontainers (Neon, Redis, R2)
│   └── e2e/               # Playwright (critical flows)
├── .env.example
├── .github/workflows/     # CI/CD
├── pyproject.toml         # Python (backend, shared, scripts)
├── package.json           # JS (frontend, widget, ui, config)
└── README.md
```

### 8.2 Python Packages (Backend + Scripts) — `pyproject.toml`

| Package | Purpose | Registry URL |
|---------|---------|--------------|
| `fastapi==0.111.*` | API framework | https://pypi.org/project/fastapi/ |
| `uvicorn[standard]==0.30.*` | ASGI server | https://pypi.org/project/uvicorn/ |
| `asyncpg==0.29.*` | Postgres driver | https://pypi.org/project/asyncpg/ |
| `pgvector==0.2.*` | Vector extension | https://pypi.org/project/pgvector/ |
| `sqlalchemy[asyncio]==2.0.*` | ORM | https://pypi.org/project/SQLAlchemy/ |
| `alembic==1.13.*` | Migrations | https://pypi.org/project/alembic/ |
| `pydantic==2.8.*` | Validation | https://pypi.org/project/pydantic/ |
| `pydantic-settings==2.3.*` | Settings management | https://pypi.org/project/pydantic-settings/ |
| `litellm==1.40.*` | LLM gateway | https://pypi.org/project/litellm/ |
| `instructor==1.5.*` | Structured output | https://pypi.org/project/instructor/ |
| `llama-index==0.10.*` | RAG pipeline | https://pypi.org/project/llama-index/ |
| `llama-index-embeddings-nvidia-nim==0.1.*` | NVIDIA embeddings | https://pypi.org/project/llama-index-embeddings-nvidia-nim/ |
| `llama-index-vector-stores-postgres==0.1.*` | pgvector integration | https://pypi.org/project/llama-index-vector-stores-postgres/ |
| `langgraph==0.2.*` | Procedure orchestration | https://pypi.org/project/langgraph/ |
| `bullmq==5.0.*` | Job queue (Redis) | https://pypi.org/project/bullmq/ |
| `upstash-redis==1.31.*` | Redis HTTP client | https://pypi.org/project/upstash-redis/ |
| `clerk-sdk-python==0.7.*` | Clerk auth | https://pypi.org/project/clerk-sdk-python/ |
| `paddle-python-sdk==2.0.*` | Paddle billing | https://pypi.org/project/paddle-python-sdk/ |
| `resend==0.11.*` | Email | https://pypi.org/project/resend/ |
| `boto3==1.34.*` | R2 (S3-compatible) | https://pypi.org/project/boto3/ |
| `httpx==0.27.*` | HTTP client | https://pypi.org/project/httpx/ |
| `python-jose[cryptography]==3.3.*` | JWT verification | https://pypi.org/project/python-jose/ |
| `cryptography==42.*` | Encryption | https://pypi.org/project/cryptography/ |
| `python-multipart==0.0.*` | Form data | https://pypi.org/project/python-multipart/ |
| `python-dotenv==1.0.*` | .env loader | https://pypi.org/project/python-dotenv/ |
| `sentry-sdk[fastapi]==1.45.*` | Error tracking | https://pypi.org/project/sentry-sdk/ |
| `posthog==3.8.*` | Analytics | https://pypi.org/project/posthog/ |
| `structlog==24.*` | Structured logging | https://pypi.org/project/structlog/ |
| `tenacity==8.*` | Retry logic | https://pypi.org/project/tenacity/ |
| `orjson==3.10.*` | Fast JSON | https://pypi.org/project/orjson/ |
| `pytest==8.2.*` | Testing | https://pypi.org/project/pytest/ |
| `pytest-asyncio==0.23.*` | Async tests | https://pypi.org/project/pytest-asyncio/ |
| `pytest-mock==3.14.*` | Mocking | https://pypi.org/project/pytest-mock/ |
| `fakeredis==2.20.*` | Redis fake | https://pypi.org/project/fakeredis/ |
| `testcontainers==4.6.*` | Integration tests | https://pypi.org/project/testcontainers/ |
| `alembic-pytest==0.1.*` | Migration tests | https://pypi.org/project/alembic-pytest/ |

### 8.3 JavaScript Packages (Frontend + Widget + UI) — `package.json`

| Package | Purpose | Registry URL |
|---------|---------|--------------|
| `next@14.2.*` | Frontend framework | https://www.npmjs.com/package/next |
| `react@18.3.*` | UI library | https://www.npmjs.com/package/react |
| `react-dom@18.3.*` | DOM renderer | https://www.npmjs.com/package/react-dom |
| `typescript@5.4.*` | Type safety | https://www.npmjs.com/package/typescript |
| `tailwindcss@3.4.*` | Styling | https://www.npmjs.com/package/tailwindcss |
| `@radix-ui/react-*@latest` | Accessible primitives | https://www.npmjs.com/package/@radix-ui/react-slot |
| `lucide-react@0.4.*` | Icons | https://www.npmjs.com/package/lucide-react |
| `zustand@4.5.*` | State management | https://www.npmjs.com/package/zustand |
| `react-hook-form@7.51.*` | Forms | https://www.npmjs.com/package/react-hook-form |
| `@hookform/resolvers@3.3.*` | Zod resolver | https://www.npmjs.com/package/@hookform/resolvers |
| `zod@3.23.*` | Schema validation | https://www.npmjs.com/package/zod |
| `@tanstack/react-query@5.28.*` | Server state | https://www.npmjs.com/package/@tanstack/react-query |
| `axios@1.7.*` | HTTP client | https://www.npmjs.com/package/axios |
| `date-fns@3.6.*` | Dates | https://www.npmjs.com/package/date-fns |
| `recharts@2.12.*` | Charts | https://www.npmjs.com/package/recharts |
| `clsx@2.1.*` | Class names | https://www.npmjs.com/package/clsx |
| `tailwind-merge@2.2.*` | Tailwind merge | https://www.npmjs.com/package/tailwind-merge |
| `vite@5.2.*` | Widget bundler | https://www.npmjs.com/package/vite |
| `@cloudflare/workers-types@4.2024.*` | Widget types | https://www.npmjs.com/package/@cloudflare/workers-types |
| `wrangler@3.47.*` | Cloudflare deploy | https://www.npmjs.com/package/wrangler |
| `eslint@8.57.*` | Linting | https://www.npmjs.com/package/eslint |
| `prettier@3.2.*` | Formatting | https://www.npmjs.com/package/prettier |
| `@playwright/test@1.44.*` | E2E tests | https://www.npmjs.com/package/@playwright/test |
| `vitest@1.5.*` | Unit tests | https://www.npmjs.com/package/vitest |
| `@testing-library/react@14.2.*` | React testing | https://www.npmjs.com/package/@testing-library/react |
| `@testing-library/jest-dom@6.4.*` | Jest matchers | https://www.npmjs.com/package/@testing-library/jest-dom |

### 8.4 `scripts/doctor.py` Requirements
```python
# scripts/doctor.py
#!/usr/bin/env python3
"""
Health check script. Runs in CI and locally.
Checks: .env loaded, DB connection, Redis, R2, Clerk, LiteLLM, Paddle, Resend, WhatsApp, Sentry, PostHog.
Exits 0 if all pass, 1 otherwise.
"""
import os
from dotenv import load_dotenv
load_dotenv()  # .env loader

# Required: python-dotenv, asyncpg, upstash-redis, boto3, clerk-sdk-python, litellm, httpx, resend, sentry-sdk, posthog
```

### 8.5 Live Tests Requirements
- **Database driver:** `asyncpg` (Neon)
- **HTTP client:** `httpx` (all external APIs)
- **Redis client:** `upstash-redis` (HTTP-based, works in testcontainers)
- **Fake services:** `fakeredis`, `tests/mocks/*.py` for all external services
- **Testcontainers:** `testcontainers[postgresql,redis,minio]` for integration tests

---

## 9. Environment Variables Table

| Exact Name | What It Is | Dashboard Page (Exact) | Dev/Prod | First Task Needing It |
|------------|------------|------------------------|----------|----------------------|
| `DATABASE_URL` | Neon Postgres connection string (pooled) | Neon Console → Project `brainly-main` → Connection Details → Pooled | Both | `scripts/migrate.py` |
| `DATABASE_URL_UNPOOLED` | Neon direct connection (migrations) | Neon Console → Connection Details → Direct | Both | `alembic upgrade head` |
| `CLERK_PUBLISHABLE_KEY` | Clerk frontend key | Clerk Dashboard → Project → API Keys → Publishable | Both | Frontend ClerkProvider |
| `CLERK_SECRET_KEY` | Clerk backend key | Clerk Dashboard → API Keys → Secret | Backend | `clerk-sdk-python` init |
| `CLERK_WEBHOOK_SECRET` | Clerk webhook signing secret | Clerk Dashboard → Webhooks → Signing Secret | Backend | User sync webhook |
| `LITELLM_MASTER_KEY` | LiteLLM proxy auth key | Railway → Service `litellm` → Variables | Backend | LiteLLM proxy calls |
| `OPENROUTER_API_KEY` | OpenRouter API key | OpenRouter Dashboard → Keys | Backend (LiteLLM) | First LLM call |
| `GROQ_API_KEY` | Groq API key | Groq Console → API Keys | Backend (LiteLLM) | Fallback LLM call |
| `NVIDIA_NIM_API_KEY` | NVIDIA NIM API key | NVIDIA NGC → API Keys | Backend (LiteLLM) | First embedding call |
| `PADDLE_API_KEY` | Paddle API key (sandbox/prod) | Paddle Dashboard → Developer Tools → API Keys | Backend | Checkout session creation |
| `PADDLE_WEBHOOK_SECRET` | Paddle webhook signing secret | Paddle Dashboard → Webhooks → Secret | Backend | Webhook verification |
| `PADDLE_VENDOR_ID` | Paddle vendor ID | Paddle Dashboard → Account → Vendor ID | Backend | Webhook payload parsing |
| `RESEND_API_KEY` | Resend API key | Resend Dashboard → API Keys | Backend | Welcome email |
| `RESEND_FROM_EMAIL` | Verified sender email | Resend Dashboard → Domains | Backend | Email `from` field |
| `R2_ACCOUNT_ID` | Cloudflare Account ID | Cloudflare Dashboard → Overview → Account ID | Backend/Widget | R2 client init |
| `R2_ACCESS_KEY_ID` | R2 Access Key ID | Cloudflare Dashboard → R2 → Manage API Tokens | Backend/Widget | Presigned URL generation |
| `R2_SECRET_ACCESS_KEY` | R2 Secret Access Key | Cloudflare Dashboard → R2 → Manage API Tokens | Backend/Widget | Presigned URL generation |
| `R2_BUCKET_NAME` | R2 bucket name (e.g., `brainly-uploads`) | Cloudflare Dashboard → R2 → Buckets | Backend/Widget | File upload/download |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis REST endpoint | Upstash Console → Database `brainly-queue` → REST URL | Backend | Rate limiting, queue |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis REST token | Upstash Console → Database → REST Token | Backend | Redis client init |
| `WHATSAPP_APP_ID` | Meta App ID | Meta Developers → App → Settings → Basic | Backend | Webhook verification |
| `WHATSAPP_APP_SECRET` | Meta App Secret | Meta Developers → App → Settings → Basic | Backend | Webhook signature check |
| `WHATSAPP_WEBHOOK_VERIFY_TOKEN` | Custom verify token (set in Meta) | Meta Developers → App → WhatsApp → Configuration | Backend | Webhook GET challenge |
| `WHATSAPP_PHONE_NUMBER_ID` | WhatsApp Business Phone Number ID | Meta Developers → App → WhatsApp → Phone Numbers | Backend | Send message API |
| `WHATSAPP_ACCESS_TOKEN` | WhatsApp Cloud API token (long-lived) | Meta Developers → App → WhatsApp → Access Tokens | Backend | All WhatsApp API calls |
| `SENTRY_DSN` | Sentry DSN (backend) | Sentry → Project → Settings → Client Keys (DSN) | Backend | `sentry_sdk.init()` |
| `SENTRY_FRONTEND_DSN` | Sentry DSN (frontend) | Sentry → Project → Client Keys | Frontend | `Sentry.init()` in Next.js |
| `POSTHOG_API_KEY` | PostHog project API key | PostHog → Project → Settings → Project API Key | Both | `posthog.init()` |
| `POSTHOG_HOST` | PostHog instance URL | PostHog → Project → Settings → Instance Address | Both | `posthog.init()` |
| `CALDEBLY_CLIENT_ID` | Calendly OAuth Client ID | Calendly Developer → Apps → Client ID | Backend | OAuth redirect |
| `CALDEBLY_CLIENT_SECRET` | Calendly OAuth Client Secret | Calendly Developer → Apps → Secret | Backend | Token exchange |
| `SHOPIFY_API_KEY` | Shopify App API Key | Shopify Partners → Apps → API Credentials | Backend | OAuth / Private app |
| `SHOPIFY_API_SECRET` | Shopify App API Secret | Shopify Partners → Apps → API Credentials | Backend | OAuth / Private app |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk key for Next.js | Same as `CLERK_PUBLISHABLE_KEY` | Frontend | `ClerkProvider` |
| `NEXT_PUBLIC_API_URL` | Backend API base URL | Railway → Service `backend` → Public URL | Frontend | `axios` baseURL |
| `NEXT_PUBLIC_WIDGET_CDN_URL` | Widget JS CDN URL | Cloudflare Workers → `widget` route | Frontend | Widget snippet generator |
| `NEXT_PUBLIC_POSTHOG_KEY` | PostHog key for client | Same as `POSTHOG_API_KEY` | Frontend | `posthog.init()` |
| `NEXT_PUBLIC_POSTHOG_HOST` | PostHog host for client | Same as `POSTHOG_HOST` | Frontend | `posthog.init()` |
| `WIDGET_API_URL` | Backend API URL for widget | Same as `NEXT_PUBLIC_API_URL` | Widget (Workers) | Widget chat API calls |
| `WIDGET_ALLOWED_ORIGINS` | Comma-separated allowed origins for widget | Configured per workspace in DB | Widget | CORS headers |

**Total: ~35 variables.** All loaded via `python-dotenv` (backend/scripts) and `next.config.js` (frontend) / `wrangler.toml` (widget).

---

## 10. Database

| Aspect | Decision |
|--------|----------|
| **Provider** | Neon Postgres (Project: `brainly-main`) |
| **MCP Used?** | **No.** Production never connected to MCP. Local dev uses Neon branch `dev-<username>` via MCP for schema exploration only. |
| **Dev Database** | Neon branch `dev-main` (created from `main` via `neonctl branch dev-main`). Each developer gets personal branch `dev-<github-username>` for isolation. |
| **Preview Deploys** | Vercel/Railway create Neon branch `preview-<pr-number>` on PR open; destroyed on PR close. |
| **Production** | Neon branch `main` (protected). No MCP access. Direct connection string only in Railway/Vercel env vars. |
| **Extensions** | `vector` (pgvector), `pg_cron` (usage rollup), `pg_trgm` (full-text search), `uuid-ossp`. |
| **Migrations** | Alembic (SQL files in `apps/backend/alembic/versions/`). Run via `scripts/migrate.py` in CI and Railway deploy. |
| **Connection Pooling** | Neon PgBouncer (pooled URL for app, direct for migrations). Max 20 connections per Railway instance. |
| **Backup** | Neon instant point-in-time restore (7 days free, 30 days Pro). No separate `pg_dump` needed. |

---

## 11. Testing Strategy, Deployment & Risks

### 11.1 Testing Strategy

| Layer | Tool | Scope | Fakes Used |
|-------|------|-------|------------|
| **Unit (Python)** | `pytest` + `pytest-mock` | Services, utilities, guardrails, credit logic | `fakeredis`, `tests/mocks/*.py` (all external) |
| **Unit (JS)** | `vitest` + `@testing-library/react` | Components, hooks, utils | MSW (API), mocked Clerk/PostHog |
| **Integration** | `pytest` + `testcontainers` | API endpoints, DB queries, RLS, migrations | Real Neon (testcontainer), real Redis (testcontainer), real MinIO (R2) |
| **Contract** | `schemathesis` (OpenAPI) | API schema compliance | Generated from FastAPI OpenAPI |
| **E2E** | `Playwright` | Critical flows: signup → onboarding → widget chat → escalation → billing | Staging environment (Vercel preview + Railway preview + Neon preview branch) |
| **Live Checks** | `scripts/live_check.py` | All external services (see §6) | **None** — real calls only |
| **Load/Soak** | `locust` (Phase 2) | Widget chat throughput, rate limits | Staging |

**Fast Test Rule:** Unit tests run in <30s (no network). Integration tests run in <2min (testcontainers). E2E runs in CI on PR merge only.

**Test Data:** `scripts/seed.py` creates deterministic workspaces, sources, conversations for integration/E2E.

### 11.2 Deployment Targets

| Component | Target | Pipeline |
|-----------|--------|----------|
| **Frontend (Dashboard)** | Vercel (Production: `brainly.ai`, Preview: `pr-<num>.brainly.ai`) | GitHub → Vercel (auto on `main` and PRs) |
| **Backend (API + Workers)** | Railway (Production: `api.brainly.ai`, Preview: `pr-<num>.api.brainly.ai`) | GitHub → Railway (auto on `main` and PRs) |
| **LiteLLM Proxy** | Railway (Internal: `litellm.brainly.internal`) | Same as backend (separate service) |
| **Widget (JS Snippet)** | Cloudflare Workers + R2 (CDN: `widget.brainly.ai`) | GitHub → Cloudflare Pages/Workers (Wrangler) |
| **Database** | Neon (Branches per environment) | `neonctl` in CI: create branch → migrate → seed → test → delete |

**Secrets Management:** All secrets in Railway/Vercel/Cloudflare dashboard (not in repo). `.env.example` documents required vars.

### 11.3 Top 5 Risks + First Mitigation Task

| # | Risk | Impact | Likelihood | First Mitigation Task |
|---|------|--------|------------|----------------------|
| 1 | **LLM Cost Overrun** — Free tier limits hit, OpenRouter/Groq costs exceed $0.10/convo target | High | Medium | Implement LiteLLM budget alerts + per-workspace hard credit limits (Week 1) |
| 2 | **WhatsApp Template Rejection** — Meta rejects templates, blocking outbound (reminders, confirmations) | High | Medium | Pre-submit 10 core templates (order, booking, lead, escalation) in Week 2; fallback to session messages |
| 3 | **pgvector Performance at Scale** — HNSW index degrades >1M vectors, hybrid search slow | Medium | Low | Load test 500K vectors in Week 3; plan partition by workspace if needed |
| 4 | **Paddle Webhook Reliability** — Missed events → wrong plan/credits | High | Low | Idempotent webhook handler + processed event log + reconciliation cron (Week 2) |
| 5 | **Widget Bundle Size > 20 KB gzipped** — Hurts page speed, adoption | Medium | Medium | Enforce `vite build --mode production` + `gzip-size` check in CI (Week 1) |

---

## Self-Check & Fix

| Check | Status | Notes |
|-------|--------|-------|
| Every Must feature appears in a diagram or component | ✅ | Sign-up (3.1), Ingestion (3.2), Widget Chat (3.3), Actions (3.4), Handoff (3.5), Billing (3.6) |
| Every external service has an env row and a live check | ✅ | §6 table + §9 env table + `scripts/live_check.py` covers all 16 services |
| Every endpoint filters by owner (workspace_id via RLS) | ✅ | All API endpoints require Clerk session → `workspace_id` → RLS; Widget uses `widget_id` → internal lookup |
| Credit system enforced at API gateway | ✅ | Pre-check in `/widget/chat` and action executor; `workspace_usage` rollup |
| Guardrails + Prompt Injection + Streaming + Memory + Audit all designed | ✅ | Guardrail engine in sequence diagrams; Instructor for structured output; SSE streaming; conversation summary; `guardrail_logs` + `action_logs` tables |
| Free-tier budget verified | ✅ | §1 table shows all services within free limits at 100 workspaces |
| Pakistan payment risk acknowledged | ✅ | §7.3: Paddle MoR works globally; Phase 2 adds JazzCash/Easypaisa for local collection |

---

## What Would You Change?

1. **Procedure Format:** Currently Python code (LangGraph). If non-technical users need to edit procedures in Phase 2, we'll need a visual builder → JSON → Python codegen. Consider designing the JSON schema now.
2. **Widget Auth:** Currently `widget_id` public. For Phase 2 (multi-brand), consider signed JWT widget tokens with expiration.
3. **Vector Dimension:** NV-Embed-QA is 1024-dim. If we switch embedding models, need migration. Could add `embedding_model_version` column to `knowledge_chunks`.
4. **Rate Limiting:** Per-IP + per-visitor. For enterprise, may need per-customer (identified) limits. Current design extensible.
5. **Analytics Events:** PostHog captures all. Define canonical event taxonomy now (e.g., `conversation_started`, `action_executed`, `human_handoff`) to avoid cleanup later.

---

**Ready for implementation.** Next steps:
1. Initialize monorepo with `pnpm` + `uv` workspaces.
2. Provision all external accounts (§11.1 PRD).
3. Run `scripts/doctor.py` to validate env.
4. Scaffold FastAPI + Next.js + Widget with shared types.
5. Implement auth sync + RLS migration (Alembic).
6. Build knowledge ingestion pipeline (LlamaIndex + pgvector).
7. Build widget chat endpoint with SSE streaming.
8. Implement actions (Shopify, Calendly, Custom API) + credit tracking.
9. Build team inbox + human handoff.
10. Integrate Paddle billing + webhooks.
11. E2E test critical flows → Launch.

**What would you change?**