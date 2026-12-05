# Setup, checks, and deployment

All commands in this document run from the **ticketing application's source checkout**, not from this documentation repository. The source project declares Node.js >=24 and <25 and includes an npm lockfile.

## Local synthetic demonstration

1. Install the declared Node.js version and enter the application directory.
2. Install locked dependencies with `npm ci`.
3. Generate a local session key:

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64url'))"
```

Create `.env.local` in the application directory:

```dotenv
PERSISTENCE_MODE=memory
ENABLE_DEMO=true
SESSION_SECRET=PASTE_YOUR_GENERATED_VALUE_HERE
```

Replace the placeholder with the generated private value of at least 32 characters. Keep local environment files out of Git.

```sh
npm run dev
```

Open http://localhost:3000. The memory adapter uses synthetic fixtures and resets on process restart. Demonstration mode disabled without a production identity integration leaves business requests unauthenticated.

## Configuration

| Variable | Purpose |
| --- | --- |
| PERSISTENCE_MODE | memory for isolated local work; postgres for hosting. |
| ENABLE_DEMO | Enable fixed synthetic personas when true. |
| SESSION_SECRET | Private signing key, at least 32 characters. |
| DATABASE_URL | PostgreSQL connection URL when postgres mode is selected. |
| TEST_DATABASE_URL | Disposable local resolve_test database for integration tests. |
| SEED_SYNTHETIC_DATA | Explicit opt-in required by seeding protections for production. |

NODE_ENV=production requires PostgreSQL. The source configuration refuses memory persistence in production. Hosted credentials are configured in the deployment environment rather than in this documentation.

## Hosted PostgreSQL and Vercel

1. Prepare a transaction-capable PostgreSQL database and connection URL suitable for the pg pool.
2. Configure DATABASE_URL, PERSISTENCE_MODE=postgres, and a unique SESSION_SECRET in the target environment.
3. Set ENABLE_DEMO=true only when publishing a synthetic demo workspace.
4. Run `npm run db:migrate` against the intended database before sending application traffic.
5. For a fresh synthetic workspace, explicitly run `npm run db:seed`. The seed is idempotent and includes production safeguards.
6. Run the production checks and deploy the Next.js application to the chosen Vercel project.

Keep migrations outside request handlers and routine serverless cold starts. Use separate databases or branches for preview and production. Configure a real identity integration before handling real employee data.

## Source commands

| Command | Purpose |
| --- | --- |
| npm run format:check | Check formatting. |
| npm run lint | Lint and check architecture import boundaries. |
| npm run typecheck | TypeScript checks. |
| npm run test | Unit and architecture suites. |
| npm run test:integration | PostgreSQL transaction tests. |
| npm run test:e2e | Playwright browser behaviors. |
| npm run check | Formatting, lint, types, unit/architecture tests, production build. |
| npm run db:migrate | Apply SQL migrations. |
| npm run db:seed | Seed synthetic fixtures explicitly. |
| npm run build / npm run start | Build and serve the production application. |

For local browser tests, install Chromium with `npx playwright install chromium` and start the demo development server as described in the original project. The CI Playwright configuration starts its own server.

## Database test boundary

The PostgreSQL integration suite requires a loopback database named resolve_test. Its guards reject remote hosts and other database names. Use disposable local test data rather than a hosted demo or production database.

## Continuous integration

The source project includes `.github/workflows/ci.yml`: it provisions disposable PostgreSQL, installs locked dependencies, checks formatting/lint/types, runs unit and integration tests, builds, and runs browser checks. A workflow definition is not a completed execution; record actual Actions results separately. This documentation repository does not run the application's CI.
