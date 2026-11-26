1. How does it sit in front of both the legacy jarvis stack and Atlas, and how can the customer migrate from one to the other.
2. Current endpoint is `api.aerchain.io` the call happens here. Does it intercept the request?
3. Migration shim, strangler-fig facade.
4. The routing service decides by the shape of the request, the signals: template id shape 0 a numeric templateId is jarvis id, a uuid templateId is atlas id.
5. What is template_instance_id, app_id, app_instance_id


Async local storage