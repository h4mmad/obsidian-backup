### cURL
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

- We would like the body to be in the nested structure.
- Note: `sample data in the body`
- Can `rfx_no` be renamed to `pr_no`? for semantic reasons only
### Responses

When `templateId` is omitted
```json
{
    "success": false,
    "error": "Either a valid templateId or both templateName and templateVersion must be provided.",
    "errors": [
        "Either a valid templateId or both templateName and templateVersion must be provided."
    ],
    "data": null
}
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


When the actual call is successful, but the transaction failed and had an error
Status: `200 OK`
```json
{
    "success": true,
    "error": null,
    "errors": [],
    "data": null
}
```

Sample curl:
```curl
curl --location --request PUT 'https://api-uat.aerchain.io/requisition/ack' \
--header 'x-api-key: [REDACTED]' \
--header 'Content-Type: application/json' \
--data '{
    "transactionData": {
        "templateId": 9038,
        "body": [
            {
                "req_no": "",
                "po_number": "",
                "rfx_no": "PR-RRLU-26-156",
                "h_message_type": "E",
                "h_message_text": "",
                "items": [
                    {
                        "main_line_item_no": 20,
                        "message_type": "E",
                        "message_text": "errored"
                    }
                ]
            }
        ]
    }
}'
```

Sample transaction in sync-failed status when po not created.
![[Pasted image 20260616141117.png]]
```