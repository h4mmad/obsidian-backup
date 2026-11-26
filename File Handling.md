# Understanding `isFromTVA` and File Handling in Integrations

## Question 1: Why is `isFromTVA` Check Required?

### The Problem: Infinite Loop Prevention

The `isFromTVA` flag prevents **infinite synchronization loops** between Aerchain and external systems.

### The Scenario Without `isFromTVA` Check

```
┌─────────────────────────────────────────────────────────────────┐
│ WITHOUT isFromTVA CHECK (INFINITE LOOP)                         │
└─────────────────────────────────────────────────────────────────┘

1. ERP sends PO to Aerchain (Inbound Integration)
   └─> TVA receives: { "EBELN": "PO-12345" }
       └─> TVA transforms and sends to Jarvis
           └─> Jarvis creates PO in database

2. Jarvis sees new PO created
   └─> Checks: "Is outbound sync enabled?" → YES
       └─> Calls syncCustomerTransactions()
           └─> Sends PO back to TVA
               └─> TVA transforms and sends to ERP
                   └─> ERP receives: { "EBELN": "PO-12345" }

3. ERP sees PO (thinks it's new or updated)
   └─> Sends PO back to Aerchain (Inbound Integration)
       └─> TVA receives → Jarvis creates PO
           └─> Jarvis sends back to ERP
               └─> ERP sends back to Aerchain
                   └─> INFINITE LOOP! 🔄
```

### The Solution: `isFromTVA` Flag

```
┌─────────────────────────────────────────────────────────────────┐
│ WITH isFromTVA CHECK (LOOP PREVENTED)                           │
└─────────────────────────────────────────────────────────────────┘

1. ERP sends PO to Aerchain (Inbound Integration)
   └─> TVA receives: { "EBELN": "PO-12345" }
       └─> TVA transforms and sends to Jarvis
           └─> TransactionFactory creates PO with isFromTVA = true
               └─> Jarvis creates PO in database

2. Jarvis sees new PO created
   └─> Checks: "Is outbound sync enabled?" → YES
       └─> Calls syncCustomerTransactions(..., isFromTVA = true)
           └─> syncCustomerTransactions checks:
               if (isFromTVA) {
                 return; // ← STOPS HERE! No outbound sync
               }
           └─> ✅ Loop prevented!
```

### How `isFromTVA` is Set

When TVA creates a transaction via inbound integration, it uses `TransactionFactory` classes that **automatically set `isFromTVA = true`**:

**File**: `jarvis/src/integrations/TransactionFactory/PoTransaction.js`

```javascript
async create(poData, auth) {
  poData.isFromTVA = true;  // ← Set to true
  poData.method = 'SUBMIT';
  // ... create PO
}
```

**File**: `jarvis/src/integrations/TransactionFactory/InvoiceTransaction.js`

```javascript
async create(invoiceData, auth) {
  invoiceData.isFromTVA = true;  // ← Set to true
  invoiceData.method = 'SUBMIT';
  // ... create invoice
}
```

**All TransactionFactory classes set this flag**:
- `PoTransaction.js`
- `InvoiceTransaction.js`
- `RequisitionTransaction.js`
- `IntakeTransaction.js`
- `ProductTransaction.js`
- `SupplierTransaction.js`
- `GrnTransaction.js`
- And more...

### How `isFromTVA` is Used

**Step 1: Transaction Created by TVA**

```javascript
// TVA calls TransactionFactory
const poTransaction = new PoTransaction();
const po = await poTransaction.create(poData, auth);
// poData.isFromTVA = true is set
```

**Step 2: Service Method Receives Flag**

```javascript
// jarvis/src/capp/services/purchaseOrderServiceV2.js
async create(values, auth) {
  // values.isFromTVA = true (from TransactionFactory)
  
  // ... create PO in database
  
  // Check if outbound sync should happen
  if (transactionSyncEnabled && !values?.isFromTVA) {
    // Only sync if NOT from TVA
    await tvaService.syncCustomerTransactions(
      'purchase_order',
      'create',
      customerId,
      purchaseOrderId,
      auth,
      values.isFromTVA,  // ← Passes true
      eventObj
    );
  }
}
```

