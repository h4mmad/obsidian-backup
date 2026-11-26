A mapper object (`MapperConfig`) is a configuration that defines how to transform data between:
- ERP format (external system) t <---> Aerchain format (internal system)
- There are two types of mapper configs
	1. `requestMap`
	2. `responseMap`

It's essentially a **translation dictionary** that tells the system:
- "When you see field `EBELN` in ERP data, map it to `poNumber` in Aerchain"
- "When you see field `LIFNR` in ERP data, map it to `supplierId` in Aerchain"
- "Apply `uppercase` formatter to the `supplierName` field"

**Why is it used?**
- Different ERP systems use different field names for the same concept.
- Aerchain needs a **unified format** internally, but must accept data from all these systems.


```js
{
  "fieldName": {
    type: 'string' | 'number' | 'boolean' | 'object' | 'array',
    key: 'ERP_FIELD_NAME',        // ← What user types in UI
    formatter: 'uppercase',        // ← Optional transformation
    identificationKey: 'aerchainField'  // ← Aerchain field identifier
  }
}
```


Example:

```js
{
  "poNumber": {
    "type": "string",
    "key": "EBELN",  // ← ERP field name
    "identificationKey": "poNumber"  // ← Aerchain field
  }
}
```



### Field Config
A field config describes how that field should be mapped.

```typescript
export type MapperConfig = { [key: string]: FieldConfig };

export type FieldConfig =

| StringFieldConfig

| NumberFieldConfig

| BooleanFieldConfig

| ArrayFieldConfig

| ObjectFieldConfig;

```

#### Array Field Config
Used for Arrays of items (line items, attachments, etc.)


```js

{

type: 'array',
key: 'items', // ERP array field name
depth: 1, // Array depth (1 = simple array, 2+ = nested)
valueType: 'object', // Type of items in array
fields: { // Field mappings for each array item
	'quantity': {
		type: 'number',
		key: 'qty',
		identificationKey: 'quantity'
	},
	'unitPrice': {
		type: 'number',
		key: 'price',
		identificationKey: 'unitPrice'
	}
},
identificationKey: 'lineItems'
}

```


---

**Output (Aerchain Format)**:

```json

{

"general_details": {

"poNumber": "PO-12345",

"supplierId": "SUPPLIER-001",

"currency": "USD" // ← Formatter applied (uppercase)

},

"line_items": [

{

"quantity": 100,

"unitPrice": 50.00,

"productCode": "PROD-001"

},

{

"quantity": 200,

"unitPrice": 75.00,

"productCode": "PROD-002"

}

]

}

```


With dot notation support, nesting is avoided?


---
# V3 vs V4 format


### V3 format (legacy)

**Structure**: Nested under `sectionValues`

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


### V4 format (new)

**Structure**: Flattened, with `lineItems` array
**Used for**: Intake, QuoteRequest (newer transaction types)

```json
{
  "poNumber": {
    "type": "string",
    "key": "EBELN",
    "identificationKey": "poNumber"
  },
  "supplierId": {
    "type": "string",
    "key": "LIFNR",
    "identificationKey": "supplierId"
  },
  "lineItems": {
    "type": "array",
    "key": "items",
    "depth": 1,
    "fields": { ... }
  }
}
```


**Where Mapper is stored**
**Database** : `IntegrationConfig` table in PostgreSQL

- `requestMap` (JSONB) - Maps ERP → Aerchain (for incoming data)
- `responseMap` (JSONB) - Maps Aerchain → ERP (for outgoing data)


---
# Mapper structure for Outbound (Jarvis --> ERP)

