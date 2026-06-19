# Tier 1 — Platform

**Core, reusable platform capabilities.** This tier is **fully independent — it depends on nothing**. It is tenant-agnostic and provides the foundation that Tiers 2 and 3 build on.

- **May depend on:** nothing.
- **Tenant-aware:** no.
- **Examples of what belongs here:** identity/authn primitives, tenancy primitives, shared kernel, cross-cutting utilities. <!-- TODO: confirm the actual module set. -->

See the [tiered architecture](../../architecture/tiered-architecture.md) for dependency rules.

## Modules

Add each module as a folder here (`<module>/README.md`) using [`templates/module.md`](../../../templates/module.md), then list it below.

| Module | Schema | Status | Summary |
|--------|--------|--------|---------|
| [tenants](tenants/README.md) | `tenants` | in design | Global tenant registry & lifecycle — the root of the multi-tenant model (no `tenant_id`/RLS). See [ADR-0004](../../decisions/0004-tenants-iam-identity-rbac.md). |
| [iam](iam/README.md) | `iam` | in design | Siloed tenant-scoped identity (accounts, credentials) + generic RBAC. Depends on `tenants`. See [ADR-0004](../../decisions/0004-tenants-iam-identity-rbac.md). |