**Step 3: syncCustomerTransactions Checks Flag**

```javascript
// jarvis/src/commons/services/tvaService.js
tvaService.syncCustomerTransactions = async (
  transactionType,
  op,
  customerId,
  transactionId,
  cappAuth,
  isFromTVA,  // ← Receives true
  eventObj
) => {
  if(isFromTVA) {
    console.log(`Not triggering outbound as this ${transactionType} transaction with transactionID: ${transactionId} is from TVA`);
    return;  // ← Exits early, no outbound sync
  }
  
  // ... rest of outbound sync logic
}
```

### Real-World Example

**Scenario**: Bidirectional PO Sync

1. **ERP creates PO** → Sends to Aerchain (inbound)
   - TVA transforms: `{ "EBELN": "PO-001" }` → `{ "poNumber": "PO-001" }`
   - TransactionFactory creates PO with `isFromTVA = true`
   - Jarvis saves PO
   - Outbound sync check: `isFromTVA = true` → **SKIPPED** ✅

2. **User creates PO in Aerchain** → Sends to ERP (outbound)
   - User creates PO manually
   - `isFromTVA = false` (not set, defaults to false)
   - Outbound sync check: `isFromTVA = false` → **PROCEEDS** ✅
   - PO sent to ERP

**Result**: 
- ✅ ERP → Aerchain: Works (inbound)
- ✅ Aerchain → ERP: Works (outbound)
- ✅ No infinite loop

### Other Uses of `isFromTVA`

The flag is also used for:

1. **Workflow Triggers**: Some workflows are skipped if `isFromTVA = true`
2. **Validation**: Some validations are bypassed for TVA-created transactions
3. **Email Notifications**: Some emails are not sent for TVA-created transactions
4. **Supplier Type Filtering**: Special handling for supplier types when from TVA

**Example**:
```javascript
// jarvis/src/capp/services/requisitionServiceV2.js
if (values.isFromTVA && customer.featureCustomFlags && 
    customer.featureCustomFlags.autoTriggerPRWorkflow) {
  // Auto-trigger workflow for TVA-created requisitions
}
```

---

## Question 2: How are Files Handled in Outbound Sync?

### Overview

Files (attachments) are handled specially in outbound integrations:
1. **Download URLs are removed** before transformation
2. **Files are converted to Base64** for transmission
3. **Base64 data is included** in the payload sent to external systems

### Step-by-Step File Handling

#### Step 1: Transaction Data Contains Attachments

When a transaction is created in Aerchain, attachments are stored with:
- `key`: S3 storage key
- `name`: File name
- `downloadUrl`: Pre-signed URL to download the file
- `size`: File size
- `type`: MIME type

**Example**:
```javascript
{
  "poNumber": "PO-001",
  "attachments": [
    {
      "key": "s3://bucket/po-001-invoice.pdf",
      "name": "invoice.pdf",
      "downloadUrl": "https://s3.amazonaws.com/bucket/po-001-invoice.pdf?signature=...",
      "size": 102400,
      "type": "application/pdf"
    }
  ]
}
```

#### Step 2: Download URLs Removed

Before transformation, `downloadUrl` fields are **removed** from the data:

**File**: `tva/src/common/Transformer/utils/transformerUtils.ts`

```typescript
export function removeDownloadUrl(obj: any): void {
  if (!obj || typeof obj !== 'object') return;

  if (Array.isArray(obj)) {
    obj.forEach(removeDownloadUrl); // Recurse into arrays
  } else {
    for (const key of Object.keys(obj)) {
      const val = obj[key];

      // Delete downloadUrl if exists
      if (key === 'downloadUrl') {
        delete obj[key];
      }

      // Recurse into nested objects
      if (val && typeof val === 'object') {
        removeDownloadUrl(val);
      }
    }
  }
}
```

