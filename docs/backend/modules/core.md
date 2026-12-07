---
sidebar_position: 6
---

# Core

The shared module every other module builds on: cross-module contracts
(events, gateways, DTOs), country data, idempotency support — and the
multi-tenancy runtime that scopes every store-owned query.

## Tables

| Table                   | Description                               |
| ----------------------- | ----------------------------------------- |
| `core_idempotency_keys` | Idempotency keys for safe request retries |

## Tenancy runtime

Core hosts the machinery described in [Multi-tenancy](/architecture/multi-tenancy):
the two-stage tenant-resolution middleware, the `TenantContext` modes
(tenant / central / inactive), the fail-closed global scope that filters
reads and stamps `tenant_id` on writes, and the registered central
operations that are the only code allowed to run outside a store.

## Events

Core emits `TenantResolved` once a request's store is known (the Setting
module reacts by applying that store's runtime), and it **listens to all
dispatched events** (persisting the event stream).

## Dependencies

None — Core is the dependency.
