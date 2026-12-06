# Our Places

**Our Places** is a booking platform for short-term rentals of luxury villas and apartments in Jamaica, owned by the project owner and partners. The MVP covers 5 properties. Guests search, price, hold and book stays. Hosts and admins manage listings, rates, bookings, messages and payouts.

It is a Rust 2024 monorepo of separate services. Each one deploys to Google Cloud Run and scales to zero when idle. The cold-start budget is under 300 ms at p50 (under 1 s at p95) on 0.25 vCPU and 256 MB.

> The repository docs are the source of truth. This page is a map: when it and the repo disagree, trust the repo.

## Where things live

| Document | What it answers |
|---|---|
| [README](https://github.com/pavelbyles/our_places_rs/blob/dev/README.md) | Feature list, API route reference, actuator and logging endpoints |
| [ARCHITECTURE](https://github.com/pavelbyles/our_places_rs/blob/dev/docs/ARCHITECTURE.md) | Crates, subsystems (booking engine, pricing, images, email, calendar sync, reviews, maps, languages), security, deploy |
| [ENVIRONMENT](https://github.com/pavelbyles/our_places_rs/blob/dev/docs/ENVIRONMENT.md) | Every environment variable and secret, per service and per GitHub environment |
| [CONSTRAINTS](https://github.com/pavelbyles/our_places_rs/blob/dev/CONSTRAINTS.md) | The quality gates every change must pass |
| [AGENTS](https://github.com/pavelbyles/our_places_rs/blob/dev/.agents/AGENTS.md) | Coding rules for people and AI agents |
| [Specs](https://github.com/pavelbyles/our_places_rs/tree/dev/docs/specs) / [Plans](https://github.com/pavelbyles/our_places_rs/tree/dev/docs/plans) | One spec and one plan per feature issue |

## Architecture

```mermaid
flowchart TB
    B["Browser<br/>(HTML + HTMX, no SPA/WASM)"]
    subgraph portals["Portals (public Cloud Run, Topcoat SSR)"]
        WG["web_ui_guest :3010"]
        WA["web_ui_admin :3012"]
        WUC["web_ui_common<br/>components, shells, CSP, l10n"]
        WC["web_client<br/>API client, sessions, guards"]
    end
    subgraph apis["APIs (private, Cloud Run IAM, Actix-web)"]
        LA["listing_api"]
        BA["booking_api"]
        UA["user_api"]
        AC["api_core<br/>errors, auth, metrics, outbox"]
    end
    subgraph workers["Workers"]
        IW["image_worker"]
        EW["email_worker"]
        CJ["calendar_sync_job<br/>(Cloud Run Job)"]
    end
    DBC["db_core<br/>(only crate that runs SQL)"]
    COM["common<br/>DTOs, Decimal pricing, rules"]
    PG[("Cloud SQL PostgreSQL<br/>+ pg_cron")]
    GCSR[("GCS raw")]
    GCSP[("GCS public")]
    PSI["Pub/Sub: images"]
    PSE["Pub/Sub: email"]
    SCH["Cloud Scheduler"]
    SMTP["SMTP"]
    ICS["Airbnb / VRBO .ics"]

    B --> WG & WA
    WG & WA --> WUC --> WC
    WC -- "ID token + user JWT" --> LA & BA & UA
    LA & BA & UA --> AC
    LA & BA & UA & IW & EW & CJ --> DBC --> PG
    LA -- "V4 signed URL" --> WA
    WA -- "direct upload" --> GCSR --> PSI --> IW --> GCSP
    BA & UA -- "outbox id" --> PSE --> EW --> SMTP
    SCH -- "hourly sweeps" --> BA
    SCH -- "every 15 min (main)" --> CJ
    LA & CJ --> ICS
    COM -.-> WC & LA & BA & UA & DBC
```

### Modules

| Layer | Crate | Role |
|---|---|---|
| Shared | `common` | Domain types, pricing and cancellation math (`rust_decimal`), the availability rule, tax documents, reference data (GCT 15%), and the typed HTTP client used by the portals. |
| | `db_core` | SQLx compile-checked queries, migrations, seeds and the connection pool. It is the only crate that touches the database. |
| APIs (Actix-web) | `api_core` | Shared API code: error types (`ApiError` → JSON `{code, message}`), JWT extractors, startup, health and Prometheus endpoints, tracing, the email outbox publisher, and the calendar fetcher (with SSRF guard) plus sync logic. |
| | `listing_api` | Listings, search, rate overrides, add-ons, geocoding (Nominatim), signed upload URLs, photos, calendar import and export. |
| | `booking_api` | Holds and bookings, availability, enquiries and requests to book, change requests, cancellations, messaging, the host ledger and payouts, promo codes, tax documents, and the cron sweeps. |
| | `user_api` | Registration, login, email verification, profiles, sessions and user admin. |
| Workers | `image_worker` | Push-triggered by Pub/Sub. Resizes uploads to 640, 1024 and 1920 px WebP. |
| | `email_worker` | Push-triggered by Pub/Sub. Claims an `email_outbox` row, renders the template and sends it over SMTP. |
| | `calendar_sync_job` | A Cloud Run Job that imports due external calendars. |
| Portals (Topcoat SSR) | `web_client` | UI-free API client, typed sessions, route guards and short-lived HS256 user JWTs. |
| | `web_ui_common` | Shared components (Tailwind v4 and DaisyUI v5), theme, guest and admin shells, security headers and CSP, and locale-aware formatting. |
| | `web_ui_guest` | The public guest site, in English, Spanish and French. |
| | `web_ui_admin` | The host and admin dashboard, in English. |

### How the parts interact

- **Portal to API:** portals never touch the database. `web_client` calls the APIs with the portal's Google ID token, which Cloud Run IAM checks, and passes the user's JWT in `X-Forwarded-Authorization`. `api_core` verifies that JWT.
- **API to API:** APIs never call or depend on each other. They share code only through `api_core`, `db_core` and `common`. All of them use one PostgreSQL database, and each table is owned by the service that writes it.
- **Async work goes through Pub/Sub:**
  - **Email** uses an outbox. The API inserts the email row in its own transaction, then publishes its id, and `email_worker` sends it. A slow publish never blocks a request.
  - **Photos:** the admin portal uploads straight to GCS with a V4 signed URL. The upload event wakes `image_worker`. Image bytes never pass through an API.
- **Scheduled work:**
  - Cloud Scheduler calls booking_api's sweeps hourly, authenticated with OIDC plus a shared secret. The sweeps expire requests and send reminders.
  - It runs the calendar sync job every 15 minutes on `main`.
  - `pg_cron` also cleans up stale holds.
- **Deploy:** one GitHub Actions workflow builds every service with cargo-chef and offline SQLx metadata. `main` deploys to prod; other branches get suffixed dev services, each with its own database schema.

### Core design rules

- **No double bookings.** Availability and holds are decided in one transaction holding `SELECT … FOR UPDATE` on the listing row; no cache takes part. A single gap-aware overlap rule is used by search, holds, changes, requests and the calendar, and parity tests keep every copy of it giving the same answer.
- **Holds expire by timestamp.** A `pending` hold blocks dates only while `expires_at > NOW()`. The window comes from config (120 minutes by default), and correctness never depends on a cleanup job running.
- **Exact money.** All amounts, rates and taxes are `Decimal`; floats are banned in money paths. A missing exchange rate is an error (`422 FX_RATE_UNAVAILABLE`), never a guessed fallback.
- **Audit trail.** Every booking and request status change writes an immutable history row.
- **No panics.** There is no `unwrap` or `expect` in production paths, and handlers instrument their calls with `tracing`.

## Features

### Guests (`web_ui_guest`)

- **Search and browse:** filter by destination, dates and guests, with HTMX updates. A dated search shows only listings that are free and meet the minimum stay. There's also a map view.
- **Listing pages:** a hero image, highlights, room-by-room suites with photos, grouped amenities, staff, house policies, nearby places, a photo viewer, an availability calendar and reviews.
- **Pricing in several currencies:** quotes in USD, JMD, EUR, GBP and CAD, with seasonal rates, weekly and monthly discounts, cleaning fee, promo codes, add-ons, 15% Jamaican GCT and a platform fee.
- **Three ways to book:**
  - instant booking with a 2-hour hold;
  - a request to book, which the host accepts, declines or answers with a custom quote;
  - enquiries, which are questions with dates and never hold dates.
- **Shadow-user checkout:** guests can book without registering first, and the booking moves to their account later.
- **My bookings:** change and cancellation requests with refund previews, add-on changes, and downloadable tax documents.
- **Messaging:** one thread per guest and listing, covering enquiries, requests and bookings.
- **Verified reviews:** a single-use token, valid until 15 days after checkout. The host can reply.
- **Account:** registration, email verification, login, password reset, profile, saved language, and account deactivation.
- **Languages:** English, Spanish and French under `/en`, `/es` and `/fr`. Dates, money (`US$`, `J$`, `$US`) and calendars are formatted for the reader's language, and the language is saved to the guest's profile.
- **Location privacy:** listings show an approximate area until the guest has a confirmed booking.
- **SEO:** a sitemap that lists every page in each language, canonical URLs, and private pages kept out of indexes.

### Hosts and admins (`web_ui_admin`)

- **Dashboard and listings:** a KPI dashboard; listing create, edit and clone; structured page content; and photo upload, ordering, naming and primary-photo choice.
- **Pricing:** seasonal and date-range rates (overlapping ranges are refused), booking mode (instant, request or both), and turnover days between bookings.
- **Add-ons:** a global catalogue plus per-listing add-ons with six pricing units, including quote-on-request.
- **Bookings and inbox:** a booking pipeline with status transitions, and an inbox for enquiries, requests and bookings with unread counts, response times and earnings estimates.
- **Message templates:** up to 50 saved messages per host with placeholders such as `{{guest_name}}`.
- **Calendar sync:** import Airbnb and VRBO `.ics` feeds as blocked dates, run a manual "Sync now", detect conflicts, and export a busy-only feed for each listing.
- **Money admin:** promo codes owned by an admin or a host (terms fixed, usage worked out from bookings), a host payout ledger with commission, CSV export and payout status, and effective-dated exchange rates.
- **Users:** user and role management and session revocation.

### Platform

- **Transactional email:** confirmations, pre-arrival notes 48 hours ahead, hold-expiry reminders, request notices, and calendar failure alerts. Scheduled emails are deduplicated.
- **Observability:**
  - OpenTelemetry tracing from browser to portal to API to worker, including across Pub/Sub, with logs correlated by trace;
  - health probes and Prometheus metrics;
  - log levels that can be changed at runtime (`/loggers`).
- **Security:**
  - private APIs behind Cloud Run IAM, with ownership checks on listing changes;
  - bcrypt passwords;
  - strict CSP with no inline JavaScript;
  - CSRF protection on form posts;
  - an SSRF guard on calendar fetches;
  - parameterized SQL only.

### Not built yet

- **Card payments:** no payment provider is integrated. Checkout creates a `pending` hold, and confirmation is a status change.
- **Promo-code rate limiting:** attempts aren't rate-limited yet ([#110](https://github.com/pavelbyles/our_places_rs/issues/110)).

## Technology stack

| Area | Choice |
|---|---|
| Language | Rust 2024 |
| Frontend | Topcoat SSR, HTMX, Tailwind CSS v4, DaisyUI v5, Fluent (translations) |
| Backend | Actix-web, Tokio |
| Data | PostgreSQL (Cloud SQL) via compile-time checked SQLx, `pg_cron` |
| Money | `rust_decimal` |
| Cloud | Cloud Run (services and a job), Cloud Storage, Pub/Sub, Cloud Scheduler, Cloud Trace |
| Auth | HS256 JWTs (`jsonwebtoken`), bcrypt, Cloud Run IAM between services |
| Observability | `tracing`, OpenTelemetry, Prometheus |
| Testing | `cargo test` (unit and DB integration), Playwright (end-to-end) |
| CI/CD | GitHub Actions; `main` deploys to prod, other branches to dev |
