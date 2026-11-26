-- sync-failed ones for shahi
SELECT i.id, i.code, i.status
FROM (
  SELECT DISTINCT ON ("entityId") "entityId"
  FROM "IntegrationStates"
  WHERE EXISTS (
    SELECT 1
    FROM jsonb_array_elements(logs) AS elem
    WHERE elem->>'message' ILIKE '%depth is required%'
  )
  AND "integrationConfigId" = 24
  ORDER BY "entityId"
) is_err
JOIN "Invoices" i ON i.id = is_err."entityId"
WHERE i.status = 'sync-failed';