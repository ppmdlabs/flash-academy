# Product Vision & Roadmap

> Status: scaffold — fill in incrementally.

## Why this exists

Flash Academy is a tennis sports facility. This product manages the day-to-day operation of that facility. From day one it is architected so the same system can serve **many** facilities — Flash Academy is simply **tenant #1**.

## Guiding principle

**Single-tenant in behavior, multi-tenant in structure.**

- *Behavior*: today the running system serves one tenant; the experience is tailored to Flash Academy.
- *Structure*: the codebase, data model, and module boundaries assume multiple tenants so onboarding tenant #2 is a configuration exercise, not a rewrite.

## Roadmap

| Phase | Goal | Tenancy |
|-------|------|---------|
| 1 | Run Flash Academy's facility operations | Single tenant live, multi-tenant structure in place |
| 2 | Harden domain modules, prove tenant isolation | Onboard a second tenant (Tier 3 only) |
| 3 | Self-serve onboarding, billing | SaaS |
| 4 | Extensible platform / configuration APIs | PaaS |

<!-- TODO: expand each phase with concrete capabilities and success criteria. -->

## Related

- [Architecture overview](../architecture/overview.md)
- [Multi-tenancy strategy](../architecture/multi-tenancy.md)
