# Architecture Overview

> Status: scaffold — expand as modules are designed.

Flash Academy is built as a **modular monolith** on Spring Boot, backed by a **single Postgres** database with **schema-per-module** persistence and **Domain-Driven Design** bounded contexts. Modules are organized into three [tiers](tiered-architecture.md) with a strict one-way dependency flow.

## Why a modular monolith

- One deployable unit keeps operations simple while the product and team are small.
- Strong **module boundaries** (separate schemas, explicit interfaces) preserve the option to extract a module into a service later without a rewrite.
- DDD bounded contexts map cleanly onto modules and Postgres schemas.

## System context (C4 — Level 1)

Within a tenant, users hold one or more **authorization roles** — **Owner**, **Coach**, or **Player** (seeded per tenant; see [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md)).

```mermaid
graph TB
    owner["Owner<br/>(runs the academy)"]
    coach["Coach<br/>(coaches, manages sessions)"]
    player["Player<br/>(books, plays)"]
    system["Flash Academy<br/>(Modular Monolith)"]
    db[("Postgres<br/>(schema-per-module)")]

    owner -->|manages tenant| system
    coach -->|coaches, schedules| system
    player -->|books, views| system
    system --> db

    %% TODO: add external integrations (payments, notifications) as they are introduced
```

Identity, authentication, and these roles are owned by the Tier-1 [`tenants`](../tiers/tier-1-platform/tenants/README.md) and [`iam`](../tiers/tier-1-platform/iam/README.md) modules — see [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md).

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
- [ADR 0004 — Tenants registry & IAM](../decisions/0004-tenants-iam-identity-rbac.md)
