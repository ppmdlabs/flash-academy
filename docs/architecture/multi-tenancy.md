# Multi-Tenancy

> Status: scaffold — finalize the isolation strategy before the first tenant-aware module ships.

## Principle

**Single-tenant in behavior, multi-tenant in structure.** The system runs for Flash Academy (tenant #1) today, but data, modules, and APIs are designed so additional tenants require only **Tier 3** changes.

## Tenant context

<!-- TODO: how a tenant is identified per request (header / subdomain / token claim),
     how tenant context propagates through the modular monolith, and where it is resolved. -->

## Data isolation

The system uses a single Postgres database with [schema-per-module](../data/data-architecture.md). The tenant-isolation approach within that model is to be decided and recorded as an ADR.

<!-- TODO: choose and document — e.g. tenant_id discriminator column vs schema-per-tenant vs hybrid.
     Capture the decision in docs/decisions/. -->

## Tier boundaries and tenancy

- **Tier 1 (Platform)** and **Tier 2 (Domain)** are **tenant-agnostic** — no tenant-specific logic.
- **Tier 3 (Tenant)** holds all per-tenant configuration and customization.

See [tiered architecture](tiered-architecture.md) for the dependency rules.

## Related

- [Vision & roadmap](../overview/vision.md)
- [Data architecture](../data/data-architecture.md)
