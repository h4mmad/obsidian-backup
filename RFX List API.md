1. Currently the database needs to scan the entire ~16 K records and then apply offsets.
	- Optimize this to last seen id

2. DB_POOL_MAX is configured correcty.
3. No need of keep keep alive in http agents


4. Check if findAllForListing is used anywhere else or only for the API.
5. Try and convert the controller based query to sql literal.
6. During load test, observe pg_activity


---
## Changes
1. Why distinct removed?
The COUNT query is the problem. Because of `distinct: true`, Sequelize includes all the LEFT JOINs in the COUNT. It joins 15,975 QRs with 371,159 SQRs, producing 79,109 rows, sorts them, then collapses back to 15,975 via `COUNT(DISTINCT id)`. **187ms** — completely wasted work because LEFT JOINs can never reduce the row count.