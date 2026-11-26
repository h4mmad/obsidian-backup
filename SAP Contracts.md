1. Are stored in which SAP table?
2. How does an amendment in SAP behave same row, or new row?
3. Items and lines will not carry deletion indicator, they will behave based on omission, a full snapshot of the RC lines keeps it, if one line item is omitted, it is marked deleted, if one lot is removed, it is deleted as well as its' lines, if one line within a lot is removed, that line only is deleted, lot kept.
	1. How does deletion of lots usually happen in SAP, do they delete the entire lot or just an item?

4. ATL-1559 says amendment is a new row. How often do SAPs push amendments. Should we even support amendments of a contract? Amendment - new row or same row? (Same row)
5. What is the contract_pool table for?
6. Can SAP update an active contract?
7. If a contract is amendable in what statuses?
8. Does create use a verb? how about amend/edit?


## Questions to ask product
1. Should amendment of contract be currently supported? Yes/No
2. Yes - in which status's of the contract should it be amendable/editable?
3. 
4. `deletionIndicator` is not required
5. 