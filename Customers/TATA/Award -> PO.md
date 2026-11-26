Questions
1. What details of an award can go outbound?
2. What info does an award actually contain?
3. An Award is scoped to a single vendor?
4. What are award flows the system supports?
	1. Intake -> Award
	2. RFQ -> Award
5. Is it always one 1:1 mapping of award and vendor?
6. So if there are 2 line items in an rfq, two vendors, vendor 1 can quote line item 1, qty 8/10 for a price, vendor 2 can quote line item 2, qty 10/10, but vendor 1 also quotes line item 2 qty 3/10, is this scenario possible?
7. Why converting an award to PO
8. How does the award allocation split work?

An award can have multiple vendors `award_vendors`. A single vendor can even hold multiple lanes. (eg. one per item-category split). This is why converting to PO produces one PO per vendor. - the vendor split is baked into the award structure.

