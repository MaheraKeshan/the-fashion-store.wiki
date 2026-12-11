# The Fashion Store Wiki

Welcome to the developer and project handbook for **The Fashion Store**, a MERN-based clothing e-commerce application being developed for a clothing retail business in Bambalapitiya, Sri Lanka.

> **Development status:** This project is still under active development. This Wiki documents the architecture and behaviours established so far, and identifies work that remains subject to implementation, verification or business decisions. A page in this Wiki is not proof that a feature is production-ready.

## Start here

- [Project Overview](Project-Overview) — purpose, scope, roles and project conventions.
- [System Architecture](System-Architecture) — application components and how they communicate.
- [Development Setup](Development-Setup) — local prerequisites and workspace commands.
- [Frontend Guide](Frontend-Guide) — React application structure and client-side responsibilities.
- [Backend and API Guide](Backend-API-Guide) — Express API, services, validation and route conventions.
- [Database Architecture](Database-Architecture) — MongoDB models, relationships, indexes and transactions.
- [Authentication and Authorization](Authentication-and-Authorization) — customer/admin sessions, permissions and CSRF.
- [Cart, Orders and Inventory](Cart-Orders-and-Inventory) — server-authoritative cart quotes, checkout and stock handling.
- [PayHere Integration](PayHere-Integration) — hosted checkout and notification handling.
- [Testing and CI](Testing-and-CI) — unit/integration tests and GitHub Actions.
- [Security and Operations](Security-and-Operations) — security baseline, secrets, backup and operational cautions.
- [Development Workflow](Development-Workflow) — GitHub Issues, commits and contribution expectations.

## Project at a glance

| Area | Current project convention |
|---|---|
| Architecture | Modular monolith in an npm-workspaces monorepo |
| Frontend | React storefront in `apps/web` |
| Backend | Express REST API in `apps/api` |
| Shared contracts | `packages/shared` |
| API prefix | `/api/v1` |
| Currency | LKR; whole-rupee integer amounts |
| Local frontend | Typically `http://localhost:5173` |
| Local API | Typically `http://localhost:5000` |
| Database | MongoDB / Mongoose |
| Shared rate limiting | Redis |
| Online payments | PayHere hosted checkout; keep sandbox mode during development |

## Important project principles

1. **The server is authoritative.** Never trust client-submitted prices, stock quantities, roles, payment status or order totals.
2. **Business logic belongs in backend services**, not route handlers.
3. **Protect customer boundaries.** Every private customer resource must be scoped to the authenticated customer on the server.
4. **Use transactions for related state changes** where MongoDB transaction support is required, such as order placement, cancellation and catalog import apply operations.
5. **Dry-run first.** Data import and operational scripts should validate input before applying changes.
6. **No production assumptions.** Local test results do not prove that live hosting, live payment processing or production infrastructure has been configured.

## Source of truth

The application code and committed documents in the main repository are authoritative. This Wiki is a developer-friendly guide and should be updated when implementation changes.

Detailed security test cases are maintained in the main repository at [docs/security/SECURITY_TEST_PLAN.md](https://github.com/MaheraKeshan/the-fashion-store/blob/main/docs/security/SECURITY_TEST_PLAN.md?utm_source=chatgpt.com). This Wiki's Security and Operations page provides an overview and links to that canonical document.

## Current development status

Features, tests and workflow checks evolve. For the current state, consult:

- GitHub [Issues](https://github.com/MaheraKeshan/the-fashion-store/issues)
- GitHub [Projects](https://github.com/MaheraKeshan/the-fashion-store/projects)
- GitHub [Actions](https://github.com/MaheraKeshan/the-fashion-store/actions)

Do not rely on a historical test count or a Wiki page to determine whether the latest commit is green. Check the latest workflow run.
