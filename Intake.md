**Questions**
1. What is `prAutoRelease`? how does it work?
2. What is `rfxAutoRelease`?
3. Why `sessionId`?
4. Why `reference`?
5. `postCreateProcessFlag`?
6. `sourcingInstructions`?
7. How does `isNegotiationActive` work?
8. `budgetConsumptionUpdateFlag`
9. Whats the difference between:
10. Check how intake is converted to requisition?
 
```js
Intake.belongsTo(models.User, {
      foreignKey: 'userId',
    });
    Intake.belongsTo(models.User, {
      foreignKey: 'initiatedById',
      as: 'InitiatedBy',
    });   
   
```

difference between userId, initiatedBy and purchaserId

intake has many intake items
what is an intake?

intake has many transaction workflow

intake has many quoteRequest, foreignKey: 'intakeId' as 'QRs'.

intake has many collaborators.

what is a dimension? 

---

**Step 1**
Intake transitions through approval workflows -> Status becomes released.

**Step 2**
Auto-Conversion Check
- `prAutoRelease` === 1 (requisition enabled)
- `rfxAutoRelease` === 1 (quote request enabled)

**Step 3**
- Sourcing Type Determination
	- Product has ID? -> Check product PPM Age ??
	- determine 'requisition' or 'negotiation' or null

**Step 5**
-  convertedQuantity += conversion_quantity
- convertedQuantity += conversion_quantity                                                                                                         
  if (convertedQuantity >= total_quantity) → 'processed'                                                                                           
  else if (convertedQuantity > 0) → 'in-progress'     ??

**Step 6 - Intake Status Recalculation**

if (all_items_processes) -> 'processed'
else if (some_items_processes) -> 'partially-processed'
else -> stays 'released'

An intake has many `TransactionWorkflow` which have `WorkflowStages`.

An intake has many IntakeItems which has many quoteRequisitinoItem / requisition item.

Budget Assignment - which budget this purchase draws from.
Business rule: Drafts get temporary codes like `DRAFT-12345`. On submit, they get official codes like `INTK-00001`.

Intakes uses a workflow engine that supports multi-stage approvals. Approvers are NOT stored directly on the intake they are managed through TransactionWorkflow records.

Active approvers receive email
->
approve, reject or review
->
moves to next approvers
->



---
integration id 1620
department field has array, only send reference

payment_terms, key

---
The approval workflow

Intake uses a workflow engine that supports multi-stage approvals. Approvers are NOT stored directly on the intake - they're managed through `TransactionWorkflow` records.

| Type                | Purpose                   | Example                  |
| ------------------- | ------------------------- | ------------------------ |
| ApproverAssignment  | Who approves the request  | Manager -> Finance -> VP |
| PurchaserAssignment | Who executes the purchase | Procurement Officer      |

Each approval stage can be one of three types:
1. APPROVE - Must explicitly approve or reject
2. REVIEW - Must review and provide feedback
3. ACKNOWLEDGE - Must acknowledge receipt

---
### Conversion Decision Logic
The system automatically determines how each item should be procured.

**Sourcing type determination**
- For each intake item:
	- Has product ID 
		- NO - Create RFX (Need to source)
		- Check PPM Age
			- How old is the last purchase
		- Check Field Filters (Does product meet criteria?)
			- Passes All - Requisition (Direct PO)
			- Fails Any - Negotiation (RFX needed)

**Sourcing type criteria**
- PPM Aging
	- is the last purchase price recent enough?
	- Ex. Must be bought within 90 days
	- Field Filters
		- Does the product meet specific conditions?
		- Ex. Category = Office Supplies AND Price < $1000.

### Two conversion paths

- Path A: Purchase Requisition (PR)
- When known product with recent pricing, trusted supplier

Intake 


---
Why is the documentId used when intake-canvas-update is being called?