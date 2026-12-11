# Cart, Orders and Inventory

## Cart data model and trust boundary

The browser persists only variant IDs and quantities. It must not be treated as the source of truth for price, compare-at price, stock or availability.

`POST /api/v1/cart/quote` validates the submitted variant IDs and quantities, loads current active catalogue records and calculates the quote server-side. A quote does not reserve stock.

## Checkout

Order creation accepts customer/contact/address data and variant IDs/quantities; the server calculates product and delivery charges from current database records, revalidates stock and stores immutable snapshots.

Guest and signed-in customer checkout are both supported by the project's design. Signed-in orders are attached to the authenticated customer ID, never a client-submitted customer ID.

## Idempotency

New COD orders store a canonical SHA-256 request fingerprint. Reusing an idempotency key for a changed checkout payload should return HTTP 409. Equivalent retries should replay the original order summary rather than creating a duplicate order or decrementing stock twice.

Existing orders without fingerprints are kept replay-compatible for migration safety.

## Stock safety

Order placement uses a MongoDB transaction so that order creation and stock decrement are atomic. Concurrent checkout tests should verify that only one order can consume the final available unit.

The cart quote does not reserve stock. Checkout must always revalidate inventory before committing.

## Cancellation and fulfilment

Administrator order status transitions are forward-only. Cancellation is restricted to eligible unpaid orders and restores stock atomically with the status change and audit event. Repeated cancellation must not restore stock more than once.

Cash-on-delivery payment collection is an administrator-confirmed action available only under the backend's defined conditions. Customers cannot mark their own orders paid.

## Order tracking

Order tracking validates the order number and checkout phone and returns limited status/timestamp information. It is rate-limited. It must not disclose customer profile information, address details or full order data.

## Security regression scenarios

- Change a cart's price in browser storage or request JSON; server totals must remain authoritative.
- Submit another customer's identifiers; backend ownership must prevent access.
- Attempt negative, fractional, zero where disallowed, excessive or duplicate quantities.
- Submit inactive/nonexistent variants or insufficient stock.
- Retry identical requests with the same idempotency key.
- Reuse a key with changed payload and verify conflict handling.
- Run concurrent checkouts for the last unit.
- Verify cancellation/stock restoration is atomic and idempotent.
