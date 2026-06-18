# Schema: `<schema_name>`

Detailed persistence design for the `<module>` module. Owned exclusively by that module — see [data architecture](../docs/data/data-architecture.md) for ownership rules (no cross-schema access).

## ER diagram

```mermaid
erDiagram
    TABLE_A ||--o{ TABLE_B : "has"
    TABLE_A {
        uuid id PK
        text name
    }
    TABLE_B {
        uuid id PK
        uuid table_a_id FK
    }
    %% TODO: model the full schema
```

## Tables

### `<table_name>`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| ... | | | |

<!-- Repeat per table. -->

## Cross-module references

References to data owned by other modules are by **identifier only** — no foreign keys across schemas.

| Field | Refers to (module) | Resolved via |
|-------|--------------------|--------------|
| <field> | <module> | API / event |

## Migrations

<!-- TODO: notes on migration files and ordering for this schema. -->
