- For 26 kb data, took 54.53s
- https://jarvis.aerchain.io/api/capp/pending-inwards/?sortKey=createdAt&sortOrder=DESC&page=1&type=purchase-orders
- With search and without search.


---
Index suggestions by claude

```sql
 Based on the EXPLAIN evidence, run these three — in this order:

  -- 1. Fixes the plain page load (kills the full-table seq scan + sort).
  --    Covers: customerId filter + createdAt DESC sort/pagination. THE most important one.
  CREATE INDEX CONCURRENTLY idx_si_customer_createdat
    ON "StockInwards" ("customerId", "createdAt");

  -- 2. Fixes the search case (makes ILIKE '%x%' indexable + fixes the rows=1
  --    misestimate that triggers the 79s nested loop). pg_trgm already installed.
  CREATE INDEX CONCURRENTLY idx_si_searchstring_trgm
    ON "StockInwards" USING gin ("searchString" gin_trgm_ops);

  -- 3. Backstops the nested-loop inner scan (TransactionWorkflows has NO
  --    transactionId index today → 92k-row seq scan per outer row).
  CREATE INDEX CONCURRENTLY idx_tw_transactionid_active
    ON "TransactionWorkflows" ("transactionId")
    WHERE active = 1 AND status = 'ACTIVE';


```


1. For the plain page load (no search query), every page load does a parallel seq scan of the whole ~1.5 M row table and a top-N sort, just to return 20 rows.
2. What are trigram keys?
3. What do you mean by the query has to materialize all 188k
4. ctid? whats that?
5. why the random jump into the table heap?