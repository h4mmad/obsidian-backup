1. The initial sync response, will all the line items have the same fields?
	1. If there are 10 line items
		1. If all 10 are success, then will the array have all 10 line items with the same item_message?
		2. If all 10 are failed, then will the array have all 10 line items with fail? - yes
		3. if 9 passed and 10 failed, will one failed be sent or all 10 be sent with corresponding sent or failed? - all 10 send with corresponding
		4. If the above is the case how do we identify which is failed and which is success?
2. How would the final structure after processing look like?
	1. Will it be a single object within an array?
	2. What would the fields be sent?
	3. Will the final response only be sent when the first is success or fail?
	4. **The final response** - would it always be a single object in an array? 
	5. would the fields at any point change?

So for the first sync response, if there is an error in any line item, then the whole line items will not have the **req_no**, and the specific line item which caused the error will have the message populated. if the req no is present on even one line item, then all line items will have the req no. Even if one line item is errored the entire transaction fails.

The final response after processing can be in two ways, one with a parent and child relationship and one flat line items. And in that the item_mess_type will be S if success and F if fail.

So if the first sync response came back with no req id then the transaction itself is failed and no point of waiting for the final processed response.

header_mess_type if S then successful


```
{
  "sectionValues": {
    "type": "object",
    "fields": {
      "response_body": {
        "type": "object",
        "fields": {
          "response_body_code": {
            "key": "response_body_code",
            "type": "string",
            "formatter": "",
            "includeKey": true,
            "sectionKey": "response_body",
            "identificationKey": "response_body_code"
          },
          "response_body_error": {
            "key": "response_body_error",
            "type": "string",
            "formatter": "",
            "includeKey": true,
            "sectionKey": "response_body",
            "identificationKey": "response_body_error"
          },
          "response_body_errors": {
            "key": "response_body_errors",
            "type": "string",
            "formatter": "",
            "includeKey": true,
            "sectionKey": "response_body",
            "identificationKey": "response_body_errors"
          },
          "response_body_success": {
            "key": "response_body_success",
            "type": "string",
            "formatter": "",
            "includeKey": true,
            "sectionKey": "response_body",
            "identificationKey": "response_body_success"
          },
          "response_body_operation": {
            "key": "response_body_operation",
            "type": "string",
            "formatter": "",
            "includeKey": true,
            "sectionKey": "response_body",
            "identificationKey": "response_body_operation"
          },
          "response_body_reference": {
            "key": "response_body_reference",
            "type": "string",
            "formatter": "",
            "includeKey": true,
            "sectionKey": "response_body",
            "identificationKey": "response_body_reference"
          }
        }
      }
    }
  }
}
```

For the final response:
- It can be sent in two formats, one is the flat line item format and the other is parent and child format.

1. Parent and child format

```json
[
   {
      "req_no":"0000008239",
      "po_number":"530064096",
      "rfx_no":"RFX-818",
      "server_id":"217",
      "h_message_type":"S",
      "h_message_text":"Purch. Order Service created under the number 530064096",
      "items":[
         {
            "main_line_item_no":20,
            "main_line_item_text":"S1",
            "message_type":"S",
            "message_text":"Purch. Order Service created under the number 530064096"
         }
      ]
   }
]

```

2. Line item format

```json



```


---
Steps to solve the double inbound responses
1. Create workflow as integration step
2. First outbound
3. Second inbound
4. Third inbound

---
For the final response, there are two types one flat, and one nested.

```json
[
   {
      "req_no":"0000008239",
      "po_number":"530064096",
      "rfx_no":"RFX-818",
      "server_id":"217",
      "h_message_type":"S",
      "h_message_text":"Purch. Order Service created under the number 530064096",
      "items":[
         {
            "main_line_item_no":20,
            "main_line_item_text":"S1",
            "message_type":"S",
            "message_text":"Purch. Order Service created under the number 530064096"
         }
      ]
   }
]
```

