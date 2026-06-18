# Tech Stack

> Status: scaffold — pin versions as the build is set up.

## Backend

| Concern | Choice | Notes |
|---------|--------|-------|
| Language / runtime | Java (version TBD) | <!-- TODO --> |
| Framework | Spring Boot | Modular monolith |
| Database | PostgreSQL | Single DB, schema-per-module |
| Persistence | TBD (Spring Data JPA / JOOQ / …) | <!-- TODO --> |
| Migrations | TBD (Flyway / Liquibase) | Per-module migrations — see [data architecture](../data/data-architecture.md) |
| Module structure | TBD (Spring Modulith / multi-module Gradle/Maven) | Enforce tier & module boundaries |
| Build | TBD (Gradle / Maven) | <!-- TODO --> |

## Cross-cutting

<!-- TODO: auth, API style (REST/GraphQL), validation, observability, testing approach. -->

## Related

- [Architecture overview](overview.md)
- [Data architecture](../data/data-architecture.md)
