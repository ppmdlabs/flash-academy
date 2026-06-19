# Architecture Decision Records (ADRs)

This folder records significant architecture decisions and the reasoning behind them. Each ADR is immutable once accepted; to change a decision, write a new ADR that supersedes the old one.

## How to add an ADR

1. Copy [`../../templates/adr.md`](../../templates/adr.md) to `NNNN-short-title.md`, using the next number in sequence.
2. Fill in **Status, Context, Decision, Consequences**.
3. Add it to the index below.

## Index

| # | Title | Status |
|---|-------|--------|
| [0001](0001-modular-monolith-tiered-architecture.md) | Modular monolith & tiered architecture | Accepted |
| [0002](0002-module-boundary-enforcement.md) | Module-boundary enforcement strategy | Accepted |
| [0003](0003-tenant-isolation-tenant-id-rls.md) | Tenant isolation via `tenant_id` + Postgres RLS | Accepted |
| [0004](0004-tenants-iam-identity-rbac.md) | Tenants registry & IAM: siloed identity + generic RBAC | Accepted |