- For the nested format, is the root array one object per PO, with all that PO's lines inside `items[]`? 
- Can a single request produce more than one PO? - more than one root object? If so, what's the split key?
- In the nested one, if `h_meesag`


#### For the first response sync call.
```json
[
   {
      "doc_type":"NB",
      "vendor_code":"10000007",
      "pur_group":"X18",
      "rfx_no":"RFX-2026-12",
      "server_id":"217",
      "line_items":"1",
      "product":"590000090",
      "quantity":"100",
      "unit_price":"199.00",
      "plant_code":"2000",
      "req_no":"0000007872",
      "message":""
   }
]
```
- if `req_no` is present then success, if absent then false.
- if `message` absent then success, if present fail?



Curl to be shared for Requisition Inbound ACK
original:
```curl
curl -X POST "https://api-uat.aerchain.io/requisition/ack" \
  -H "X-API-Key: [REDACTED]" \
  -H "Content-Type: application/json" \
  -d '{
  "transactionData": {
    "response_body_code": "sample value",
    "response_body_error": "sample value",
    "response_body_errors": "sample value",
    "response_body_success": "sample value",
    "response_body_operation": "sample value",
    "response_body_reference": "sample value",
    "templateId": 9038
  }
}'
```

what they will send
```curl
curl -X POST "https://api-uat.aerchain.io/requisition/ack" \
  -H "X-API-Key: [REDACTED]" \
  -H "Content-Type: application/json" \
  -d '[
  {
    "req_no": "7874",
    "purchase_order": "460154022",
    "rfx_no": "RFX-2026-12",
    "server_id": "217",
    "header_mess_type": "S",
    "header_message": "Standard PO created under the number 460154022",
    "line_items": "1",
    "product": "400000412",
    "item_mess_type": "S",
    "item_message": "Standard PO created under the number 460154022"
  },
  {
  "req_no": "7872",
  "purchase_order": "",
  "rfx_no": "RFX-2026-12",
  "server_id": "217",
  "header_mess_type": "",
  "header_message": "",
  "line_items": "1",
  "product": "590000090",
  "item_mess_type": "E",
  "item_message": "Cost center 9008/100000000 does not exist"
}
]'
```


- Max character for transaction code sent is 15



```json

  curl -X PUT "https://api-uat.aerchain.io/requisition/ack" \
   -H "X-API-Key: [REDACTED]" \
   -H "Content-Type: application/json" \
   -d '{
   "transactionData": {
     "templateId": 9038,
       {
         "req_no": "0000008239",
         "po_number": "530064096",
         "rfx_no": "PR-RRLU-26-157",
         "server_id": "217",
         "h_message_type": "S",
         "h_message_text": "Purch. Order Service created under the number 530064096",
         "items": [
           { "main_line_item_no": 20, "main_line_item_text": "S1", "message_type": "S", "message_text": "Purch. Order Service created under the number 530064096" }
         ]
       }
     ]
   }
  }'

```


Curl and Responses

```curl
curl --location --request PUT 'https://api-uat.aerchain.io/requisition/ack' \
--header 'x-api-key: [REDACTED]' \
--header 'Content-Type: application/json' \
--data '{
    "transactionData": {
        "templateId": 9038,
        "body": [
            {
                "req_no": "0000008239",
                "po_number": "530064096",
                "rfx_no": "PR-RRLU-26-157",
                "h_message_type": "S",
                "h_message_text": "PO created",
                "items": [
                    {
                        "main_line_item_no": 20,
                        "message_type": "S",
                        "message_text": "created"
                    }
                ]
            }
        ]
    }
}'

```

When `x-api-key` is omitted
Status: `401 Unauthorized`
```json
{
    "success": false,
    "error": "Unauthorized!",
    "errors": [
        "Unauthorized!"
    ],
    "data": null
}
```

When `successful`
Status: `200 OK`
```json
{
    "success": true,
    "error": null,
    "errors": [],
    "data": null
}
```


