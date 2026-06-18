# Flash Academy — System Design

System design documentation for **Flash Academy**, a tennis sports-facility management product.

The product is built **single-tenant in behavior, multi-tenant in structure** — Flash Academy is simply tenant #1. The longer-term goal is to grow this into a **SaaS/PaaS for sports-facility management**.

## Architecture at a glance

- **Modular monolith** on Spring Boot, backed by a **single Postgres** database.
- **Schema-per-module** persistence with **Domain-Driven Design** bounded contexts.
- **Tiered layered architecture** — three tiers with a strict one-way dependency flow:

```
Tier 1 — Platform   (core, no dependencies)
        ▼
Tier 2 — Domain     (sports-domain modules, depends on Tier 1)
        ▼
Tier 3 — Tenant     (tenant-config modules, depends on Tier 1 + 2)
```

Onboarding a new tenant should change **only Tier 3**.

## Documentation map

| Area | Location | What's there |
|------|----------|--------------|
| Product vision & roadmap | [`docs/overview/vision.md`](docs/overview/vision.md) | Why this exists, the single→multi-tenant journey, SaaS/PaaS roadmap |
| Glossary | [`docs/overview/glossary.md`](docs/overview/glossary.md) | Ubiquitous language (tennis + facility + platform terms) |
| Architecture overview | [`docs/architecture/overview.md`](docs/architecture/overview.md) | Modular-monolith big picture + system context diagram |
| Tiered architecture | [`docs/architecture/tiered-architecture.md`](docs/architecture/tiered-architecture.md) | The 3-tier model and dependency rules |
| Multi-tenancy | [`docs/architecture/multi-tenancy.md`](docs/architecture/multi-tenancy.md) | Single-tenant behavior, multi-tenant structure |
| Modularity & DDD | [`docs/architecture/modularity.md`](docs/architecture/modularity.md) | Schema-per-module, bounded contexts, naming |
| Module communication | [`docs/architecture/module-communication.md`](docs/architecture/module-communication.md) | In-process APIs vs domain events |
| Tech stack | [`docs/architecture/tech-stack.md`](docs/architecture/tech-stack.md) | Spring Boot, Postgres, libraries, build |
| Data architecture | [`docs/data/data-architecture.md`](docs/data/data-architecture.md) | Single DB, schema-per-module, migrations |
| Decisions (ADRs) | [`docs/decisions/`](docs/decisions/) | Architecture Decision Records |
| Tier 1 — Platform | [`docs/tiers/tier-1-platform/`](docs/tiers/tier-1-platform/) | Core modules index |
| Tier 2 — Domain | [`docs/tiers/tier-2-domain/`](docs/tiers/tier-2-domain/) | Sports-domain modules index |
| Tier 3 — Tenant | [`docs/tiers/tier-3-tenant/`](docs/tiers/tier-3-tenant/) | Tenant-config modules index |
| Templates | [`templates/`](templates/) | Reusable module / ADR / schema templates |

## Conventions

- **Diagrams** are written as inline [Mermaid](https://mermaid.js.org/) fenced code blocks so they stay diffable and render natively on GitHub.
- This is **plain Markdown** for now — a docs-site generator can be layered on later without restructuring.

## How to add a module

1. Pick the tier the module belongs to (see [tiered-architecture.md](docs/architecture/tiered-architecture.md)).
2. Create a folder `docs/tiers/tier-<n>-<name>/<module>/` and start `README.md` from [`templates/module.md`](templates/module.md).
3. Add the module to that tier's `README.md` index.

## How to record a decision

Copy [`templates/adr.md`](templates/adr.md) into `docs/decisions/` as `NNNN-short-title.md`, increment the number, and link it from the [ADR index](docs/decisions/README.md).

See [`CLAUDE.md`](CLAUDE.md) for the full set of working rules and architecture invariants.
