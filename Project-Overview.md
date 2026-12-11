# Project Overview

## Purpose

The Fashion Store is an e-commerce application for clothing retail. The project is being developed as a modular monolith with a React customer storefront and an Express REST API. It is intended to support product discovery, shopping, customer accounts, order management and payment options.

The retail context includes clothing for women, men and children, with products such as basics, jeans and T-shirts. The exact catalogue, product data and business policies must be confirmed by the business; do not assume example data is approved production data.

## Application scope

### Customer-facing capabilities

The application architecture and current implementation work include:

- Product catalogue listing and product detail views.
- Catalogue filtering/search, including gender, category/collection, size, colour and price-related filters.
- Variant selection with variant-specific price and stock.
- Browser-persisted guest cart and wishlist.
- Server-generated cart quotes.
- Guest checkout and signed-in customer checkout flows.
- Customer registration, sign-in, profile and order-history capabilities.
- Delivery-address support for signed-in customers.
- Cash on Delivery (COD) and optional PayHere hosted checkout.

The implementation of individual screens or edge cases may still be in progress. Check the source and GitHub Issues before treating any item as complete.

### Administrator capabilities

The backend includes an administrator authentication model and protected operations such as order administration and delivery-setting management. The current role model has one administrator role; a multi-role permission system is not assumed.

### Technical capabilities

- npm workspaces monorepo.
- Zod request/import validation.
- Mongoose models and MongoDB indexes.
- Redis-backed rate limiting.
- MongoDB transactions for operations that require atomic updates.
- Automated tests and GitHub Actions CI.

## Roles and trust boundaries

| Actor | Intended access |
|---|---|
| Guest visitor | Public catalogue, guest cart/wishlist and supported guest checkout |
| Signed-in customer | Own profile, saved data, orders and customer operations |
| Administrator | Protected admin operations, including order and store-setting management |
| External payment provider | Sends signed payment notifications to the backend; it does not receive admin/customer session authority |

The backend must enforce each boundary. Hiding links or pages in React is not an authorization control.

## Business and data conventions

- Currency is LKR.
- Monetary values are whole-rupee integers.
- Product variant price and optional compare-at price are authoritative at the variant level.
- Stock quantity belongs to the variant.
- Orders preserve server-created price and address snapshots.
- The client sends variant identifiers and quantities; the backend recalculates authoritative pricing and availability.
- Product, category and collection slugs and variant SKUs have uniqueness requirements enforced by validation/indexes.

## Out of scope or not assumed complete

The following must not be represented as finished unless a later issue or implementation explicitly completes them:

- Production hosting and deployment.
- PayHere live-mode activation and real-payment verification.
- Final business/legal data-retention policy.
- Final production delivery-area and delivery-fee approval.
- Complete production monitoring and incident-response arrangements.
- A full independent penetration test or compliance certification.

## Project links

- [Main repository](https://github.com/MaheraKeshan/the-fashion-store)
- [Issues](https://github.com/MaheraKeshan/the-fashion-store/issues)
- [Actions](https://github.com/MaheraKeshan/the-fashion-store/actions)
