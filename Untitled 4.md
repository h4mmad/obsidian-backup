```json

{
  "externalRef": "PFTL406443",
  "record": {
    "legalEntityExternalRef": "0803523647",
    "legalEntityName": "AGLIOS PVT LTD",
    "name": "HEXAROOT SOLUTIONS PRIVATE LIMITED", 
    "tax_id": "AADCH8414R",
    "country": "IN",
    "group": "Dilip Kumar",
    "groupCode": "0800002300",
    "registrationNumber": "36AADCH8414R1Z9",
    "isActive": false,
    "users": [ { "name": "…", "email": "…", "phone": "…" } ],
    "companyAssignments": [ { "companyCode": "1000", "status": "Active" } ]
  }
}

```

Any push creates.

- Naming, from decisions for the flat contract #2 
- Who updates legal-entity fields (name, PAN, group)
- In TCL prod 190 of 568 PF accounts have a different name from their main (e.g "BHARTI AIRTEL LIMITED"). So any push would keep renaming the company explain more.
  In the current payload we have only one name field.
- So in the current integration we could not name each pf? the name field was used for legal entity?
- Wouldn't the legal entity name be just the main vendor account name?

 
- Once a vendor code is generated like PFTL406443 can it be edited in SAP?
- Wait one person is one row per company?, the same email on 30 pushes stays one contact? how? then what if we want to make a user inactive only on one registration?
- Limiting a login to one GSTIN is still new work (Vendor users, below) -- what is this?

- Need clarity on how Tata's SAP stores vendor contacts. -- Adithya
- What does it mean by automatic determination will not use an invoicing-party partner that is not extended to the PO's company code? India GST picks the tax code from the invoicing party first so a PF account that invoices must carry it's own company codes?
- For the naming question check web, should we make legalEntityName mandatory?
---

- So to be clear currently, the header name becomes the legal-entity name and every registration created takes that same name. But this differs in bulk upload. Since they can add a different name for each pf.
- So name will be mandatory but legalEntityName will be optional, since name comes from each vendor record and in gstin portal it is same the same name will be there per registratoin, if they want they can send it differently.
- What is the edge case? - so external ref should be the matching thing right? since it is a new account
- 