**Called in Transformer**:
```typescript
// tva/src/common/Transformer/index.ts
async toJarvis(data, direction) {
  // ... mapping logic
  removeDownloadUrl(mapped);  // ← Removes downloadUrl
  return mapped;
}

async fromJarvis(data, direction) {
  // ... mapping logic
  removeDownloadUrl(mapped);  // ← Removes downloadUrl
  return mapped;
}
```

**Why Remove?**:
- Download URLs are temporary (pre-signed URLs expire)
- External systems can't access Aerchain's S3 buckets
- Files need to be embedded in the payload

#### Step 3: Files Converted to Base64

For outbound sync, files are converted to Base64 format:

**File**: `tva/src/common/Transformer/formatters/dataParser.ts`

```typescript
export const convertAttachmentsToBase64 = (attachments = []) => {
  if(!attachments) return attachments;
  
  return Promise.all(
    attachments?.map(async (attachment) => {
      try {
        // Get pre-signed URL
        const preSignedUrl = attachment?.downloadUrl || attachment?.signedUrl;
        
        // Download file from S3
        const response = await axios.get(preSignedUrl, { 
          responseType: "arraybuffer" 
        });
        
        // Convert to Base64
        const base64String = Buffer.from(response.data).toString("base64");
        
        // Remove downloadUrl
        delete attachment.downloadUrl;
        
        // Return with base64Image field
        return {
          ...attachment,
          base64Image: base64String,  // ← Base64 encoded file
        };
      } catch (err) {
        console.error(`Error converting attachment ${attachment.name} to base64`, err);
        return attachment; // Return unchanged if failed
      }
    })
  );
}
```

#### Step 4: Base64 Data Sent to External System

The transformed payload includes Base64-encoded files:

**Before Transformation**:
```json
{
  "poNumber": "PO-001",
  "attachments": [
    {
      "name": "invoice.pdf",
      "downloadUrl": "https://s3.amazonaws.com/...",
      "size": 102400,
      "type": "application/pdf"
    }
  ]
}
```

**After Transformation** (with Base64):
```json
{
  "EBELN": "PO-001",
  "attachments": [
    {
      "name": "invoice.pdf",
      "base64Image": "JVBERi0xLjQKJeLjz9MKMyAwIG9iago8PC9MZW5ndGggNCAwIFIvRmlsdGVyL0ZsYXRlRGVjb2RlPj4Kc3RyZWFtCnic7Z1N...",  // ← Base64 string
      "size": 102400,
      "type": "application/pdf"
    }
  ]
}
```

### When Files are Converted

Files are converted to Base64 when:

1. **Outbound Integration**: When sending data to external systems
2. **Formatter Applied**: If a formatter like `convertAttachmentsToBase64` is configured
3. **Before Sending**: Just before the HTTP request to external system

