# Module: iam

- **Tier:** 1 — Platform
- **Schema:** `iam` (matches module name)
- **Status:** in design
- **Owner:** TBD

## Purpose & responsibilities

Owns **identity and access** for the tenant plane: siloed tenant-scoped **accounts**, the **credential** boundary (authentication), and generic **RBAC** (authorization). See [ADR-0004](../../../decisions/0004-tenants-iam-identity-rbac.md).

Three concerns are kept distinct (decision 4 of ADR-0004):

- **Authentication** — *who you are.* A `UserAccount` + a `Credential` verified behind a provider-agnostic `Authenticator`.
- **Authorization** — *what you may do.* Roles, permission keys, and assignments — all **data**, not code.
- **Domain persona** — *what you are in the sport* — is **not** here. A Coach's coaching profile or a Player's membership lives in future **Tier 2** modules, linked to a `UserAccount` **by identifier**.

Identity is **siloed**: a `UserAccount` belongs to exactly one tenant, is private to it, and email is unique **per tenant**. There is no cross-tenant account.

**Not responsible for:** the tenant registry (that is [`tenants`](../tenants/README.md)); any sports-domain concept; the **control plane** (Flash Inc. operator identity) — explicitly deferred ([ADR-0004 §7](../../../decisions/0004-tenants-iam-identity-rbac.md)). `iam` never learns the word "tennis"; `Owner`/`Coach`/`Player` appear only as seeded role data, not as code.

## Domain model

```mermaid
classDiagram
    class UserAccount {
        +UUID id
        +UUID tenantId
        +String email
        +String displayName
        +UserStatus status
    }
    class Credential {
        +UUID id
        +UUID userId
        +CredentialType type
        +String secretHash
        +String externalSubject
    }
    class Role {
        +UUID id
        +String key
        +String name
    }
    class RolePermission {
        +String permissionKey
    }
    class RoleAssignment {
        +UUID userId
        +UUID roleId
    }
    class Principal {
        +UUID userId
        +UUID tenantId
        +Set~String~ roles
    }
    UserAccount "1" --> "0..*" Credential : verified behind Authenticator
    UserAccount "1" --> "0..*" RoleAssignment
    Role "1" --> "0..*" RoleAssignment
    Role "1" --> "0..*" RolePermission
    UserAccount ..> Principal : authenticate() yields
```

- **`UserAccount`** — aggregate root; the siloed, tenant-scoped identity.
- **`Credential`** — the authentication secret, kept behind an `Authenticator` so the concrete provider (password, external IdP) is pluggable and deferred.
- **`Role` / `RolePermission` / `RoleAssignment`** — generic RBAC. `Owner`/`Coach`/`Player` are seeded `Role` rows per tenant.
- **`Principal`** — the authenticated claims contract (`user_id`, `tenant_id`, `roles`) that feeds the [tenant-context interceptor](../../../architecture/multi-tenancy.md#tenant-context).

## Database schema

This module owns schema `iam`. No other module accesses it directly. Every table is **tenant-scoped** (`tenant_id` + RLS per [ADR-0003](../../../decisions/0003-tenant-isolation-tenant-id-rls.md)) — there is no global table here; the global registry lives in [`tenants`](../tenants/README.md).

See [`schema.md`](schema.md) for the full table-level design.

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
        text status
    }
    role {
        uuid id PK
        uuid tenant_id
        text key
    }
```

## Public interface

### Commands / Queries (synchronous API)

| Operation | Type | Description |
|-----------|------|-------------|
| `authenticate(credentials)` | query | Verify credentials (within the resolved tenant) and return a `Principal` carrying `user_id`, `tenant_id`, `roles`. |
| `getPrincipal(userId)` | query | Resolve a user's current principal/claims. |
| `hasPermission(userId, permissionKey)` | query | Authorization check against the user's roles' permission keys. |
| `rolesOf(userId)` | query | The roles assigned to a user. |
| `inviteUser(email, displayName)` / `registerUser(...)` | command | Create a siloed account in the current tenant. |
| `assignRole(userId, roleId)` | command | Grant a role to a user. |
| `revokeRole(userId, roleId)` | command | Remove a role from a user. |
| `seedDefaultRoles(tenantId)` | command | Seed Owner/Coach/Player default roles for a tenant (invoked on `TenantProvisioned`). |

### Domain events

| Event | Published / Consumed | When / Why |
|-------|----------------------|------------|
| `UserRegistered` | published | An account was created. |
| `RoleAssigned` | published | A role was granted — the seam a future `coaching` module reacts to (`role=Coach` → provision a coaching profile) without `iam` knowing what a Coach is. |
| `RoleRevoked` | published | A role was removed; downstream personas react. |
| `UserDeactivated` | published | An account was deactivated; downstream modules revoke access. |
| `TenantProvisioned` | consumed | From [`tenants`](../tenants/README.md) → seed Owner/Coach/Player default roles for the new tenant. |

## Dependencies

| Depends on | Tier | Why |
|------------|------|-----|
| [`tenants`](../tenants/README.md) | 1 — Platform | Validate/resolve `tenant_id` against the registry. Acyclic **intra-Tier-1** dependency — allowed; only *cross-tier upward* deps are forbidden. See [tiered architecture](../../../architecture/tiered-architecture.md#dependencies-within-a-tier). |

## Open questions

- Concrete authentication provider behind `Authenticator` (self-managed Spring Authorization Server vs external IdP) — its own ADR.
- Permission-key naming convention, and which module owns each key.
- MFA, password reset, and invitation/expiry flows.
