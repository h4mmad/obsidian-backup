

1. Replace the serial evaluator-email loop with the existing batch helper in fieldTransformers.js:342-350:      
  ▎ userController.findAllByCaseInsensitiveEmails(emails). Single DB round-trip regardless of evaluator count. 
  ▎ Highest-leverage change.                                                                                        
  ▎ 2. Pass resp?.id into markOperationClosed in the v4 handler (src/integrations/index.js:195) to match v3 
  ▎ behaviour. Eliminates orphan tracking.                                                                          
  ▎ 3. Add an entry-point log at the very top of the v4 route handler so future RCAs can split middleware vs 
  ▎ transformInternal cost without guessing.                                                                        
  ▎ 4. Tighten validAppAccess to filter by label in the SQL WHERE, not in JS.
  ▎ 5. Confirm the LOWER(email) functional index exists on Users. Without it, Op.iLike cannot use an index.


---
1. validAppAccess
```
const apps = await db.App.findAll({

where: {

customerId,

active: 1,

},

attributes:['id','label']

});
```

add index on customerId and active on Apps table.




```
{
  "contentLength": "34",
  "entity.guid": "Mjg5Mzk0MXxBUE18QVBQTElDQVRJT058NjMzNDk5MzUx",
  "entity.guids": "Mjg5Mzk0MXxBUE18QVBQTElDQVRJT058NjMzNDk5MzUx",
  "entity.name": "jarvis-prod",
  "entity.type": "SERVICE",
  "hostname": "ip-172-31-56-38",
  "level": "info",
  "message": "35.95.252.83, 172.68.174.37, 172.31.58.81 [2026-05-06T08:55:20.273Z] \"POST /integration/tva/v4/quoterequest/create HTTP/1.1\" 200 34 \"-\" \"axios/1.7.9\"",
  "method": "POST",
  "newrelic.IP": "35.95.252.83",
  "newrelic.IP_01": "172.68.174.37",
  "newrelic.IP_02": "172.31.58.81",
  "newrelic.logPattern": "<IP>, <IP>, <IP> [<DATETIME>] \"POST <*> HTTP/1.1\" 200 <*> \"-\" <*>",
  "newrelic.source": "logs.APM",
  "original_timestamp": 1778057720274,
  "referrer": "-",
  "requestPayload.categoryL1": "Indirects",
  "requestPayload.default_section.user_email_id": "Rohan4.Jadhav@ril.com",
  "requestPayload.evaluationFields": "[]",
  "requestPayload.evaluations": "[{\"user_ids\":[\"yash3.mishra@ril.com\"],\"ratingType\":\"yes-no\",\"approvalType\":\"any\",\"visibleFields\":[\"PRNumber\",\"PRLineNumber\",\"itemReference\",\"description\",\"plantDescription\",\"requisitioner\"],\"evaluationLabel\":\"Technical Evaluation\",\"evaluationFields\":[\"technicaloffer\"],\"lineItemReferences\":[\"002472862500010\",\"002472862600010\",\"002472862400010\",\"002472862300010\"],\"evaluationSectionKey\":\"lineItems\"}]",
  "requestPayload.lineItems": "[{\"unit\":\"EA\",\"billTo\":\"36DN\",\"client\":\"610\",\"prType\":\"Normal\",\"server\":\"RP2\",\"shipTo\":\"36DN1000\",\"product\":\"2002180293\",\"PRNumber\":\"0024728625\",\"quantity\":1,\"attachments\":[],\"description\":\"ASSY,SLEEVE;PN:704900011/1\",\"PRLineNumber\":\"00010\",\"equipmentTag1\":\"000000001001503705,SODIUM SULFITE SOLUTION (5%) FEED PUMP,BT 1500-BT1501,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T581-107-MP-THT581-P107011B\",\"equipmentTag2\":\"000000001001503704,SODIUM SULFITE SOLUTION (5%) FEED PUMP,BT 1500-BT1501,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T581-107-MP-THT581-P107011A\",\"itemReference\":\"2002180293\",\"prReleaseDate\":\"2025-11-26T00:00:00.000Z\",\"requisitioner\":\"JIIR-MEC\",\"referencePrices\":[],\"slocDescription\":\"JMD- MMC- JIIR\",\"companyReference\":\"5166\",\"plantDescription\":\"JMD-Rev Proc-Sibur Elastomers\",\"usageOfProcurement\":\"01\",\"RfpIHAN8EZQbDrlw7QFJQ\":\"5166\",\"purchasingOrganization\":\" \"},{\"unit\":\"EA\",\"billTo\":\"36DN\",\"client\":\"610\",\"prType\":\"Normal\",\"server\":\"RP2\",\"shipTo\":\"36DN1000\",\"product\":\"2002181562\",\"PRNumber\":\"0024728626\",\"quantity\":1,\"attachments\":[],\"description\":\"SPACER;PN:033802263/X\",\"PRLineNumber\":\"00010\",\"equipmentTag1\":\"000000001001503718,SALT CONTAINING WATER PUMP,DP0470/17-18,3*1.5 -8,JGY-HIR-T581-108-MP-THT581-P108004B\",\"equipmentTag2\":\"000000001001503717,SALT CONTAINING WATER PUMP,DP0470/17-18,3*1.5 -8,JGY-HIR-T581-108-MP-THT581-P108004A\",\"equipmentTag3\":\"000000001001503769,BLEACH LYE CIRCULATION PUMP FOR C205002,DP0470/17-18,3*1.5 -8,JGY-HIR-T762-205-MP-TYT762-P205013A\",\"itemReference\":\"2002181562\",\"prReleaseDate\":\"2025-11-26T00:00:00.000Z\",\"requisitioner\":\"JIIR-MEC\",\"referencePrices\":[],\"slocDescription\":\"JMD- MMC- JIIR\",\"companyReference\":\"5166\",\"plantDescription\":\"JMD-Rev Proc-Sibur Elastomers\",\"usageOfProcurement\":\"01\",\"RfpIHAN8EZQbDrlw7QFJQ\":\"5166\",\"purchasingOrganization\":\" \"},{\"unit\":\"EA\",\"billTo\":\"36DN\",\"client\":\"610\",\"prType\":\"Normal\",\"server\":\"RP2\",\"shipTo\":\"36DN1000\",\"product\":\"2002180248\",\"PRNumber\":\"0024728624\",\"quantity\":1,\"attachments\":[],\"description\":\"RING,RETAINER;PN:026801594\",\"PRLineNumber\":\"00010\",\"equipmentTag1\":\"000000001001503704,SODIUM SULFITE SOLUTION (5%) FEED PUMP,BT 1500-BT1501,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T581-107-MP-THT581-P107011A\",\"equipmentTag2\":\"000000001001503705,SODIUM SULFITE SOLUTION (5%) FEED PUMP,BT 1500-BT1501,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T581-107-MP-THT581-P107011B\",\"itemReference\":\"2002180248\",\"prReleaseDate\":\"2025-11-26T00:00:00.000Z\",\"requisitioner\":\"JIIR-MEC\",\"referencePrices\":[],\"slocDescription\":\"JMD- MMC- JIIR\",\"companyReference\":\"5166\",\"plantDescription\":\"JMD-Rev Proc-Sibur Elastomers\",\"usageOfProcurement\":\"01\",\"RfpIHAN8EZQbDrlw7QFJQ\":\"5166\",\"purchasingOrganization\":\" \"},{\"unit\":\"EA\",\"billTo\":\"36DN\",\"client\":\"610\",\"prType\":\"Normal\",\"server\":\"RP2\",\"shipTo\":\"36DN1000\",\"product\":\"2002180247\",\"PRNumber\":\"0024728623\",\"quantity\":1,\"attachments\":[],\"description\":\"SEAT;PN:041800954\",\"PRLineNumber\":\"00010\",\"equipmentTag1\":\"000000001001503754,18% CAUSTIC TRANSFER PUMP,BT 1510-BT1512,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T672-203-MP-TYT672-P203001B\",\"equipmentTag2\":\"000000001001503755,18% CAUSTIC TRANSFER PUMP,BT 1510-BT1512,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T672-203-MP-TYT672-P203001C\",\"equipmentTag3\":\"000000001001503753,18% CAUSTIC TRANSFER PUMP,BT 1510-BT1512,BT 5-2 H2 BH 2X Z-8,JGY-HIR-T672-203-MP-TYT672-P203001A\",\"itemReference\":\"2002180247\",\"prReleaseDate\":\"2025-11-26T00:00:00.000Z\",\"requisitioner\":\"JIIR-MEC\",\"referencePrices\":[],\"slocDescription\":\"JMD- MMC- JIIR\",\"companyReference\":\"5166\",\"plantDescription\":\"JMD-Rev Proc-Sibur Elastomers\",\"usageOfProcurement\":\"01\",\"RfpIHAN8EZQbDrlw7QFJQ\":\"5166\",\"purchasingOrganization\":\" \"}]",
  "requestPayload.purchase_group": "JM1",
  "requestPayload.rfxInitiator": "Rohan4.Jadhav@ril.com",
  "requestPayload.subCategoryL1": "MRO Materials",
  "requestPayload.subCategoryL2": "General Industrial Supplies",
  "requestPayload.subCategoryL3": "General Industrial Supplies",
  "requestPayload.subCategoryL4": "Oil Seals",
  "requestPayload.subject": "Seal Spares - EBIPL - JMD Sibur Elastomer",
  "requestPayload.suppliers": "[]",
  "requestPayload.templateId": 948,
  "requestPayload.templateKey": "null",
  "requestPayload.user_ids": "[]",
  "requestPayload.visibleFields": "[]",
  "status": 200,
  "timestamp": 1778057720275,
  "url": "/integration/tva/v4/quoterequest/create",
  "userAgent": "axios/1.7.9",
  "x-client": "capp",
  "x-customer-id": 79,
  "x-http-duration-ms": "18046.875",
  "x-jarvis-version": "21.0.8",
  "x-log-type": "http",
  "x-session-id": "73d9e7d1-4c60-4434-aef4-510b66002264",
  "x-user-id": 21245
}
```

