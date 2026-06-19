# Multi-Tenancy

> Status: isolation strategy decided ([ADR-0003](../decisions/0003-tenant-isolation-tenant-id-rls.md)); propagation mechanics being built out.

## Principle

**Single-tenant in behavior, multi-tenant in structure.** The system runs for Flash Academy (tenant #1) today, but data, modules, and APIs are designed so additional tenants require only **Tier 3** changes.

## Tenant context

Tenant identity is resolved **once at the request boundary**, from the authenticated principal's **tenant claim**, into a request-scoped tenant context. A platform-level transaction interceptor then binds it to the database session per transaction via `SET LOCAL app.current_tenant = …`, so:

- The value is scoped to the transaction and **cleared automatically on commit/rollback** — required for safety behind a connection pool.
- Module code never reads or sets tenant context by hand; isolation is enforced underneath it (see [Data isolation](#data-isolation)).

Work that has **no inbound request** — background jobs, async domain-event handlers — must establish tenant context explicitly before touching tenant-scoped data.

The **resolver and the tenant claim are now designed** ([ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md)): each tenant has its own subdomain; the edge resolves the subdomain to a tenant (via [`tenants.resolveBySlug`](../tiers/tier-1-platform/tenants/README.md)) **before** authentication, then the user authenticates *within* that tenant. Authentication ([`iam`](../tiers/tier-1-platform/iam/README.md)) issues a principal carrying `user_id`, `tenant_id`, and `roles`; the interceptor above reads `tenant_id` from that validated principal. Identity is **siloed per tenant** — a user account belongs to exactly one tenant.

## Data isolation

The system uses a single Postgres database with [schema-per-module](../data/data-architecture.md). Within that model, tenants are isolated by a **`tenant_id` discriminator column enforced by Postgres Row-Level Security (RLS)** — see **[ADR-0003](../decisions/0003-tenant-isolation-tenant-id-rls.md)** for the full rationale and trade-offs.

- Every **tenant-scoped** table carries a non-null `tenant_id`; RLS is **enabled and forced**, with policies filtering on `current_setting('app.current_tenant')`.
- The application connects through a role **without `BYPASSRLS`**, so RLS is the real isolation boundary — a missing `WHERE tenant_id` clause cannot leak data across tenants.
- **Global / platform** tables that are not tenant-scoped (e.g. the tenant registry) carry no `tenant_id` and no RLS.

See [data architecture](../data/data-architecture.md#multi-tenant-data-isolation) for the data-layer view.

## Tier boundaries and tenancy

- **Tier 1 (Platform)** and **Tier 2 (Domain)** are **tenant-agnostic in behavior** — no tenant-specific logic or branching. They still carry `tenant_id` and inherit RLS; that is *structural*, not behavioral, and does not violate tenant-agnosticism.
- The tenant-isolation **mechanism** (context resolution, the `SET LOCAL` interceptor, RLS conventions) is a cross-cutting **Tier 1** platform concern, applied uniformly.
- **Tier 3 (Tenant)** holds all per-tenant **configuration and customization**.
- **Onboarding a tenant** inserts rows (a new `tenant_id`) plus Tier 3 config — it never changes Tier 1/2 schema or logic.

See [tiered architecture](tiered-architecture.md) for the dependency rules.

## Two planes

There are two distinct identity/access planes ([ADR-0004 §7](../decisions/0004-tenants-iam-identity-rbac.md)):

- **Tenant plane** — a tenant's own Owner/Coach/Player. Siloed, tenant-scoped identity in [`iam`](../tiers/tier-1-platform/iam/README.md), RLS-enforced. **This is what the design above covers.**
- **Control plane** — Flash Inc.'s own operators/support who oversee *all* tenants: a separate, global identity population with cross-tenant access via tenant impersonation or the elevated read path [ADR-0003](../decisions/0003-tenant-isolation-tenant-id-rls.md) foresaw. **Explicitly deferred** to its own later ADR/module — it is additive and does not change the siloed tenant model.

## Related

- [Vision & roadmap](../overview/vision.md)
- [Data architecture](../data/data-architecture.md)
