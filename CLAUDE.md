# CLAUDE.md — Working rules for this repository

This repo is the **system design documentation** for Flash Academy (a tennis sports-facility management product). It is **documentation only** — no application code lives here yet. Keep everything consistent with the invariants and conventions below.

## What we are building

- A product to manage the Flash Academy tennis facility, designed to grow into a **SaaS/PaaS for sports-facility management**.
- **Single-tenant in behavior, multi-tenant in structure.** Flash Academy is tenant #1. Never bake tenant-specific assumptions into Tier 1 or Tier 2.

## Architecture invariants (do not violate)

- **Modular monolith** on Spring Boot, one **Postgres** database, **schema-per-module**, **Domain-Driven Design** (each module is a bounded context).
- **Tiered layered architecture** — three tiers, strict **one-way** dependency flow:
  - **Tier 1 — Platform**: core modules. **Independent — depends on nothing.**
  - **Tier 2 — Domain**: sports-domain modules. May depend on **Tier 1 only**.
  - **Tier 3 — Tenant**: tenant-config modules. May depend on **Tier 1 and Tier 2**.
  - Dependency direction is always `1 → 2 → 3`. **Never depend upward** (Tier 1 must not reference Tier 2/3; Tier 2 must not reference Tier 3).
- **Onboarding a new tenant changes only Tier 3.** Tiers 1 and 2 stay tenant-agnostic.
- Modules communicate through **explicit public interfaces** (in-process APIs / domain events) — never by reaching into another module's schema or internals.

## Documentation conventions

- **Diagrams**: always inline **Mermaid** fenced blocks (` ```mermaid `). No binary diagram assets unless a diagram genuinely can't be expressed in Mermaid.
- **Module docs are nested under their tier**: `docs/tiers/tier-<n>-<name>/<module>/README.md`. A module is a folder so it can grow extra files (e.g. `schema.md`) over time.
- **New modules** start from [`templates/module.md`](templates/module.md); add them to the tier's `README.md` index.
- **New decisions** are recorded as ADRs from [`templates/adr.md`](templates/adr.md), numbered sequentially in `docs/decisions/`, and linked from the [ADR index](docs/decisions/README.md).
- Keep internal links **relative** so they resolve on GitHub and in IDEs.

## Where things go

```
README.md                  → entry point + documentation map
CLAUDE.md                  → this file
docs/overview/             → vision, glossary
docs/architecture/         → overview, tiered-architecture, multi-tenancy, modularity,
                             module-communication, tech-stack
docs/decisions/            → ADRs (NNNN-title.md) + index
docs/tiers/tier-1-platform → core module docs + index
docs/tiers/tier-2-domain   → sports-domain module docs + index
docs/tiers/tier-3-tenant   → tenant-config module docs + index
docs/data/                 → data architecture (single DB, schema-per-module)
templates/                 → module.md, adr.md, schema.md
```

## Working style

- This is incremental. Most files are scaffolds with `TODO` markers — fill them in as the design matures rather than inventing detail prematurely.
- When you add real design content, update the relevant index/README and add an ADR if a non-obvious decision was made.
