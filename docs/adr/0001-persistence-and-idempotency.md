# ADR 0001 — Transactional persistence and command idempotency

- **Status:** Proposed — pending instructor approval.
- **Original decision date:** November 28, 2026.
- **Documentation review:** December 5, 2026.
- **Approval:** Not recorded.

## Context

A request command can update a ticket, audit history, an internal note, and a receipt that records the result of an idempotent operation. Partial writes or a lost response can otherwise leave an ambiguous state.

Instance-local memory is not shared durable storage across hosted application instances or restarts. The project must also remain usable for isolated local demonstrations and tests.

## Proposed decision

Use transactional PostgreSQL with Drizzle and pg for hosted persistence. UnitOfWork provides transaction-bound repositories. A unique actor + operation + key receipt scope coordinates repeated commands. The business mutation, optional note, audit event, and receipt commit together.

Require an expected request version for updates. Keep an isolated memory adapter that serializes operations and restores state after failure for local demos and tests. Production configuration rejects memory mode.

Application services depend on their ports. Concrete database imports remain inside the persistence adapter. The composition root selects the implementation. Current commands emit no external message within the transaction.

## Alternatives

| Option | Assessment |
| --- | --- |
| Memory only | Useful locally; not shared durable storage for hosted instances. |
| Local file or SQLite storage | Does not match this project's ephemeral hosted-instance persistence requirements. |
| Transactional PostgreSQL | Provides shared storage, transactions, constraints, and concurrency coordination. |
| External messaging/event infrastructure | Requires a separate delivery design if future external effects justify it. |

## Benefits

- Atomic ticket, note, audit, and receipt writes.
- Safe replay when the original response is lost.
- Distinct behavior for payload conflicts, stale versions, and persistence failures.
- Reusable domain/application rules behind storage contracts.
- Isolated tests and demos using the memory adapter.

## Costs and limitations

- Hosted use requires database provisioning, private configuration, and explicit migrations.
- Each adapter must preserve equivalent transaction, version, retry, and projection semantics.
- The prototype retains command receipts without a purge policy. Long-lived use needs a retention decision.
- A successful commit followed by a lost response remains uncertain to the browser until same-key replay.
- Fixed demo personas are not a production identity provider.
- Database and connection capacity still require operational sizing.

## Revisit when

Obtain reviewer approval for the stack, synthetic public demo, and lifecycle policies. Revisit this decision when introducing production identity, external messages, another database, a different hosting environment, or receipt-retention requirements.
