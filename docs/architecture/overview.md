# Architecture Overview

> Status: scaffold — expand as modules are designed.

Flash Academy is built as a **modular monolith** on Spring Boot, backed by a **single Postgres** database with **schema-per-module** persistence and **Domain-Driven Design** bounded contexts. Modules are organized into three [tiers](tiered-architecture.md) with a strict one-way dependency flow.

## Why a modular monolith

- One deployable unit keeps operations simple while the product and team are small.
- Strong **module boundaries** (separate schemas, explicit interfaces) preserve the option to extract a module into a service later without a rewrite.
- DDD bounded contexts map cleanly onto modules and Postgres schemas.

## System context (C4 — Level 1)

```mermaid
graph TB
    user["Facility staff / admin"]
    member["Member / player"]
    system["Flash Academy<br/>(Modular Monolith)"]
    db[("Postgres<br/>(schema-per-module)")]

    user -->|manages facility| system
    member -->|books, views| system
    system --> db

    %% TODO: add external integrations (payments, notifications, auth) as they are introduced
```

## Container view

See [tiered-architecture.md](tiered-architecture.md) for the module/tier container diagram and dependency rules.

## Key references

- [Tiered architecture](tiered-architecture.md)
- [Multi-tenancy](multi-tenancy.md)
- [Modularity & DDD](modularity.md)
- [Module communication](module-communication.md)
- [Tech stack](tech-stack.md)
- [Data architecture](../data/data-architecture.md)
- [ADR 0001 — Modular monolith & tiered architecture](../decisions/0001-modular-monolith-tiered-architecture.md)
