- Supplier Upsert by RIL - 79
- Around ~11k upsert logs found between 10-3 pm IST, `POST /integration/tva/supplier/upsert`
- Every supplier upsert starts with a `findOne` by reference, reference field is not indexed.
  Index to be added
```sql

```
- Total supplier rows is 1,416,155. 11 K upsert calls in such a short span will increase load on the db.
- Using Lucence query check exactly how many calls happended.
- Check who all is using the upsert functionality for suppliers
- Make a find one by id for integration endpoint for supplier instead of calling find one by id for view.
  
  
  Number of unique suppliers upserted by 79.
```nrql
  SELECT uniqueCount(`requestPayload.sectionValues.supplier_details.supplier_details_reference`) AS 'distinct suppliers'
  FROM Log_Jarvis_Prod
  WHERE message LIKE '%supplier/upsert%'
    AND `requestPayload.customerId` = 79
  SINCE '2026-07-29 10:43:00' UNTIL '2026-07-29 15:57:00'
```


- All upserts have a return of findOneByIdForView
- We need to check which ones are used and which ones aren't
---

po_benchmark, po_insights, benchmark_prices