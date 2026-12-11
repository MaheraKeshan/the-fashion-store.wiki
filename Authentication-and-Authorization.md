# Authentication and Authorization

## Overview

The application supports separate customer and administrator authentication flows. They are distinct trust boundaries and must remain isolated.

## Customer authentication

Current design/implementation work includes:

- Public customer registration and sign-in.
- HTTP-only, CSRF-protected customer sessions.
- Password hashing using salted scrypt.
- Session revocation after password changes.
- Password reset tokens stored as hashes, expiring and consumed once.
- Customer profile and delivery-address management for the authenticated customer.
- Guest checkout remains supported; existing guest orders are not automatically claimed or migrated to a customer.

Exact expiry values and environment settings should be confirmed in the current configuration and environment schema rather than copied into this Wiki as constants.

## Administrator authentication

The administrator flow uses a protected session cookie and an in-memory synchronizer CSRF token. Session creation/revocation and sensitive administrator actions are audited.

The current application has one administrator role. Do not assume role-based staff tiers or public admin registration exist.

The first administrator is bootstrapped through private environment settings and the `admin:create` CLI command. The CLI is designed to refuse creation when an active administrator already exists.

## Authorization rules

- Guest users must not access private customer account resources.
- A signed-in customer can access only their own profile, saved data and orders.
- Customer identity must be derived from the validated server session, not from an untrusted request-body ID.
- Customers must never access administrator endpoints.
- Only an authenticated administrator may perform protected admin operations.
- Hiding controls in the frontend does not replace backend authorization.

## Cookie and CSRF expectations

For cookie-authenticated state-changing routes:

- Enforce CSRF validation.
- Enforce the expected origin/same-origin rules.
- Use appropriate `HttpOnly`, `Secure` and `SameSite` cookie settings for the environment.
- Production cookies require HTTPS.
- Do not expose session tokens or CSRF secrets in browser storage or logs.

## Password reset

Password reset delivery uses a configured backend webhook. The API sends the reset information to the delivery integration; no email provider credentials should be embedded in the frontend. Requests should remain enumeration-safe and rate-limited.

## Security tests to maintain

1. Customer A cannot read or modify customer B's profile, address, cart, wishlist or orders.
2. Unauthenticated requests cannot access private customer endpoints.
3. Customer requests cannot reach administrator operations.
4. Additional fields such as `role`, `isAdmin` or another customer ID cannot escalate privileges.
5. Revoked and expired sessions are rejected.
6. Password change/reset revokes other active sessions as designed.
7. Missing/invalid CSRF tokens are rejected on protected mutations.
8. Password-reset tokens cannot be reused or used after expiry.

See the repository's detailed security test plan for the broader test matrix.
