# 0002 — Module-boundary enforcement strategy

- **Status:** Accepted
- **Date:** 2026-06-19

## Context

[ADR-0001](0001-modular-monolith-tiered-architecture.md) commits us to a modular monolith with two boundary rules that must hold at all times:

1. **Tier dependency direction** — a strict one-way flow `Tier 1 → Tier 2 → Tier 3`; no tier may depend upward.
2. **Module boundaries** — modules communicate only through explicit public interfaces / domain events, never by reaching into another module's schema or internals.

Boundaries that are only documented erode. We want them enforced by tooling so a violation fails the build rather than slipping through review — while keeping build ceremony low and boundaries cheap to refactor, since the design is still fluid and modules will move between tiers as it settles.

ADR-0001 left "boundary-enforcement tooling" as an open follow-up; this ADR closes it.

## Decision

Build as a **single Gradle module** and enforce boundaries with **Spring Modulith** over a tier-namespaced package layout:

```
com.flashacademy.platform.<module>    // Tier 1 — Platform
com.flashacademy.domain.<module>      // Tier 2 — Domain
com.flashacademy.tenant.<module>      // Tier 3 — Tenant
```

- **Spring Modulith** treats each `<module>` package as an application module and enforces, in its `verify()` test:
  - **Module boundaries** — access only through a module's public API; internals live in `internal` sub-packages and are not reachable from other modules.
  - **Tier dependency direction** — each module declares its `allowedDependencies`, so a tier-2 module may depend on tier-1 modules but a tier-1 module cannot depend on tier-2/3.
- Spring Modulith also provides the **event publication registry** backing our domain-event communication, and generates module documentation.
- `verify()` runs in CI as a required check — this is where the rules are actually enforced.
- **Flyway** manages **schema-per-module migrations**, with per-module migration locations so each module owns its schema and migration history (see [data architecture](../data/data-architecture.md)).

**Deferred — multi-module Gradle.** A single module keeps the build simple and lets us move modules between tiers by moving packages. Splitting into per-tier or per-module Gradle subprojects (which would add compile-time isolation) is a mechanical refactor we will do only at a concrete trigger: build times start to hurt, or a module is about to be extracted into its own service.

**Deferred — ArchUnit.** Spring Modulith covers both architecture invariants, so ArchUnit is not needed for them. Its remaining value is finer-grained *stylistic/layering* rules (e.g. constructor-injection only, controllers must not call repositories directly, naming conventions). It is purely additive — test dependencies and test classes, no structural change — so we adopt it later if and when those rules are worth codifying.

## Consequences

- **Positive:** the architecture invariants from ADR-0001 become executable with a minimal toolset and almost no build ceremony. Boundaries are cheap to refactor while the design is fluid. Spring Modulith's event registry gives us a reliable async communication channel and free module documentation.
- **Negative / trade-offs:** enforcement is test-time (via `verify()` in CI) rather than compile-time, so the boundary checks must actually run to catch violations. Stylistic/layering rules are not enforced until ArchUnit is added.
- **Follow-ups (open):**
  - Define the Spring Modulith module set and each module's `allowedDependencies` as modules are created.
  - Wire Spring Modulith `verify()` into CI as a required check.
  - Settle the Flyway per-module migration layout and history-table strategy in the [data architecture](../data/data-architecture.md) doc.
  - Revisit multi-module Gradle / ArchUnit only at the concrete triggers above.
