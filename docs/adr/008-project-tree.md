# ADR-008: Project Tree — Complete Monorepo Structure

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly is a monorepo with three independently deployable applications and shared packages. This document captures the complete folder structure for all apps, packages, infrastructure, and tooling.

## Decision

**Use a pnpm monorepo with the following structure:**

```
brainly/
├── apps/
│   ├── frontend/          # Next.js 14 Dashboard (Vercel)
│   ├── backend/           # FastAPI API + Workers (Railway)
│   └── widget/            # Vanilla TS Chat Widget (Cloudflare Workers + R2)
│
├── packages/
│   ├── shared/            # Shared types, Zod/Pydantic schemas, constants
│   ├── ui/                # Shared React components (Tailwind + Radix)
│   └── config/            # ESLint, Prettier, TypeScript, Tailwind configs
│
├── infra/
│   ├── docker/            # Dockerfiles for each service
│   ├── railway/           # railway.toml, nixpacks.toml
│   ├── vercel/            # vercel.json
│   └── cloudflare/        # wrangler.toml
│
├── scripts/               # Cross-cutting operational scripts
│   ├── doctor.py          # Health checks + LIVE CHECKs (CI gate)
│   ├── live_check.py      # Real API calls to all 16 external services
│   ├── migrate.py         # Alembic wrapper (blocks production)
│   └── seed.py            # Deterministic dev seed data
│
├── tests/                 # Cross-app E2E tests
│   └── e2e/               # Playwright critical flows
│
├── docs/
│   ├── PRD.md
│   ├── TECH_DESIGN.md
│   ├── BACKEND_FOLDER_TREE.md
│   └── adr/
│       ├── 001-deployable-shape.md
│       ├── 002-tenancy-model.md
│       ├── 003-auth-authorization.md
│       ├── 004-data-store.md
│       ├── 005-async-work.md
│       ├── 006-api-style.md
│       ├── 007-hosting-frontend.md
│       └── 008-project-tree.md
│
├── .github/
│   └── workflows/         # CI/CD pipelines
│       ├── ci.yml         # Unit + integration tests
│       ├── deploy-preview.yml
│       └── deploy-prod.yml
│
├── .env.example           # Root env template (all 35 vars)
├── .gitignore
├── .prettierrc
├── package.json           # pnpm workspace root
├── pnpm-workspace.yaml    # pnpm workspace config
├── pyproject.toml         # Python workspace config (uv)
├── uv.lock
├── turbo.json             # Turborepo pipeline config
├── README.md
└── LICENSE
```

---

## Detailed App Structures

### 1. `apps/frontend/` — Next.js 14 Dashboard (Vercel)

