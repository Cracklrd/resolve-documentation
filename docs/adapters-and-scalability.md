# Adapters, adaptability, and scalability

## Why the interface can stay stable

The screens use HTTP contracts rather than directly accessing a database. The backend service uses application ports rather than constructing a storage driver. An adapter translates between those stable contracts and a concrete technology.

When a storage adapter is replaced by a compatible implementation, the API used by the screens and the ticket rules can remain the same. The change is concentrated in the adapter, schema mapping, migrations, and dependency wiring.

```mermaid
flowchart LR
    UI[Existing screens] --> API[Stable HTTP contract]
    API --> SERVICE[Same application service]
    SERVICE --> PORT[Storage interfaces]
    PORT --> MEMORY[Memory implementation]
    PORT --> PG[PostgreSQL implementation]
```

## Contracts in the code

`src/features/service-requests/application/ports/persistence.ts` defines the interfaces. For example:

```ts
export interface RequestRepository {
  get(id: string): Promise<ServiceRequest | null>;
  list(filters: RequestFilters): Promise<RequestPage>;
  insert(request: ServiceRequest): Promise<void>;
  update(request: ServiceRequest, expectedVersion: number): Promise<void>;
  nextDisplayId(): Promise<string>;
}
```

The same ports file defines NoteRepository, AuditRepository, ActorDirectory, IdempotencyRepository, Transaction, and UnitOfWork. These types describe required behavior independently of PostgreSQL.

ServiceRequestService receives a UnitOfWork, Clock, and IdGenerator through its constructor. `src/server/composition-root.ts` creates either the memory implementation or the PostgreSQL implementation and injects it into the service.

## Existing adapters

| Adapter | Use | Behavior |
| --- | --- | --- |
| HTTP | Browser and API entry point | Validates transport input, verifies the actor, calls use cases, returns safe DTOs/errors. |
| Memory persistence | Local demos and isolated tests | Stores synthetic data in process; serializes operations and restores state after failure. |
| PostgreSQL persistence | Hosted durable storage | Implements the same repository contracts using Drizzle, pg, and database transactions. |

The memory implementation is process-local. Production configuration requires PostgreSQL rather than relying on instance memory.

## What makes the design adaptable

- **Stable contracts:** A storage change that preserves the contracts can reuse the existing UI, API, and business rules.
- **Focused implementation changes:** Database-specific queries and type mappings stay inside the persistence adapter.
- **Dependency injection:** The composition root selects implementations without changing the domain.
- **Testability:** An isolated memory implementation can exercise the same use cases without connecting to a live database.
- **Other entry points:** A future inbound adapter can call existing use cases while translating its own transport format and identity context.

New business capabilities may still require changes to use cases, ports, or DTOs. Adapter compatibility preserves existing behavior; it does not make every feature change invisible to the interface.

## What supports runtime growth

Shared PostgreSQL storage lets multiple application instances operate on the same durable records. Transactional receipts and version checks coordinate conflicting commands through the database rather than process-local state. The pg pool manages connections from an application instance.

Actual throughput depends on database CPU and I/O, indexes, query behavior, connection limits, application instance count, and hosting configuration. Pool capacity must be considered across all instances. The architecture allows these infrastructure choices to change without embedding database-specific behavior in the domain.

No load test or measured capacity is claimed by this documentation. The scalability benefit is an architectural boundary that supports infrastructure changes, combined with shared transactional storage.

## Adding or replacing a storage adapter

1. Implement the application ports and transaction-bound repository interfaces.
2. Map the domain data to the new storage schema and prepare migrations.
3. Preserve atomic request/note/audit/receipt commits and rollback behavior.
4. Preserve expected-version checks, unique receipt scope, payload conflict detection, and deterministic list ordering.
5. Exercise the behavioral contract, including concurrent duplicate commands, failures, and retries after a lost response.
6. Select the new adapter in the composition root and validate the hosted configuration.

Do not move business rules or ownership checks into browser controls as part of an adapter change. See the [verification map](verification.md).
