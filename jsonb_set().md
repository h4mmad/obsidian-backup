The `jsonb_set()` function allows you to replace an existing value specified by a path with a new value in JSON document of the JSONB type.

More specifically, the `jsonb_set()` function allows you to replace an array element or key/value in a JSON object, or nested combinations of them.

### Renaming a nested value of the JSON object

```sql
UPDATE "IntegrationConfigs"
SET "request" = jsonb_set(
	"requestMap",
	'{line_item_section,key}',
	'"line_item_section_NEW_value'
)
WHERE id = 213;

```

### Renaming the key itself

```sql
UPDATE "IntegrationConfigs"
SET "requestMap" = jsonb_set(
	"requestMap" - 'line_item_section', -- Remove old key
	'{line_item_section_NEW_KEY}', -- Add new key
	"requestMap" -> 'line_item_section' -- With old value
)
WHERE id = 213;
```