# Glossary — Ubiquitous Language

> Status: scaffold — add terms as bounded contexts are defined. Keep definitions aligned with the language used in code and module docs.

Terms are grouped by area. When a term means different things in different bounded contexts, note the context.

## Platform terms

| Term | Definition |
|------|------------|
| Tenant | An organization using the system. Flash Academy is tenant #1. |
| Tier | One of the three architectural layers: Platform (1), Domain (2), Tenant (3). |
| Module | A bounded context with its own Postgres schema and explicit public interface. |

<!-- TODO -->

## Facility terms

| Term | Definition |
|------|------------|
| Facility | A physical site managed by a tenant. |
| Court | A bookable tennis court within a facility. |

<!-- TODO -->

## Sports / tennis terms

<!-- TODO: coaching, programs, sessions, membership, etc. -->

## Related

- [Modularity & DDD](../architecture/modularity.md)
