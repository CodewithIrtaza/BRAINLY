# ADR-003: Auth & Authorization — Clerk + JWT + Server-Side RBAC

**Date:** 2026-12-01  
**Status:** Accepted  
**Deciders:** Founder (Technical)

## Context

Brainly needs: email/password + Google OAuth + 2FA (TOTP), multi-workspace per account, role-based access (Owner, Admin, Editor, Viewer, Agent), session management. Team of 2, $0 budget, 8-week MVP.

## Options Considered

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **1. Roll Own Auth (NextAuth.js + DB)** | Custom credentials, OAuth, 2FA, sessions in Neon | Full control; no vendor | High risk (security); 2-3 weeks to build right; MFA/device tracking complex |
| **2. Clerk** (Chosen) | Hosted auth: email/password, Google OAuth, 2FA, orgs, webhooks, session mgmt | Battle-tested; free 10K MAU; handles MFA, device tracking, SCIM, webhooks; 1-day integration | Vendor dependency; cost at scale ($25/mo after 10K MAU) |
| **3. Supabase Auth** | Built into Supabase (but we use Neon) | Integrated if using Supabase | Conflicts with Neon choice; less mature org/MFA features |
| **4. Auth0 / Firebase Auth** | Enterprise-grade auth | Feature-rich | Expensive free tiers; overkill for MVP |

## Decision

**Use Clerk for authentication, with JWT verification in FastAPI middleware and server-side RBAC.**

### Architecture

1. **Frontend (Next.js):** `ClerkProvider` + Clerk-hosted sign-in/up pages (or embedded components)
2. **Session:** Clerk issues short-lived JWT (`session_token`) with `sub` = Clerk user ID, `org_id` = workspace ID
3. **API (FastAPI) Middleware:**
   - Verify JWT via Clerk JWKS (cached)
   - Extract `user_id` (Clerk `sub`) and `workspace_id` (from `org_id` or header)
   - `SET LOCAL app.current_workspace_id = '<workspace_id>';` for RLS
   - Attach `request.state.user_id` and `request.state.workspace_id`
4. **RBAC Enforcement:** `require_role(workspace_id, user_id, allowed_roles)` checks `workspace_members.role`
5. **2FA:** Clerk handles TOTP setup/verification; enforced at sign-in
6. **Webhooks:** Clerk → FastAPI `/webhooks/clerk` for user sync (create `users` row on first login)

### Role Matrix (Enforced Server-Side)

| Role | Workspace Settings | Knowledge | Agents | Channels | Billing | Team | Analytics | Playground |
|------|-------------------|-----------|--------|----------|---------|------|-----------|------------|
| Owner | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Admin | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Editor | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Viewer | ❌ | 👁️ | 👁️ | 👁️ | ❌ | ❌ | 👁️ | 👁️ |
| Agent | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ (Team inbox only) |

## Consequences

### Positive
- **Security:** Clerk handles password hashing, breached password detection, device tracking, attack protection
- **Speed:** Auth working in hours, not weeks
- **Compliance:** SOC 2 Type II, GDPR, CCPA handled by Clerk
- **Multi-workspace:** Clerk Organizations maps 1:1 to Brainly workspaces

### Negative
- **Vendor lock-in:** Migration off Clerk non-trivial (but standard OAuth/OIDC)
- **Cost at scale:** $25/mo after 10K MAU (Year 1 target: ~2K MAU → free)
- **Customization limits:** Hosted pages have branding constraints

## Revisit When

- MAU approaches 10K free tier limit
- Enterprise SSO/SAML required (Phase 2: Clerk supports SCIM/SAML on paid plans)
- Need passwordless authentication (magic links) — Clerk supports, just enable

## References

- TECH_DESIGN.md §2.2 (Auth Flow), §2.4 (RBAC), §8 (Environment Variables)
- PRD §5.1 B1 (Sign-up/login), B2 (Team model), B9 (2FA), B10 (RBAC)
- Clerk Docs: https://clerk.com/docs