```
apps/frontend/
├── Dockerfile                    # Multi-stage: builder → runtime (node:20-alpine)
├── vercel.json                   # Vercel config (rewrites, headers, cron)
├── next.config.js                # Next.js config (transpilePackages, images)
├── package.json
├── tsconfig.json
├── .env.example
├── .eslintrc.js
├── .prettierrc
├── tailwind.config.ts
├── postcss.config.js
├── public/                       # Static assets
│   ├── favicon.ico
│   └── images/
├── src/
│   ├── app/                      # App Router pages
│   │   ├── layout.tsx            # Root layout (ClerkProvider, Toaster)
│   │   ├── page.tsx              # Landing / redirect to dashboard
│   │   ├── (auth)/               # Auth group (no sidebar)
│   │   │   ├── login/
│   │   │   │   └── page.tsx      # Clerk SignIn
│   │   │   ├── register/
│   │   │   │   └── page.tsx      # Clerk SignUp
│   │   │   └── 2fa/
│   │   │       └── page.tsx      # TOTP setup
│   │   ├── (dashboard)/          # Protected group (sidebar + header)
│   │   │   ├── layout.tsx        # Dashboard layout with navigation
│   │   │   ├── page.tsx          # Overview analytics
│   │   │   ├── workspaces/
│   │   │   │   ├── page.tsx      # Workspace switcher / list
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx  # Workspace settings
│   │   │   │       ├── members/
│   │   │   │       ├── billing/
│   │   │   │       └── usage/
│   │   │   ├── knowledge/
│   │   │   │   ├── page.tsx      # Sources list + create
│   │   │   │   ├── [id]/
│   │   │   │   │   ├── page.tsx  # Source details + status
│   │   │   │   │   └── edit/
│   │   │   │   └── generate-faq/
│   │   │   ├── agents/
│   │   │   │   ├── page.tsx      # Agents list + create
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx  # Agent config (persona, guardrails)
│   │   │   │       └── playground/
│   │   │   ├── channels/
│   │   │   │   ├── page.tsx      # Website + WhatsApp config
│   │   │   │   └── widget/
│   │   │   │       └── [id]/     # Widget builder + snippet
│   │   │   ├── inbox/
│   │   │   │   ├── page.tsx      # Team inbox (real-time SSE)
│   │   │   │   └── [conversationId]/
│   │   │   │       └── page.tsx  # Transcript + agent reply
│   │   │   ├── analytics/
│   │   │   │   ├── page.tsx      # Overview dashboard
│   │   │   │   ├── topics/
│   │   │   │   ├── conversations/
│   │   │   │   └── leads/
│   │   │   └── playground/
│   │   │       ├── page.tsx      # Test chat with citations/tools
│   │   │       └── test-cases/
│   │   ├── api/                  # Next.js API routes (proxy to backend)
│   │   │   ├── auth/
│   │   │   │   └── [...clerk]/   # Clerk webhook handler
│   │   │   ├── webhooks/
│   │   │   │   └── paddle/
│   │   │   └── widget/
│   │   │       └── config/
│   │   └── globals.css
│   ├── components/               # React components
│   │   ├── ui/                   # Base components (Button, Input, Card, etc.)
│   │   ├── dashboard/            # Dashboard-specific (Sidebar, Header, KPI)
│   │   ├── knowledge/            # SourceCard, UploadZone, StatusBadge
│   │   ├── inbox/                # ConversationList, TranscriptView, ReplyForm
│   │   ├── widget/               # WidgetBuilder, ColorPicker, Preview
│   │   ├── analytics/            # Charts (Recharts), DataTable, ExportButton
│   │   └── playground/           # ChatView, CitationPanel, ToolCallView
│   ├── lib/                      # Utilities
│   │   ├── api.ts                # Axios instance (baseURL, interceptors)
│   │   ├── auth.ts               # Clerk helpers, getToken()
│   │   ├── utils.ts              # cn(), formatDate, truncate
│   │   ├── validations/          # Zod schemas (shared with backend)
│   │   └── constants.ts          # Plan limits, error codes, routes
│   ├── hooks/                    # Custom React hooks
│   │   ├── useWorkspaces.ts
│   │   ├── useConversations.ts
│   │   ├── useKnowledgeSources.ts
│   │   ├── useRealtime.ts        # SSE hook for inbox
│   │   └── useCreditBalance.ts
│   ├── stores/                   # Zustand stores
│   │   ├── workspaceStore.ts
│   │   ├── widgetConfigStore.ts
│   │   └── playgroundStore.ts
│   └── types/                    # TypeScript types (mirror backend schemas)
│       ├── api.ts
│       ├── workspace.ts
│       ├── knowledge.ts
│       └── conversation.ts
├── tests/
│   ├── unit/                     # Vitest + Testing Library
│   ├── integration/              # MSW + test API routes
│   └── e2e/                      # Playwright (critical flows)
└── .next/                        # Build output (gitignored)
```

### 2. `apps/backend/` — FastAPI API + Workers (Railway)

