# 0004 — Tenants registry & IAM: siloed identity + generic RBAC

- **Status:** Accepted
- **Date:** 2026-06-19

## Context

The client needs three roles — **Owner, Coach, Player** — but the product is designed to grow into a sports-facility SaaS ([single-tenant in behavior, multi-tenant in structure](../architecture/multi-tenancy.md)). [ADR-0001](0001-modular-monolith-tiered-architecture.md) fixes the tier model and [ADR-0003](0003-tenant-isolation-tenant-id-rls.md) fixes tenant isolation (`tenant_id` + RLS, tenant context bound per-transaction via `SET LOCAL app.current_tenant`). ADR-0003 explicitly left two things open that this ADR closes: the **tenant-claim format / request resolver** ("once auth is designed") and the **global tenant-registry** that its RLS carve-out referenced but no module yet owned.

"Owner / Coach / Player" conflates three distinct concerns — *who you are* (authentication), *what you may do* (authorization), and *what you are in the domain* (a Coach's profile, a Player's membership). Baking them together as an enum in one identity service would make the platform tennis-aware and force code changes for every new role or tenant. We also have to decide whether a person is one global identity that joins many tenants, or a separate account per tenant — a product decision, not just a technical one.

A further force: there are really **two populations of users**. A tenant's own Owner/Coach/Player, and — eventually — Flash Inc.'s own operators/support who oversee *all* tenants. Conflating them is how SaaS systems leak cross-tenant access.

## Decision

Introduce two **Tier-1 (Platform)** modules and design them now for the **tenant plane** only. Defer the control plane.

### 1. Siloed, tenant-scoped identity (tenant plane)

A `user_account` belongs to **exactly one tenant**, is created/invited by that tenant's Owner, is private to that tenant, and is never shared with or visible to another tenant. Email is unique **per tenant** (`unique (tenant_id, email)`), not globally. There is no cross-tenant identity and no auto-join.

This is the product-correct model: we give each tenant *their own system*. A person who is a Player at two academies has two accounts — which is the expected, unsurprising behavior in B2B SaaS (Slack/Linear work this way), not a limitation.

### 2. Tenant resolved at the edge, then authenticate within the tenant

Each tenant has its own URL/subdomain. The edge resolves the subdomain → tenant → sets tenant context → the user authenticates *within that tenant* (an RLS-scoped credential lookup). Authentication issues a principal/token carrying `user_id`, `tenant_id`, and `roles`. The ADR-0003 interceptor then reads `tenant_id` from that validated principal for `SET LOCAL app.current_tenant` on every subsequent transaction. **This closes the open tenant-claim / resolver follow-up from ADR-0003.**

### 3. A `tenants` module owns the global registry; `iam` depends on it

The Tier-1 **`tenants`** module owns the **global tenant registry** and lifecycle — this is the ADR-0003 registry carve-out (the `tenant` table has **no `tenant_id` and no RLS**). The Tier-1 **`iam`** module owns siloed accounts, credentials, and RBAC, and depends on `tenants` to validate/resolve `tenant_id`.

This requires a clarification of the tier rule (stated here, since ADR-0001 is immutable): **the "never depend upward" rule forbids *cross-tier* upward dependencies only. Acyclic dependencies *between modules of the same tier* are allowed** — so `iam → tenants` (both Tier 1) is legal. See [tiered architecture](../architecture/tiered-architecture.md#dependencies-within-a-tier).

### 4. Separate authentication, authorization, and domain persona

- **Authentication** (who you are) — `iam`.
- **Authorization** (what you may do) — `iam`, generic RBAC.
- **Domain persona** (a Coach's coaching profile, a Player's membership) — future **Tier 2** modules (e.g. `coaching`, `membership`), linked to the `iam` account **by identifier** (no cross-schema FK). `iam` never learns the word "tennis."

The seam: when `iam` publishes `RoleAssigned{role=Coach}`, a future `coaching` module reacts by provisioning a coaching profile — without `iam` knowing what a Coach *is*.

### 5. Authentication mechanism is abstract; provider decided later

Fix the **principal/claims contract** now; hide credential verification behind a provider-agnostic **`Authenticator`** interface. The concrete provider (self-managed Spring Authorization Server vs an external IdP) is deferred to a later ADR. This same seam keeps a future "reuse one credential across your academies" SSO feature possible as a **credential-layer change only** — the siloed account model does not change.

### 6. RBAC: roles & permissions as data

Generic `Role` / `permission_key` / `RoleAssignment` primitives. **Owner / Coach / Player are seeded default data per tenant at onboarding** (on `TenantProvisioned`), not a hardcoded enum. The platform stays domain-agnostic; new roles need no code change. A `permission_key` (e.g. `booking:create`) is an opaque capability string owned by-convention by the domain module that enforces it.

### 7. Two planes — tenant plane now, control plane deferred

- **Tenant plane** — a tenant's Owner/Coach/Player. Siloed, tenant-scoped `iam`, RLS-enforced. **This ADR designs the tenant plane (decisions 1–6).**
- **Control plane** — Flash Inc.'s operators/support who oversee *all* tenants: a separate, global identity population with cross-tenant access via tenant impersonation or the elevated read path ADR-0003 already foresaw. The control plane (operator identity, impersonation + audit, cross-tenant reporting/billing, the SaaS admin panel) is **explicitly deferred** to its own later ADR/module. Flash Academy is single-tenant today and the control plane is Phase 2/3 (SaaS) on the roadmap; it fits as an additive layer with **no change** to the siloed tenant model.

Consequently, `tenants.provisionTenant` / `suspendTenant` are **control-plane operator actions** — documented now as the registry's lifecycle API, but their caller and authorization belong to the deferred control-plane design.

## Consequences

- **Positive:**
  - Identity matches the product promise ("each tenant gets their own system"); no cross-tenant account confusion.
  - The platform stays tenant- and domain-agnostic: no tennis term and no per-tenant logic in Tier 1. New roles/tenants are data, not code.
  - The principal/claims contract unblocks the ADR-0003 interceptor and the resolver follow-up.
  - Auth provider and the entire control plane can be added later without reworking the model — clean seams (`Authenticator`, domain events, the elevated path) are reserved up front.
- **Negative / trade-offs:**
  - A person active at multiple academies maintains multiple accounts (accepted as expected B2B behavior, not solved now).
  - RBAC-as-data needs a seeding mechanism and a permission-key naming convention spanning modules — more moving parts than a hardcoded enum.
  - Designing two modules and a two-plane split up front is more upfront structure than a single "users" table — justified by the SaaS trajectory.
- **Follow-ups (open):**
  - Concrete authentication provider behind `Authenticator` (self-managed vs external IdP) — its own ADR.
  - MFA, password reset, invitation/expiry flows.
  - The **control plane**: operator identity, impersonation + audit trail, cross-tenant reporting/billing, admin panel — its own ADR/module (decision 7).
  - Permission-key naming convention and which module owns each key.
  - Future cross-academy credential reuse / SSO (credential-layer only; model unchanged).
