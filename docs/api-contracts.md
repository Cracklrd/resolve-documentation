# API contracts

## Common behavior

Business API base path: `/api/v1`. Bodies use JSON, camelCase, and UTC ISO timestamps. Resource paths use canonical UUIDs; display identifiers such as REQ-1042 are for people.

Successful responses use `{ "data": ... }`. Lists also include pagination. Errors use:

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "Only a supervisor can close a request.",
    "correlationId": "example-correlation-id"
  }
}
```

Validation errors may include a fields object. Responses are private and no-store. Unexpected failures return a generic message and correlation identifier.

## Identity and write requirements

Every business route requires a server-verified session and a current active actor. The server derives requester and role from that actor. Unknown business input fields, including a supplied actorId or role, are rejected by strict validation.

Business POST commands require an `Idempotency-Key` of 1–128 trimmed characters. Commands against an existing request also require a positive expectedVersion.

The same actor + operation/resource + key and identical canonical payload replay the recorded result, with `Idempotency-Replayed: true`. Another payload under that key returns 409 IDEMPOTENCY_CONFLICT. Replaying a privileged command rechecks the actor's current permissions.

## Route reference

| Method | Path after /api/v1 | Purpose | Scope |
| --- | --- | --- | --- |
| GET | /requests | Filtered, paginated list. | Employee ownership or staff scope. |
| POST | /requests | Create a request. | Active actor. |
| GET | /requests/{id} | Request and permitted activity. | Owner or staff. |
| POST | /requests/{id}/assign | Assign an active Agent. | Support staff. |
| POST | /requests/{id}/status | Apply a permitted transition. | Staff; Supervisor for closure. |
| POST | /requests/{id}/notes | Add a private internal note. | Support staff. |
| GET | /agents | Assignable active Agents. | Support staff. |
| GET | /dashboard | Counts and recent requests. | Current actor's permitted scope. |

## Create a request

`POST /api/v1/requests`

Headers: Content-Type: application/json and Idempotency-Key.

```json
{
  "title": "Outlook closes on startup",
  "description": "Outlook closes after opening my mailbox.",
  "category": "IT_PROBLEM",
  "priority": "HIGH"
}
```

Title and description must be nonblank and at most 120 and 4,000 characters. Supported categories are IT_PROBLEM, ACCESS_REQUEST, EQUIPMENT, INCIDENT, and GENERAL_QUESTION. Priorities are LOW, MEDIUM, HIGH, and URGENT.

Success is 201 Created with the request DTO in data. The server generates its UUID, display identifier, and timestamps; derives requesterId; sets status NEW, assigneeId null, and version 1. An identical replay returns the original logical result and identifier.

## List and read

`GET /api/v1/requests` supports status, category, priority, search, page, and pageSize. Assignee filtering is reserved to staff. Page defaults to 1; pageSize defaults to 20 and is limited to 100. Ordering is creation time descending, then UUID descending.

```json
{
  "data": [],
  "pagination": { "page": 1, "pageSize": 20, "total": 0 }
}
```

An Employee's requester scope is set from the session and cannot be expanded by query parameters. A valid empty list returns 200.

`GET /api/v1/requests/{id}` returns the request and permitted activity. Staff can also receive internal notes. Employee projections omit notes and internal-note events. An unknown valid UUID returns 404; an Employee targeting another person's request is forbidden.

## Assignment

`POST /api/v1/requests/{id}/assign`

```json
{ "assigneeId": "agent-alex", "expectedVersion": 1 }
```

The target must be an active Agent. NEW becomes ASSIGNED. Reassignment is allowed while ASSIGNED or IN_PROGRESS. Success returns 200 with the updated DTO. An invalid assignee returns 422 INVALID_ASSIGNEE.

## Status change

`POST /api/v1/requests/{id}/status`

```json
{ "newStatus": "IN_PROGRESS", "expectedVersion": 2 }
```

Success returns 200 and increments the version. The lifecycle is strict. Starting work requires assignment. Agent closure returns 403 FORBIDDEN. Skipped, backward, or identical transitions return 409 INVALID_TRANSITION. Closed-request mutations return 409 REQUEST_CLOSED.

## Internal note

`POST /api/v1/requests/{id}/notes`

```json
{ "body": "Checked the mailbox profile.", "expectedVersion": 3 }
```

The body must be nonblank and at most 2,000 characters. Success returns 201 with noteId, requestId, and version, without echoing the note body. Staff read notes through the request detail. Closed requests reject this mutation.

## Error mapping

| HTTP | Codes or condition |
| --- | --- |
| 401 | UNAUTHENTICATED: missing, invalid, expired session or inactive actor. |
| 403 | FORBIDDEN: ownership or staff/closure permission denied. |
| 404 | REQUEST_NOT_FOUND. |
| 409 | INVALID_TRANSITION, REQUEST_CLOSED, VERSION_CONFLICT, IDEMPOTENCY_CONFLICT. |
| 422 | VALIDATION_ERROR, INVALID_ASSIGNEE. |
| 503 | PERSISTENCE_UNAVAILABLE; includes Retry-After: 2. |
| 500 | INTERNAL_ERROR with a generic message. |

The error order is session authentication, input/key validation, actor/resource authorization, replay/payload verification, version/transition checks, then commit. Forbidden closure is checked before evaluating the transition.

## Retry and transaction behavior

The receipt, business mutation, optional note, and audit share one transaction. Failure before commit rolls them back together. When a response is lost or a retryable persistence error occurs, retain the same payload and key. A new key represents a new command and can create another request.

## Demonstration session routes

The separate `/api/demo/session` endpoint supports POST to select a fixed personaId, GET to read the current persona, and DELETE to sign out. These are not business mutation commands. Fixed IDs are employee-emma, employee-noah, agent-alex, agent-jordan, and supervisor-morgan. Session creation is disabled when demonstration mode is disabled.