```
apps/backend/
├── Dockerfile                    # Multi-stage: builder → runtime (python:3.11-slim)
├── railway.toml                  # Railway service config (healthcheck, restart, vars)
├── nixpacks.toml                 # Nixpacks build config (optional)
├── pyproject.toml                # uv workspace config (dependencies, scripts)
├── uv.lock                       # Locked dependencies
├── .env.example                  # Template for local dev (35 vars)
├── .dockerignore
├── .gitignore
├── alembic.ini                   # Alembic config (script_location = apps.backend.alembic)
├── README.md                     # Backend-specific docs (run, test, migrate)
│
├── alembic/                      # Database migrations
│   ├── env.py                    # Async engine, target_metadata, online/offline modes
│   ├── script.py.mako            # Migration template
│   └── versions/                 # Numbered SQL + Python migrations
│       ├── 0001_initial_schema.py
│       ├── 0002_add_guardrail_logs.py
│       └── ...
│
├── scripts/                      # Operational scripts (run via `uv run scripts/...`)
│   ├── migrate.py                # Wrapper: alembic upgrade head + seed if empty (blocks prod)
│   ├── seed.py                   # Deterministic dev data (workspaces, sources, convos)
│   ├── doctor.py                 # Health checks (DB, Redis, R2, Clerk, LiteLLM, Paddle, etc.)
│   ├── live_check.py             # Real API calls to all 16 external services (CI gate)
│   ├── worker.py                 # BullMQ worker entrypoint (ingestion, email, webhooks)
│   └── litellm_proxy.py          # LiteLLM config loader (models, fallbacks, budgets)
│
├── tests/                        # Backend tests (pytest)
│   ├── conftest.py               # Fixtures: async_client, db_session, redis, mock_external
│   ├── unit/                     # Fast, no network (<30s)
│   │   ├── test_credits.py
│   │   ├── test_guardrails.py
│   │   ├── test_rag_pipeline.py
│   │   └── test_action_schemas.py
│   ├── integration/              # Testcontainers (Neon, Redis, MinIO) (<2min)
│   │   ├── test_api_endpoints.py
│   │   ├── test_rls_policies.py
│   │   ├── test_ingestion_pipeline.py
│   │   └── test_billing_webhooks.py
│   ├── e2e/                      # Playwright (staging only, not in CI unit pipeline)
│   └── mocks/                    # Fake implementations for unit tests
│       ├── __init__.py
│       ├── clerk.py              # Mint test JWTs, mock users
│       ├── litellm.py            # Canned streaming responses
│       ├── paddle.py             # Signature verification, event payloads
│       ├── whatsapp.py           # Webhook signatures, message templates
│       ├── resend.py             # Capture sent emails
│       ├── r2.py                 # Local filesystem or minio
│       ├── sentry.py             # No-op
│       └── posthog.py            # Capture events
│
├── app/                          # Main application package
│   ├── __init__.py
│   ├── main.py                   # FastAPI app factory, lifespan, middleware, routers
│   ├── config.py                 # Pydantic Settings (loads .env, validates all 35 vars)
│   ├── database.py               # Async engine, sessionmaker, Base, get_db dependency
│   ├── redis.py                  # Upstash Redis client (async HTTP), connection pool
│   ├── security.py               # Clerk JWT verification, get_current_workspace, RBAC deps
│   ├── exceptions.py             # Custom exceptions + handlers (RFC 9457 error format)
│   ├── logging.py                # Structlog config (JSON in prod, console in dev)
│   ├── middleware.py             # Request ID, timing, workspace context (SET LOCAL RLS)
│   │
│   ├── models/                   # SQLAlchemy 2.0 ORM models (typed, Mapped)
│   │   ├── __init__.py           # Exports all models
│   │   ├── base.py               # Base class with id, created_at, updated_at
│   │   ├── user.py               # User, Workspace, WorkspaceMember
│   │   ├── knowledge.py          # KnowledgeSource, KnowledgeChunk (pgvector)
│   │   ├── conversation.py       # Conversation, ConversationMessage
│   │   ├── widget.py             # WidgetConfig
│   │   ├── integration.py        # WorkspaceIntegration, CustomAction
│   │   ├── action_log.py         # ActionLog, GuardrailLog
│   │   ├── usage.py              # WorkspaceUsage (daily rollup)
│   │   ├── billing.py            # PaddleSubscription, PaddleWebhookEvent
│   │   ├── lead.py               # Lead
│   │   └── ticket.py             # Ticket
│   │
│   ├── schemas/                  # Pydantic v2 schemas (request/response, validation)
│   │   ├── __init__.py
│   │   ├── common.py             # Pagination, ErrorResponse, SuccessResponse
│   │   ├── auth.py               # SyncUserRequest, WorkspaceCreate, InviteMember
│   │   ├── knowledge.py          # KnowledgeSourceCreate, KnowledgeSourceUpdate, FAQGenerate
│   │   ├── widget.py             # WidgetChatRequest, WidgetChatResponse, EscalateRequest
│   │   ├── conversation.py       # ConversationList, Transcript, AgentReply
│   │   ├── action.py             # CustomActionCreate, ActionTestRequest, ActionLogResponse
│   │   ├── integration.py        # IntegrationConnect, ShopifyConfig, CalendlyConfig
│   │   ├── analytics.py          # OverviewResponse, TopicResponse, UsageResponse
│   │   ├── billing.py            # PortalResponse, InvoiceResponse
│   │   ├── playground.py         # PlaygroundChatRequest, TestCaseCreate
│   │   └── webhook.py            # PaddleWebhook, WhatsAppWebhook
│   │
│   ├── api/                      # API route modules (each = router + dependencies)
│   │   ├── __init__.py           # Aggregates all routers
│   │   ├── deps.py               # Common deps: get_db, get_redis, get_workspace, require_role
│   │   ├── v1/                   # Versioned API (/v1 prefix)
│   │   │   ├── __init__.py       # include_router for all v1 modules
│   │   │   ├── auth.py           # POST /auth/sync-user
│   │   │   ├── workspaces.py     # CRUD workspaces, members, usage, settings
│   │   │   ├── knowledge.py      # Knowledge sources CRUD, retrain, generate-faq
│   │   │   ├── widget.py         # Public: config, chat (SSE), escalate, lead, feedback, history
│   │   │   ├── conversations.py  # Team inbox: list, transcript, assign, reply, notes, status
│   │   │   ├── actions.py        # Custom actions CRUD, test execution
│   │   │   ├── integrations.py   # Shopify, Calendly, WhatsApp, Custom API connect/disconnect
│   │   │   ├── analytics.py      # Overview, topics, usage, leads, conversation search
│   │   │   ├── billing.py        # Portal, invoices, webhook (Paddle)
│   │   │   ├── playground.py     # Chat test, test suite, test cases CRUD
│   │   │   └── health.py         # GET /health, /ready (Railway healthcheck)
│   │   └── webhooks/             # External webhooks (no auth, signature verified)
│   │       ├── paddle.py         # POST /webhooks/paddle
│   │       ├── whatsapp.py       # GET/POST /webhooks/whatsapp (Meta verification)
│   │       └── calendly.py       # POST /webhooks/calendly (booking confirmations)
│   │
│   ├── services/                 # Business logic (stateless, injected via deps)
│   │   ├── __init__.py
│   │   ├── auth.py               # sync_user_from_clerk, create_workspace, invite_member
│   │   ├── knowledge/            # Ingestion pipeline (LlamaIndex + pgvector)
│   │   │   ├── __init__.py
│   │   │   ├── ingest.py         # Orchestrate: crawl → chunk → embed → store
│   │   │   ├── crawler.py        # LlamaIndex SimpleWebPageReader + sitemap
│   │   │   ├── parsers.py        # PDF, DOCX, CSV, TXT readers (LlamaIndex)
│   │   │   ├── chunking.py       # SentenceSplitter config, metadata enrichment
│   │   │   ├── embeddings.py     # LiteLLM → NVIDIA NIM embeddings (batch, retry)
│   │   │   └── vector_store.py   # pgvector upsert, hybrid search (vector + keyword)
│   │   ├── chat/                 # Core chat loop (streaming + guardrails + actions)
│   │   │   ├── __init__.py
│   │   │   ├── service.py        # process_message: retrieve → guardrail → LLM → stream → guardrail → log
│   │   │   ├── retrieval.py      # query_embedding → knowledge_chunks search
│   │   │   ├── guardrails.py     # Input/output check: topics, keywords, injection, PII
│   │   │   ├── memory.py         # Short-term (last 20 turns), long-term (user profile summary)
│   │   │   ├── summarization.py  # Auto-summarize after 15 turns (LLM call)
│   │   │   ├── streaming.py      # SSE formatter, token accumulator, citation injection
│   │   │   └── fallbacks.py      # Safe mode (keyword FAQ), cached responses
│   │   ├── actions/              # Action execution engine (Instructor + credit check)
│   │   │   ├── __init__.py
│   │   │   ├── executor.py       # Route to handler, credit check, log, metrics
│   │   │   ├── registry.py       # Built-in actions: order_lookup, book_appointment, custom_api
│   │   │   ├── shopify.py        # GraphQL/REST client, auth, error mapping
│   │   │   ├── calendly.py       # OAuth token management, scheduling API
│   │   │   ├── custom_api.py     # Instructor validation, request/response transform
│   │   │   └── schemas.py        # Pydantic models for all action params/results
│   │   ├── billing/              # Paddle integration (provider-agnostic interface)
│   │   │   ├── __init__.py
│   │   │   ├── provider.py       # BillingProvider interface + Paddle implementation
│   │   │   ├── webhook_handler.py # Verify signature, idempotency, normalize events
│   │   │   ├── credit_enforcer.py # Pre-check, deduct, rollup, alerts (80%/95%)
│   │   │   └── plans.py          # PLAN_LIMITS, tier resolution
│   │   ├── widget/               # Widget-specific logic
│   │   │   ├── __init__.py
│   │   │   ├── config.py         # Resolve widget_id → workspace_id, branding, allowed_domains
│   │   │   ├── rate_limit.py     # Per-IP, per-visitor, per-workspace (Upstash)
│   │   │   └── session.py        # Visitor fingerprint → conversation mapping
│   │   ├── analytics/            # Aggregation queries (PostgreSQL + pgvector)
│   │   │   ├── __init__.py
│   │   │   ├── overview.py       # Conversations, automation rate, resolution, CSAT
│   │   │   ├── topics.py         # Topic detection, FAQ gaps, unanswered questions
│   │   │   ├── usage.py          # Credit/token breakdown, daily rollup
│   │   │   └── leads.py          # Lead funnel, export CSV
│   │   ├── notifications/        # Outbound communications
│   │   │   ├── __init__.py
│   │   │   ├── email.py          # Resend templates: welcome, invite, billing, escalation
│   │   │   ├── whatsapp.py       # Template messages, session management
│   │   │   └── inbox_events.py   # Redis Pub/Sub → SSE for agent inbox
│   │   └── playground/           # Testing playground (mirrors production)
│   │       ├── __init__.py
│   │       ├── runner.py         # Shows citations, confidence, tool calls
│   │       └── test_suite.py     # Run saved test cases, compare expected vs actual
│   │
│   ├── workers/                  # BullMQ job processors (separate Railway services)
│   │   ├── __init__.py
│   │   ├── ingestion_worker.py   # Process knowledge source ingestion jobs
│   │   ├── email_worker.py       # Send transactional emails (Resend)
│   │   ├── webhook_worker.py     # Process Paddle/WhatsApp/Calendly webhooks (retry, DLQ)
│   │   ├── usage_rollup_worker.py # Daily cron: aggregate workspace_usage
│   │   ├── credit_alert_worker.py # Cron: check 80%/95% thresholds, send emails
│   │   └── retrain_worker.py     # Manual retrain button → full re-index
│   │
│   └── utils/                    # Pure utilities (no DI, no external deps)
│       ├── __init__.py
│       ├── crypto.py             # Encrypt/decrypt integration credentials (Fernet)
│       ├── fingerprint.py        # Visitor fingerprint from headers
│       ├── language.py           # Detect Urdu/Roman Urdu/English
│       ├── sanitize.py           # PII redaction, markdown/HTML strip, JSON validate
│       ├── credits.py            # Credit cost constants, calculation helpers
│       └── pagination.py         # Cursor/offset pagination helpers
```

