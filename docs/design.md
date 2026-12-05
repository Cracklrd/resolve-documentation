# Design document

## Context and objective

IT requests arriving through email can lose their owner, priority, or current state. Resolve makes each request a structured record containing the issue, requester, assigned agent, lifecycle state, and activity history.

The project demonstrates a service desk with clear responsibilities and a backend that enforces its rules independently of interface controls.

## Scope

Included capabilities:

- Create a request with title, description, category, and priority.
- Read a request by identifier; search, filter, and paginate the permitted queue.
- Assign an active Agent and reassign work while processing is permitted.
- Advance a request through the defined lifecycle.
- Record activity and add staff-only internal notes.
- Reject unauthorized actions, invalid transitions, stale updates, and incompatible retries.
- Return a useful persistence error while preserving the command's retry behavior.
- Demonstrate controlled failures using an isolated memory store.

The current demonstration has fixed synthetic personas. Integration with a production identity provider, external notifications, and service-level agreement reporting are outside the documented implementation.

## Actors and permissions

| Action | Employee | Agent | Supervisor |
| --- | --- | --- | --- |
| Create a request | Yes | Yes | Yes |
| Read own requests | Yes | Yes | Yes |
| Read another person's requests | No | Yes | Yes |
| Assign or reassign an Agent | No | Yes | Yes |
| Add or read internal notes | No | Yes | Yes |
| Start work and resolve | No | Yes | Yes |
| Close a resolved request | No | No | Yes |

Employees are scoped by the server-derived actor identifier. A client-supplied requester filter cannot expand their scope. The assignment target must be an active Agent.

## Request data

| Field | Rule |
| --- | --- |
| Title | Nonblank, normalized, maximum 120 characters. |
| Description | Nonblank, normalized, maximum 4,000 characters. |
| Category | IT_PROBLEM, ACCESS_REQUEST, EQUIPMENT, INCIDENT, or GENERAL_QUESTION. |
| Priority | LOW, MEDIUM, HIGH, or URGENT. |
| Requester | Derived from the verified session. |
| Assignee | Initially absent; later an active Agent. |
| Status | NEW, ASSIGNED, IN_PROGRESS, RESOLVED, or CLOSED. |
| Version | Positive integer, initially 1; incremented by mutations. |
| Identifiers | Canonical UUID for API addressing and a readable REQ display identifier. |

## Lifecycle rules

1. Creation produces NEW, no assignee, version 1, and an audit event.
2. Assignment is the command that moves NEW to ASSIGNED.
3. Starting work requires an assignee and ASSIGNED status.
4. Status changes are sequential: ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED.
5. Only a Supervisor can close a request.
6. Reassignment is permitted while ASSIGNED or IN_PROGRESS.
7. Internal notes are nonblank and limited to 2,000 characters. They may be added until closure.
8. CLOSED requests are immutable for staff mutations.

These roles and strict transitions are project policy. They remain design choices to confirm with the assignment's reviewer.

## Privacy and integrity

The server checks session identity, resource scope, and staff privileges. Employees receive a safe projection that omits internal notes and internal-note audit events.

Mutation commands require an idempotency key. Repeating a command with the same scoped key and payload returns its recorded result. Reusing that key with another payload conflicts. Expected versions detect stale changes.

Request changes, notes when applicable, audit events, and command receipts share one transaction. Failure before commit rolls them back together.

## Acceptance criteria

The normal workflow must be demonstrable across Employee, Agent, and Supervisor. Direct API calls must enforce the same permissions as the interface. Invalid transitions, duplicate commands, stale updates, unauthorized access, and persistence failures must have explicit observable behavior. See the [verification map](verification.md).
