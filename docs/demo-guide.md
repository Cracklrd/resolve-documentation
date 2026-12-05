# Demonstration guide

Live application: https://resolve-itsm.vercel.app/dashboard  
Presentation: https://resolve-presentation.vercel.app

Use synthetic information throughout. The following walkthrough takes about five minutes.

## Preparation

- Open the presentation and the service desk in separate tabs.
- Confirm that Emma, Alex, and Morgan can be selected.
- Choose a short, specific issue such as “Outlook closes on startup.”
- Keep the presentation screenshots available if the live site becomes unavailable.

## Purpose and roles — 1 minute

Explain that Resolve keeps the issue, owner, status, and history together. Employee submits and follows requests; Agent handles the work; Supervisor closes resolved requests.

## One request — 2 minutes

1. Select Emma. Submit a synthetic request and show its NEW status and REQ identifier.
2. Select Alex. Open the same request, assign Alex, move to IN_PROGRESS, optionally add a private note, then mark RESOLVED.
3. Select Morgan. Close the resolved request and show the activity history.
4. Return to Emma if time permits. Show that status/history remain visible while private support notes are absent.

Refresh before a mutation if another demo user changed the ticket. Follow the state currently returned by the server.

## Backend and adapters — 1 minute

Use the presentation's backend tab:

“A Next.js route validates input, the application service checks permissions, and pure TypeScript functions enforce the lifecycle. A Unit of Work commits the request, audit, and command receipt together.”

“The service depends on shared interfaces. Memory and PostgreSQL adapters implement the same contracts, so storage can change without rewriting the screens or ticket rules. Shared database storage supports multiple application instances; capacity still depends on database resources, connection limits, and hosting.”

## Reliability — 1 minute

If needed, open System Lab as Morgan and run Duplicate command or Rollback and retry. Read the observed result rather than predicting it. Explain that these controlled scenarios run against an isolated memory store and leave existing demo tickets unchanged.

## Questions

**Why adapters?** They separate reusable application contracts and rules from concrete transport or storage technology.

**Can an Agent close using a direct API call?** Server-side authorization rejects it; the rule does not depend on a hidden button.

**What happens if a response is lost?** Retry the same command with the same key. The server can return its recorded result without another logical write.

**Does the adapter pattern automatically scale capacity?** It isolates infrastructure changes. Actual capacity is determined by the shared database, query/index behavior, pool limits, instances, and hosting configuration.

**Is the persona selector real authentication?** It is a fixed-account demonstration mechanism. Real users need a production identity integration.
