# Tech Stack

> Status: scaffold — pin versions as the build is set up.

## Backend

| Concern | Choice | Notes |
|---------|--------|-------|
| Language / runtime | Java (version TBD) | <!-- TODO --> |
| Framework | Spring Boot | Modular monolith |
| Database | PostgreSQL | Single DB, schema-per-module |
| Persistence | TBD (Spring Data JPA / JOOQ / …) | <!-- TODO --> |
| Migrations | **Flyway** | Per-module migrations — also add `tenant_id` + RLS on tenant-scoped tables; see [data architecture](../data/data-architecture.md) |
| Tenant isolation | **`tenant_id` + Postgres RLS** | Single DB; RLS-enforced, app role without `BYPASSRLS` — see [ADR-0003](../decisions/0003-tenant-isolation-tenant-id-rls.md) |
| Identity & access | **Pluggable `Authenticator` + generic RBAC** | Provider TBD (later ADR); siloed tenant-scoped identity, roles-as-data — see [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md), [`iam`](../tiers/tier-1-platform/iam/README.md) |
| Module framework | **Spring Modulith** | Enforces module boundaries and tier dependency direction; provides the event publication registry and module docs |
| Build | **Gradle, single module** | Tier-namespaced packages; split into subprojects deferred — see [ADR-0002](../decisions/0002-module-boundary-enforcement.md) |

## Boundary enforcement

How the [architecture invariants](../decisions/0001-modular-monolith-tiered-architecture.md) are made executable — see [ADR-0002](../decisions/0002-module-boundary-enforcement.md) for the full rationale.

Modules live in tier-namespaced packages (`com.flashacademy.{platform,domain,tenant}.<module>`); Spring Modulith's `verify()` test, run in CI, enforces the rules.

| Concern | Enforced by | How |
|---------|-------------|-----|
| Tier dependency direction (`1 → 2 → 3`, never upward) | **Spring Modulith** | Per-module `allowedDependencies` — a tier-1 module cannot declare a dependency on tier-2/3. |
| Module boundaries (public API / events only, no reaching into internals) | **Spring Modulith** | `verify()` module test + `internal`-package convention. |
| Schema-per-module migrations | **Flyway** | Per-module migration locations; each module owns its schema and history. |

Multi-module Gradle and ArchUnit are deferred until a concrete trigger — see [ADR-0002](../decisions/0002-module-boundary-enforcement.md).

## Cross-cutting

**Tenant context** is resolved from the authenticated principal's tenant claim at the request boundary and bound to each DB transaction via `SET LOCAL app.current_tenant`, backing the RLS isolation above — see [multi-tenancy](multi-tenancy.md#tenant-context).

**Identity & access** ([ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md), [`iam`](../tiers/tier-1-platform/iam/README.md)): credential verification is hidden behind a provider-agnostic `Authenticator` (concrete provider — self-managed vs external IdP — deferred to a later ADR), and authorization is generic RBAC with roles-as-data. The fixed contract now is the **principal/claims** (`user_id`, `tenant_id`, `roles`), which feeds the tenant interceptor above.

<!-- TODO: API style (REST/GraphQL), validation, observability, testing approach. -->

## Related

- [Architecture overview](overview.md)
- [Data architecture](../data/data-architecture.md)
