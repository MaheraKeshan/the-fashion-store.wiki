# Testing and CI

## Testing strategy

The project uses multiple layers:

1. **Unit tests** for validation, service logic and isolated business rules.
2. **Integration tests** for API/database behavior, transactions, authentication and cross-request state.
3. **Frontend tests** for React component flows and browser-state behavior in jsdom.
4. **TypeScript checks** to catch static typing errors, including API scripts.
5. **Build checks** to verify production compilation.
6. **Dependency audit** to detect known vulnerable npm dependencies.

Local checks provide evidence for that checkout only. The latest GitHub Actions result is the source for the latest CI status.

## Current test tooling

- API: Node.js test runner invoked through `tsx`.
- API database integration: `mongodb-memory-server` replica-set support.
- Frontend: Vitest, jsdom and React Testing Library.
- CI: GitHub Actions.

## API commands

```powershell
npm run typecheck --workspace=@fashion-store/api
npm run typecheck:scripts --workspace=@fashion-store/api
npm run test --workspace=@fashion-store/api
npm run test:integration --workspace=@fashion-store/api
npm run build --workspace=@fashion-store/api
```

API unit tests and integration tests are separate. The integration suite includes transaction and replica-set cases. Do not treat a unit-test pass as proof of transaction correctness.

## Frontend commands

```powershell
npm run test --workspace=@fashion-store/web
npm run typecheck --workspace=@fashion-store/web
npm run build --workspace=@fashion-store/web
```

The frontend suite includes catalog/search, cart operations/persistence and customer account/saved-item synchronization coverage. Extend it as new security-sensitive UI flows are built.

## Dependency audit

```powershell
npm audit --audit-level=moderate
```

Resolve vulnerable dependencies deliberately. Do not blindly run `npm audit fix --force`; it may introduce breaking major upgrades. Review the advisory, compatible patched versions, lockfile changes and test results.

## GitHub Actions

The CI workflow is located at `.github/workflows/backend.yml`. It is named `CI checks` and is configured for pull requests and pushes to `main`.

The backend job uses Redis for tests that need rate-limiting state and runs API typecheck, API script typecheck, unit tests, integration tests, build and npm audit. The frontend job runs frontend tests, typecheck and build.

Always inspect the latest workflow run after pushing. A previous green run does not validate later commits. YAML indentation errors can prevent jobs from starting at all.

## Security testing additions

Maintain dedicated tests for:

- Customer-to-customer isolation and IDOR.
- Customer/admin privilege separation.
- CSRF and cookie/session behavior.
- XSS-safe rendering and browser storage.
- NoSQL injection and mass assignment.
- Price/stock tampering and order idempotency.
- PayHere notification signature and replay handling.
- Rate-limit behavior across multiple API instances.
- Secret and sensitive-data exposure.

See [Security and Operations](Security-and-Operations) for the security plan reference.

## Test data and safety

- Use temporary databases and test users.
- Never use production credentials or real customer/payment data in tests.
- Do not run destructive tests against Atlas/shared databases.
- Keep test fixtures synthetic and avoid logging passwords, cookies, tokens or full payment payloads.
- Ensure test cleanup disconnects Mongoose and stops temporary MongoDB replica sets.
