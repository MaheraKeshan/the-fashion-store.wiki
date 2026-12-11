# Database Architecture

## Database technology

The API uses MongoDB through Mongoose. Models use the default Mongoose connection configured by the API database module.

## Main catalogue collections

| Model | Collection | Main purpose |
|---|---|---|
| `Category` | `categories` | Catalogue taxonomy and hierarchy |
| `Collection` | `collections` | Merchandising groups |
| `Product` | `products` | Product description and catalogue relationships |
| `ProductVariant` | `product_variants` | SKU, size, colour, price and stock |

A product references one category through `categoryId` and zero or more collections through `collectionIds`. Variants are stored separately and reference their product through `productId`.

## Other domain data

The API also has models for customer/admin authentication and sessions, orders, store settings and audit events. Consult `apps/api/src/models` for the exact current schema and indexes. This page intentionally does not duplicate every field because schemas evolve.

## Important data rules

- Category, collection and product slugs are unique.
- Variant SKUs are unique.
- A compound unique index prevents duplicate size/colour pairs for one product using the model's configured collation.
- Variant price and optional compare-at price are authoritative; product documents do not provide a fallback price.
- `stockQuantity` belongs to a variant.
- Currency amounts are whole-LKR integers.
- Orders preserve immutable checkout snapshots rather than relying on future edits to products or customer addresses.

## Indexes

Required indexes are declared in Mongoose schemas and prepared by the API's database-index script. Index deployment must be reviewed and verified against the target database. Do not assume that an index declaration in source proves that the index exists in a deployed database.

Before a production rollout, verify the required unique indexes and resolve any existing duplicate data before index creation.

## Transactions

The project uses transactions for workflows where partial updates would corrupt business state, including order placement and cancellation. The catalogue importer also runs its apply operation transactionally across categories, collections, products and variants.

Transaction requirements:

- MongoDB must run as a replica set or another transaction-capable deployment.
- All participating operations must use the same session.
- On a later write failure, earlier writes in the transaction must roll back.
- Do not use a non-transactional fallback for operations whose correctness depends on atomicity.

## Development and test databases

Use isolated development/test databases. Integration tests use an in-memory MongoDB replica set where configured by the test suite. Do not run destructive database operations against Atlas/shared/production data as part of ordinary test runs.

## Backups and retention

The project has exercised an encrypted local backup/restore drill. Operational backup scheduling, retention, access controls and final legal/business retention decisions must be reviewed and documented before production. Do not infer a final retention policy from the existence of a backup script or test.
