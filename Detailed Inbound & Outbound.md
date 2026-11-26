# Detailed Inbound Execution Flow

We will trace an inbound requisition transaction to be created.

# TVA
1. External request hits TVA on `PORT` `8001`.
2. Request intercepted by `loggingMiddleware()`. See `tva/src/common/middlewares/loggingMiddleware.ts`.
3. `loggingMiddleware`captures the duration of the request and response via `startTime` used in a closure. `next()` is called.
4. `bodyParser.json()` middle-ware used with a `limit: "5mb"` body size.
5. `bodyParser.urlEncoded()` used.
6. A switch statement is used to identify `routerType`.
7. `apiKeyAuthMiddleware()` is used, reads `hashedApiKey` from `req.headers["x-api-key"]`.
8. For inbound integration, `externalRouter` is used.
9. Request goes to `router.post("/:transactionType/:op", createTransaction);`
10. `createTransaction(req, res, next)` is called.
11. `mapConfig` is fetched from database via `getMapperConfig()`.
12. `getMapperConfig` has the following parameters:
	1. `auth.customerId`
	2. `transactionType`
	3. `op as Operation`
	4. `Direction.IN`
	5. `transactionData.templateId` as number
	6. `transactionData.templateName` as string
	7. `transactionData.templateVersion` as number
13. If mapper config not found, `NotFoundError` is thrown.
14. `stateHandler` is initiated with `new StateHandler(Source.TVA_EXTERNAL, mapConfig.id. {transactionData} as Record<string, MetadataValue>)`
15. `stateHandler.initiateLifeCycle()` called, `stageId` stored.
16. The same `stageId` will be used across `TVA` and `Jarvis` to track the stage of the inbound integration request.
17. Instance of `Transformer` created by passing `mapConfig`.
18. `transformer.toJarvis()` called to transform request payload to `Jarvis`payload with the following parameters:
	1. `transactionData`
	2. `Direction.IN`
19. `jarvisPayload.customerId` set to `auth.customerId`.
20. `jarvisPayload.templateId` set to `mapConfig.templateId` 
21. `jarvisPayload.default_section` set to `transactionData?.default_section`.
22. `stateHandler.markTransformedForJarvis()` called.
23. `jarvisRequest` is created.
24. State handler marks sent to `Jarvis` before sending???? **get clarification from Saurabh**
25. Request transformed and forwarded to `Jarvis` at  `HTTP POST /{transactionType}/{op}`
26. TVA recevies response from jarvis
27. const mappedResponse = await transformer.fromJarvis(jarvisResponse, Direction.IN)
28. res.send(createResponse(mappedResponse))

**Important: Jarvis does not make a new HTTP request. It responds to the existing request form TVA External**

1. TVA External (port 8001) initiates TCP connection to Jarvis (port 8088)
   Source: TVA External:8001
   Destination: Jarvis:8088
   
2. HTTP Request sent over this connection
   GET/POST /integration/tva/purchase_order/create
   
3. Jarvis processes and calls res.send(resp)
   
4. HTTP Response sent back on the SAME TCP connection
   Source: Jarvis:8088
   Destination: TVA External:8001  ← Same port that initiated the connection




## Jarvis
1. `Jarvis`receives POST request at `/{transactionType}/{op}`. See `jarvis/src/integrations/index.js`
2. `validAppAccess` middleware intercepts request.
	1. Checks if `customerId` or `transactionType` is missing. Sends `400` code if missing.
	2. Queries the `App` table for all active apps for the customer. Returns their `id` and `label`.
	3. Uses `Array.some()` to see if any app matches
	4. Normalized the app label
	5. Compares the normalized label to `transactionType`.
	6. If no matching app is found, returns `404`.
	7. `next()` called.
3. `creatorAccess`middleware intercepts request.
	1. Checks if `customerId` or `transactionType` is missing. Sends `400` code if missing.
	2. Extracts `user_email_id` or `user_reference` from the request body. Checks two possible locations to identify the user who will be the creator of transaction:
		1. `req.body.default_section` (v4 format)
		2. `req.body.sectionValues.default_section` (v3 format)
	3. Exit if no user specified.
	4. If user is not found, returns a `404`.
	5. Check role permissions (transaction specific). (Can explain more)
	6. Rejects if role doesn't exist or the permission is 0 (disabled).
	7. Attaches user info to request.
4. Back in `router.post('/:transaction/:op')`
5. Instance of `TrTrmplateController` created by passing `cappAuth.customerId` in constructor.
6. `trTemplateController.findOneByIdForView(body.templateId)`.
7. `stateHandler` instantiated with source set to `JARVIS`.
8. `stageId` extracted from request header `x-stage-id` passed to `stateHandler.setIntegrationState(stageId)`.
9. `finalPayload` set by calling `transformInternal`
10. `stateHandler` marks operationInitiated
11. set statehandler to markOperationClosed(respid)
12. resp.send(resp)
13. ```
     res.on('finish', async () => {
      await stateHandler.markSentToTVA();
    });

    ```
    