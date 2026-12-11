# PayHere Integration

## Scope and development mode

PayHere is an optional hosted-checkout integration. Keep `PAYHERE_MODE=sandbox` during development and testing. Live mode must not be enabled until the application, merchant configuration, notification endpoint and end-to-end verification are deliberately approved.

This Wiki does not claim that live payment processing has been verified.

## Trust model

- The browser must not calculate or authorize the final amount.
- The API creates the checkout payload and signature using backend-only configuration.
- Merchant credentials remain on the backend and must never be sent to React or exposed in API responses/logs.
- PayHere sends server-to-server notifications to the configured notify endpoint.
- The API verifies merchant identity, signature, order match, amount and currency before changing payment state.

## Checkout flow (logical)

1. Customer submits checkout details and variant IDs/quantities.
2. API revalidates stock, product prices and order amount.
3. API creates the order and server-generated PayHere checkout payload/hash.
4. Browser is redirected to the configured PayHere hosted checkout endpoint.
5. PayHere sends a notification to the backend.
6. Backend validates the notification and applies an allowed state transition to the matching order.

The browser return/redirect must not be treated as proof of payment. The verified server notification is the authority for payment reconciliation.

## Payment state safety

The application supports paid and chargeback payment-state handling. A valid notification may update only its matching PayHere order. Replayed or duplicate notifications must be idempotent. Invalid merchant/signature/amount/currency/order combinations must not modify order data.

This documentation does not describe refund functionality as implemented.

## Sandbox security checklist

- Invalid signature is rejected.
- Invalid merchant ID is rejected.
- Amount mismatch is rejected.
- Currency mismatch is rejected.
- Unknown order is rejected.
- A notification cannot affect a different order.
- Duplicate success notifications do not duplicate transitions.
- Duplicate chargeback notifications are idempotent and preserve relevant metadata.
- Non-terminal statuses do not incorrectly mark an order paid.
- A COD order cannot be reconciled as a PayHere payment.
- Credentials and notification secrets do not appear in frontend bundles, logs or responses.

## Configuration and rollout

Use the environment schema and current deployment configuration as the source of truth for variable names and URL requirements. Production payment notification URLs must use HTTPS. Keep test credentials out of Git and Wiki pages.

Before live mode: complete sandbox verification, verify a stable HTTPS notification endpoint, review merchant configuration, verify logging/monitoring, and obtain explicit business approval. Do not use real payment data in automated tests.
