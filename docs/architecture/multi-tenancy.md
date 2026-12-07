---
sidebar_position: 2
---

# Multi-tenancy

One Baxela installation serves many independent stores. A **tenant** is a
single store business — its own catalog, orders, content, settings,
domains, payment credentials, and staff — living in the same deployment
and the same database as every other store. Isolation is row-level:
store-owned tables carry a `tenant_id` column, and a fail-closed query
scope guarantees that no request or queued job ever sees another store's
rows.

The store registry itself (tenants, domains, memberships, onboarding) is
the [Tenant module](/backend/modules/tenant); the runtime that scopes
every other module lives in [Core](/backend/modules/core).

## How a request finds its store

Every API route is classified into an **audience** (`admin`, `user`,
`public`, `webhook`, `machine`, `onboarding`), and the audience decides
which signal identifies the store:

| Signal                    | Applies to   | Notes                                                                                                                                                       |
| ------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `X-Tenant-Host`           | public, user | The storefront host the customer is on. The storefront sends the browser's `location.host` on client fetches and the request's host on server-side renders. |
| `X-Tenant-Id`             | admin        | The store selected in the admin panel. Requires an active membership; platform super-admins may select any store.                                           |
| `Host`                    | all          | Consulted when the API itself is served on a store's own domain.                                                                                            |
| `{tenantSlug}` path param | webhook      | Gateway callbacks address a store directly: `POST /payment/webhook/{tenantSlug}/{driver}`.                                                                  |
| Bearer token              | machine      | Machine tokens carry their store at issuance — headers are ignored on machine routes.                                                                       |

Two rules hold everywhere: `X-Forwarded-Host` is **never** trusted for
store identity, and a request whose store cannot be resolved fails with
`404 core.tenant.not_found` — unless the host matches the fallback list
(`TENANCY_FALLBACK_HOSTS`, `localhost,127.0.0.1` in development, empty
in production, where it maps to the default store). A **suspended**
store answers `403 core.tenant.suspended` on shopper surfaces, while
staff keep access to read and settle their affairs.

```mermaid
flowchart TD
    A[API request] --> B{Audience}
    B -- webhook --> W[tenant slug in path]
    B -- machine --> M[token's bound store]
    B -- admin --> I[X-Tenant-Id + membership check]
    B -- public / user --> H[X-Tenant-Host, then Host]
    W --> R
    M --> R
    I --> R
    H --> R
    R[Resolve tenant] --> S{Servable?}
    S -- unknown --> E404["404 core.tenant.not_found"]
    S -- suspended --> E403["403 core.tenant.suspended"]
    S -- ok --> T[TenantResolved event]
    T --> U[Store runtime applied]
```

Once resolved, the request carries its store through logging context,
cache prefixes (`t{id}:`), rate-limit keys, and the `TenantResolved`
domain event — the Setting module reacts to it by applying that store's
runtime (timezone, pricing mode, FX settings, tax context).

## Data isolation

- **Store-owned tables** — catalog, orders, payments, content, settings,
  media, and the rest — carry `tenant_id`. A global Eloquent scope
  filters every read to the resolved store and stamps every write;
  supplying an explicit foreign `tenant_id` throws, and the column is
  immutable after creation.
- **Fail-closed** — without a resolved tenant, tenant-scoped queries
  throw instead of returning unfiltered rows. Only registered central
  operations (audited, single-transaction) may run outside a store.
- **Installation-level tables** stay unscoped: user accounts, the tenant
  registry and domains, reference data (countries, currencies,
  languages), and platform-tier settings rows (`tenant_id` null).
- **Queues** snapshot the tenant context into the job and restore it per
  attempt, so one worker safely serves stores in sequence.
- **Side channels are scoped too** — realtime channels are
  `private-tenant.{tenantId}.*`, search documents carry `tenant_id` with
  the filter injected unconditionally, and idempotency keys are unique
  per store.

The guarantees are enforced, not conventional: architecture tests fail
the build on undeclared central-mode use or raw query chains that bypass
the scope, and an adversarial security gate replays forged `X-Tenant-Id`
headers, spoofed hosts, cross-store machine tokens, and mid-session
membership revocations against production-like configuration.

## Users, memberships, and roles

User accounts are global — you sign in once. What a user can do is
decided per store by a **membership** row (`active`, `invited`, or
`suspended`, with an owner flag). Roles and permissions are per-store
teams: permissions derive from route names and are seeded with
`auth:sync-permissions`, while store roles are seeded for each store at
provisioning.

A platform **super-admin** bypasses membership checks: it sees every
store in the switcher, and is the only audience for tenant administration
and the extension toggles. Regular members see only the stores they
belong to. The sign-in response returns the user's `memberships` and an
`active_tenant` when the user belongs to exactly one store.

## Domains

A store is reachable on its own domains, verified by challenge:

1. **Attach** — add the domain to the store (a domain serves exactly one
   store).
2. **Challenge** — the API issues a one-time token, stored hashed, that
   must be served at `https://{domain}/.well-known/baxela-verification.txt`
   within the TTL (`TENANCY_DOMAIN_VERIFICATION_TTL`, 48 hours).
3. **Verify** — the fetch is HTTPS-first, rejects redirects and
   non-public IPs, and compares in constant time. Failed or expired
   challenges leave the domain `pending` and re-challengeable.
4. **Release** — a released domain cannot be re-attached by another
   store until a cooling-off window passes
   (`TENANCY_DOMAIN_COOLING_OFF_DAYS`, 7 days).

One domain per store is **primary**, and in production the payment
return URL — where gateways send customers back after hosted checkout —
is derived from the primary verified domain of the order's store.

## Onboarding and store lifecycle

Store creation is self-serve: `POST /api/v1/onboarding/tenants`
(authenticated, tenant-neutral) provisions a store in one transaction —
slug, subdomain under `TENANCY_SUBDOMAIN_BASE`, seeded roles — with the
creator as owner. Each user may own a limited number of stores
(`TENANCY_MAX_TENANTS_PER_USER`, default 3), enforced under a row lock.

Super-admins can **suspend** a store (shoppers get
`core.tenant.suspended`, staff keep admin access) and reactivate it.
Deletion is soft by default; permanent deletion is a deliberate central
operation with a reason and a retention window.

## Per-store configuration

Everything a store brands itself with is per tenant:

- **Settings** — setting rows are store-owned; installation-level rows
  (`tenant_id` null) hold platform-wide values.
- **Languages & currencies** — each store enables its own list
  (`tenant_languages`, `tenant_currencies`).
- **Payment credentials** — gateway keys are encrypted per store
  (`payment_driver_credentials`) with version-stamped rotation,
  administered in the admin panel's payment settings; environment
  variables act only as a fallback for keys with no stored row.
- **Theme** — the `storefront_theme` setting, like every other setting,
  resolves per store.

## Multi-store development on localhost

Browsers resolve every `*.localhost` name to loopback, so no hosts-file
edits are needed:

- The storefront dev server serves **any** host on `:3000` —
  `a.localhost:3000` and `b.localhost:3000` are different stores.
- The API on `:8085` passes the `Host` header through, and the develop
  fallback hosts map `localhost`/`127.0.0.1` to the default store.
- The dev-only `StorefrontHostsSeeder` seeds two demo stores served on
  `a.localhost` and `b.localhost`.

```bash
curl --resolve a.localhost:8085:127.0.0.1 \
  -H 'X-Tenant-Host: a.localhost' \
  http://a.localhost:8085/api/v1/catalog/public/products
```

See [Configuration](/guide/configuration) for the `TENANCY_*` environment
variables and [Deployment](/deployment/develop-stack) for the stacks.
