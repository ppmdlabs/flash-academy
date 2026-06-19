# 0003 — Tenant isolation via `tenant_id` + Postgres Row-Level Security

- **Status:** Accepted
- **Date:** 2026-06-19

## Context

[ADR-0001](0001-modular-monolith-tiered-architecture.md) commits us to a modular monolith on a **single Postgres database** with **schema-per-module**, and to the principle **single-tenant in behavior, multi-tenant in structure**: Flash Academy is tenant #1, and additional tenants must require only Tier 3 changes. Both [multi-tenancy](../architecture/multi-tenancy.md) and [data architecture](../data/data-architecture.md) left the *within-database* tenant-isolation strategy open, to be settled here.

The candidate models were:

- **Discriminator column (`tenant_id`)** — one set of tables, every tenant-scoped row tagged with its tenant.
- **Schema-per-tenant** — a copy of each module's schema per tenant.
- **Database-per-tenant** — a separate database (or cluster) per tenant.

Schema-per-tenant and database-per-tenant give strong physical isolation but multiply migration, connection, and operational cost linearly with tenant count, and they fight our schema-per-**module** layout (we would get a schema matrix of *module × tenant*). At our stage — one live tenant, growing toward many small-to-medium tenants — that cost is not justified.

A `tenant_id` discriminator fits the single-DB model cleanly, but on its own it relies on every query remembering its `WHERE tenant_id = ?` clause. A single missed filter is a cross-tenant data leak. We want isolation that does not depend on application discipline alone.

## Decision

Isolate tenants with a **`tenant_id` discriminator column enforced by Postgres Row-Level Security (RLS)**.

### Data model

- Every **tenant-scoped** table carries a non-null `tenant_id` column.
- **Global / platform-owned** tables that are not tenant-scoped (e.g. the tenant registry itself, system reference data) do **not** carry `tenant_id` and have no RLS. Each module decides, per table, which category it is.
- `tenant_id` participates in indexes for tenant-scoped access paths (typically as the leading column).

### Enforcement — RLS as the backstop

- Tenant-scoped tables have RLS **enabled and forced** (`ENABLE` + `FORCE ROW LEVEL SECURITY`, so the table owner is also subject to policy).
- Policies filter on the current tenant taken from a session setting, e.g. `tenant_id = current_setting('app.current_tenant')::uuid`.
- The application connects through a **non-superuser role without `BYPASSRLS`**, so the policy cannot be silently skipped. A separate migration/admin role is used for schema changes.

RLS is the guarantee; the application's own `WHERE tenant_id` clauses are an optimization, not the security boundary.

### Tenant context propagation

- Tenant identity is resolved **once at the request boundary** (from the authenticated principal's tenant claim — see [tenant context](../architecture/multi-tenancy.md#tenant-context)).
- It is bound to the database session **per transaction** via `SET LOCAL app.current_tenant = …`, so the value is scoped to that transaction and **automatically cleared on commit/rollback**. This is mandatory with a connection pool — `SET LOCAL` prevents tenant context from leaking across pooled connections.
- A platform-level transaction interceptor sets this on every tenant-scoped request; module code never sets it by hand.

### Where this lives in the tier model

Tenant isolation is a **cross-cutting Tier 1 (Platform) mechanism**, applied uniformly. This does **not** break the "Tier 1/2 are tenant-agnostic" rule: `tenant_id` and RLS are *structural* — Tier 1 and Tier 2 modules carry the column and inherit the policy but contain **no tenant-specific behavior or branching**. Per-tenant *configuration and customization* still lives only in Tier 3. Onboarding a tenant inserts rows (a new `tenant_id`) and Tier 3 config — it never changes Tier 1/2 schema or logic.

### Migrations

- Each module's [Flyway per-module migrations](../data/data-architecture.md) are responsible for adding `tenant_id`, enabling + forcing RLS, and creating the policy on its tenant-scoped tables. A shared convention/helper will standardize this so every module does it the same way.

## Consequences

- **Positive:**
  - Fits the single-DB, schema-per-module model with no schema/DB matrix; cheapest operational model at our tenant scale.
  - **Defense in depth** — RLS contains a missing `WHERE` clause that would otherwise leak data across tenants.
  - Tenant onboarding stays a Tier 3 + data concern; no per-tenant provisioning of schemas or databases.
  - Tenant context is set in one place and enforced everywhere, transparently to module code.
- **Negative / trade-offs:**
  - Correctness hinges on `SET LOCAL app.current_tenant` being set for every tenant-scoped transaction and on the app role never having `BYPASSRLS`; both must be covered by tests.
  - All tenants share tables — weaker physical isolation than schema/DB-per-tenant, and a "noisy" or very large tenant is not physically partitioned.
  - RLS adds a predicate to every tenant-scoped query (planning/runtime cost) and makes cross-tenant admin/reporting queries require an explicit elevated path.
  - Background jobs, event handlers, and async work must establish tenant context explicitly since there is no inbound request to derive it from.
- **Follow-ups (open):**
  - Fix the GUC name (`app.current_tenant`) and the `tenant_id` type (UUID assumed) and record them in [data architecture](../data/data-architecture.md).
  - Build the platform transaction interceptor that issues `SET LOCAL`, and the request-boundary tenant resolver.
  - Define the Postgres role model (app role vs migration/admin role) and confirm neither app path has `BYPASSRLS`.
  - Provide the shared Flyway convention/helper for `tenant_id` + RLS so modules apply it uniformly.
  - Decide how async/background work and the (global) tenant-registry path set or bypass tenant context.
  - Note the escape hatch: a future large tenant can be promoted to schema- or database-per-tenant (hybrid) without changing the application contract — revisit only at a concrete trigger.
