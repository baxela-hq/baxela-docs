---
sidebar_position: 16
---

# Tenant

Responsible for the store registry and everything around store identity:
tenants, their verified domains, user memberships, per-store language and
currency lists, and self-serve onboarding. The runtime that scopes every
other module's queries to the resolved store lives in
[Core](/backend/modules/core) — the full isolation model is documented in
[Multi-tenancy](/architecture/multi-tenancy).

## Tables

| Table                | Description                                                                     |
| -------------------- | ------------------------------------------------------------------------------- |
| `tenant_tenants`     | Stores: name, unique slug, status (`active`/`suspended`), soft deletes          |
| `tenant_domains`     | A store's domains with verification state, primary flag, and cooling-off window |
| `tenant_memberships` | User ↔ store membership: status (`active`/`invited`/`suspended`), owner flag    |
| `tenant_languages`   | The store's enabled languages                                                   |
| `tenant_currencies`  | The store's enabled currencies                                                  |

Machine tokens bind to a store through a nullable `tenant_id` on
`personal_access_tokens` — issued per store, immutable afterwards.

## Endpoints

Platform routes are super-admin-only (they pass the super-admin bypass
alone — no permission rows exist for them):

| Endpoint                                                       | Audience | Purpose                               |
| -------------------------------------------------------------- | -------- | ------------------------------------- |
| `GET/POST /tenant/admin/tenants`                               | Platform | List / create stores                  |
| `GET/PATCH/DELETE /tenant/admin/tenants/{id}`                  | Platform | Show / update / soft-delete a store   |
| `POST /tenant/admin/tenants/{id}/suspend`                      | Platform | Suspend a store (shoppers get `403`)  |
| `POST /tenant/admin/tenants/{id}/activate`                     | Platform | Reactivate a suspended store          |
| `GET/POST /tenant/admin/tenants/{id}/domains`                  | Platform | List / attach domains                 |
| `DELETE /tenant/admin/tenants/{id}/domains/{domainId}`         | Platform | Release a domain (starts cooling-off) |
| `POST /tenant/admin/tenants/{id}/domains/{domainId}/challenge` | Platform | Issue a verification token            |
| `POST /tenant/admin/tenants/{id}/domains/{domainId}/verify`    | Platform | Verify the challenge                  |

Membership routes are ordinary admin routes with permission rows
(`tenant.admin.memberships.*`), operating on the store selected via
`X-Tenant-Id`:

| Endpoint                                                 | Audience | Purpose                               |
| -------------------------------------------------------- | -------- | ------------------------------------- |
| `GET/POST /tenant/admin/memberships`                     | Admin    | List members / invite a member        |
| `POST /tenant/admin/memberships/{id}/activate`           | Admin    | Accept an invited member              |
| `POST /tenant/admin/memberships/{id}/suspend`            | Admin    | Suspend a member's access             |
| `POST /tenant/admin/memberships/{id}/transfer-ownership` | Admin    | Hand the owner flag to another member |
| `PUT /tenant/admin/memberships/{id}/roles`               | Admin    | Sync a member's roles                 |
| `DELETE /tenant/admin/memberships/{id}`                  | Admin    | Remove a member                       |

| Endpoint                   | Audience   | Purpose                                               |
| -------------------------- | ---------- | ----------------------------------------------------- |
| `POST /onboarding/tenants` | Onboarding | Self-serve store provisioning; quota-limited per user |

## Events emitted

None of its own. The tenancy runtime in Core emits `TenantResolved` once
a request's store is known — see [Core](/backend/modules/core).

## Seeders

- `TenantDatabaseSeeder` — creates the `default` store (served on the
  fallback hosts `localhost`/`127.0.0.1`), seeds its store roles, and
  grants owner memberships to the platform super-admins. **Auth must be
  seeded before Tenant** — the grants go to the super-admins that exist
  when it runs.
- `StorefrontHostsSeeder` — development/demo only: two verified demo
  stores served on `a.localhost` and `b.localhost`.
- `SeedsDefaultTenant` — concern that wraps a store-owned data seeder in
  the default store, so each module's seeder is safe to run alone.

## Dependencies

| Module | Reason                                                                      |
| ------ | --------------------------------------------------------------------------- |
| Core   | Tenancy runtime: `TenantContext`, resolution middleware, central operations |
| Auth   | User validation and store-role seeding through the access gateway           |
