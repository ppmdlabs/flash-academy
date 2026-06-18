# Module: <name>

- **Tier:** <1 — Platform | 2 — Domain | 3 — Tenant>
- **Schema:** `<postgres_schema_name>` (matches module name)
- **Status:** <proposed | in design | implemented>
- **Owner:** <person/team>

## Purpose & responsibilities

What this bounded context is responsible for, and — just as importantly — what it is **not**. State the ubiquitous language it owns.

## Domain model

Key aggregates, entities, and value objects.

```mermaid
classDiagram
    class AggregateRoot {
        +UUID id
    }
    %% TODO: model the aggregates, entities, value objects and their relationships
```

## Database schema

This module owns schema `<schema_name>`. No other module accesses it directly. See ownership rules in `docs/data/data-architecture.md`.

```mermaid
erDiagram
    EXAMPLE_TABLE {
        uuid id PK
        text name
    }
    %% TODO: model the tables, columns, keys and relationships within this schema
```

<!-- For larger modules, split detailed schema docs into a sibling schema.md using templates/schema.md -->

## Public interface

What this module exposes to others (respecting the tier dependency rules).

### Commands / Queries (synchronous API)

| Operation | Type | Description |
|-----------|------|-------------|
| <name> | command/query | <what it does> |

### Domain events

| Event | Published / Consumed | When / Why |
|-------|----------------------|------------|
| <Event> | published | <trigger> |
| <Event> | consumed | <reaction> |

## Dependencies

Modules/tiers this module depends on (must point downward only — see the tier rules in `docs/architecture/tiered-architecture.md`).

| Depends on | Tier | Why |
|------------|------|-----|
| <module> | <tier> | <reason> |

## Open questions

- <!-- TODO -->
