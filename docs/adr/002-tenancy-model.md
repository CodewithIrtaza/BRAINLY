# ADR-002: Tenancy Model — Pooled Tenancy with Row-Level Security on Neon Postgres

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly targets 500 workspaces in Year 1 (100 paying). Each workspace needs strict data isolation: conversations, knowledge, billing, analytics must never leak across workspaces. Budget is $0 upfront — free tiers only.

## Options Considered

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **1. Separate Database per Workspace** | Neon project per workspace, or separate schema | Perfect isolation; simple mental model | Cost explodes (Neon free tier = 1 project); connection pooling nightmare; migration chaos |
| **2. Shared Database, Application-Layer Filters** | Single DB, every query adds `WHERE workspace_id = ?` | Simple to understand; one DB | Easy to forget filter; SQL injection risk; no defense-in-depth |
| **3. Pooled Tenancy + RLS** (Chosen) | Single Neon DB, `workspace_id` on every table, Row-Level Security policies | DB-enforced isolation; zero-trust; free tier supports; performant with indexes | Requires discipline (SET LOCAL per request); migration complexity for RLS |

## Decision

**Pooled tenancy on a single Neon Postgres database with Row-Level Security (RLS) on every tenant table.**

### Implementation

1. **Every tenant table has `workspace_id UUID NOT NULL REFERENCES workspaces(id)`**
2. **RLS policy on each table:**
   ```sql
   ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
   CREATE POLICY conversations_isolation ON conversations
     USING (workspace_id = current_setting('app.current_workspace_id')::uuid)
     WITH CHECK (workspace_id = current_setting('app.current_workspace_id')::uuid);
   ```
3. **FastAPI middleware:** On each authenticated request, extract `workspace_id` from Clerk JWT → `SET LOCAL app.current_workspace_id = '<workspace_id>';`
4. **Widget requests:** Resolve `widget_id` → `workspace_id` internally, set same context.
5. **Background workers:** Job payload includes `workspace_id`; worker sets RLS context before processing.

### Backstops

- **CI linter rule:** Every `SELECT/INSERT/UPDATE/DELETE` on tenant tables must reference `workspace_id` (via RLS context or explicit parameter)
- **Integration tests:** Cross-workspace query attempts must return zero rows
- **Penetration test:** Attempt RLS bypass via SQL injection, session manipulation

## Consequences

### Positive
- **Zero-trust isolation:** Database enforces it; application bugs cannot leak data
- **Cost-effective:** Single Neon project (free 0.5 GB) handles all 500 workspaces
- **Operational simplicity:** One DB to monitor, backup, migrate, scale
- **Neon branching:** Preview deploys get isolated DB branches automatically

### Negative
- **RLS discipline required:** Every code path must set `app.current_workspace_id`
- **Migration complexity:** Adding RLS to existing tables requires careful expand-then-contract
- **Debugging:** Queries in psql need `SET app.current_workspace_id = '...';` to see data

## Revisit When

- Workspace count exceeds 5,000 (Neon compute/storage limits)
- Enterprise customer demands dedicated database (data residency)
- RLS performance degrades (unlikely with proper indexes; pgvector HNSW is per-workspace)

## References

- TECH_DESIGN.md §2 (Tenancy & Auth), §4.1 (Core Tables), §9 (Database)
- PRD §2.1 (Multi-Workspace per Account), §6.9 stories 28-30 (Data Isolation)
- Supabase Postgres Best Practices: `security-rls-policies.md`, `schema-tenant-isolation.md`