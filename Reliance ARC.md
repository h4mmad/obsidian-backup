

```json
"general_details_created_by": {
        "identificationKey": "general_details_email",
        "includeKey": true,
        "key": "User.email",
        "path": "general_details.general_details_email",
        "sectionKey": "general_details",
        "tempKey": "general_details.general_details_email",
        "type": "string"
}
```


```sql

  UPDATE "IntegrationConfigs"                                                                                                                                           
  SET "responseMap" = jsonb_set(                                                                                                                                        
    "responseMap",                                                                                                                                                      
    '{general_details_created_by}',                                                                                                                                     
    '{                                                                                                                                                                  
      "identificationKey": "general_details_email",                                                                                                                     
      "includeKey": true,                                                                                                                                               
      "key": "User.email",                                                                                                                                              
      "path": "general_details.general_details_email",                                                                                                                  
      "sectionKey": "general_details",                                                                                                                                  
      "tempKey": "general_details.general_details_email",                                                                                                               
      "type": "string"                                                                                                                                                  
    }'::jsonb                                                                                                                                                           
  )                                                                                                                                                                     
  WHERE id = 44; 

```


---

```json
 "rfxId": {
        "identificationKey": "general_details_rfxId",
        "includeKey": true,
        "key": "Award.QuoteRequest.id",
        "path": "general_details.general_details_rfxId",
        "sectionKey": "general_details",
        "tempKey": "general_details.general_details_rfxId",
        "type": "string"
}
```

sql query to update:

```sql
UPDATE "IntegrationConfigs"                                                                                                                                       
  SET "responseMap" = jsonb_set(                                                                                                                                        
    "responseMap",                                                                                                                                                      
    '{rfxId}',                                                                                                                                                          
    '{                                                                                                                                                                  
      "identificationKey": "general_details_rfxId",                                                                                                                     
      "includeKey": true,                                                                                                                                               
      "key": "Award.QuoteRequest.id",                                                                                                                                   
      "path": "general_details.general_details_rfxId",                                                                                                                  
      "sectionKey": "general_details",                                                                                                                                  
      "tempKey": "general_details.general_details_rfxId",                                                                                                               
      "type": "string"                                                                                                                                                  
    }'::jsonb                                                                                                                                                           
  )                                                                                                                                                                     
  WHERE id = 44;


```

---

```json
"customField1": {
        "identificationKey": "customField1",
        "includeKey": true,
        "key": "id",
        "path": "general_details.customField1",
        "sectionKey": "general_details",
        "tempKey": "general_details.customField1",
        "type": "string"
    }
```

```sql
UPDATE "IntegrationConfigs"                                                                                                                                           
  SET "responseMap" = jsonb_set(                                                                                                                                        
    "responseMap",                                                                                                                                                      
    '{customField1}',                                                                                                                                                   
    '{                                                                                                                                                                  
      "identificationKey": "customField1",                                                                                                                              
      "includeKey": true,                                                                                                                                               
      "key": "id",                                                                                                                                                      
      "path": "general_details.customField1",                                                                                                                           
      "sectionKey": "general_details",                                                                                                                                  
      "tempKey": "general_details.customField1",                                                                                                                        
      "type": "string"                                                                                                                                                  
    }'::jsonb                                                                                                                                                           
  )                                                                                                                                                                     
  WHERE id = 44; 


```

---

**Change**:

```json
 "general_details_event_type": {
        "includeKey": true,
        "key": "fieldResponses.general_details_event_type.reference",
        "path": "general_details.general_details_event_type",
        "tempKey": "general_details.general_details_event_type",
        "type": "string"
    }
```

TO based on what kirti says they want label or value:

```json
 "general_details_event_type": {
        "includeKey": true,
        "key": "fieldResponses.general_details_event_type.label",
        "path": "general_details.general_details_event_type",
        "tempKey": "general_details.general_details_event_type",
        "type": "string"
    }
```

```sql
  UPDATE "IntegrationConfigs"                                                                                                                                           
  SET "responseMap" = jsonb_set(                                                                                                                                        
    "responseMap",                                                                                                                                                      
    '{general_details_event_type,key}',                                                                                                                         
    '"fieldResponses.general_details_event_type.label"'                                                                                                    
  )                                                                              
  WHERE id = 44;  
```


