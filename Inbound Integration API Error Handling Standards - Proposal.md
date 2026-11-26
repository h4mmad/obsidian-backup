### Problem
When designing and testing the universal api for v4 transactions, I came across the frustrating issue of creating payloads.

Our API currently exposes internal JavaScript error messages (e.g., "Cannot read properties of undefined (reading 'toString')") directly to clients when requests fail. These technical error messages reveal our implementation details and provide no actionable guidance to help clients fix their requests.
### Business Impact

**Poor Client Experience** - Implementation teams cannot determine what's wrong with their requests, leading to frustration and delayed integrations.

**Increased Support Costs** - Clients must contact Implementation for errors they should be able to self-diagnose and fix, creating unnecessary ticket volume. Implementation team comes to devs, which takes away their time also.

**Damaged Credibility** - Exposing raw JavaScript errors makes our API appear unprofessional and poorly maintained, potentially affecting client trust and retention.

**Security Risk** - Internal error messages expose our technology stack, code structure, and potential vulnerabilities that could be exploited.

### Current (bad)
```json
{
  "success": false,
  "error": "Cannot read properties of undefined (reading 'toString')",
  "errors": ["Cannot read properties of undefined (reading 'toString')"],
  "data": null
}
```

### Proposed (good)
```json
{
  "success": false,
  "error": {
    "code": "MISSING_REQUIRED_FIELD",
    "message": "Required field missing in request",
    "details": [{
      "field": "transactionData.customerId",
      "issue": "This field is required for amend actions"
    }]
  }
}
```

---
### Current (good)
```json
{
    "success": false,
    "error": "Product not found for reference: dsds",
    "errors": [
        "Product not found for reference: dsds"
    ],
    "data": null
}
```
### Proposed (better)
```json
{
  "success": false,
  "error": {
    "code": "REFERENCE_NOT_FOUND",
    "message": "Product not found for reference: dsds"
  }
}
```

mapper config not found with publish
### **Benefits**
- **Better client experience**: Clear, actionable error messages
- **Reduced support burden**: Clients can fix issues themselves
- **Improved security**: No internal implementation exposure
- **Faster integration**: Implementation teams debug issues quickly, they don't have to comes to devs that much.
- **Professional credibility**: API appears well-designed and reliable

### List of error codes for inbound integration

1. `MISSING_REQUIRED_FIELD`
2. `REFERENCE_NOT_FOUND`

---
No proper status codes.
