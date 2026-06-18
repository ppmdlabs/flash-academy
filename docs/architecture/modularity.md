# Modularity & Domain-Driven Design

> Status: scaffold — refine conventions as the first modules are built.

## Module = bounded context

Each module is a **DDD bounded context** with:
- A clear **purpose** and ubiquitous language.
- Its own **Postgres schema** (schema-per-module).
- An explicit **public interface** — other modules may only interact through it.
- A **tier** assignment (Platform / Domain / Tenant).

## Schema-per-module

- One Postgres schema per module; the schema name matches the module name.
- A module **owns** its schema. No other module reads or writes those tables directly.
- Cross-module data access goes through the owning module's public API or domain events — never cross-schema joins. See [data architecture](../data/data-architecture.md).

## Module boundaries

<!-- TODO: define the internal package/layering convention for a module
     (e.g. api / application / domain / infrastructure), and what is public vs internal. -->

## Naming conventions

<!-- TODO: module names, schema names, event names, API/package naming. -->

## Module documentation

Every module is documented from [`templates/module.md`](../../templates/module.md) and lives under its tier:
`docs/tiers/tier-<n>-<name>/<module>/README.md`.

## Related

- [Tiered architecture](tiered-architecture.md)
- [Module communication](module-communication.md)
- [Data architecture](../data/data-architecture.md)