### 3. `apps/widget/` — Vanilla TS Chat Widget (Cloudflare Workers + R2)

```
apps/widget/
├── Dockerfile                    # Not used (Wrangler builds)
├── wrangler.toml                 # Cloudflare Workers config (routes, bindings, vars)
├── package.json
├── tsconfig.json
├── vite.config.ts                # Vite config (IIFE output, minify, gzip)
├── .env.example
├── .eslintrc.js
├── .prettierrc
├── public/                       # Static assets copied to R2
│   └── icons/
├── src/
│   ├── widget.ts                 # Main entry point (IIFE, registers web component)
│   ├── components/               # Preact components
│   │   ├── ChatBubble.tsx        # Floating button + unread badge
│   │   ├── ChatWindow.tsx        # Main chat container (header, messages, composer)
│   │   ├── MessageList.tsx       # Virtualized list (user/assistant/agent/tool)
│   │   ├── MessageBubble.tsx     # Single message with citations/actions
│   │   ├── Composer.tsx          # Textarea + send + attach (lead form)
│   │   ├── TypingIndicator.tsx   # Animated dots
│   │   ├── LeadForm.tsx          # Name/email/phone capture
│   │   ├── EscalateButton.tsx    # "Talk to Human" trigger
│   │   ├── CSATRating.tsx        # 1-5 stars + comment
│   │   └── ErrorBanner.tsx       # Rate limited, credits exhausted, offline
│   ├── streaming.ts              # SSE client (EventSource + reconnection + Last-Event-ID)
│   ├── config.ts                 # Fetch widget config (branding, allowed_domains, rules)
│   ├── session.ts                # Cookie/localStorage session_id + visitor_id
│   ├── api.ts                    # API calls (chat, escalate, lead, feedback, history)
│   ├── utils.ts                  # fingerprint, language detect, sanitize, format
│   ├── styles.css                # Scoped CSS (CSS modules or vanilla)
│   └── types.ts                  # TypeScript interfaces (match backend schemas)
├── tests/
│   ├── unit/                     # Vitest (utils, streaming, session)
│   └── e2e/                      # Playwright (widget on test page)
└── dist/                         # Build output (gitignored)
    ├── widget.js                 # ~15 KB gzipped
    ├── widget.js.map
    └── widget.css
```

