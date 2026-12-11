# Frontend Guide

## Responsibility

`apps/web` contains the React storefront and browser-facing application. It presents catalogue and account experiences, collects user input and communicates with the backend API.

The frontend is **not** an authority for prices, stock, payment status, order ownership or user roles. Those decisions must be revalidated by the API.

## Main customer journeys

- Browse and search the product catalogue.
- Filter products by available catalogue attributes.
- Open product details and select an available size/colour variant.
- Add variants to the cart.
- Maintain a guest wishlist in the browser.
- Request a server-calculated cart quote.
- Sign in or register for a customer account.
- Use guest or signed-in checkout as supported by the backend.
- View own account and order information when authenticated.

The exact implementation and availability of each journey may change during development; verify current routes and components in `apps/web/src`.

## Data handling

### Cart

The browser persists variant identifiers and quantities, not authoritative price or stock. The backend quote and order services load current product/variant data and calculate the amounts.

Treat local storage as untrusted and potentially editable by the user. On load and submission, validate and reconcile its contents with the API.

### Wishlist

Guest wishlist state is persisted by product slug in the browser. It is not the same as the server-authoritative cart or order system. Signed-in synchronization must be scoped to the authenticated customer.

### Authentication

Authentication uses backend-managed HTTP-only cookies. Do not store passwords, session IDs, session tokens, CSRF secrets or provider credentials in localStorage/sessionStorage. Do not attempt to implement authorization solely with client route guards.

## Secure frontend practices

- Render untrusted text as text; avoid unsafe HTML insertion.
- Treat product descriptions, search terms, profile fields and API responses as untrusted.
- Validate API response shapes before using them where the app already uses Zod contracts.
- Do not expose server environment variables or merchant secrets in Vite client variables.
- Avoid logging credentials, cookies, tokens or personal order data.
- Ensure sign-out and account switching clear customer-specific in-memory state.
- Handle unauthorized responses without leaving stale private information visible.
- Use safe URL handling for images and external links.
- Keep errors user-friendly and avoid showing stack traces or backend internals.

## Frontend testing

Current automated frontend tests use Vitest, jsdom and React Testing Library. The suite includes tests for catalogue behavior, cart operations/persistence, and customer account/saved-item synchronization.

Commands:

```powershell
npm run test --workspace=@fashion-store/web
npm run typecheck --workspace=@fashion-store/web
npm run build --workspace=@fashion-store/web
```

Recommended security regression additions include XSS rendering tests, account-switch state isolation, unauthorized route behavior, malicious local-storage values, redirect validation and CSRF behavior in real-browser tests.

## Where to look

- Frontend application: `apps/web/src`
- Frontend package scripts and dependencies: `apps/web/package.json`
- Frontend test setup: `apps/web/src/test`
- Frontend tests: `apps/web/src/features/**` test files
