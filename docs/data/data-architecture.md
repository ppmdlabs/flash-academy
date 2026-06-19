# Data Architecture

> Status: scaffold — refine as the first schemas are designed.

## Single database, schema-per-module

The system uses **one Postgres database**. Each module owns a **dedicated schema** named after the module.

```mermaid
graph TB
    subgraph pg["Postgres (single database)"]
        s1[["schema: module_a"]]
        s2[["schema: module_b"]]
        s3[["schema: module_c"]]
    end
    %% TODO: replace with real module schemas as they are defined
```

## Ownership rules

- A module's schema is **private** to that module. No other module reads or writes it directly.
- **No cross-schema joins or foreign keys** across module boundaries. References to data owned by another module are by **identifier**, resolved through that module's public API or via domain events.
- Within its own schema, a module uses foreign keys and constraints freely.

## Migrations

- Each module manages its **own migrations** for its schema.
- Tooling (Flyway/Liquibase) and layout to be decided — see [tech stack](../architecture/tech-stack.md).

<!-- TODO: migration ordering across modules, naming, and how tier boundaries map to migration grouping. -->

## Multi-tenant data isolation

Within each module's schema, tenants are isolated by a **`tenant_id` discriminator column enforced by Postgres Row-Level Security (RLS)** — see **[ADR-0003](../decisions/0003-tenant-isolation-tenant-id-rls.md)** and [multi-tenancy](../architecture/multi-tenancy.md#data-isolation).

- **Tenant-scoped tables** carry a non-null `tenant_id` (UUID), have RLS **enabled and forced** (`ENABLE` + `FORCE ROW LEVEL SECURITY`), and a policy filtering on `tenant_id = current_setting('app.current_tenant')::uuid`. `tenant_id` leads the indexes for tenant-scoped access paths.
- **Global / platform tables** that are not tenant-scoped (e.g. the tenant registry, system reference data) carry no `tenant_id` and no RLS. Each module classifies each of its tables.
- The application connects through a **non-superuser role without `BYPASSRLS`**; a separate migration/admin role owns schema changes.
- Tenant context reaches the session via `SET LOCAL app.current_tenant`, set per transaction by a platform interceptor — see [tenant context](../architecture/multi-tenancy.md#tenant-context).

Each module's [Flyway migrations](#migrations) add `tenant_id`, enable + force RLS, and create the policy on its tenant-scoped tables; a shared convention/helper standardizes this across modules.

## Related

- [Modularity & DDD](../architecture/modularity.md)
- [Multi-tenancy](../architecture/multi-tenancy.md)
- [Schema template](../../templates/schema.md)
