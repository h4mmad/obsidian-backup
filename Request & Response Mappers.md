**TLDR:  The outer key is always the destination the data travels to.**
# Inbound

## Mappers
#### Request
When ERPs send data via integration to Aerchain
The Request mapper transforms their payload into a payload we can understand

```json
 "JARVIS_KEY": {
    "key": "ERP_KEY",
	"type": "string",
	...
}
```


#### Response 
When Aerchain sends the response back from the inbound request.

```json
"ERP_KEY": {
        "key": "JARVIS_PATH",
        "path": "line_items.line_items_invoice",
        ...
      }
```

---
# Outbound

## Mappers
#### Request
When Aerchain sends data via integration to customer ERP.
The Request mapper transforms our payload into a payload ERPs can understand.

```json
"ERP_KEY": {
        "key": "JARVIS_PATH",
        "type": "string",
        ...
      }
```
