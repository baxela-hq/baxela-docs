---
sidebar_position: 2
---

# Configuration

Baxela is configured through environment variables at three layers: the
compose stack at the repo root, and one `.env` per app.

## Root compose environment (`.env`)

These variables drive `docker-compose.yml` — ports, database credentials,
and which profiles start.

| Variable              | Default          | Description                                                |
| --------------------- | ---------------- | ---------------------------------------------------------- |
| `COMPOSE_PROFILES`    | `frontend`       | Compose profiles to enable; empty for a backend-only stack |
| `BACKEND_APP_PORT`    | `8085`           | Host port for the backend (nginx)                          |
| `REVERB_DEV_PORT`     | `8080`           | Host port for the Reverb websocket server                  |
| `ADMIN_DEV_PORT`      | `5173`           | Host port for the admin dev server                         |
| `STOREFRONT_DEV_PORT` | `3000`           | Host port for the storefront dev server                    |
| `BACKEND_MYSQL_PORT`  | `3308`           | Host port for MySQL                                        |
| `BACKEND_REDIS_PORT`  | `6378`           | Host port for Redis                                        |
| `MAILPIT_PORT`        | `8025`           | Host port for Mailpit (`mail` profile)                     |
| `DEV_DB_DATABASE`     | `baxela_backend` | Develop database name                                      |
| `DEV_DB_USERNAME`     | `baxela`         | Develop database user                                      |
| `DEV_DB_PASSWORD`     | `password`       | Develop database password                                  |
| `MYSQL_ROOT_PASSWORD` | `password`       | MySQL root password                                        |

## Admin panel (`apps/admin/.env`)

| Variable               | Description                                                     |
| ---------------------- | --------------------------------------------------------------- |
| `VITE_API_BASE_URL`    | Base URL of the Baxela API, e.g. `http://localhost:8085/api/v1` |
| `VITE_STORE_FRONT_URL` | Storefront base URL, used for product/page preview links        |

## Storefront (`apps/storefront/.env.local`)

| Variable                   | Description                                                                                                                       |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_API_BASE_URL` | Browser-facing API base URL, e.g. `http://localhost:8085/api/v1`                                                                  |
| `SERVER_API_BASE_URL`      | Optional override for server-side (SSR) fetches — inside the compose network this reaches nginx directly (`http://web:80/api/v1`) |

## Backend (`apps/backend/.env`)

The Laravel application keeps its own `.env` (database, Redis, mail,
Sanctum stateful domains, and so on) exactly like any Laravel app. The
develop stack bind-mounts `apps/backend` into the container, so editing it
on the host applies to the running stack.

Notable backend-specific variables:

| Variable                                     | Description                                                                                      |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `CORS_ALLOWED_ORIGINS`                       | Comma-separated browser origins allowed to call the API (storefront, admin)                      |
| `TENANCY_FALLBACK_HOSTS`                     | Hosts served by the default store (develop: `localhost,127.0.0.1`; production: empty)            |
| `TENANCY_CENTRAL_HOSTS`                      | Hosts serving host-less platform/admin traffic (default: empty)                                  |
| `TENANCY_SUBDOMAIN_BASE`                     | Base domain for self-serve store subdomains (`<slug>.<base>`)                                    |
| `TENANCY_MAX_TENANTS_PER_USER`               | Per-user cap on stores created through onboarding (default: 3)                                   |
| `TENANCY_DOMAIN_VERIFICATION_TTL`            | Domain-challenge token lifetime in hours (default: 48)                                           |
| `TENANCY_DOMAIN_COOLING_OFF_DAYS`            | Days a released domain waits before another store can attach it (default: 7)                     |
| `STRIPE_SECRET`                              | Stripe API secret key; the `stripe` payment method is only offered when it is set                |
| `STRIPE_WEBHOOK_SECRET`                      | Signing secret for `POST /api/v1/payment/webhook/{tenantSlug}/stripe`                            |
| `STRIPE_SUCCESS_URL`                         | Storefront return page after hosted checkout (`{order_code}` templated)                          |
| `STRIPE_CANCEL_URL`                          | Storefront return page for cancelled checkouts                                                   |
| `ADMIN_NOTIFICATION_EMAILS`                  | Comma-separated admin recipients for email notifications (default: mail sender)                  |
| `ADMIN_NOTIFICATION_USER_IDS`                | Restrict database admin notifications to fixed user ids (default: all staff)                     |
| `REVERB_APP_ID`/`_KEY`/`_SECRET`             | Laravel Reverb credentials for realtime notification broadcasting                                |
| `VAPID_PUBLIC_KEY`/`_PRIVATE_KEY`/`_SUBJECT` | Web-push signing keys (`php artisan notification:generate-vapid`); the channel no-ops when unset |

See [Multi-tenancy](/architecture/multi-tenancy) for how these shape
store resolution, domain verification, and onboarding.

Every additional payment driver (PayPal, Adyen, Mercado Pago, NowPayments,
Checkout.com, Razorpay) brings its own credential block —
see [Payment flow](/architecture/flows/payment-flow) for the full per-driver
variable tables. Payment credentials and return URLs are resolved
**per store** — the admin panel stores each store's gateway keys in the
database, and in production the return URL is derived from the store's
primary verified domain; the `.env` values are development/test
fallbacks. The shared-hosting deploy tool keeps its connection
settings in `.env.sharedhosting` at the repo root (see
[Shared hosting](/deployment/shared-hosting)).
