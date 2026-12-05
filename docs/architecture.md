# Backend architecture

## Architectural approach

Resolve uses a feature-oriented hexagonal architecture. The Service Request feature contains domain rules, application use cases, ports, and adapters. The domain and application stay independent of concrete web and database technology.

## Runtime responsibilities

```mermaid
flowchart LR
    UI[React interface] --> HTTP[Next.js HTTP adapter]
    HTTP --> APP[Application service]
    APP --> DOMAIN[Pure TypeScript rules]
    APP --> UOW[Unit of Work]
    UOW --> REPOS[Transaction-bound repositories]
    REPOS --> DB[(PostgreSQL)]
```

A mutation follows these steps:

1. The HTTP adapter verifies the mutation origin and signed session, validates JSON with Zod, and obtains the idempotency key.
2. The application service authorizes the actor and resource, opens a Unit of Work, and checks replay information.
3. Domain functions validate the requested business change. An expected version guards against a stale update.
4. Transaction-bound repositories persist the change, audit event, optional note, and command receipt.
5. The transaction commits and the HTTP adapter returns a safe JSON result. An error before commit rolls the transaction back.

The diagram shows runtime responsibilities. It is distinct from the direction of source imports.

## Source dependencies

```mermaid
flowchart TB
    HTTP[HTTP adapter] --> APP[Application use cases]
    APP --> DOMAIN[Domain]
    APP --> PORTS[Application ports]
    MEMORY[Memory adapter] -. implements .-> PORTS
    POSTGRES[PostgreSQL adapter] -. implements .-> PORTS
    ROOT[Composition root] --> APP
    ROOT --> MEMORY
    ROOT --> POSTGRES
```

Application code depends on interfaces declared in its own ports. Concrete adapters implement those interfaces. The composition root selects and injects them. The domain and application do not import React, Next.js, SQL, Zod, Drizzle, or a storage driver.

## Source map

All paths below refer to the ticketing application's checkout.

| Concern | Location |
| --- | --- |
| HTTP endpoints | `src/app/api/v1/` |
| HTTP guards, validation, error mapping | `src/features/service-requests/adapters/http/` |
| Application service | `src/features/service-requests/application/use-cases/service.ts` |
| Ports | `src/features/service-requests/application/ports/persistence.ts` |
| Idempotency coordination | `src/features/service-requests/application/idempotency.ts` |
| Domain functions | `src/features/service-requests/domain/service-request.ts` |
| Memory adapter | `src/features/service-requests/adapters/persistence/memory/store.ts` |
| PostgreSQL adapter | `src/features/service-requests/adapters/persistence/postgres/unit-of-work.ts` |
| Concrete dependency wiring | `src/server/composition-root.ts` |
| Signed demo session | `src/server/session.ts` |
| Schema and migrations | `src/db/schema.ts`, `src/db/migrations/` |

## Data ownership

The Service Request module owns requests, internal notes, audit events, and command receipts. Other features consume public DTOs or approved read models rather than writing those tables directly. Identity data is read through ActorDirectory.

| Table | Responsibility |
| --- | --- |
| service_requests | Ticket fields, requester, agent, status, version, timestamps. |
| internal_notes | Private support notes and authors. |
| request_audit_events | Actor, event type, safe metadata, occurrence time. |
| command_receipts | Key scope, payload hash, recorded result, resource identifier. |
| demo_users | Synthetic actor names, roles, active state. |

Request identifiers connect notes and audit events to their parent ticket. The receipt scope has a unique actor + operation + key constraint. The schema also enforces supported statuses, categories, priorities, positive versions, and required assignments after NEW.

## Identity and privacy boundary

The demonstration uses an HMAC-signed HttpOnly cookie with SameSite=Lax and a twelve-hour lifetime. Secure cookies are enabled in production. Each request reloads the current active actor; role values in business JSON are not trusted.

Employees receive a safe response projection. Notes and internal-note activity are excluded by the server, rather than sent to the browser and hidden by CSS.

## Transaction boundary

The UnitOfWork gives the application a single transaction containing request, note, audit, actor-read, and receipt repositories. PostgreSQL uses Drizzle with a pg connection pool. The memory adapter serializes operations and restores snapshots on failure.

The prototype emits no external message within a transaction. An outbox or another delivery strategy would be a separate design decision if notifications or distributed side effects were introduced.

See [adapters and scalability](adapters-and-scalability.md) and the [persistence ADR](adr/0001-persistence-and-idempotency.md).
