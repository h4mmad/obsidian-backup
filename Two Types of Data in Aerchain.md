### 1. Master Data (Reference/Setup Data)

These are the "building blocks" - data that other transactions reference:

|Entity|Transaction Class|Examples|
|---|---|---|
|Products|ProductTransaction|Materials, Items, SKUs|
|Suppliers|SupplierTransaction|Vendors, Manufacturers|
|Plants|AppTransaction (generic)|Warehouses, Locations|
|Cost Centers|AppTransaction (generic)|Departments, Units|
|Users|UserTransaction|System users|

### 2. Transactional Data (Business Documents)

These are the actual business processes that reference master data:

|Entity|Transaction Class|Description|
|---|---|---|
|Requisition|RequisitionTransaction|Purchase request|
|Quote Request (RFx)|RfxTransaction|RFQ/RFP to suppliers|
|Quote Comparison|QuoteComparisionTransaction|Compare vendor quotes|
|Purchase Order|PoTransaction|Order to supplier|
|GRN|GrnTransaction|Goods receipt|
|Invoice|InvoiceTransaction|Supplier bill|
|Payment|PaymentTransaction|Payment to supplier|
|Advance|AdvanceTransaction|Advance payment|
|Intake|IntakeTransaction|Intake requests|

---

## Visual Relationship

┌─────────────────────────────────────────────────────────────────┐

│                     MASTER DATA (Setup)                         │

│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │

│  │ Products │  │ Suppliers│  │  Plants  │  │  Users   │        │

│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘        │

└───────┼─────────────┼─────────────┼─────────────┼───────────────┘

        │             │             │             │

        ▼             ▼             ▼             ▼

┌─────────────────────────────────────────────────────────────────┐

│                 TRANSACTIONAL DATA (Documents)                   │

│                                                                  │

│  Requisition → RFx → Quote Comparison → PO → GRN → Invoice → Pay│

│       │                    │             │                       │

│  (has products)      (from suppliers) (to plant)                 │

└─────────────────────────────────────────────────────────────────┘

---

## Why the Confusing Names?

The code uses "Transaction" classes for everything because:

1. Both master data and business documents go through the same integration pipeline (/v4/:transactionType/:op)

2. Both use templates (TrTemplates)

3. Both have similar operations (create, amend, upsert)

So when you call:

- POST /v4/product/create → Creates a product master record

- POST /v4/requisition/create → Creates a purchase requisition document

- POST /v4/plant/create → Creates a plant master record

They all flow through the same TransactionFactory → appropriate *Transaction class.s