### File Handling Flow

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. Transaction Created in Aerchain                              │
│    attachments: [                                                │
│      { key: "s3://...", downloadUrl: "https://...", name: "..." }│
│    ]                                                             │
└───────────────────────┬─────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. Jarvis Sends to TVA                                          │
│    Includes attachments with downloadUrl                         │
└───────────────────────┬─────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. TVA Transforms Data                                           │
│    - removeDownloadUrl() removes downloadUrl fields             │
│    - convertAttachmentsToBase64() converts files               │
└───────────────────────┬─────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. TVA Downloads Files from S3                                  │
│    - Uses downloadUrl to fetch file                             │
│    - Converts binary data to Base64 string                       │
└───────────────────────┬─────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. Base64 Data Included in Payload                              │
│    attachments: [                                                │
│      { name: "...", base64Image: "JVBERi0xLjQK...", type: "..." }│
│    ]                                                             │
└───────────────────────┬─────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. Sent to External System                                      │
│    POST https://erp.com/api/purchase-orders                     │
│    Body: { "EBELN": "PO-001", "attachments": [...] }            │
└─────────────────────────────────────────────────────────────────┘
```

### File Size Considerations

**Base64 Encoding**:
- Increases file size by ~33% (Base64 encoding overhead)
- Example: 1MB file → ~1.33MB Base64 string
- Large files can cause:
  - Slow transmission
  - Large payload sizes
  - Memory issues

**Best Practices**:
1. **Limit file sizes** in integration configs
2. **Use file references** instead of Base64 for very large files (if supported)
3. **Compress files** before Base64 encoding
4. **Stream large files** if possible

### Inbound File Handling

For **inbound** integrations (External → Aerchain):

1. **External system sends Base64**:
   ```json
   {
     "EBELN": "PO-001",
     "attachments": [
       {
         "name": "invoice.pdf",
         "base64Image": "JVBERi0xLjQK...",
         "type": "application/pdf"
       }
     ]
   }
   ```

2. **TVA transforms** using requestMap:
   - Maps external fields to Aerchain fields
   - Keeps Base64 data

3. **Jarvis receives** Base64 data:
   - Converts Base64 to binary
   - Uploads to S3
   - Stores S3 key in database
   - Creates downloadUrl

**File**: `jarvis/src/integrations/TransformInternal/fieldTransformers.js`

```javascript
const convertBase64AttachmentsToSignedUrls = async (base64String, contentType, fileName, customerId) => {
  // Decode Base64
  const decodedData = Buffer.from(base64String, 'base64');
  
  // Generate S3 upload URL
  const { key: attachmentKey, uploadUrl, name: attachmentName } =
    await uploadService.generateUploadUrlForCustomer(urlPayload, { customerId });
  
  // Upload to S3
  await axios.put(uploadUrl, decodedData, {
    headers: { 'Content-Type': contentType },
  });
  
  // Return S3 details
  return {
    key: attachmentKey,
    name: attachmentName,
    type: contentType,
    path: attachmentKey,
    isUploaded: true,
    size: decodedData.length,
  };
};
```

### Summary

#### `isFromTVA` Check

✅ **Purpose**: Prevents infinite loops between inbound and outbound integrations

✅ **How it works**:
1. TVA creates transactions with `isFromTVA = true`
2. Service methods check this flag before triggering outbound sync
3. `syncCustomerTransactions` exits early if `isFromTVA = true`

✅ **Result**: Bidirectional sync works without loops

#### File Handling

✅ **Outbound (Aerchain → External)**:
1. Files stored with `downloadUrl` in Aerchain
2. `downloadUrl` removed before transformation
3. Files downloaded from S3
4. Converted to Base64
5. Base64 included in payload sent to external system

✅ **Inbound (External → Aerchain)**:
1. External system sends Base64 files
2. TVA transforms (keeps Base64)
3. Jarvis receives Base64
4. Converts Base64 to binary
5. Uploads to S3
6. Stores S3 key in database

✅ **Format**: Base64 string in `base64Image` field

✅ **Size**: Base64 increases file size by ~33%

---

## Code References

### `isFromTVA` Related Files

- **Check**: `jarvis/src/commons/services/tvaService.js` (line 47)
- **Set**: `jarvis/src/integrations/TransactionFactory/*.js` (all factory classes)
- **Pass**: `jarvis/src/capp/services/*ServiceV2.js` (all service methods)

### File Handling Related Files

- **Remove URL**: `tva/src/common/Transformer/utils/transformerUtils.ts`
- **Convert to Base64**: `tva/src/common/Transformer/formatters/dataParser.ts`
- **Convert from Base64**: `jarvis/src/integrations/TransformInternal/fieldTransformers.js`
- **S3 Upload**: `jarvis/src/commons/services/uploadService.js`