https://onenr.io/02wdXWynzwE
---

https://onenr.io/0oR8rE9E6QG
https://onenr.io/0ERPxd1dlRW

https://onenr.io/0oR8rvVAXQG
 WebTransaction/Expressjs/POST//integration/tva/v4/:transactionType/:op
log details (6th may): https://onenr.io/0BQ1r0BlKwx

 WebTransaction/Expressjs/POST//integration/tva/:transactionType/:op

---
- Products table is 39 GB in prod
- RIL customer Id 79 has 3 million rows out of 6 mil total rows, it owns half the rows in the table.
- 
Index to create
```sql
CREATE INDEX CONCURRENTLY "Products_customerId_reference_idx"                    
    ON "Products" ("customerId", "reference");
```

An index that can serve the reference filter is worth the most. what is TIDs?


---
- What is toast volume? What is storing on toast mean?

### TOAST
- The oversized attribute storage technique. Its how pg handles rows that are two big to fit in a single page, now what is a page?
- 

---
## Things to test before shipping the slim query
1. check if all rfx creations go through that path?
2. check what gets mapped to product in rfx integration config id 14
3. time the function before and after


---

![[Pasted image 20260509202624.png]]

---
### Convert dataset lookup
1. For each type of field which is a lookup a call is made to db finding by reference, here reference acts like the pk which we are finding the id and other related data, by default all tables have index on pk not on reference.
2. The `findOne` controller needs to first find a row with the reference, so seq scan and then return the entire row, however the code following it doesn't consume all the data.
3. Batch all statehandler and save db round trips.


