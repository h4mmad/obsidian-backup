## Table of Contents
1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Key Concepts](#key-concepts)
4. [Components Breakdown](#components-breakdown)
5. [How Mappers Work](#how-mappers-work)
6. [Data Flow](#data-flow)
7. [Integration States & Error Handling](#integration-states--error-handling)
8. [Step-by-Step Workflows](#step-by-step-workflows)
9. [Technical Implementation Details](#technical-implementation-details)

---

## Overview

**Integration Management** is a comprehensive system that enables Aerchain to communicate with external systems (ERPs, accounting software, etc.) by transforming data between different formats. It acts as a bridge between:

- **External Systems** (ERPs like SAP, Oracle, etc.) - Use their own data formats
- **Aerchain Internal System** - Uses standardized templates and field structures

### What It Does

1. **Configures API endpoints** for external system communication
2. **Maps fields** between external formats and internal templates
3. **Manages authentication** for external system connections
4. **Tracks integration status** and handles errors
5. **Transforms data** in real-time during API calls

### Key Benefits

- **Bidirectional Communication**: Supports both inbound (ERP → Aerchain) and outbound (Aerchain → ERP) integrations
- **Flexible Mapping**: Map any external field to any internal field
- **Template-Based**: Works with transaction templates (Purchase Orders, Invoices, etc.)
- **Version Control**: Supports versioning of integration configurations
- **Status Tracking**: Full visibility into integration execution and errors

---

## System Architecture

### Three-Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    External System (ERP)                     │
│              (SAP, Oracle, Custom APIs, etc.)                │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        │ HTTP Requests/Responses
                        │ (External Format)
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                         TVA                                  │
│              (TypeScript Middleware Service)                  │
│  • Receives requests from external systems                   │
│  • Fetches mapper configs from Jarvis                       │
│  • Transforms data using Transformer class                   │
│  • Handles authentication via Connections                    │
│  • Tracks integration states                                 │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        │ Transformed Data
                        │ (Aerchain Format)
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                      Jarvis (Backend)                        │
│              (Node.js/Express API Server)                   │
│  • Stores integration configs                               │
│  • Stores connections (auth configs)                        │
│  • Stores integration states                                 │
│  • Business logic processing                                 │
│  • Database operations                                       │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        │ API Calls
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                    Spike (Frontend)                          │
│              (React + TypeScript UI)                         │
│  • Configuration UI                                         │
│  • Create/edit integration configs                           │
│  • Create/edit connections                                   │
│  • Map fields (mapper interface)                             │
│  • View integration states                                  │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Role | Key Functions |
|-----------|------|---------------|
| **Spike** | Configuration UI | Create/edit configs, map fields, manage connections |
| **Jarvis** | Data Storage & Business Logic | Store configs, process transactions, manage states |
| **TVA** | Transformation Engine | Transform data, execute API calls, track execution |

---

## Key Concepts

### 1. Integration Direction

#### Inbound (`in`)
- **Flow**: External System → Aerchain
- **Purpose**: External system sends data to Aerchain
- **Example**: ERP creates a Purchase Order and sends it to Aerchain
- **Request Mapper**: Maps external request → Internal template format
- **Response Mapper**: Maps internal response → External format

#### Outbound (`out`)
- **Flow**: Aerchain → External System
- **Purpose**: Aerchain sends data to external system
- **Example**: User creates Purchase Order in Aerchain, system sends it to ERP
- **Request Mapper**: Maps internal template → External request format
- **Response Mapper**: Maps external response → Internal format

### 2. Integration Config

An **Integration Config** defines how to communicate with an external system for a specific:
- **Transaction Type**: `purchase_order`, `invoice`, `intake`, etc.
- **Template**: Specific template within that transaction type
- **Operation**: `create`, `update`, `get_all`, `get_one`, `cancel`, `ack`
- **Direction**: `in` or `out`

**Structure**:
```typescript
{
  id: number;
  api: string;                    // API endpoint path (e.g., "/api/purchase-orders")
  method: 'post' | 'put' | 'get' | 'delete';
  requestMap: MapperConfig;        // Field mapping for requests
  responseMap: MapperConfig;      // Field mapping for responses
  transactionType: string;        // e.g., "purchase_order"
  operationId: number;             // References AppOperation
  templateId: number;              // References TrTemplate
  direction: 'in' | 'out';
  version: number;                 // Version number
  status: 'draft' | 'published' | 'unpublished';
  enabled: boolean;                // Whether integration is active
  authConnectionId?: number;      // References AuthConfig (Connection)
}
```

### 3. Connection (AuthConfig)

A **Connection** stores authentication credentials for communicating with external systems.

**Supported Auth Types**:
- `basic` - Basic HTTP authentication
- `bearer` - Bearer token authentication
- `oauth` - OAuth 2.0 (with grant types: `authorization_code`, `client_credentials`, `password`)
- `apikey` - API key authentication
- `noAuth` - No authentication
- `dsGroupCustomAuth` - Custom authentication

**Structure**:
```typescript
{
  id: number;
  connectionName: string;          // Display name
  baseUrl: string;                 // Base URL of external system
  authType: AuthType;
  direction: 'in' | 'out';         // Which direction this connection is for
  credentials: {                   // Encrypted credentials
    username?: string;
    password?: string;
    token?: string;
    clientId?: string;
    clientSecret?: string;
    // ... other auth-specific fields
  };
  isIPsecEnable: boolean;          // Whether to use IPsec tunnel
  isActive: boolean;
}
```

### 4. Mapper

A **Mapper** defines how to transform data between two formats:
- **External Format**: Field names used by external system (e.g., `EBELN`, `LIFNR`)
- **Internal Format**: Field names used by Aerchain templates (e.g., `poNumber`, `supplierId`)

**Mapper Types**:
- **Request Mapper**: Transforms data for requests
- **Response Mapper**: Transforms data for responses

### 5. Integration State

An **Integration State** tracks the execution of a single integration call:
- **Stage**: Current stage of execution (INITIATED, TRANSFORMED, SENT_TO_CLIENT, etc.)
- **Status**: SUCCESS, ERROR, PENDING
- **Logs**: Array of log entries with timestamps
- **Error**: Error details if status is ERROR
- **Retry Count**: Number of retry attempts

---

## Components Breakdown

### 1. API Settings (`/integration-management/api-settings`)

**Purpose**: Manage Aerchain's API key for external systems to authenticate with Aerchain.

**Features**:
- Generate API key
- View API key (hashed)
- Copy API key
- Deactivate API key

**How It Works**:
- When external systems want to send data to Aerchain (inbound), they use this API key
- The API key is sent in the `Authuser` header
- TVA validates the API key before processing requests

**Code Location**: `spike/sites/diy/src/integrationManagement/components/apiSettings/index.tsx`

### 2. Connections (`/integration-management/connections`)

**Purpose**: Store and manage authentication credentials for external systems.

**Features**:
- Create connection with authentication details
- Edit existing connections
- View connection details
- Activate/deactivate connections
- Support multiple auth types (Basic, Bearer, OAuth, API Key, etc.)

**Connection Form Fields**:
- **Connection Name**: Display name (e.g., "SAP Production")
- **Base URL**: Base URL of external system (e.g., `https://sap.example.com`)
- **Auth Type**: Type of authentication
- **Credentials**: Auth-specific fields (username/password, tokens, OAuth config, etc.)
- **IPsec Enable**: Whether to use IPsec tunnel
- **Direction**: `in` or `out` (which direction this connection is used for)

**Code Location**: `spike/sites/diy/src/integrationManagement/components/connections/`

### 3. Integration Configs (`/integration-management/integration-configs-v2`)

**Purpose**: Configure how to communicate with external systems for specific transactions.

**Features**:
- Create integration config
- Edit integration config
- Map fields (Request Mapper & Response Mapper)
- Publish/unpublish configs
- Version management
- Enable/disable integrations

**Creating an Integration Config**:

1. **Select Module**: Choose transaction type (Purchase Order, Invoice, etc.)
2. **Select Template**: Choose specific template within that transaction type
3. **Select Direction**: Inbound or Outbound
4. **Select Operation**: Create, Update, Get All, Get One, Cancel, Acknowledge
5. **Enter API Endpoint**: Path relative to base URL (e.g., `/api/purchase-orders`)
6. **Select HTTP Method**: POST, PUT, GET, DELETE
7. **Select Connection**: Choose authentication connection
8. **Map Fields**: Configure Request Mapper and Response Mapper

**Code Location**: `spike/sites/diy/src/integrationManagement/pages/IntegrationConfigEditPage.tsx`

---

## How Mappers Work

### Mapper Structure

A mapper configuration defines how to transform data. It has two main parts:

1. **Request Mapper**: How to transform data for requests
2. **Response Mapper**: How to transform data for responses

### Field Mapping

Each field in a template can be mapped to an external field:

```typescript
{
  // Internal field (Aerchain template)
  identificationKey: "general_details_po_number",
  systemKey: "poNumber",
  
  // External field (ERP format)
  integrationKey: "EBELN",  // What user types in UI
  
  // Optional
  formatter: "uppercase",    // Data transformation formatter
  includeKey: true           // Whether to include in mapping
}
```

### Mapper Config Format (Stored in Database)

The mapper config is stored in a nested structure:

```json
{
  "sectionValues": {
    "type": "object",
    "fields": {
      "general_details": {
        "type": "object",
        "key": "header",           // External section name
        "fields": {
          "poNumber": {
            "type": "string",
            "key": "EBELN",        // External field name
            "formatter": ""
          },
          "supplierId": {
            "type": "string",
            "key": "LIFNR",
            "formatter": ""
          }
        }
      },
      "line_items": {
        "type": "array",
        "key": "items",
        "fields": {
          "productName": {
            "type": "string",
            "key": "MATNR"
          },
          "quantity": {
            "type": "string",
            "key": "MENGE"
          }
        }
      }
    }
  }
}
```

### Direction-Specific Mapping Logic

#### Inbound Mapping

**Request Mapper** (External → Internal):
- External system sends: `{ "EBELN": "12345" }`
- Mapper config: `{ "poNumber": { "key": "EBELN" } }`
- Result: `{ "poNumber": "12345" }`

**Response Mapper** (Internal → External):
- Internal system returns: `{ "id": 123, "status": "active" }`
- Mapper config: `{ "id": "PO_ID", "status": "STATUS" }`
- Result: `{ "PO_ID": 123, "STATUS": "active" }`

#### Outbound Mapping

**Request Mapper** (Internal → External):
- Internal system sends: `{ "poNumber": "12345" }`
- Mapper config: `{ "EBELN": { "key": "poNumber" } }` (reversed)
- Result: `{ "EBELN": "12345" }`

**Response Mapper** (External → Internal):
- External system returns: `{ "PO_ID": 123 }`
- Mapper config: `{ "id": "PO_ID" }`
- Result: `{ "id": 123 }`

### Formatters

Formatters transform data during mapping:

- `uppercase` - Convert to uppercase
- `lowercase` - Convert to lowercase
- `date_format` - Format dates
- Custom formatters can be added

### Reference Fields

Fields with `systemKey` (like `supplierId`, `deliveryAddressId`) are reference fields. They map to nested objects:

```json
{
  "supplierId": {
    "key": "supplier.reference",  // Maps to supplier.reference in external format
    "type": "string"
  }
}
```

### Line Items Mapping

Line items (table sections) map to arrays in external format:

```json
{
  "line_items": {
    "type": "array",
    "key": "items",  // External array name
    "fields": {
      "productName": { "key": "MATNR" },
      "quantity": { "key": "MENGE" }
    }
  }
}
```

---

## Data Flow

### Inbound Flow (External System → Aerchain)

```
1. External System (ERP)
   └─> Sends HTTP request to TVA
       POST /api/purchase-orders
       Headers: { "Authuser": "api-key-123" }
       Body: { "EBELN": "12345", "LIFNR": "SUPPLIER-001" }

2. TVA (Middleware)
   ├─> Validates API key
   ├─> Extracts templateId from query params or body
   ├─> Fetches Integration Config from Jarvis:
   │   {
   │     direction: "in",
   │     transactionType: "purchase_order",
   │     operation: "create",
   │     templateId: 5,
   │     status: "published"
   │   }
   ├─> Fetches Connection (AuthConfig) for authentication
   ├─> Transforms request using Request Mapper:
   │   { "EBELN": "12345" } → { "poNumber": "12345" }
   ├─> Creates Integration State (stage: INITIATED)
   └─> Sends transformed data to Jarvis

3. Jarvis (Backend)
   ├─> Receives transformed data
   ├─> Validates data against template
   ├─> Creates/updates transaction
   ├─> Updates Integration State (stage: PROCESSED)
   └─> Returns response: { "id": 123, "status": "active" }

4. TVA (Middleware)
   ├─> Receives response from Jarvis
   ├─> Transforms response using Response Mapper:
   │   { "id": 123 } → { "PO_ID": 123 }
   ├─> Updates Integration State (stage: CLIENT_RESPONDED, status: SUCCESS)
   └─> Sends response to External System

5. External System (ERP)
   └─> Receives: { "PO_ID": 123, "STATUS": "active" }
```

### Outbound Flow (Aerchain → External System)

```
1. User Action in Aerchain
   └─> User creates Purchase Order in Spike UI
       └─> Jarvis creates transaction

2. Jarvis (Backend)
   ├─> Transaction created/updated
   ├─> Checks if outbound integration exists:
   │   {
   │     direction: "out",
   │     transactionType: "purchase_order",
   │     operation: "create",
   │     templateId: 5,
   │     status: "published",
   │     enabled: true
   │   }
   ├─> Fetches Integration Config
   ├─> Creates Integration State (stage: INITIATED)
   └─> Sends data to TVA:
       POST /internal/purchase_order/create
       Body: { transactionData: { "poNumber": "12345", ... } }

3. TVA (Middleware)
   ├─> Receives data from Jarvis
   ├─> Fetches Integration Config
   ├─> Fetches Connection (AuthConfig)
   ├─> Transforms data using Request Mapper:
   │   { "poNumber": "12345" } → { "EBELN": "12345" }
   ├─> Updates Integration State (stage: TRANSFORMED)
   ├─> Constructs HTTP request to External System:
   │   POST https://sap.example.com/api/purchase-orders
   │   Headers: { "Authorization": "Bearer token-123" }
   │   Body: { "EBELN": "12345", "LIFNR": "SUPPLIER-001" }
   └─> Sends request to External System

4. External System (ERP)
   ├─> Receives request
   ├─> Processes request
   └─> Returns response: { "PO_ID": 123, "STATUS": "created" }

5. TVA (Middleware)
   ├─> Receives response from External System
   ├─> Transforms response using Response Mapper:
   │   { "PO_ID": 123 } → { "id": 123 }
   ├─> Updates Integration State (stage: CLIENT_RESPONDED, status: SUCCESS)
   └─> Sends response to Jarvis

6. Jarvis (Backend)
   ├─> Receives response from TVA
   ├─> Updates transaction if needed
   └─> Updates Integration State (status: SUCCESS)
```

---

## Integration States & Error Handling

### Integration State Stages

The integration execution goes through these stages:

1. **INITIATED**: Integration started
2. **TRANSFORMED**: Data transformed (for outbound)
3. **SENT_TO_TVA**: Data sent to TVA (for outbound)
4. **TRANSFORMED_FOR_CLIENT**: Data transformed for external system (for outbound)
5. **SENT_TO_CLIENT**: Request sent to external system (for outbound)
6. **CLIENT_RESPONDED**: External system responded
7. **PROCESSED**: Transaction processed in Jarvis

### Integration State Status

- **SUCCESS**: Integration completed successfully
- **ERROR**: Integration failed
- **PENDING**: Integration in progress

### Error Handling

When an error occurs:

1. **Error is captured** with details:
   ```json
   {
     "message": "Connection timeout",
     "stack": "Error stack trace",
     "axiosData": { "error": "Request failed" }
   }
   ```

2. **Integration State is updated**:
   - `status`: `ERROR`
   - `message`: Error message
   - `error`: Error details
   - `logs`: Array of log entries

3. **Retry Logic**:
   - `retryCount` is incremented
   - System can retry failed integrations (configurable)

### Integration State Structure

```typescript
{
  id: number;
  stage: IntegrationStage;           // Current stage
  status: 'SUCCESS' | 'ERROR' | 'PENDING';
  integrationConfigId: number;      // References IntegrationConfig
  entityId: number;                 // Transaction ID
  retryCount: number;
  message: string;                   // Success/error message
  logs: Array<{
    message: string;
    timestamp: Date;
    source: string;                 // 'JARVIS' or 'TVA'
  }>;
  error: {
    message: string;
    stack?: string;
    axiosData?: any;
  };
  meta: Record<string, any>;        // Additional metadata
  source: string;                   // 'JARVIS' or 'TVA_INTERNAL' or 'TVA_EXTERNAL'
}
```

---

## Step-by-Step Workflows

### Workflow 1: Setting Up an Inbound Integration

**Goal**: Configure Aerchain to receive Purchase Orders from an external ERP system.

#### Step 1: Create Connection

1. Navigate to `/integration-management/connections`
2. Click "Create Connection"
3. Fill in:
   - **Connection Name**: "SAP Production"
   - **Base URL**: `https://sap.example.com`
   - **Auth Type**: "Bearer"
   - **Credentials**: Enter bearer token
   - **Direction**: "in"
4. Click "Save"

#### Step 2: Create Integration Config

1. Navigate to `/integration-management/integration-configs-v2`
2. Click "Create Integration Config"
3. Fill in:
   - **Module**: "Purchase Order"
   - **Template**: Select a template (e.g., "Standard PO Template")
   - **Direction**: "Inbound"
   - **Operation**: "Create"
   - **API Endpoint**: `/api/purchase-orders`
   - **HTTP Method**: "POST"
   - **Connection**: Select "SAP Production"
4. Click "Create"

#### Step 3: Configure Request Mapper

1. In the Integration Config page, go to "Request Mapper" tab
2. For each field in the template:
   - **Field**: "PO Number"
   - **Integration Key**: Enter `EBELN` (external field name)
   - **Formatter**: (optional) Select formatter
   - **Include Key**: Toggle to include/exclude
3. Repeat for all fields
4. Click "Save"

#### Step 4: Configure Response Mapper

1. Go to "Response Mapper" tab
2. Map internal response fields to external format:
   - **Field**: "ID"
   - **Integration Key**: `PO_ID`
3. Click "Save"

#### Step 5: Publish Integration

1. Click "Publish" button
2. Confirm publication
3. Integration is now live and will process incoming requests

### Workflow 2: Setting Up an Outbound Integration

**Goal**: Configure Aerchain to send Purchase Orders to an external ERP system.

#### Step 1: Create Connection

1. Navigate to `/integration-management/connections`
2. Click "Create Connection"
3. Fill in:
   - **Connection Name**: "SAP Production Outbound"
   - **Base URL**: `https://sap.example.com`
   - **Auth Type**: "OAuth"
   - **Credentials**: Enter OAuth credentials
   - **Direction**: "out"
4. Click "Save"

#### Step 2: Create Integration Config

1. Navigate to `/integration-management/integration-configs-v2`
2. Click "Create Integration Config"
3. Fill in:
   - **Module**: "Purchase Order"
   - **Template**: Select template
   - **Direction**: "Outbound"
   - **Operation**: "Create"
   - **API Endpoint**: `/api/purchase-orders`
   - **HTTP Method**: "POST"
   - **Connection**: Select "SAP Production Outbound"
4. Click "Create"

#### Step 3: Configure Request Mapper

1. Go to "Request Mapper" tab
2. Map internal fields to external format:
   - **Field**: "PO Number"
   - **Integration Key**: `EBELN`
3. Click "Save"

#### Step 4: Configure Response Mapper

1. Go to "Response Mapper" tab
2. Map external response to internal format:
   - **Field**: "ID"
   - **Integration Key**: `PO_ID`
3. Click "Save"

#### Step 5: Publish Integration

1. Click "Publish"
2. Integration is now active
3. When users create Purchase Orders in Aerchain, they will automatically be sent to the ERP system

### Workflow 3: Testing an Integration

#### Using cURL Preview

1. In Integration Config page, click "cURL Preview"
2. View the generated cURL command
3. Copy and execute in terminal to test

#### Monitoring Integration States

1. Integration states are automatically created when integrations execute
2. View states in transaction details or integration logs
3. Check for errors in the `error` field
4. Review logs for detailed execution history

---

## Technical Implementation Details

### File Structure

#### Spike (Frontend)
```
spike/sites/diy/src/integrationManagement/
├── components/
│   ├── apiSettings/          # API Settings component
│   ├── connections/           # Connections components
│   ├── integrationConfigs/   # Integration Config components
│   ├── MapperTableV2.tsx     # Main mapper UI component
│   ├── MapperTableFormV2.tsx # Mapper form fields
│   └── MapperTabs.tsx         # Request/Response mapper tabs
├── pages/
│   ├── IntegrationConfigLisitingPage.tsx
│   └── IntegrationConfigEditPage.tsx
├── redux/api/
│   ├── integrationConfigEndpoints.ts
│   └── integrationConnectionEndpoints.ts
├── types.ts                   # TypeScript types
└── constants.ts               # Constants and mappings
```

#### Jarvis (Backend)
```
jarvis/src/
├── models/
│   ├── IntegrationConfig.js
│   ├── IntegrationState.js
│   └── AuthConfig.js
├── capp/
│   ├── controllers/
│   │   └── integrationConfigController.js
│   ├── services/
│   │   ├── integrationConfigService.js
│   │   ├── integrationConnectionService.js
│   │   └── integrationStateService.js
│   └── routers/
│       ├── integrationConfigRouter.js
│       └── integrationConnectionRouter.js
└── commons/services/
    ├── integrationStateService.js
    └── tvaService.js
```

#### TVA (Middleware)
```
tva/src/
├── restApi/
│   ├── external/              # External API endpoints
│   │   └── TransactionService.ts
│   ├── internal/             # Internal API endpoints
│   │   └── TransactionService.ts
│   └── models/
│       ├── IntegrationConfig/
│       └── IntegrationState/
├── common/
│   ├── Transformer/           # Data transformation logic
│   │   ├── index.ts
│   │   └── mapper.ts
│   └── StateHandler/          # Integration state management
└── helpers/
    └── getMapperConfig.ts     # Fetch mapper configs
```

### Key API Endpoints

#### Integration Config Endpoints (Jarvis)

- `GET /capp/integration-configs` - Get all integration configs
- `GET /capp/integration-configs/:id` - Get one integration config
- `POST /capp/integration-configs` - Create integration config
- `PATCH /capp/integration-configs/:id` - Update integration config
- `POST /capp/integration-configs/:id/publish` - Publish config
- `POST /capp/integration-configs/:id/unpublish` - Unpublish config
- `POST /capp/integration-configs/:id/version` - Create new version

#### Connection Endpoints (Jarvis)

- `GET /capp/integration-connections` - Get all connections
- `GET /capp/integration-connections/:id` - Get one connection
- `POST /capp/integration-connections` - Create connection
- `PATCH /capp/integration-connections/:id` - Update connection

#### TVA Endpoints

- `POST /:transactionType/:operation` - External endpoint (inbound)
- `POST /internal/:transactionType/:operation` - Internal endpoint (outbound)

### Data Transformation Flow

#### Inbound Transformation (TVA)

```typescript
// 1. Receive external request
const externalData = { "EBELN": "12345", "LIFNR": "SUPPLIER-001" };

// 2. Fetch mapper config
const mapConfig = await getMapperConfig(customerId, transactionType, operation, Direction.IN, templateId);

// 3. Transform using Transformer
const transformer = new Transformer(mapConfig);
const jarvisPayload = await transformer.toJarvis(externalData, Direction.IN);
// Result: { "poNumber": "12345", "supplierId": "SUPPLIER-001" }

// 4. Send to Jarvis
const response = await sendToJarvis(jarvisPayload);

// 5. Transform response back
const externalResponse = await transformer.fromJarvis(response, Direction.IN);
// Result: { "PO_ID": 123, "STATUS": "active" }
```

#### Outbound Transformation (TVA)

```typescript
// 1. Receive from Jarvis
const jarvisData = { "poNumber": "12345", "supplierId": "SUPPLIER-001" };

// 2. Fetch mapper config
const mapConfig = await getMapperConfig(customerId, transactionType, operation, Direction.OUT, templateId);

// 3. Transform using Transformer
const transformer = new Transformer(mapConfig);
const erpPayload = await transformer.fromJarvis(jarvisData, Direction.OUT);
// Result: { "EBELN": "12345", "LIFNR": "SUPPLIER-001" }

// 4. Send to External System
const response = await sendToExternalSystem(erpPayload);

// 5. Transform response back
const jarvisResponse = await transformer.toJarvis(response, Direction.OUT);
// Result: { "id": 123, "status": "active" }
```

### Mapper Config Conversion

The mapper config goes through several conversions:

1. **UI Form → Mapper Config**: User enters integration keys in UI
2. **Mapper Config → Database Format**: Converted to nested structure
3. **Database Format → Transformer Format**: Loaded and used by TVA

**Key Functions**:
- `buildV4MapConfig()` - Builds mapper config from form values
- `buildInitialConfigMapper()` - Converts database format to UI format
- `replaceSystemKeysWithIdentificationKeys()` - Converts system keys to identification keys
- `replaceIdentificationKeysWithSystemKeys()` - Converts identification keys to system keys

### Authentication Flow

#### For Inbound Requests

1. External system sends request with API key in `Authuser` header
2. TVA validates API key against stored API keys in Jarvis
3. If valid, request is processed

#### For Outbound Requests

1. Jarvis triggers outbound integration
2. TVA fetches Connection (AuthConfig) from Jarvis
3. TVA uses credentials to authenticate with external system:
   - **Basic**: `Authorization: Basic base64(username:password)`
   - **Bearer**: `Authorization: Bearer token`
   - **OAuth**: Obtains access token using OAuth flow, then uses bearer token
   - **API Key**: Adds API key to headers or query params

### Version Management

Integration configs support versioning:

1. When you edit a published config, a new version is created
2. Old version is archived
3. New version starts as `draft`
4. Must publish new version to make it active
5. History of all versions is maintained

### Status Management

- **Draft**: Config is being created/edited, not active
- **Published**: Config is active and will be used by TVA
- **Unpublished**: Config was published but is now inactive
- **Archived**: Old version of a config

---

## Common Use Cases

### Use Case 1: SAP Integration

**Scenario**: Integrate with SAP ERP system for Purchase Orders

1. **Create Connection**:
   - Name: "SAP Production"
   - Base URL: `https://sap.company.com`
   - Auth: OAuth 2.0
   - Direction: Both (in and out)

2. **Create Inbound Integration**:
   - Module: Purchase Order
   - Direction: Inbound
   - Operation: Create
   - Map SAP fields (`EBELN`, `LIFNR`) to Aerchain fields (`poNumber`, `supplierId`)

3. **Create Outbound Integration**:
   - Module: Purchase Order
   - Direction: Outbound
   - Operation: Create
   - Map Aerchain fields to SAP fields

### Use Case 2: Custom API Integration

**Scenario**: Integrate with a custom REST API

1. **Create Connection**:
   - Name: "Custom API"
   - Base URL: `https://api.customsystem.com`
   - Auth: Bearer Token
   - Direction: Out

2. **Create Integration Config**:
   - Map custom API fields to Aerchain template fields
   - Configure request/response mappers

### Use Case 3: Multi-Template Integration

**Scenario**: Different templates need different mappings

1. Create separate Integration Config for each template
2. Each config can have different:
   - API endpoints
   - Field mappings
   - Connections
   - Operations

---

## Troubleshooting

### Common Issues

1. **Integration not executing**:
   - Check if config is `published`
   - Check if `enabled` is `true`
   - Verify connection is `active`
   - Check integration state for errors

2. **Mapping errors**:
   - Verify integration keys match external system fields
   - Check formatters are correct
   - Verify field types match

3. **Authentication errors**:
   - Verify connection credentials
   - Check if API key is valid (for inbound)
   - Verify OAuth tokens are not expired

4. **Transformation errors**:
   - Check mapper config structure
   - Verify template fields exist
   - Check for missing required fields

### Debugging Steps

1. **Check Integration States**:
   - View integration state logs
   - Check error messages
   - Review execution stages

2. **Test with cURL**:
   - Use cURL preview to test API calls
   - Verify request/response formats

3. **Review Mapper Config**:
   - Verify mapper config structure
   - Check field mappings
   - Validate formatters

---

## Best Practices

1. **Naming Conventions**:
   - Use descriptive connection names
   - Use clear integration config names
   - Document integration keys

2. **Security**:
   - Store credentials securely (encrypted)
   - Use OAuth when possible
   - Rotate API keys regularly

3. **Testing**:
   - Test in staging environment first
   - Use cURL preview to verify mappings
   - Monitor integration states

4. **Version Management**:
   - Keep old versions for rollback
   - Document changes between versions
   - Test new versions before publishing

5. **Error Handling**:
   - Monitor integration states
   - Set up alerts for errors
   - Implement retry logic

---

## Conclusion

Integration Management is a powerful system that enables seamless communication between Aerchain and external systems. By understanding:

- **Components**: API Settings, Connections, Integration Configs
- **Mappers**: How field mapping works
- **Data Flow**: How data transforms between systems
- **States**: How to track and debug integrations

You can effectively set up and manage integrations with any external system.

For more details, refer to:
- `FRONTEND_GUIDE.md` - Frontend implementation details
- `MAPPER_FILES_EXPLANATION.md` - Mapper system details
- `OUTBOUND_SYNC_FLOW.md` - Outbound integration flow

