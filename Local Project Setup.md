1. Get access to Aerchain repositories, you'll get an invite
2. Clone `Jarvis`, `TVA`, `Tom`, `Spike`
3. Create a .env in the root of Jarvis directory
4. Paste the environment variables provided
5. Install posgresql and pgAdmin
6. create a database in postgres with the same name as mentioned in the .env
7. create a user in postgres with the same name as mentioned in .env
8. Use the database dump provided and import it into the database mentioned in .env, jarvis uses this db.
9. you may get `jarvis` role doesn't exist
10. ignore that use no owner flag in `pg-restore`
11. in `tom` create .env and point to jarvis
12. When running `tom` front-end you will encounter the following errors




---
# Database setup 
### Overview
- The guide explains installing and setting up `PostgreSQL`, `pgAdmin4`
- Importing the DB dump (use pg-restore)

**Note: The dump may not represent the latest schema or migration, use `alterQueries.sql`** to add columns in ad-hoc manner.

You may encounter the following types of errors when creating transactions like requisitions, POs etc.:
```js
{
    "success": 0,
    "reason": "column TransactionLog.redirectionUrl does not exist"
}
```

```js
{
    "success": 0,
    "reason": "column \"activeRoleIds\" of relation \"TransactionWorkflows\" does not exist"
}
```

**Solution:**
Go to `alterQueries.sql`, from there run the appropriate SQL query. That file is used to run ad-hoc queries.

---






