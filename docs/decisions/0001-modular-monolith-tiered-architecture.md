# 0001 — Modular monolith & tiered architecture

- **Status:** Accepted
- **Date:** 2026-06-18

## Context

We are building a management product for the Flash Academy tennis facility, intended to grow into a SaaS/PaaS for sports-facility management. Flash Academy is tenant #1, but the system must be **multi-tenant in structure** while remaining **single-tenant in behavior** initially. We need a structure that:

- keeps operations and the codebase simple while the team and product are small,
- enforces strong boundaries so the design stays clean and modules could later be extracted into services,
- separates reusable platform capabilities from sports-domain logic and from per-tenant customization,
- ensures onboarding a new tenant does not ripple through the whole system.

## Decision

- Build a **modular monolith** on **Spring Boot**, deployed as a single unit.
- Use a **single PostgreSQL** database with **schema-per-module** persistence; each module owns its schema and is a **DDD bounded context** with an explicit public interface. No cross-schema access between modules.
- Organize modules into a **three-tier layered architecture** with a strict one-way dependency flow `Tier 1 → Tier 2 → Tier 3`:
  - **Tier 1 — Platform**: core modules, fully independent (no dependencies).
  - **Tier 2 — Domain**: sports-facility domain modules, depend on Tier 1 only.
  - **Tier 3 — Tenant**: tenant-config modules, depend on Tiers 1 and 2.
- Keep Tiers 1 and 2 **tenant-agnostic**; all per-tenant variation lives in Tier 3. **Onboarding a new tenant changes only Tier 3.**

## Consequences

- **Positive:** simple deployment; strong, enforceable boundaries; clear separation of platform/domain/tenant concerns; cheap path to multi-tenant; modules can be extracted to services later without a rewrite.
- **Negative / trade-offs:** discipline required to prevent boundary erosion (no cross-schema joins, no upward dependencies); shared runtime means a single scaling/deploy unit for now; cross-module data access has more overhead than a direct join.
- **Follow-ups (open):** within-schema tenant isolation strategy (see [multi-tenancy](../architecture/multi-tenancy.md)); module-communication mechanism for sync vs async; migration tooling and boundary-enforcement tooling (see [tech stack](../architecture/tech-stack.md)).
