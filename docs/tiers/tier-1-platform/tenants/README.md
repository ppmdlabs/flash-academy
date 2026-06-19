# Module: tenants

- **Tier:** 1 — Platform
- **Schema:** `tenants` (matches module name)
- **Status:** in design
- **Owner:** TBD

## Purpose & responsibilities

Owns the **global tenant registry** and the **tenant lifecycle** (provision, activate, suspend). A `Tenant` is the root that the whole multi-tenant model hangs off: RLS policies, the [tenant-context interceptor](../../../architecture/multi-tenancy.md#tenant-context), and `iam` accounts all reference a `tenant_id` that originates here.

This is the **registry carve-out** from [ADR-0003](../../../decisions/0003-tenant-isolation-tenant-id-rls.md): the registry is the one place that must be readable *before* a tenant context exists (to resolve a request's subdomain → tenant), so its table is **global — no `tenant_id`, no RLS**.

**Not responsible for:** users, credentials, or roles (that is [`iam`](../iam/README.md)); any sports-domain concept; per-tenant configuration (Tier 3). The lifecycle commands here are **control-plane operator actions** whose caller and authorization are part of the deferred control plane — see [ADR-0004 §7](../../../decisions/0004-tenants-iam-identity-rbac.md).

## Domain model

```mermaid
classDiagram
    class Tenant {
        +UUID id
        +String name
        +String slug
        +TenantStatus status
    }
    class TenantStatus {
        <<enumeration>>
        PROVISIONING
        ACTIVE
        SUSPENDED
    }
    Tenant --> TenantStatus
```

- **`Tenant`** — aggregate root. `slug` is the subdomain label used to resolve a request to its tenant at the edge (unique, global).

## Database schema

This module owns schema `tenants`. No other module accesses it directly. See ownership rules in [`docs/data/data-architecture.md`](../../../data/data-architecture.md).

The `tenant` table is **global**: it carries **no `tenant_id`** and has **no RLS** — the ADR-0003 carve-out, since it must be resolvable before tenant context is established.

```mermaid
erDiagram
    tenant {
        uuid id PK
        text name
        text slug "unique — subdomain label"
        text status "PROVISIONING | ACTIVE | SUSPENDED"
        timestamptz created_at
        timestamptz updated_at
    }
```

## Public interface

### Commands / Queries (synchronous API)

| Operation | Type | Description |
|-----------|------|-------------|
| `resolveBySlug(slug)` | query | Resolve a subdomain label to a `TenantId` at the request edge, before tenant context exists. |
| `getTenant(id)` | query | Fetch a tenant's registry record. |
| `provisionTenant(name, slug)` | command | Register a new tenant; starts in `PROVISIONING` (**control-plane operator action** — caller/authorization deferred, see [ADR-0004](../../../decisions/0004-tenants-iam-identity-rbac.md)). |
| `activateTenant(id)` | command | Transition `PROVISIONING` → `ACTIVE` once provisioning prerequisites (e.g. `iam` default-role seeding) are complete, and `SUSPENDED` → `ACTIVE` to reinstate. (**control-plane operator action** — same deferral.) |
| `suspendTenant(id)` | command | Transition `ACTIVE` → `SUSPENDED` (**control-plane operator action** — same deferral). |

### Domain events

| Event | Published / Consumed | When / Why |
|-------|----------------------|------------|
| `TenantProvisioned` | published | A tenant was registered (now in `PROVISIONING`). The seam [`iam`](../iam/README.md) consumes to seed Owner/Coach/Player default roles for the new tenant. |
| `TenantActivated` | published | A tenant became `ACTIVE` (after provisioning, or reinstated from `SUSPENDED`); downstream modules may react (e.g. unblock access). |
| `TenantSuspended` | published | A tenant was suspended; downstream modules react (e.g. block access). |

## Dependencies

This module depends on **nothing** — it is the foundational Tier-1 module (and the root other modules' `tenant_id` references).

| Depends on | Tier | Why |
|------------|------|-----|
| _none_ | — | Foundational registry; the root of the tenant model. |

## Open questions

- Tenant lifecycle states beyond provision/active/suspend (e.g. trial, archived)?
- What triggers `PROVISIONING` → `ACTIVE` — an explicit operator `activateTenant`, or an automatic transition once `iam` signals default-role seeding is complete? (The seam exists either way; the trigger is unsettled.)
- Who may call the lifecycle commands — resolved by the deferred [control-plane](../../../decisions/0004-tenants-iam-identity-rbac.md) design.
