# Schema: `iam`

Detailed persistence design for the [`iam`](README.md) module. Owned exclusively by that module — see [data architecture](../../../data/data-architecture.md) for ownership rules (no cross-schema access).

Every table here is **tenant-scoped**: it carries a non-null `tenant_id` and has RLS **enabled and forced**, with a policy filtering on `tenant_id = current_setting('app.current_tenant')::uuid` — see [ADR-0003](../../../decisions/0003-tenant-isolation-tenant-id-rls.md). There is no global table in this schema; the global tenant registry lives in [`tenants`](../tenants/README.md).

## ER diagram

```mermaid
erDiagram
    user_account ||--o{ credential : "has"
    user_account ||--o{ role_assignment : "has"
    role ||--o{ role_assignment : "granted via"
    role ||--o{ role_permission : "grants"
    user_account {
        uuid id PK
        uuid tenant_id
        text email
        text display_name
        text status
        timestamptz created_at
    }
    credential {
        uuid id PK
        uuid tenant_id
        uuid user_id FK
        text type
        text secret_hash
        text external_subject
    }
    role {
        uuid id PK
        uuid tenant_id
        text key
        text name
    }
    role_permission {
        uuid tenant_id
        uuid role_id FK
        text permission_key
    }
    role_assignment {
        uuid tenant_id
        uuid user_id FK
        uuid role_id FK
    }
```

## Tables

### `user_account`

The siloed, tenant-scoped identity. Email is unique **per tenant**, not globally.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| tenant_id | uuid | not null, RLS | Owning tenant; references `tenants.tenant.id` by identifier. |
| email | text | not null, `unique (tenant_id, email)` | Login identifier within the tenant. |
| display_name | text | | |
| status | text | not null | `ACTIVE` \| `INVITED` \| `DEACTIVATED`. |
| created_at | timestamptz | not null | |

### `credential`

The authentication secret, kept behind the `Authenticator` interface so the provider is pluggable. Columns are nullable per type (`password` uses `secret_hash`; `external` uses `external_subject`).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| tenant_id | uuid | not null, RLS | Owning tenant. |
| user_id | uuid | not null, FK → `user_account.id` | Owning account (same schema, FK allowed). |
| type | text | not null | `password` \| `external`. |
| secret_hash | text | nullable | Set for `password`. |
| external_subject | text | nullable | Set for `external` (IdP subject). |

### `role`

Generic RBAC role. `Owner`/`Coach`/`Player` are seeded rows per tenant at onboarding — not an enum in code.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| tenant_id | uuid | not null, RLS | Owning tenant. |
| key | text | not null, `unique (tenant_id, key)` | Stable role key, e.g. `owner`, `coach`, `player`. |
| name | text | not null | Display name. |

### `role_permission`

Maps a role to the opaque capability strings it grants. A `permission_key` (e.g. `booking:create`) is owned by-convention by the domain module that enforces it.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| tenant_id | uuid | not null, RLS | Owning tenant. |
| role_id | uuid | not null, FK → `role.id` | |
| permission_key | text | not null, PK `(role_id, permission_key)` | Opaque capability string. |

### `role_assignment`

Grants a role to a user.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| tenant_id | uuid | not null, RLS | Owning tenant. |
| user_id | uuid | not null, FK → `user_account.id` | |
| role_id | uuid | not null, FK → `role.id` | |
|  |  | PK `(user_id, role_id)` | |

## Cross-module references

References to data owned by other modules are by **identifier only** — no foreign keys across schemas.

| Field | Refers to (module) | Resolved via |
|-------|--------------------|--------------|
| `tenant_id` (all tables) | [`tenants`](../tenants/README.md) (`tenant.id`) | `tenants` API / `TenantProvisioned` event |
| `user_account.id` (consumed elsewhere) | future Tier 2 domain modules (e.g. `coaching`, `membership`) reference *this* by id | `iam` API / `iam` domain events |

## Migrations

Per-module [Flyway migrations](../../../data/data-architecture.md#migrations) create these tables and, on every one, add `tenant_id`, `ENABLE` + `FORCE ROW LEVEL SECURITY`, and the tenant policy — via the shared `tenant_id` + RLS convention/helper (ADR-0003 follow-up). Seeding of Owner/Coach/Player default roles is **data**, applied per tenant on `TenantProvisioned`, not a schema migration.
