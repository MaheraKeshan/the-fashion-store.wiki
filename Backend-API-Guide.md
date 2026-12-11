# Backend and API Guide

## Responsibility

`apps/api` contains the Express REST API, validation schemas, middleware, backend services, Mongoose models and operational scripts.

The API prefix is `/api/v1`.

## Architectural conventions

- Keep route handlers thin.
- Put business logic in services.
- Validate request bodies, route parameters and query parameters.
- Reject unexpected fields where schemas use strict validation.
- Never trust client-supplied prices, stock values, roles, payment status or order totals.
- Scope private data access to the authenticated principal on the server.
- Keep third-party provider secrets on the backend.
- Use explicit transaction/session handling for multi-document atomic operations.

## Important API areas

The following routes are known project interfaces. Confirm current route registration and request/response schemas in source before building a client integration.

| Area | Route or route family | Purpose |
|---|---|---|
| Health | `GET /api/v1/health` | Basic API health |
| Readiness | `GET /api/v1/health/ready` | Checks required dependencies such as MongoDB and Redis |
| Catalogue | `GET /api/v1/products` | Product listing and filters |
| Product detail | `GET /api/v1/products/:slug` | Active product by slug |
| Cart quote | `POST /api/v1/cart/quote` | Server-side price and availability quote |
| Order creation | `POST /api/v1/orders` | Server-calculated checkout and order creation |
| Order tracking | `POST /api/v1/orders/track` | Limited order status lookup using verification data |
| Customer order history | `GET /api/v1/customer/auth/orders` | Authenticated customer's own orders |
| Admin login | `POST /api/v1/admin/auth/login` | Administrator sign-in |
| Admin session | `GET /api/v1/admin/auth/session` | Validate current administrator session |
| Admin logout | `POST /api/v1/admin/auth/logout` | Revoke administrator session |
| PayHere notification | `POST /api/v1/payments/payhere/notify` | Receive and verify provider notification |

Customer profile, delivery-address, saved-item, order administration and delivery-setting routes are implemented as route families; inspect the router files for current method/path details.

## Validation and error handling

- Use the project's Zod schemas and existing validation conventions.
- Reject malformed and unexpected input.
- Apply bounds to pagination, quantities, list sizes and string lengths.
- Do not return raw database documents if they contain internal fields or secrets.
- Return appropriate client errors for invalid requests and authentication/authorization failures.
- Avoid leaking stack traces, connection strings, database names or secret configuration.

## Authentication and authorization

Protected operations must validate the server-side session and enforce ownership/role checks. A user-provided customer ID or role must not override the authenticated identity.

State-changing cookie-authenticated routes must enforce the project's CSRF and same-origin protections.

## Transactions

Use one MongoDB session for all participating reads and writes in an atomic workflow. Do not run operations in parallel within a transaction unless the driver/Mongoose usage explicitly supports it; MongoDB transaction operations should generally be sequenced.

Do not silently fall back to individual writes when transactions are unsupported. Report a clear failure.

## Operational scripts

API scripts are under `apps/api/scripts`. The main API TypeScript config is scoped to `src`, so scripts are checked separately with:

```powershell
npm run typecheck:scripts --workspace=@fashion-store/api
```

Review scripts before running them against any shared database. Catalogue import defaults to dry-run; `--apply` requires a transaction-capable MongoDB deployment.
