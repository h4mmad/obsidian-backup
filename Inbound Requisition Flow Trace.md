
restApi/external/index.ts


	1. POST /:transactionType/:**op**
	2. try and get transactionData from the body
	3. use customerId, transactionType, op, templateId, tempalteName & templateVersion to get mapperConfig.
	4. getMapperConfig -> where status must be published and enabled be true.
	5. findOne
	6. if not found, error
	7. if found then initiate state handler
	8. initiate state handler which tracks the integration state/lifecycle
	9. create a transformer by passing mapConfig
	10. transform request payload to jarvis by passing transactionData and Direction.IN
	11. after transformation mark stateHandler as markTransformedForJarvis().
	12. next create a jarvisRequest by calling functoin constructuJarvisRequest
	13. add x-customer-id
	14. IMPORTANT: add x-stage-id in request (This will track the state/stage of the request)

In `TransactionService.ts` lines 516 - 525
Why are we marking `sentToJarvis` before sending?


Why is it used:
```js
res.on("finish", async () => {
      await stateHandler.complete();
    });
```


If there is an error, mark the error.


- Whats the difference between transformInternal vs transformer.fromJarvis
- Why are we creating a Transaction Factory