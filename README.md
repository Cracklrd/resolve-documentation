# Resolve — IT service desk documentation

Project documentation for the Resolve ticketing system: requirements, backend architecture, API contracts, adapters, scalability, verification, and deployment.

[Open the ticketing system](https://resolve-itsm.vercel.app/dashboard) · [Open the presentation](https://resolve-presentation.vercel.app)

## Documentation deliverables

| Document | Contents |
| --- | --- |
| [Design document](docs/design.md) | Problem, scope, actors, permissions, lifecycle, and business rules. |
| [Backend architecture](docs/architecture.md) | Request flow, source structure, dependency direction, and data ownership. |
| [Adapters and scalability](docs/adapters-and-scalability.md) | Stable interfaces, replaceable adapters, testing, and capacity considerations. |
| [API contracts](docs/api-contracts.md) | Routes, JSON examples, validation, authorization, errors, and retries. |
| [Verification map](docs/verification.md) | Requirements, test locations, observed lab results, and evidence status. |
| [Setup and deployment](docs/setup-and-deployment.md) | Local configuration, PostgreSQL, migrations, checks, and Vercel deployment. |
| [Demonstration guide](docs/demo-guide.md) | A short presentation and a practical walkthrough. |
| [ADR 0001: persistence and idempotency](docs/adr/0001-persistence-and-idempotency.md) | Proposed decision, alternatives, consequences, and review criteria. |
| [Sources and review scope](docs/sources.md) | Source references and the limits of the documentation review. |

## Project overview

Resolve centralizes IT support requests so the problem, responsible agent, current status, and history can be found together. Employees submit requests and follow their own tickets. Agents assign and process work. Supervisors oversee the queue and close resolved requests.

```mermaid
flowchart LR
    NEW[New] --> ASSIGNED[Assigned]
    ASSIGNED --> IN_PROGRESS[In progress]
    IN_PROGRESS --> RESOLVED[Resolved]
    RESOLVED --> CLOSED[Closed]
```

The application provides request intake, category and priority selection, filtering and pagination, personal assignments, private support notes, activity history, and a System Lab for isolated reliability scenarios.

## Implementation

The source application uses Next.js App Router and TypeScript, Zod validation, a pure TypeScript domain, application use cases, and persistence ports. Memory and PostgreSQL adapters implement those contracts. PostgreSQL persistence uses Drizzle and the pg connection pool.

Shared interfaces make storage implementations replaceable while preserving the API used by the screens and the core ticket rules. Runtime capacity is managed through shared database storage, connection limits, and hosting resources. See [adapters and scalability](docs/adapters-and-scalability.md).

## Scope of this repository

This repository contains documentation for the ticketing system. Application source paths and commands refer to the ticketing application's source checkout. No website bundle, slide deck, database contents, or deployment credentials are included.

All visible demo personas and ticket examples are synthetic. The persona selector is a demonstration mechanism, not production authentication.

Documentation reviewed on **December 5, 2026**. The persistence ADR remains **Proposed — pending instructor approval**. Verification distinguishes reviewed source and observed lab results from automated suites that were not rerun during this documentation work.
