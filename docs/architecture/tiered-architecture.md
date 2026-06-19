# Tiered Layered Architecture

Modules are organized into **three tiers** with a strict **one-way** dependency flow. This is the backbone of the system — every module belongs to exactly one tier, and dependencies may only point "downward".

## The three tiers

| Tier | Name | Contains | May depend on | Tenant-aware? |
|------|------|----------|---------------|---------------|
| 1 | **Platform** | Core, reusable capabilities (e.g. identity, tenancy primitives, shared kernel) | **Nothing** — fully independent | No |
| 2 | **Domain** | Sports-facility domain modules (the business) | **Tier 1 only** | No (tenant-agnostic) |
| 3 | **Tenant** | Tenant-specific configuration & customization | **Tier 1 and Tier 2** | Yes |

## Dependency rule

```mermaid
graph TD
    subgraph T3["Tier 3 — Tenant (per-tenant config)"]
        t3[Tenant modules]
    end
    subgraph T2["Tier 2 — Domain (sports business)"]
        t2[Domain modules]
    end
    subgraph T1["Tier 1 — Platform (core, independent)"]
        t1[Platform modules]
    end

    t3 --> t2
    t3 --> t1
    t2 --> t1

    classDef tier fill:#f5f5f5,stroke:#333;
    class t1,t2,t3 tier;
```

**Invariant:** dependencies flow `Tier 1 → Tier 2 → Tier 3` (arrows above point from dependant to dependency). A module must **never depend upward**:
- Tier 1 references neither Tier 2 nor Tier 3.
- Tier 2 references only Tier 1.
- Tier 3 references Tier 1 and Tier 2.

### Dependencies within a tier

The "never depend upward" rule forbids **cross-tier upward** dependencies only. **Acyclic dependencies *between modules of the same tier* are allowed.** For example, the Tier-1 [`iam`](../tiers/tier-1-platform/iam/README.md) module depends on the Tier-1 [`tenants`](../tiers/tier-1-platform/tenants/README.md) module to resolve `tenant_id` — both are Tier 1, the dependency is one-way, and it does not cross a tier boundary, so it is legal. Cycles between modules (in any tier) remain forbidden. See [ADR-0004](../decisions/0004-tenants-iam-identity-rbac.md).

## What changes when onboarding a new tenant

Only **Tier 3** changes. Tiers 1 and 2 are tenant-agnostic and are reused as-is.

```mermaid
graph LR
    t1["Tier 1 — Platform<br/>(reused unchanged)"]
    t2["Tier 2 — Domain<br/>(reused unchanged)"]
    t3a["Tier 3 — Flash Academy<br/>(tenant #1 config)"]
    t3b["Tier 3 — New Tenant<br/>(tenant #2 config)"]

    t1 --- t2
    t2 --- t3a
    t2 --- t3b
```

## Tier indexes

- [Tier 1 — Platform](../tiers/tier-1-platform/README.md)
- [Tier 2 — Domain](../tiers/tier-2-domain/README.md)
- [Tier 3 — Tenant](../tiers/tier-3-tenant/README.md)

## Related

- [Architecture overview](overview.md)
- [Multi-tenancy](multi-tenancy.md)
- [ADR 0001 — Modular monolith & tiered architecture](../decisions/0001-modular-monolith-tiered-architecture.md)