---

## Shared Packages

### `packages/shared/` — Types, Schemas, Constants

```
packages/shared/
├── package.json
├── tsconfig.json
├── pyproject.toml                # Python package for Pydantic models
├── src/
│   ├── constants/
│   │   ├── plans.ts              # PLAN_LIMITS, TIER_ORDER
│   │   ├── credits.ts            # CREDIT_COSTS (msg=1, action=5)
│   │   ├── limits.ts             # Rate limits, token budgets
│   │   └── error-codes.ts        # Standard error codes
│   ├── schemas/
│   │   ├── workspace.ts          # Zod + Pydantic (Workspace, Member, Invite)
│   │   ├── knowledge.ts          # KnowledgeSource, Chunk, FAQGenerate
│   │   ├── widget.ts             # WidgetConfig, ChatRequest, ChatResponse
│   │   ├── conversation.ts       # Conversation, Message, Transcript
│   │   ├── action.ts             # CustomAction, ActionLog, ToolCall
│   │   ├── integration.ts        # Shopify, Calendly, WhatsApp configs
│   │   ├── analytics.ts          # Overview, Topic, Usage, Lead
│   │   ├── billing.ts            # Plan, Subscription, Invoice, Webhook
│   │   └── playground.ts         # TestCase, PlaygroundChat
│   ├── types/
│   │   ├── api.ts                # ApiResponse, PaginatedResponse, ErrorResponse
│   │   ├── events.ts             # SSE event types (token, citation, tool_call, done)
│   │   └── webhooks.ts           # Paddle, WhatsApp, Calendly payloads
│   └── validators/
│       ├── sanitize.ts           # PII redaction, markdown strip
│       └── language.ts           # detectLanguage (en/ur/ur-Roman)
├── tests/
│   └── schema-validation.test.ts # Zod ↔ Pydantic parity tests
└── dist/                         # Built output (gitignored)
```