```There it is. The answer is actually in how JSON.stringify works natively in JavaScript.                                                                               
                                                                                                                                                                        
  The mapper sets result[key] = fetchedFieldValue where fetchedFieldValue is initialized as null (line 23 of mapper.ts). But getValueFromKey returns null when          
  traversing a path that doesn't exist (line 96-97). So the value stays null.                                                                                           
                                                                                                                                                                        
  However — JSON.stringify includes null values but omits undefined values. So if the field is showing up as completely absent from the response, the value must be     
  undefined at some point, not null.                                                                                                                                    
                                                                                                                                                                        
  Look at getValueFromKey again:                                                                                                                                        
                                                                                                                                                                        
  return key.split(".").reduce((obj, part) => {                                                                                                                         
    if (obj === null || obj === undefined) {                                                                                                                            
      return null;                                                                                                                                                      
    }                                                                                                                                                                   
    return obj[part];  // ← if obj exists but obj[part] doesn't, returns undefined                                                                                      
  }, data);                                                                                                                                                             
                                                                                                                                                                        
  For fieldResponses.general_details_event_type.reference:                                                                                                              
  1. data.fieldResponses → exists (object)                                                                                                                              
  2. .general_details_event_type → exists ({ label: "Termsheet", value: 77272 })                                                                                        
  3. .reference → obj[part] returns undefined (not null, because the object exists but has no reference key)                                                            
                                                                                                                                                                        
  The reduce returns undefined (not null, since the null check at line 96 only triggers when obj itself is null/undefined — here obj is a valid object, it just doesn't 
  have the .reference property).                                                                                                                                        
                                                                                                                                                                        
  Then result[key] = undefined, and JSON.stringify strips undefined values from the output entirely.                                                                    
                                                                                                                                                                        
  So the field is genuinely absent from the response, not null. That's standard JS behavior.   
```


The fix is small. The root cause is in getValueFromKey in mapper.ts — it returns undefined on the final traversal step when a property doesn't exist, but only        
  normalizes to null for intermediate steps. Two options:                                                                                                               
                                                                                                                                                                        
  Option 1: Fix in getValueFromKey (at the source)                                                                                                                      
                                                                                                                                                                        
  function getValueFromKey(data: Record<string, any>, key: string) {                                                                                                    
    if (!key) return data;                                                                                                                                              
                                                                                                                                                                        
    if (key.includes("$")) {                                                                                                                                            
      const [parentKey, nestedKey] = key.split(".$.");                                                                                                                  
      return data[parentKey].map((item) => item[nestedKey]);                                                                                                            
    }                                                                                                                                                                   
                                                                                                                                                                        
    const result = key.split(".").reduce((obj, part) => {                                                                                                               
      if (obj === null || obj === undefined) {                                                                                                                          
        return null;                                                                                                                                                    
      }                                                                                                                                                                 
      return obj[part];                                                                                                                                                 
    }, data);                                                                                                                                                           
    return result ?? null;  // normalize undefined to null                                                                                                              
  }                                                                                                                                                                     
                                                                                                                                                                        
  Option 2: Fix in mapData (at the assignment)                                                                                                                          
                                                                                                                                                                        
  result[key] = fetchedFieldValue ?? null;                                                                                                                              
                                                                                                                                                                        
  Which is better                                                                                                                                                       
                                                                                                                                                                        
  Option 1 — it fixes the problem at the source and aligns with the existing intent (the comment on line 97 already says "Instead of stopping at undefined, return      
  null"). It ensures every call to getValueFromKey consistently returns null instead of undefined, regardless of where it's called from.                                
                                                                                                                                                                        
  Option 2 works too but only covers the mapData assignment — if getValueFromKey is used elsewhere, those callers would still get undefined.                            
                                                                                                                                                                        
  Either way, the result changes from the field being silently omitted to appearing as:                                                                                 
                                                                                                                                                                        
  {                                                                                                                                                                     
    "general_details_event_type": null                                                                                                                                  
  }                                                                                                                                                                     
                                                                                                                                                                        
  Want me to make the change?        