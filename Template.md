Linear: https://linear.app/aerchain/issue/PLA-376/usage-of-procurement-field-data-needs-to-be-updated

Steps
1. Get all the template id present in the ticket
	1. For each template check the line item section id
	2. For each section id, see which field line_items_usage_of_procurement is

2. Check the field responses for RequisitionsItems where line_items_usage_of_procurement is null.

```sql
  SELECT COUNT(DISTINCT ri."requisitionId")                                     
  FROM "RequisitionItems" ri
  JOIN "Requisitions" r ON r."id" = ri."requisitionId"
  WHERE ri."customerId" = 79
  AND ri."fieldResponses" ? 'line_items_usage_of_procurement'
  AND ri."fieldResponses"->'line_items_usage_of_procurement' = 'null'::jsonb;    
```

3. The requisition table has an award id column.
4. The award is the also has the quote request id from which the pr was made
5. now for these quote request items, i need to know line_items_usage_of_procurement is stored where?
	1. in QuoteRequestItems fieldResponses?
	2. in the schema itself?


---
## Copy the fieldResponses from RFQ to PR

```sql
UPDATE "RequisitionItems" ri

SET "fieldResponses" = jsonb_set(

ri."fieldResponses",

'{line_items_usage_of_procurement}',

qri."fieldResponses" -> 'usageOfProcurement',

false

),

"updatedAt" = NOW()

FROM "Requisitions" r,

"AwardItems" ai,

"QuoteRequestItems" qri

WHERE r."id" = ri."requisitionId"

AND ai."id" = ri."awardItemId"

AND qri."id" = ai."quoteRequestItemId"

AND ri."customerId" = ${CUSTOMER_ID}

AND r."source" = 'awards'

AND ri."fieldResponses" ? 'line_items_usage_of_procurement'

AND ri."fieldResponses" -> 'line_items_usage_of_procurement' = 'null'::jsonb

AND qri."fieldResponses" -> 'usageOfProcurement' IS NOT NULL

AND qri."fieldResponses" -> 'usageOfProcurement' <> 'null'::jsonb;
```


---
## Set the fields to active 0

1. The header level usage of procurement and Company (code) field needs to be removed from the above mentioned templates (field IDs: general_details_usage_of_procurement, general_details_company_code)

### 1670
```sql
update "TrFields"
set "active" = 0
where "identificationKey" in ('general_details_company_code', 'general_details_usage_of_procurement')
and "customerId" = 79
and "sectionId" = 6927;
and "id" in ()
```

### 1671
```sql
update "TrFields"
set "active" = 0
where "identificationKey" in ('general_details_company_code', 'general_details_usage_of_procurement')
and "customerId" = 79
and "sectionId" = 6936;
```

### **1672**
```sql
update "TrFields"
set "active" = 0
where "identificationKey" in ('general_details_company_code', 'general_details_usage_of_procurement')
and "customerId" = 79
and "sectionId" = 6945;
```


---
Check for transactions before 

before 27th april - date the type text changed to lookup

---
## MIN, MAX, COUNT `createdAt` date for rfxs with usageOfProcurement with type text

`min createdAt`: `2025-09-29`
`max createdAt`: `2026-04-27`
`count`:  3877 rfxs
`query used`:
```sql
 SELECT min("createdAt")                                                                                                                                                                                         
  FROM "QuoteRequests" qr
  WHERE "templateId" IN (948, 1382, 1383)                                                                                                                                                                              
    AND "createdAt" < '2025-12-01 00:00:00'
    AND EXISTS (                                                                                                                                                                                                       
      SELECT 1    
      FROM jsonb_array_elements(qr."schema"::jsonb -> 'sections') AS section,                                                                                                                                          
           jsonb_array_elements(section -> 'fields') AS field                                                                                                                                                          
      WHERE field ->> 'key' = 'usageOfProcurement'
        AND field ->> 'type' = 'text'                                                                                                                                                                                  
    )
```

---
418 rows which will be affect qis.
```sql
  SELECT                                                                                                                                                                                                                                                                                                                                                                                        
    COUNT(*)            AS matched_rows                                                                                                                                                                                
  FROM "RequisitionItems" ri
  JOIN "Requisitions"      r   ON r."id"   = ri."requisitionId"                                                                                                                                                        
  JOIN "AwardItems"        ai  ON ai."id"  = ri."awardItemId"                                                                                                                                                          
  JOIN "QuoteRequestItems" qri ON qri."id" = ai."quoteRequestItemId"
  JOIN "QuoteRequests"     qr  ON qr."id"  = qri."quoteRequestId"                                                                                                                                                      
  WHERE ri."customerId" = 79                                                                                                                                                                                           
    AND r."source" = 'awards'                                                                                                                                                                                          
    AND r."status" <> 'submitted'                                                                                                                                                                                      
    AND r."templateId" IN (1670, 1671, 1672)
    AND ri."fieldResponses" ? 'line_items_usage_of_procurement'
    AND ri."fieldResponses" -> 'line_items_usage_of_procurement' = 'null'::jsonb
    AND qri."fieldResponses" -> 'usageOfProcurement' IS NOT NULL                                                                                                                                                       
    AND qri."fieldResponses" -> 'usageOfProcurement' <> 'null'::jsonb
    AND TRIM(qri."fieldResponses" ->> 'usageOfProcurement') <> '';  
```


type -> lookup,
check the schema,
field 
lookup properties.

---

### 948

```json
{
          "key": "usageOfProcurement",
          "name": "Usage of Procurement",
          "type": "lookup",
          "wrap": false,
          "fieldId": "usageOfProcurement",
          "isHidden": false,
          "isLocked": false,
          "visibleIn": [
            "document-create",
            "document-view",
            "response-create",
            "response-view",
            "analysis",
            "negotiation",
            "new-award",
            "award-view"
          ],
          "editableIn": [
            "document-create"
          ],
          "isDisabled": false,
          "description": "",
          "inputSource": "document",
          "isMandatory": false,
          "typeProperties": {},
          "lookupProperties": {
            "appId": "219",
            "filters": []
          },
          "visibleToSupplier": false
        }
```

### 1382

```json
{
          "key": "usageOfProcurement",
          "name": "Usage of Procurement",
          "type": "lookup",
          "wrap": false,
          "fieldId": "usageOfProcurement",
          "isHidden": false,
          "isLocked": false,
          "visibleIn": [
            "document-create",
            "document-view",
            "analysis",
            "negotiation",
            "new-award",
            "award-view"
          ],
          "editableIn": [
            "document-create"
          ],
          "isDisabled": false,
          "description": "",
          "inputSource": "document",
          "isMandatory": false,
          "typeProperties": {
            "locale": "en-in"
          },
          "lookupProperties": {
            "appId": "219",
            "filters": []
          },
          "visibleToSupplier": false
        }
```

### 1383
```json
{
          "key": "usageOfProcurement",
          "name": "Usage of Procurement",
          "type": "lookup",
          "wrap": false,
          "fieldId": "usageOfProcurement",
          "isHidden": false,
          "isLocked": false,
          "visibleIn": [
            "document-create",
            "document-view",
            "analysis",
            "negotiation",
            "new-award",
            "award-view"
          ],
          "editableIn": [
            "document-create"
          ],
          "isDisabled": false,
          "description": "",
          "inputSource": "document",
          "isMandatory": false,
          "typeProperties": {
            "locale": "en-in"
          },
          "lookupProperties": {
            "appId": "219",
            "filters": []
          },
          "visibleToSupplier": false
        }
```



-- APPLY=true npm run script

fieldResponses from QRIs and rows from schema