### `packages/ui/` — Shared React Components

```
packages/ui/
├── package.json
├── tsconfig.json
├── tailwind.config.ts            # Extends root config
├── src/
│   ├── components/
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── textarea.tsx
│   │   ├── select.tsx
│   │   ├── card.tsx
│   │   ├── badge.tsx
│   │   ├── avatar.tsx
│   │   ├── dropdown.tsx
│   │   ├── dialog.tsx
│   │   ├── tooltip.tsx
│   │   ├── toast.tsx             # Sonner wrapper
│   │   ├── table.tsx             # TanStack Table wrapper
│   │   ├── tabs.tsx
│   │   ├── sidebar.tsx
│   │   ├── header.tsx
│   │   ├── kpi-card.tsx
│   │   ├── chart-wrapper.tsx     # Recharts wrapper
│   │   ├── data-table.tsx        # Sortable, filterable, paginated
│   │   ├── status-badge.tsx      # Processing/Ready/Failed/Connected
│   │   ├── credit-meter.tsx      # Visual credit usage bar
│   │   └── empty-state.tsx
│   ├── hooks/
│   │   ├── use-toast.ts
│   │   ├── use-media-query.ts
│   │   └── use-debounce.ts
│   └── utils/
│       ├── cn.ts                 # clsx + tailwind-merge
│       └── format.ts             # formatNumber, formatDate, formatCurrency
├── tests/
└── dist/
```

