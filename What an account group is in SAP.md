In SAP, every vendor (or Business Partner with a vendor/supplier role in S/4HANA) is created under an **account group**.

- Are vendors modelled as Business Partner in S/4HANA? What other entities are also created as Business Partner?
- The account group is a classification that decides how the vendor master behaves.
	- It controls which number range the vendor ID comes from.
	- Which fields are mandatory, optional, or hidden (for example, whether a GSTIN, PAN, or bank SWIFT code is required).
	- Whether the vendor is a one-time or regular vendor, and sometimes which partner functions and reports apply.

The vendors sourcing alone doesn't matter, an Indian distributor buys goods from Germany, clears custom itself, and then sells them to TCL from it's Indian warehouse. For TCL, that's a normal domestic purchase with a regular GST invoice, so the vendor would still be **DOMS**. Where the distributor got the goods is irrelevant to TCL's books.

In SAP terms, each Tata Communications legal entity is a separate **company code**.
Why is a GST invoice needed?
What is zero rated under GST?

Is an invoice enforceable by law? if so, how can an invoice created in india be enforceable by the foreign vendor, i.e how can the foriegn vendor make a case if tata doesn't pay them. 