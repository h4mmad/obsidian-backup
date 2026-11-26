
template `updatedAt`: `2026-02-12 02:27:14.973+00`
last successful: `2026-02-12 09:17:05.38+00`
errors from: `2026-02-12 09:36:52.315+00`

Function signature of


`resp = await transaction[op](finalPayload, cappAuth, stateHandler);`

`RfxTransaction.ack(payload, auth, stateHandler)`

`quoteRequestService.ack = async (data, auth, stateHandler)`

---

  1. Started from the error message: "Cannot read properties of null (reading 'id')" — this means something is null and .id is accessed on it.                                                          
                  
  2. Traced the request flow from the route handler:                                                                                                                                                    
  - POST /v4/:transactionType/:op in integrations/index.js:167
  - Line 176: fetches trTemplate by templateId
  - Line 178: accesses trTemplate.schema — if trTemplate were null, error would say 'schema' not 'id', so trTemplate was found fine
  - Line 183: calls transformInternal(body, ...) — this is where field transformers run

  3. Checked what transformInternal does with each request key:
  - For each key in the body, it checks if there's a fieldTransformer registered for it
  - currencies has a transformer: convertCurrenciesToObject

  4. Found the mismatch in convertCurrenciesToObject:
  for (const currencyRef of value) {  // value = "AED" (string)
      const {id, name, ...} = await currencyController.findOneByReference(currencyRef);
  - for...of on a string iterates character by character: "A", "E", "D"
  - findOneByReference("A") returns null (no currency with code "A")
  - Destructuring null → "Cannot read properties of null (reading 'id')"

  5. The fix was simple: the function expects an array ["AED"], not a string "AED".

  The key debugging technique was following the data transformation chain — from raw request body → transformInternal (field transformers) → generateTemplateObject → quoteRequestService.create — and
  checking where the actual data types didn't match what the code expected.


---

  1. Searched for .map() calls in the create flow that could fail:                                                                                                                                      
  - quoteRequestService.js:1290: templateObject.suppliers.map(...)                                                                                                                                      
  - quoteRequestService.js:1295: templateObject.evaluations.map(...)                                                                                                                                    
                  
  2. Traced where suppliers gets set on templateObject:
  - RfxTransaction.js:22: payload.templateObject.suppliers = rfxData.suppliers;
  - So if rfxData.suppliers is undefined, then templateObject.suppliers is undefined, and .map() fails

  3. Checked if suppliers should survive transformInternal:
  - fieldTransformers.js:566 has suppliers: convertSuppliersV4 — so there IS a transformer registered
  - If the suppliers key reaches jarvis, transformInternal would call convertSuppliersV4 and produce the right output

  4. But suppliers wasn't in the requestMap you showed — and currencies (which WAS in the requestMap) worked fine. This told me:
  - The requestMap acts as a whitelist/passthrough filter in an external gateway
  - Keys in the requestMap → pass through to jarvis
  - Keys NOT in the requestMap → get stripped before reaching jarvis
  - suppliers was being stripped, so rfxData.suppliers was undefined

  5. Confirmed by pattern: Your original payload had keys like plantCode, purchaseRequisition — all present in the requestMap. The fields causing errors (suppliers, subject, bidDueDate) were all
  absent from the requestMap. That pattern confirmed the requestMap was the gatekeeper.

  So the logic was: the code to handle suppliers already existed (convertSuppliersV4), meaning the data just wasn't reaching it — and the requestMap was the only filter between your curl and jarvis.

---