----
May 12 (10.97 s)- https://onenr.io/0nQxmJ0oBwV

next to optimize:
```sql
SELECT "id", "active", "code", "name", "reference", "fieldResponses", "status", "value", "valueInBaseCurrency", "transactionCurrencyExchangeRate", "paymentTerms", "listingDate", "searchString", "live", "previousStatus", "convertedKeys", "source", "subject", "draftFlag", "uniqueId", "attachments", "schema", "document", "isCompletedFromIntegration", "budgetConsumptionUpdateFlag", "createdAt", "updatedAt", "appId", "quoteComparisonItemId", "customerId", "templateId", "ledgerId", "costCentreId", "departmentId", "deliveryAddressId", "userId", "supplierId", "currencyId", "currentApprovalId", "categoryId", "bulkUploadId", "initiatedById", "dimensionOneId", "dimensionTwoId", "dimensionThreeId", "billingAddressId", "companyId", "productId" FROM "Transactions" AS "Transaction" WHERE "Transaction"."reference" IN ('EA') AND "Transaction"."appId" = '169' AND "Transaction"."customerId" = 79;
```


Index to be created:
```sql
  CREATE INDEX CONCURRENTLY "Transactions_appId_reference_idx"
    ON "Transactions" ("appId", "reference");
```



---
invoice adjustment create
"trace.id":"aa04c0131f9b1c4daaf1aa8b30ea56de"

https://onenr.io/0qQa4nzkZj1