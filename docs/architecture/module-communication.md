# Module Communication

> Status: scaffold — decide the default collaboration patterns and record an ADR.

Modules collaborate **only through explicit public interfaces**, never by touching another module's schema or internals. Two mechanisms are expected:

## 1. In-process API calls (synchronous)

For request/response collaboration where the caller needs an immediate result.

<!-- TODO: define the contract style (interface in the module's `api` package),
     who may call whom (respecting tier dependency rules), and error handling. -->

## 2. Domain events (asynchronous)

For decoupled notifications where modules react to things that happened.

<!-- TODO: choose the eventing mechanism (e.g. Spring application events now,
     outbox + broker later), event naming, payload conventions, and delivery guarantees. -->

## Direction rules

All collaboration must respect the [tier dependency rule](tiered-architecture.md): `Tier 1 → Tier 2 → Tier 3`, never upward. A lower tier must not call or depend on a higher tier; if a lower tier needs to trigger higher-tier behavior, it does so by **publishing an event** that the higher tier subscribes to.

## Related

- [Modularity & DDD](modularity.md)
- [Tiered architecture](tiered-architecture.md)
