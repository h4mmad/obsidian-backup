1. Why is `isFromTVA` check required?
2. How files handled? Are they converted to Base64 or some other format for outbound sync?


3. Why is the following used?
```javascript
const opToTvaHTTPActionsMap = {
  'create': 'POST',
  'amend': 'PUT',
  'edit': 'PUT',
  'cancel': 'PUT',
  'block': 'PUT',
  'unblock': 'PUT'
};
```


In Inbound:
1. The incoming request is mapped to aerchain's data through `requestMap` and outgoing response is `responseMap`?

In Outbound:
1. The outgoing request from aerchain is mapped to customer's format through outbound `requestMap` and it's response through 'responseMap' correct?

so in total there are 4 mappers:
1. 2 request map, one for inbound and one for outbound
2. 2 response map, one for inbound and one for outbound

is this correct?

---
So outbound sync is continuously triggered?

