
Error 500

```json
{
    "success": 0,
    "reason": "column ListingConfig.slug does not exist"
}
```


Solution:

```sql
ALTER TABLE "ListingConfigs"
ADD COLUMN "slug" character varying;
```

