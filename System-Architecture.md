# System Architecture

## Architectural style

The application starts as a **modular monolith** in an npm-workspaces monorepo. The frontend and backend are separate workspaces, with shared TypeScript contracts in `packages/shared`.

```mermaid
flowchart TD
    Browser[Customer or admin browser]
    Web[React storefront\napps/web]
    API[Express REST API\napps/api]
    Shared[Shared contracts\npackages/shared]
    Mongo[(MongoDB)]
    Redis[(Redis)]
    PayHere[PayHere hosted checkout\nand notification service]
    Reset[Password-reset delivery webhook]

    Browser --> Web
    Web -->|HTTPS / JSON| API
    Shared -. contracts used by .- Web
    Shared -. contracts used by .- API
    API --> Mongo
    API --> Redis
    API <-->|Checkout / signed notifications| PayHere
    API -->|Reset delivery request| Reset
```

The diagram represents logical responsibilities, not a production deployment topology.

## Workspace responsibilities

| Path | Responsibility |
|---|---|
| `apps/web` | React customer storefront and frontend application |
| `apps/api` | Express REST API, domain services, models, middleware and scripts |
| `packages/shared` | Shared contracts and types used by workspaces |
| `.github/workflows` | GitHub Actions CI workflows |
| `docs` | Version-controlled project documentation |

## Request flow

1. The browser renders the React application.
2. The frontend calls the versioned API under `/api/v1`.
3. Express middleware handles cross-cutting controls such as security headers, origin restrictions, request parsing, authentication, CSRF protection and rate limiting where applicable.
4. Route handlers validate/dispatch requests and call backend services.
5. Services enforce business rules and use Mongoose models to read or mutate MongoDB.
6. Redis is used for shared rate-limiting state where configured.
7. External payment notifications are verified by the backend before changing an order's payment state.

## Local development endpoints

| Component | Typical local URL |
|---|---|
| Storefront | `http://localhost:5173` |
| API | `http://localhost:5000` |
| API health | `http://localhost:5000/api/v1/health` |
| API readiness | `http://localhost:5000/api/v1/health/ready` |

Ports can be changed by local configuration. A health response is not equivalent to a production-readiness assessment.

## Design principles

- Keep business logic in services, not route handlers.
- Treat every browser request as untrusted.
- Do not trust client price, stock, role or payment-state fields.
- Keep provider credentials and signing secrets on the backend.
- Use transactions when multiple database changes must succeed or fail together.
- Use explicit API versioning and shared contracts where practical.
- Prefer observable, testable functions and isolated integration tests.

## Transaction-capable MongoDB

Some operations rely on MongoDB transactions. They must run against a replica set or another transaction-capable MongoDB deployment. A standalone local MongoDB server is not sufficient for those operations. The application must fail clearly rather than silently degrade to non-transactional writes.

## Architecture changes

When a design decision materially changes a data model, trust boundary, API contract or operational dependency, update this page and record the decision in the repository's architecture documentation if such a record exists.
