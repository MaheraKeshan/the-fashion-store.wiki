# Development Setup

This guide describes the local developer workflow. Use development/test credentials and non-production data only.

## Prerequisites

- Git.
- Node.js 22 (use a current compatible Node 22 release; the project has been tested with Node 22.23.4).
- npm with workspace support.
- A code editor with TypeScript support.
- Docker when running Redis or local database tooling in containers.
- Access to a transaction-capable MongoDB environment for integration tests or operations that require transactions. The test suite uses an in-memory MongoDB replica set where configured by the test harness.

## Clone and install

```powershell
git clone https://github.com/MaheraKeshan/the-fashion-store.git
cd the-fashion-store
npm ci
```

`npm ci` installs from the committed lockfile. Avoid using `npm install` for routine clean CI-like verification unless dependency changes are intended.

## Local configuration

Review the API environment schema and any maintained example environment file in the repository before creating local configuration. Do not copy production secrets into development files or commit `.env` files.

Important configuration areas include:

- MongoDB connection (`MONGODB_URI`).
- Storefront origin (`CLIENT_URL`).
- Redis-backed rate limiting (`RATE_LIMIT_REDIS_URL`).
- PayHere mode (`PAYHERE_MODE`); keep this set to `sandbox` during development.
- Password-reset delivery and PayHere notification URLs where those flows are tested.
- Session, administrator and provider secrets used by the backend.

Use fake/test values or sandbox credentials. Never paste secret values into Issues, Wiki pages, screenshots or logs.

## Start the applications

Use separate terminals from the repository root:

```powershell
npm run dev --workspace=@fashion-store/api
```

```powershell
npm run dev --workspace=@fashion-store/web
```

The typical local ports are API `5000` and storefront `5173`. Confirm the actual startup output if local configuration changes.

## Redis

The API uses Redis for shared rate-limiting behavior when configured. For local work, use the project's Redis development container or another isolated local Redis service. Do not expose an unauthenticated Redis instance to the public internet.

## Database guidance

- Use a development database, not production data.
- Do not run destructive scripts against a shared database without an explicit review and backup.
- Transactional integration tests should use a replica set; the project test suite includes `mongodb-memory-server` replica-set coverage.
- Database index preparation is an explicit operation. Review the script and target database before running it.

## Useful commands

Run from the repository root:

```powershell
# API application typecheck
npm run typecheck --workspace=@fashion-store/api

# API scripts typecheck
npm run typecheck:scripts --workspace=@fashion-store/api

# API unit tests
npm run test --workspace=@fashion-store/api

# API integration tests
npm run test:integration --workspace=@fashion-store/api

# API build
npm run build --workspace=@fashion-store/api

# Frontend tests
npm run test --workspace=@fashion-store/web

# Frontend typecheck
npm run typecheck --workspace=@fashion-store/web

# Frontend build
npm run build --workspace=@fashion-store/web

# Dependency audit
npm audit --audit-level=moderate

# Whitespace/error check
 git diff --check
```

The API script typecheck is separate because the main API `tsconfig.json` is scoped to application source. `apps/api/tsconfig.scripts.json` includes scripts for explicit checking.

## Before opening a pull request

1. Run the relevant workspace typecheck.
2. Run relevant unit and integration tests.
3. Run affected builds.
4. Run `npm audit --audit-level=moderate` after dependency changes.
5. Run `git diff --check`.
6. Inspect `git status --short` and stage only files belonging to the change.
7. Never commit screenshots, environment files, database dumps or credentials unless explicitly required and safely sanitized.
