# PRIMEX AI — contributor and coding-agent instructions

## Scope
PRIMEX AI is a React/TypeScript web application with Cloudflare Workers, D1 persistence, and an operator-managed inference route. Work from the public source snapshot in PRIMEX-AI-1.0-source.zip. Extract it first; the archive includes the frontend, Worker, migrations, lockfile, fixtures and tests. The source is not an open-source license grant.

## Understand and plan
- Read README.md, ARCHITECTURE.md and the relevant API contract before changing code.
- Trace the real user-facing path, including frontend state, authentication, request validation, database ownership and provider eligibility. Separate confirmed behavior from assumptions.
- Make a scoped plan and preserve existing account data and concurrent changes.

## Build and test
- Never include live API keys, secret values, credentials, production IDs or customer records in source, logs, fixtures or commit messages.
- Use synthetic, isolated records and mocked providers by default. Do not make paid or unapproved provider calls. Respect provider terms, usage limits and recipient authorization. Do not bypass security controls.
- Use npm ci for locked dependencies. Run npm run typecheck, node scripts/build.mjs --public, node scripts/check-password.mjs, node scripts/check-free-public.mjs, node scripts/check-public.mjs, node scripts/check-pwa-console.mjs, and relevant tests with npm test.
- For bug fixes, reproduce the failure, add a targeted regression, test the actual entry path and verify access boundaries. Keep the unfinished output distinguishable from a complete response.
- Keep temporary chat and cross-account data isolated. History recall must remain explicit and bounded.

## Review, document, ship, automate
- Inspect the diff for secrets, regressions, unexpected migrations and unsupported feature claims. Record what was verified and what was not.
- Document current behavior, setup, model/provider limitations, tests and deployment prerequisites.
- Do not deploy, change public visibility, run destructive migrations, add billing, or make external writes without the project owner's authorization.
- Preserve existing bindings and data; verify public routes and denied protected routes after a release. Use repeatable offline checks; a synthetic test is not proof of live provider or device compatibility.