### `packages/config/` — Tooling Configs

```
packages/config/
├── package.json
├── eslint/
│   ├── base.js                   # Base ESLint config
│   ├── nextjs.js                 # Next.js extensions
│   ├── node.js                   # Node/Backend extensions
│   └── react.js                  # React extensions
├── prettier/
│   ├── index.js                  # Prettier config
│   └── ignore.js                 # .prettierignore patterns
├── typescript/
│   ├── base.json                 # Base TS config
│   ├── nextjs.json               # Next.js TS config
│   ├── node.json                 # Node/Backend TS config
│   └── react.json                # React TS config
├── tailwind/
│   ├── base.js                   # Base Tailwind config
│   ├── colors.js                 # Brand colors, semantic colors
│   └── plugins.js                # Custom plugins
└── jest/
    └── base.js                   # Jest/Vitest base config
```

---

## Infrastructure

### `infra/docker/`

```
infra/docker/
├── backend.Dockerfile            # Multi-stage: builder → runtime (python:3.11-slim)
├── worker.Dockerfile             # Same as backend, different entrypoint
├── litellm.Dockerfile            # LiteLLM proxy (python:3.11-slim)
├── frontend.Dockerfile           # Multi-stage: builder → runtime (node:20-alpine)
└── .dockerignore
```

### `infra/railway/`

```
infra/railway/
├── railway.toml                  # Main config (services, healthchecks, vars)
├── nixpacks.toml                 # Nixpacks build config
└── services/
    ├── backend-api.toml
    ├── backend-ingestion-worker.toml
    ├── backend-email-worker.toml
    ├── backend-webhook-worker.toml
    └── litellm-proxy.toml
```

### `infra/vercel/`

```
infra/vercel/
├── vercel.json                   # Rewrites, headers, cron, regions
└── preview-deploy.sh             # Preview deploy script
```

### `infra/cloudflare/`

```
infra/cloudflare/
├── wrangler.toml                 # Workers config (routes, bindings, vars)
├── r2-buckets.toml               # R2 bucket definitions
└── worker-routes.toml            # Custom domain routes
```

---

## Root Configuration Files

| File | Purpose |
|------|---------|
| `package.json` | pnpm workspace root, root scripts (`dev`, `build`, `test`, `lint`) |
| `pnpm-workspace.yaml` | Defines workspace packages (`apps/*`, `packages/*`) |
| `pyproject.toml` | Python workspace config (uv), shared dependencies |
| `uv.lock` | Locked Python dependencies |
| `turbo.json` | Turborepo pipeline (build, test, lint, typecheck) |
| `.env.example` | All 35 environment variables documented |
| `.gitignore` | Root ignores (node_modules, .next, dist, __pycache__, .env, etc.) |
| `.prettierrc` | Root Prettier config (extends packages/config) |
| `README.md` | Monorepo overview, quick start, architecture diagram |
| `LICENSE` | MIT License |

---

## CI/CD Pipeline (`.github/workflows/`)

