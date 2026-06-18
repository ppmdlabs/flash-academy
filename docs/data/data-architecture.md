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

The within-schema tenant isolation strategy is open — see [multi-tenancy](../architecture/multi-tenancy.md). Document the chosen approach as an ADR.

## Related

- [Modularity & DDD](../architecture/modularity.md)
- [Multi-tenancy](../architecture/multi-tenancy.md)
- [Schema template](../../templates/schema.md)
