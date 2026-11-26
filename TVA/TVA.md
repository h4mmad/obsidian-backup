### Questions


So this is part of how a TVA works?
1. It is like a middleware that processes transactions and validates, is it limited to this or more?

2. So the first point of contact is Logging and Auth Middleware, if request is unauthenticated, then the request is sent to the authentication layer, there is an apiKeyService over there, what does encryption utls do?

3. The authconfig db is used to store auth config data. which database is this? We'll get back to the details of authentication and how it works later.

4. Then there is an API Type check is there a field in the request that tells whether the type is external or internal? what are the fields that differ if a request is external or internal?

5. if request is internal why is there no more diagrams or arrows attached to the diagram?

6. so the external router has upload file, check status, get config and IntegrationState, what is integrationState?

7. What happens in Bulk Processing -> bulkService

8. What's a temporal client?
9. More clarification required about how Bulk Processing works
	1. What are the functions of the following:
		1. BulkService
		2. Temporal client -> start workflow
		3. Temporal Worker does not have any parent
		4. what is the relationship between temporal client and BulkCreateWorkflow and why is the relationship labeled start workflow
		5. 
10. 