```
.github/workflows/
├── ci.yml                    # Main CI: lint → typecheck → unit → integration
├── deploy-preview.yml        # Deploys PR previews (Vercel, Railway, Cloudflare)
├── deploy-prod.yml           # Deploys to production on main merge
├── live-check.yml            # Runs scripts/live_check.py on schedule
├── dependency-update.yml     # Dependabot auto-merge for patch updates
└── release.yml               # Tags release, generates changelog
```

### CI Pipeline Stages

```yaml
# ci.yml simplified
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [checkout, setup-pnpm, pnpm install, pnpm lint]
  
  typecheck:
    runs-on: ubuntu-latest
    steps: [checkout, setup-pnpm, pnpm install, pnpm typecheck]
  
  unit-tests:
    runs-on: ubuntu-latest
    steps: [checkout, setup-pnpm, pnpm install, pnpm test:unit]
    # Frontend: vitest, Backend: pytest (unit), Widget: vitest
  
  integration-tests:
    runs-on: ubuntu-latest
    services: [postgresql, redis, minio]
    steps: [checkout, setup-pnpm, pnpm install, pnpm test:integration]
    # Testcontainers: Neon branch, Upstash Redis, MinIO for R2
  
  build:
    needs: [lint, typecheck, unit-tests, integration-tests]
    runs-on: ubuntu-latest
    steps: [checkout, setup-pnpm, pnpm install, pnpm build]
    # Builds all 3 apps + shared packages
```

---

## Key Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Independent deployability** | Each app has own Dockerfile, deploy config, CI pipeline |
| **Shared types = single source of truth** | `packages/shared` exports Zod (frontend/widget) + Pydantic (backend) |
| **No circular dependencies** | Apps → packages (never reverse); packages/ui → packages/shared only |
| **Layered backend** | api → services → models → workers (ADR-008) |
| **RLS everywhere** | Middleware sets `app.current_workspace_id`; DB enforces (ADR-002) |
| **Testability** | Every external call behind interface → faked in `tests/mocks/` |
| **Observability** | Structlog + Sentry + PostHog in every service; request ID propagated |
| **Credit enforcement** | Single `credit_enforcer.py` called before LLM + every action (ADR-006) |

---

## Entry Points Summary

| App | Dev Command | Prod Entrypoint |
|-----|-------------|-----------------|
| **Frontend** | `pnpm dev --filter=frontend` | `node server.js` (Vercel) |
| **Backend API** | `uv run uvicorn app.main:app --reload` | `uvicorn app.main:app` (Railway) |
| **Backend Workers** | `uv run scripts/worker.py ingestion` | `scripts/worker.py` (Railway) |
| **LiteLLM** | `litellm --config scripts/litellm_proxy.py` | Same (Railway) |
| **Widget** | `pnpm dev --filter=widget` | `wrangler deploy` (Cloudflare) |

---

## First 10 Files to Create (Week 1)

| Priority | Path | Purpose |
|----------|------|---------|
| 1 | `package.json` + `pnpm-workspace.yaml` | Monorepo foundation |
| 2 | `packages/shared/src/schemas/` | Zod/Pydantic parity (workspace, knowledge, chat) |
| 3 | `apps/backend/app/config.py` | All 35 env vars validated |
| 4 | `apps/backend/app/database.py` | Async SQLAlchemy + base model |
| 5 | `apps/backend/app/security.py` | Clerk JWT + `get_current_workspace` |
| 6 | `apps/backend/app/middleware.py` | Request ID + `SET LOCAL app.current_workspace_id` |
| 7 | `apps/backend/alembic/env.py` | Async migration runner |
| 8 | `apps/backend/scripts/migrate.py` | Wrapper that blocks production |
| 9 | `apps/backend/scripts/doctor.py` | Health checks for all 16 services |
| 10 | `apps/frontend/src/lib/api.ts` | Axios instance with auth interceptor |

---

## References

- TECH_DESIGN.md §7.1 (Monorepo layout), §8 (Folder Structure), §10.2 (Deployment targets)
- ADR-001 (Monorepo with three deployables)
- ADR-002 (RLS context in middleware)
- ADR-005 (BullMQ workers as separate services)
- ADR-006 (Credit enforcement in services)
- ADR-007 (Vercel/Railway/Cloudflare hosting)