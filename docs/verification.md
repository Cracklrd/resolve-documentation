# Verification map

## Evidence status

This document maps behaviors to tests in the ticketing application's source checkout. Test locations are verification targets, not a claim that every suite was rerun for this documentation repository.

The deployed source and its original documents were reviewed on December 5, 2026. Five isolated System Lab scenarios were observed to report PASS. Full source unit, PostgreSQL integration, browser, and GitHub Actions suites were not rerun during this documentation work.

## Requirement-to-test mapping

| Requirement | Source test or verification target |
| --- | --- |
| Create NEW with derived owner, no assignee, version 1, and audit. | tests/unit/service-request.test.ts |
| Reject blank title or description without writes. | tests/unit/service-request.test.ts |
| Reject NEW directly to IN_PROGRESS or CLOSED. | tests/unit/service-request.test.ts |
| Reject Agent closure, including a direct HTTP call. | tests/unit/service-request.test.ts; tests/e2e/portal.spec.ts |
| Return not-found for an unknown valid identifier. | tests/unit/service-request.test.ts |
| Repeat a creation with the same key without another logical write. | tests/unit/service-request.test.ts; persistence contract checks |
| Roll back request/audit/receipt on failure and allow retry. | tests/unit/service-request.test.ts; tests/integration/postgres-transaction.test.ts |
| Expose a usable persistence error and retry behavior in the browser. | tests/e2e/portal.spec.ts |
| Scope Employee reads and ignore forged ownership filters. | tests/unit/service-request.test.ts |
| Omit internal notes and note events from Employee JSON. | tests/unit/service-request.test.ts; tests/e2e/portal.spec.ts |
| Follow the normal lifecycle and reject closed mutations. | tests/unit/service-request.test.ts |
| Coordinate concurrent commands using the same key. | Unit and PostgreSQL persistence behavior tests. |
| Reject changed payloads under an existing key. | tests/unit/service-request.test.ts |
| Detect stale expectedVersion values. | tests/unit/service-request.test.ts |
| Replay the original result after a lost response. | tests/unit/service-request.test.ts |
| Reject forged roles, invalid personas, and tampered cookies. | tests/e2e/portal.spec.ts |
| Reload data under the new persona's scope. | tests/e2e/portal.spec.ts; src/components/app/app-shell.tsx |
| Reject absent, inactive, or non-Agent assignment targets. | tests/unit/service-request.test.ts |
| Preserve filtering, pagination, and deterministic ordering. | tests/unit/service-request.test.ts |
| Recheck current privileges before replay. | tests/unit/service-request.test.ts |
| Prevent core imports of UI, framework, driver, or SDK dependencies. | tests/architecture/boundaries.test.ts; scripts/check-architecture.mjs |

## Observed isolated scenarios

| System Lab scenario | Observation on December 5, 2026 |
| --- | --- |
| Duplicate command | PASS: same logical identifier and one creation. |
| Agent cannot close | PASS: forbidden action; status remained RESOLVED. |
| Rollback and retry | PASS: failed isolated write rolled back; retry created one request. |
| Invalid transition | PASS: NEW directly to CLOSED rejected. |
| Internal note protection | PASS: Employee projection omitted note content and its event. |

The lab uses a disposable memory store. Its adapter-generated statuses describe controlled scenarios; they are not evidence of an actual hosted PostgreSQL outage. Existing demo tickets were not changed by these scenarios.

## Commands for a new application verification run

Run from the ticketing source checkout:

```sh
npm ci
npm run format:check
npm run lint
npm run typecheck
npm run test
npm run test:integration
npm run test:e2e
npm run build
```

PostgreSQL tests require a disposable loopback database named resolve_test supplied through TEST_DATABASE_URL. Browser tests require Chromium and the documented local demo server configuration. See [setup and deployment](setup-and-deployment.md).

Record the date, source revision, environment, commands, exit codes, and output of a new run. A test file, CI workflow, or expected outcome alone does not establish a passing execution.
