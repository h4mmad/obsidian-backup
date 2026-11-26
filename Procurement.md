# Stages in the procurement process

### 1. Intake (capturing demand)

Intake is the starting point for demand-driven procurement. Requests for goods or services are received and captured from internal stakeholders within an organisation.

This stage involves:
- What's needed, quantity, specifications and justification
- Initial validation: ensuring the request is legitimate, within budget, and aligns with company policies.
- Gathering approvals: routing the request to appropriate managers

The intake process serves as a gateway that helps organizations maintain control over spending, ensure compliance, consolidate demand, and create visibility into what's being purchased across the organization.

### 2. Requisition (internal document)

Unlike a Purchase Order (which goes to the supplier) it's an internal document which stays within the organization. It's essentially an employee or department saying to procurement team: "We need you to buy this for us". It formally requests the procurement team to purchase specific goods or services.

It triggers the approval workflow - the requisition gets routed through managers, budget owners or procurement teams for approval.

It captures detailed requirements:
- item description, specs
- quantity
- when it's needed
- why it's needed
- estimated cost
- preferred supplier (if any)

#### Intake vs Requisition:
Think of it this way:
- **Intake** = The initial request/need expressed by the stakeholder (could be informal)
- **Requisition** = The formalized, structured document that results from intake

Intake and requisition can be the same step from a system perspective in an ERP system.

## Is there an existing supplier or need to source a supplier?

## Path 1: Existing Supplier/Contract (Direct Path)

**Purchase Order (PO) creation** → Send to supplier

If there's already:

- An approved supplier for this item
- An existing **Rate Contract** with agreed pricing
- A catalog item with a known vendor

Then procurement (or the system automatically) converts the approved requisition directly into a **Purchase Order** and sends it to the supplier.

## Path 2: Need to Source a Supplier (RFQ Path)

**Quote Request (RFQ/RFP)** → **Quote Comparison** → **Supplier selection** → **PO creation**

If there's no existing supplier or you need competitive bidding:

1. Create a **Quote Request** based on the requisition details
2. Send to multiple potential suppliers
3. Receive quotes back
4. Do **Quote Comparison** to evaluate options
5. Select winning supplier
6. If new supplier: **Supplier On-boarding**
7. Optionally create **Rate Contract** for future purchases
8. Create and send **Purchase Order**

---


## Fulfillment phase

### GRN (Goods Receipt Note)
- Documentation of what actually was received.
- Primary responsibility of the warehouse / receiving team.
- GRN creation may require sign-offs from:
	- QA team (quality approval)
	- Engineering team (technical acceptance)
	- End user department (functional verification)
### Invoice
- After delivery (or according to payment terms), supplier sends an invoice

## 3 way match
- **Crucial step**: Procurement / Accounts Payable matches three documents
	1. Purchase Order (PO) -> What we ORDERED
	2. Goods Receipt Note (GRN) -> What we RECEIVED
	3. Invoice -> What we're billed for.

Match? Invoice approved for payment
Mismatch: Invoice held, query sent to supplier -> need to investigate.


---

## GRN reversals

It is cancelling or 'undoing' a previously created Goods Receipt Note. It's like a "Ctrl + Z" for goods receipt.

Why would you need to reverse a GRN?
1. Data entry error: receiving team creates GRN for 25 laptops when 15 laptops received.
2. Quality rejection after initial receipt
3. Wrong item recorded
4. Duplicate GRN
5. Goods returned to supplier
6. Wrong quantity
7. Wrong PO reference


## Stock Inward

---
# Incoterms - International Commercial Terms
- they are a set of standardised, globally recognized rules that define who is responsible for what in international trade - specifically, who pays for shipping, who buys insurance, and crucially, at what point does the risk of goods transfer from the seller to the buyer.
- The core problem they solve:
	- When a buyer in mumbai orders goods from supplier in germany, dozens of questions arise:
	- Who books and pays for the freight?
	- Who arranges export customs clearance?
	- Who arranges import customs clearance?
	- If the goods are damaged on the ship, who bears tthe loss?

## Sealed Bid
- A sealed bid is a procurement method where all suppliers submit their prices simultaneously and confidentially, without knowing what any competitor has quoted. After a date the buyer can see all the bids and evaluate.

## Category (L1) - Indirects
- Indirects (also called Indirect Spend or MRO) - Maintenance, Repair & Operations in manufacturing contexts refers to everything a company buys that does not go directly into the product it sells.

## Payment terms
- Payment terms define when the buyer will pay the supplier, after the goods or services are delivered and invoiced.

