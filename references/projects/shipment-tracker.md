# Shipment Tracker — Project Reference

**Type:** Logistics operations dashboard (full-stack, live on Render)

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | Angular, TypeScript, Angular Material, RxJS |
| **Backend** | Node.js, Express.js |
| **Database** | PostgreSQL |
| **ORM** | Prisma (migrations, seeding) |
| **Testing** | Vitest (unit tests) |
| **Deployment** | Render (frontend + backend + PostgreSQL) |
| **Validation** | Zod (shared schema, identical on both layers) |

## Implicit Skills & Concepts Demonstrated

- **RxJS / Reactive programming** — autocomplete search built with `debounceTime`, `switchMap`, `distinctUntilChanged`, `catchError`, type guards in streams
- **Angular reactive forms** — `FormControl`, `Validators`, touched/invalid state, custom validation signals
- **Prisma ORM** — schema-first migrations (`prisma migrate deploy`), seeding (`prisma db seed`), query builder
- **State machine design** — strict `CONFIRMED → PREPARED → PICKED_UP → DEPARTED → AT_HUB → OUT_FOR_DELIVERY → DELIVERED` flow, enforced server-side in `domain/stateMachine.ts`, loop only on `AT_HUB → DEPARTED`
- **Computed fields over stored flags** — `isLate` and `lateByMs` computed at read time in mapper, never stored in DB (avoids stale data, avoids GET-with-side-effects)
- **Append-only event log** — `ShipmentEvent` is source of truth; `currentStatus` is a denormalized cache for fast queries
- **HTTP 422 Unprocessable Entity** — used for illegal state transitions (rejected before transaction opens)
- **Pagination** — used for large shipment lists to avoid performance issues
- **Database indexes** — applied on frequently queried columns for read performance
- **Zod validation** — human-readable messages placed directly inside rules (`.min()`, `.refine()`), same schema on frontend and backend
- **Render deployment** — free-tier deployment with sleep/wake behavior, environment variables, PostgreSQL on cloud
- **Seed data scripting** — realistic seed covering all statuses (late, delivered, out for delivery, etc.)
- **REST API design** — proper use of GET/POST/PUT/PATCH/DELETE, HTTP status codes, health check endpoint
- **Angular signals** — used for reactive UI state (`fieldErrors` signal)
- **Software architecture decisions** — documented trade-offs (e.g. why no NgRx, why no Order entity, why no auth)

## Architecture Notes

- No authentication (explicitly out of scope)
- No NgRx — plain Angular services with signals sufficient for this scope
- Lateness computed on read: `now > promisedDeliveryDate` evaluated in mapper
- Frontend offers only allowed next statuses (UX); backend enforces the rule (security)
- Shipment metadata (customer, origin, destination, promised date) is editable; event log is immutable
