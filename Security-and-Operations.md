# Security and Operations

## Security posture

Security work is part of development. This page is an overview, not a claim that the application has passed an independent penetration test, compliance assessment or production security review.

The detailed, version-controlled security test plan is maintained in the main repository at [docs/security/SECURITY_TEST_PLAN.md](https://github.com/MaheraKeshan/the-fashion-store/blob/main/docs/security/SECURITY_TEST_PLAN.md?utm_source=chatgpt.com). Treat that file as the canonical detailed test matrix and avoid maintaining conflicting copies in this Wiki.

## Priority security controls

### Frontend

- Render user-controlled content safely.
- Do not store authentication credentials in browser storage.
- Treat local cart/wishlist state as untrusted.
- Clear private state on logout/account switch.
- Do not embed backend secrets in frontend bundles.

### Backend

- Validate request data and reject unexpected fields.
- Enforce customer ownership and admin authorization on the API.
- Use secure password hashing and server-managed sessions.
- Enforce CSRF/same-origin rules on protected mutations.
- Rate-limit sensitive authentication and tracking endpoints.
- Recompute prices, delivery fees and stock server-side.
- Verify provider notifications before changing payment state.
- Use transactions where multiple writes must be atomic.

### Infrastructure

- Keep MongoDB and Redis private and access-controlled.
- Use HTTPS for production traffic and provider notification URLs.
- Keep secrets outside source control.
- Apply least-privilege database credentials.
- Encrypt backups and verify restore procedures.
- Avoid logging passwords, cookies, session tokens, reset tokens or provider secrets.

## Security testing stages

| Stage | Appropriate work |
|---|---|
| During development | Unit/integration regression tests, validation, auth/authorization, business logic and dependency audit |
| Staging | Browser-level tests, passive web scanning, configuration review and authorized manual security testing |
| Before production | Full security review, critical/high finding remediation, infrastructure review, monitoring and incident-response readiness |
| After launch | Dependency monitoring, patching, access review, backup/restore drills and periodic security reassessment |

Run aggressive scans or load tests only against isolated systems you own or are authorized to test.

## Secrets

Do not commit or publish:

- `.env` files or secret values.
- MongoDB connection strings.
- Redis credentials.
- PayHere merchant secrets.
- Session/signing secrets.
- Administrator bootstrap passwords.
- Password-reset webhook credentials.
- Customer personal data or real order/payment records.

The Wiki may name configuration concepts, but it must never contain actual values.

## Health and readiness

The API exposes a basic health endpoint and a readiness endpoint. Readiness is intended to check required dependencies such as MongoDB and Redis. Do not expose detailed diagnostics or secrets through public health responses.

## Backups and data retention

An encrypted local backup/restore drill has been exercised during development. A production backup schedule, retention period, access policy and final legal/business data-retention policy still require explicit review. Do not delete customer/order records automatically based on assumptions.

## Incident handling (development guidance)

If a secret is accidentally committed or disclosed:

1. Revoke/rotate the affected secret immediately.
2. Check relevant provider/database access logs.
3. Remove the secret from active configuration and replace it safely.
4. Review Git history and follow the platform's guidance for sensitive-data removal where required.
5. Record the incident without including the secret itself.

Removing a secret from the latest file does not invalidate an already exposed credential.
