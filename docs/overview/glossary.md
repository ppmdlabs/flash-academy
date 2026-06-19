# Glossary — Ubiquitous Language

> Status: scaffold — add terms as bounded contexts are defined. Keep definitions aligned with the language used in code and module docs.

Terms are grouped by area. When a term means different things in different bounded contexts, note the context.

## Platform terms

| Term | Definition |
|------|------------|
| Tenant | An organization using the system. Flash Academy is tenant #1. |
| Tier | One of the three architectural layers: Platform (1), Domain (2), Tenant (3). |
| Module | A bounded context with its own Postgres schema and explicit public interface. |
| `tenant_id` | Discriminator column on every tenant-scoped table identifying its owning tenant. See [ADR-0003](../decisions/0003-tenant-isolation-tenant-id-rls.md). |
| RLS (Row-Level Security) | Postgres policies that filter rows by `tenant_id` against the session's current tenant — the enforced tenant-isolation boundary. |
| Tenant context | The current tenant for a request/transaction, resolved at the boundary and bound to the DB session via `SET LOCAL app.current_tenant`. |
| Tenant slug / subdomain | The unique label identifying a tenant in its URL; resolved to a `TenantId` at the edge **before** authentication. See [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md). |
| User / Account | A `UserAccount` in [`iam`](../tiers/tier-1-platform/iam/README.md). **Siloed and tenant-scoped** — belongs to exactly one tenant, private to it, email unique per tenant. No cross-tenant account. |
| Principal | The authenticated claims contract carrying `user_id`, `tenant_id`, and `roles`; feeds the tenant interceptor. |
| Role | A generic RBAC role (roles-as-data, seeded per tenant) — *not* a hardcoded enum. Distinct from a domain persona. |
| Permission | An opaque capability key (e.g. `booking:create`) granted to a role; owned by-convention by the domain module that enforces it. |
| Owner / Coach / Player | The tenant's **authorization roles**, seeded as default `Role` data per tenant at onboarding. Distinct from **domain personas** (a Coach's coaching profile, a Player's membership) which live in Tier 2. See [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md). |
| Tenant plane / Control plane | Two identity/access planes: the **tenant plane** (a tenant's own siloed users) vs the **control plane** (Flash Inc. operators overseeing all tenants — deferred). See [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md). |

<!-- TODO -->

## Facility terms

| Term | Definition |
|------|------------|
| Facility | A physical site managed by a tenant. |
| Court | A bookable tennis court within a facility. |

<!-- TODO -->

## Sports / tennis terms

<!-- TODO: coaching, programs, sessions, membership, etc. -->

## Related

- [Modularity & DDD](../architecture/modularity.md)
