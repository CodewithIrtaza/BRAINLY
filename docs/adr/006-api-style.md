# ADR-006: API Style — REST + OpenAPI 3.1 + SSE Streaming + RFC 9457 Errors

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly needs: type-safe contracts between frontend/backend/widget, streaming responses for chat widget, standard error handling, pagination, rate limiting headers, idempotency. Team of 2, 8-week MVP.

## Options Considered

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **REST + OpenAPI 3.1 + SSE** (Chosen) | Standard REST, OpenAPI spec, SSE for streaming, custom error format | Universal tooling; type generation; streaming works; simple | SSE not bidirectional; OpenAPI 3.1 SSE support limited |
| **GraphQL** | Single endpoint, flexible queries | Frontend controls data; subscriptions for streaming | Overkill; N+1 risk; streaming complex; learning curve |
| **tRPC** | Type-safe RPC, TypeScript end-to-end | Incredible DX; no schema drift | TypeScript-only (backend is Python); no streaming; vendor lock-in |
| **gRPC + Connect/REST** | Binary protocol, codegen | Fast; streaming native; multi-lang | Complex tooling; browser support via Connect only; overkill |
| **WebSocket** | Bidirectional streaming | True duplex | Connection management; proxy issues; overkill for chat |

## Decision

**REST API with OpenAPI 3.1, Server-Sent Events (SSE) for streaming, RFC 9457-inspired error format, cursor-based pagination, idempotency keys.**

### API Contract (OpenAPI 3.1)

- **Source of truth:** FastAPI auto-generates OpenAPI from Pydantic models + route decorators
- **Shared types:** `packages/shared` exports Zod schemas (frontend) and Pydantic models (backend) from single source
- **Versioning:** URL prefix `/v1/`; backward-compatible changes only; new version = `/v2/`

### Streaming (Widget Chat)

- **Endpoint:** `POST /v1/widget/chat` with `Accept: text/event-stream`
- **Protocol:** SSE (`text/event-stream`), events: `token`, `citation`, `tool_call`, `tool_result`, `done`, `error`
- **Heartbeat:** `: ping\n\n` every 15s to prevent proxy timeouts
- **Reconnection:** Widget stores `conversation_id` + `last_event_id`; reconnects with `Last-Event-ID` header

### Error Format (RFC 9457 Inspired)

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Try again in 30 seconds.",
    "details": { "retry_after": 30, "limit": 10, "window": "1m" }
  }
}
```

**Standard Error Codes:** `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `VALIDATION_ERROR`, `RATE_LIMITED`, `CREDITS_EXHAUSTED`, `GUARDRAIL_BLOCKED`, `INTEGRATION_ERROR`, `LLM_UNAVAILABLE`, `INTERNAL_ERROR`

### Pagination

- **Cursor-based:** `?cursor=<opaque>&limit=50` → response: `{ "data": [], "next_cursor": "..." }`
- **No offset:** Prevents drift on concurrent writes; works with real-time data

### Idempotency

- **Header:** `Idempotency-Key: <uuid-v4>` (client-generated)
- **Scope:** Per workspace + endpoint + key
- **TTL:** 24 hours (Redis `SETNX` with TTL)
- **Required on:** All mutating endpoints (`POST/PUT/PATCH/DELETE`) except `/widget/chat` and webhooks
- **Conflict:** Same key + different payload → `409 CONFLICT`

### Rate Limit Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 97
X-RateLimit-Reset: 1701432000
Retry-After: 30  (on 429)
```

### Auth

- **Dashboard/API:** `Authorization: Bearer <clerk_session_token>` (JWT)
- **Widget:** `widget_id` in body/query (public, resolved to workspace internally)
- **Webhooks:** Signature verification (Paddle, WhatsApp, Clerk) — no auth header

## Consequences

### Positive
- **Type safety:** Pydantic (backend) ↔ Zod (frontend) ↔ OpenAPI (docs) — single source
- **Streaming works:** SSE is simple, works over HTTP/2, supported everywhere (including Cloudflare Workers)
- **Standard tooling:** OpenAPI → client generation, mock servers, contract testing (Schemathesis)
- **Simple mental model:** REST is well-understood; easy to debug with curl/Postman

### Negative
- **SSE limitations:** Unidirectional (server→client); no binary data; connection limits per browser (6/host)
- **OpenAPI 3.1 SSE support:** Limited; custom `x-streaming` extension needed for docs
- **Over-fetching:** REST endpoints may return more data than needed (mitigated: sparse fieldsets `?fields=`)

## Revisit When

- Frontend needs complex nested queries → evaluate GraphQL for specific subdomains
- Real-time bidirectional needed (collaborative editing) → add WebSocket for that feature only
- Mobile app → same REST API works; consider tRPC if TypeScript backend

## References

- TECH_DESIGN.md §4.2 (API Contract), §4.3 (Request/Response Shapes), §6 (Billing Design)
- PRD §5.1 B19 (Rate limiting), S3 (Streaming responses), S7 (Per-conversation rate limiting)
- RFC 9457: https://www.rfc-editor.org/rfc/rfc9457
- FastAPI OpenAPI: https://fastapi.tiangolo.com/tutorial/metadata/