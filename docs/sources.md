# Sources and review scope

## Primary application references

- [Ticketing application](https://resolve-itsm.vercel.app/dashboard)
- [Architecture page](https://resolve-itsm.vercel.app/architecture)
- [System Lab](https://resolve-itsm.vercel.app/system-lab)
- [Design sheet](https://resolve-itsm.vercel.app/api/docs/fiche-conception)
- [API contracts](https://resolve-itsm.vercel.app/api/docs/contracts)
- [Verification map](https://resolve-itsm.vercel.app/api/docs/verification)
- [Original persistence ADR](https://resolve-itsm.vercel.app/api/docs/0001-persistence-and-idempotency)
- [Original demonstration guide](https://resolve-itsm.vercel.app/api/docs/demo-guide)
- [Original CI and deployment guide](https://resolve-itsm.vercel.app/api/docs/ci)
- [Interactive presentation](https://resolve-presentation.vercel.app)

## Source inspection

On December 5, 2026, the application's uploaded source was retrieved through authenticated Vercel access for documentation review. Inspected files included API routes, application services, domain rules, persistence ports, both storage adapters, schema/migrations, session/configuration code, package scripts, and source-project verification documents.

This repository contains written documentation derived from that review. It contains no deployment access token, database credentials, session cookie, or live database snapshot.

## Status of claims

The implementation descriptions are based on the reviewed source and live interface. System Lab PASS observations are listed in the [verification map](verification.md). No new execution of the complete application test suites, GitHub Actions workflow, database outage test, or capacity benchmark is claimed by this documentation work.

The original documents include historical results from November 28, 2026. Those historical statements are not treated as fresh December 5 executions. The ADR's proposed status is preserved.

All named demo personas and ticket examples are synthetic. A later source revision or deployment can change behavior; review these documents alongside the relevant application revision when maintaining them.
