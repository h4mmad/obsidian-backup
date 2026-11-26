There are four versioning systems in the codebase:

1. V2 Services (Service layer refactoring)
	- Refactored business logic services (e.g., `purchaseOrderServiceV2`).
	- Not related to templates or mappers
	- Used for improved business logic

2. V3/V4 Template Schema Versions (Database storage)
	- V3: Uses Sequelize associations (`TrSection`,`TrField` tables)with capitalized `Sections`/`Fields`.
	- V4: Uses JSONB `schema` field with lowercase `sections`/`fields`.
	- Determines how templates are stored in the database.

3. V3/V4 Mapper Config Formats (Integration mapping)

Example 1 (V3 Format):
```json
{
  "sectionValues": {
    "type": "object",
    "fields": {
      "general_details": { ... },
      "line_items": { ... }
    }
  }
}
	  ```

- Wrapped in `sectionValues`.
- Nested by template sections
- Used for: Purchase Orders, Invoices, Requisitions

Example 2 (V4 Format):
```json
{
  "poNumber": { ... },
  "supplierId": { ... },
  "lineItems": { ... }
}
```
- Flattened structure (no `sectionValues` wrapper)
- Direct field mappings at root level.
- Used for: Intake, QuoteRequest.


### 4. V3/V4 API Routes (API endpoints)
- V3: POST /:transactionType/:op (regular routes)
- -V4: POST /v4/:transactionType/:op (v4 routes)
- Determines which handler processes the request


