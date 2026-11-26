## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Data Models](#data-models)
4. [Intake Lifecycle & Status Flow](#intake-lifecycle--status-flow)
5. [Intake Creation Process](#intake-creation-process)
6. [Workflow & Approval System](#workflow--approval-system)
7. [Sourcing Process](#sourcing-process)
8. [AI/Bot Integration & Enrichment](#aibot-integration--enrichment)
9. [Budget Management](#budget-management)
10. [Conversion to Downstream Transactions](#conversion-to-downstream-transactions)
11. [Frontend Implementation (Spike)](#frontend-implementation-spike)
12. [API Reference](#api-reference)
13. [Configuration & Templates](#configuration--templates)
14. [Key Files Reference](#key-files-reference)

---

## Overview

The **Intake** system is a core procurement module in Aerchain that enables organizations to capture, enrich, and process purchase requests. It serves as the entry point for procurement activities, allowing users to:

- Create purchase requests through intelligent forms or AI-powered chat
- Route requests through approval workflows
- Enrich items with AI-powered product suggestions
- Automatically convert approved requests to Requisitions or Quote Requests (RFX)
- Track budget consumption and manage costs
- Collaborate across teams with multiple stakeholders

### Key Capabilities

| Capability | Description |
|------------|-------------|
| **Intelligent Intake Creation** | Canvas-based forms with dynamic templates |
| **AI-Powered Enrichment** | Chatbot integration for product extraction and suggestions |
| **Workflow Approvals** | Multi-stage approval and review processes |
| **Budget Management** | Real-time budget validation and consumption tracking |
| **Auto-Conversion** | Automatic creation of Requisitions or RFX from approved intakes |
| **Collaboration** | Multi-user access with roles (creator, approver, purchaser) |

---

## System Architecture

### Technology Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Spike)                         │
│  React + TypeScript + Redux Toolkit + RTK Query + Vite          │
├─────────────────────────────────────────────────────────────────┤
│                        BACKEND (Jarvis)                         │
│  Node.js + Express + Sequelize ORM + PostgreSQL                 │
├─────────────────────────────────────────────────────────────────┤
│                      AI/BOT Services                            │
│  External Bot API (v4BotBaseURL) for enrichment                 │
├─────────────────────────────────────────────────────────────────┤
│                      Database (PostgreSQL)                      │
│  Intake, IntakeItem, IntakeChatLog, TransactionWorkflow         │
└─────────────────────────────────────────────────────────────────┘
```

### Repository Structure

| Repository | Purpose | Key Directories |
|------------|---------|-----------------|
| **Jarvis** | Backend API, business logic, models | `/src/models/`, `/capp/services/V4/`, `/capp/routers/V4/` |
| **Spike** | Primary frontend (React) | `/sites/rfx/src/pages/`, `/modules/IntakeChat/` |
| **Tom** | Legacy frontend with intake integration | `/app/v3/modules/RequisitionsApp/` |

---

## Data Models

### Intake Model (Main Entity)

**Location:** `/src/models/Intake.js`

```javascript
{
  // Identification
  id: INTEGER (Primary Key),
  code: STRING (Unique intake code),

  // Description
  subject: STRING,
  summary: TEXT,

  // Template & Form Data
  schema: JSONB (Template structure),
  fieldResponses: JSONB (User input data),
  templateId: INTEGER (Foreign Key to TrTemplate),

  // Status & Flags
  status: ENUM (See status lifecycle),
  active: BOOLEAN (Default: 1),
  draftFlag: INTEGER (0=submitted/non-draft, 1=draft),
  // Note: Model comment is misleading; actual behavior:
  // - draftFlag=0 means intake is submitted (not a draft)
  // - draftFlag=1 means intake is saved as draft

  // Financial
  exchangeRate: DECIMAL,
  valueInBaseCurrency: DECIMAL,
  budgetItemId: INTEGER (Foreign Key to BudgetItem),

  // Auto-Conversion Flags
  prAutoRelease: INTEGER (0=off, 1=pending, 2=success, 3=failed),
  rfxAutoRelease: INTEGER (0=off, 1=pending, 2=success, 3=failed),

  // Processing
  postCreateProcessFlag: INTEGER,
  budgetConsumptionUpdateFlag: INTEGER,

  // Advanced Features
  sourcingInstructions: JSONB,
  supplierMappings: JSONB (Array of supplier associations),
  isNegotiationActive: BOOLEAN,

  // Relationships
  customerId: INTEGER (Required),
  userId: INTEGER (Creator),
  initiatedBy: INTEGER,
  purchaserId: INTEGER
}
```

### IntakeItem Model (Line Items)

**Location:** `/src/models/IntakeItem.js`

```javascript
{
  id: INTEGER (Primary Key),
  intakeId: INTEGER (Foreign Key to Intake),

  // Item Details
  productName: STRING,
  description: TEXT,
  quantity: DECIMAL,
  convertedQuantity: DECIMAL (Tracks processed amount),
  key: STRING (Template row key),
  reference: STRING,
  fieldResponses: JSONB (Stores additional fields like unit, etc.),

  // Pricing
  suggestedPrice: DECIMAL (Default: 0),
  totalPrice: DECIMAL,
  totalPriceInBaseCurrency: DECIMAL,

  // Status
  status: STRING (Default: 'pending'),
  // Values: 'pending', 'in-progress', 'processed', 'cancelled', 'deleted'

  // Sourcing
  sourceType: STRING (Note: Actually represents conversionType),
  enrichmentThreadId: STRING (AI enrichment thread reference),
  botSuggestion: JSONB {
    sourceType: STRING,
    supplierId: INTEGER,
    suggestedPrice: DECIMAL
  },

  // Attachments
  attachments: JSONB (Default: []),
  extractedAttachmentDetails: JSONB (Default: {}),

  // Notes
  remarks: TEXT,
  sourcingInstructions: TEXT,
  duplicateReason: STRING,

  // Relationships (Foreign Keys)
  customerId: INTEGER (Required),
  productId: INTEGER,
  supplierId: INTEGER,
  budgetItemId: INTEGER
}
```

### IntakeChatLog Model (AI Chat History)

**Location:** `/src/models/IntakeChatLog.js`

```javascript
{
  id: INTEGER (Primary Key),
  intakeId: INTEGER,

  // Session Tracking
  sessionId: STRING,
  threadId: STRING,

  // Content
  contentType: ENUM ('user-chat', 'bot-chat', 'questionnaire', etc.),
  extractedContent: JSONB,

  // API Tracking
  apiEndpoint: STRING,
  status: ENUM ('success', 'error')
}
```

### Entity Relationships

```
                    ┌─────────────┐
                    │  Customer   │
                    └──────┬──────┘
                           │
                           │ belongsTo
                           ▼
┌──────────┐         ┌─────────────┐         ┌──────────────┐
│   User   │◄────────│   Intake    │────────►│ TrTemplate   │
│(Creator) │         └──────┬──────┘         └──────────────┘
└──────────┘                │
                            │ hasMany
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
       ┌───────────┐ ┌─────────────┐ ┌───────────────┐
       │IntakeItem │ │Transaction  │ │ Collaborator  │
       └───────────┘ │  Workflow   │ └───────────────┘
                     └─────────────┘
                            │
                            │ links to
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
       ┌───────────┐ ┌─────────────┐ ┌───────────────┐
       │Requisition│ │QuoteRequest │ │  BudgetItem   │
       └───────────┘ │    (RFX)    │ └───────────────┘
                     └─────────────┘
```

---

## Intake Lifecycle & Status Flow

### Status Values

```
┌─────────────────────────────────────────────────────────────────┐
│                        STATUS LIFECYCLE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐                                                  │
│   │  draft   │  (draftFlag=1, saved but not submitted)          │
│   └────┬─────┘                                                  │
│        │ submit                                                 │
│        ▼                                                        │
│   ┌──────────────────┐                                          │
│   │ pending-approval │  (awaiting approver action)              │
│   └────────┬─────────┘                                          │
│            │                                                    │
│     ┌──────┴──────┐                                             │
│     ▼             ▼                                             │
│ ┌────────┐  ┌──────────────────┐                                │
│ │rejected│  │ pending-review   │  (in reviewer stage)           │
│ └────────┘  └────────┬─────────┘                                │
│                      │                                          │
│                      ▼                                          │
│            ┌─────────────────────────┐                          │
│            │ pending-acknowledgement │                          │
│            └───────────┬─────────────┘                          │
│                        │                                        │
│                        ▼                                        │
│            ┌───────────────────────────┐                        │
│            │ pending-purchaser-approval│                        │
│            └───────────┬───────────────┘                        │
│                        │                                        │
│                        ▼                                        │
│               ┌────────────────┐                                │
│               │    released    │  (ready for sourcing)          │
│               └────────┬───────┘                                │
│                        │                                        │
│         ┌──────────────┼──────────────┐                         │
│         ▼              ▼              ▼                         │
│   ┌───────────┐ ┌─────────────┐ ┌───────────┐                   │
│   │in-progress│ │partially-   │ │ processed │                   │
│   │           │ │ processed   │ │           │                   │
│   └───────────┘ └─────────────┘ └───────────┘                   │
│                                                                 │
│   Other states: cancelled, quoted, ready-to-process             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Amendment Status Flow

```
released/processed → pending-amend-approval → pending-amend-review → pending-amend-acknowledgement → released
```

### Item Status Lifecycle

```
pending → in-progress (partially converted) → processed (fully converted)
    │
    └── cancelled (user cancellation)
    └── deleted (item removal)
```

---

## Intake Creation Process

### Step-by-Step Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    INTAKE CREATION FLOW                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. TEMPLATE SELECTION                                          │
│     └── User selects intake template from app configuration     │
│                                                                 │
│  2. FORM RENDERING                                              │
│     └── Canvas component renders dynamic form from schema       │
│     └── Sections: Header Details, Notes, Item Details, etc.     │
│                                                                 │
│  3. DATA ENTRY                                                  │
│     └── User fills form fields                                  │
│     └── Adds line items (products, quantities, prices)          │
│     └── Attaches supporting documents                           │
│                                                                 │
│  4. VALIDATION                                                  │
│     └── Template schema validation                              │
│     └── Budget availability check (if applicable)               │
│     └── Required fields validation                              │
│                                                                 │
│  5. SUBMISSION                                                  │
│     └── Option A: Save as Draft (draftFlag=1)                   │
│     └── Option B: Submit for Approval                           │
│                                                                 │
│  6. POST-CREATE PROCESSING                                      │
│     └── AI enrichment of items (if enabled)                     │
│     └── Supplier suggestion extraction                          │
│     └── Sourcing type determination                             │
│                                                                 │
│  7. WORKFLOW INITIATION                                         │
│     └── Creates ApproverAssignment workflow                     │
│     └── Creates PurchaserAssignment workflow                    │
│     └── Sends email notifications                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Backend Service Logic

- Why does cron pickup

**Location:** `/capp/services/V4/intakeService.js`

```javascript
async create(data, customer, user, method) {
  // 1. Validate template schema
  // 2. Read conversion settings from template
  //    - prAutoRelease: Set to 1 if requisition auto-conversion enabled
  //    - rfxAutoRelease: Set to 1 if quote request auto-conversion enabled

  // 3. Determine initial status
  //    - If approval workflow: 'pending-approval'
  //    - If saved as draft: 'draft' (draftFlag=1)
  //    - Otherwise: 'released'

  // 4. Create database records (within transaction)
  //    - Create main Intake record
  //    - Bulk create IntakeItems
  //    - Calculate totals (exchangeRate, valueInBaseCurrency)

  // 5. Setup workflows (if applicable)
  //    - ApproverAssignment workflow
  //    - PurchaserAssignment workflow
  //    - Send email notifications

  // 6. Budget processing
  //    - Create BudgetItemConsumptionRequest
  //    - Validate budget availability

  // 7. Post-create processing (if enabled)
  //    - AI enrichment via bot
  //    - Supplier suggestion extraction
  //    - Attachment analysis
}
```

---

## Workflow & Approval System

### Workflow Types

| Workflow Type | Purpose | Key Actions |
|---------------|---------|-------------|
| **ApproverAssignment** | Route intake through approval gates | Approve, Reject, Review |
| **PurchaserAssignment** | Assign purchasing responsibility | Accept, Reject |

### Workflow Stages

```
APPROVE    → Requires explicit approval from designated approver
REVIEW     → Requires review and feedback
ACKNOWLEDGE → Requires acknowledgement of receipt
```

### Workflow Manager Integration

**Component:** `TransactionWorkflowManager (TWFManager)`

```javascript
// Workflow creation
TWFManager.create({
  transactionType: 'intake',
  transactionId: intakeId,
  workflowType: 'ApproverAssignment',
  stages: workflowApprovals
});

// Workflow actions
TWFManager.approve(workflowId, userId, comments);
TWFManager.reject(workflowId, userId, reason);
TWFManager.recall(workflowId, userId);
```

### Email Notifications

- Sent via ZeptoMail integration
- Include intake details, attachments (PDF/Excel)
- Recipients tracked via `activeUserIds` in TransactionWorkflow
- In-app notifications also sent via notification service

---

## Sourcing Process

### Sourcing Overview

The sourcing process determines how intake items are converted to downstream transactions:

```
┌─────────────────────────────────────────────────────────────────┐
│                      SOURCING DECISION TREE                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌─────────────────┐                          │
│                    │  Intake Item    │                          │
│                    └────────┬────────┘                          │
│                             │                                   │
│                    ┌────────▼────────┐                          │
│                    │ Has Product ID? │                          │
│                    └────────┬────────┘                          │
│                             │                                   │
│              ┌──────────────┼──────────────┐                    │
│              │ YES          │              │ NO                 │
│              ▼              │              ▼                    │
│    ┌─────────────────┐      │    ┌─────────────────┐            │
│    │ Check PPM Age   │      │    │ Create RFX for  │            │
│    │ & Field Filters │      │    │ New Sourcing    │            │
│    └────────┬────────┘      │    └─────────────────┘            │
│             │               │                                   │
│    ┌────────▼────────┐      │                                   │
│    │ Meets Criteria? │      │                                   │
│    └────────┬────────┘      │                                   │
│             │               │                                   │
│      ┌──────┴──────┐        │                                   │
│      │ YES         │ NO     │                                   │
│      ▼             ▼        │                                   │
│ ┌──────────┐ ┌──────────┐   │                                   │
│ │ Create   │ │ Create   │   │                                   │
│ │Requisition│ │   RFX   │   │                                   │
│ └──────────┘ └──────────┘   │                                   │
│                             │                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Sourcing Type Determination

**Function:** `getSourcingType()`

Evaluates multiple criteria:

1. **Conversion Settings** - Template configuration for requisition vs. negotiation
2. **Product Aging** - Based on PPM (Product Price Master) creation date
3. **Field Filter Conditions** - Custom criteria with AND/OR logic

**Filter Operators:**
- `greater-than`
- `less-than`
- `equal`
- `not-equal`
- `contains`
- `starts-with`
- `ends-with`

### Auto-Conversion Flow

**Function:** `checkAndCreateIntakeConversions()`

```javascript
// When intake is released and auto-conversion enabled:

// For Requisitions (prAutoRelease=1)
if (intake.prAutoRelease === 1) {
  // Filter eligible items (must have productId)
  // Apply fieldsFilterCriteria based on product attributes
  // Check agingSettings: Product PPM age requirements
  // Auto-create Purchase Requisitions
  intake.prAutoRelease = 2; // success
}

// For Quote Requests (rfxAutoRelease=1)
if (intake.rfxAutoRelease === 1) {
  // Create RFX transactions for sourcing
  intake.rfxAutoRelease = 2; // success
}
```

### Sourcing Instructions

Items can have specific sourcing instructions stored in:
- `Intake.sourcingInstructions` - Header-level instructions
- `IntakeItem.sourcingInstructions` - Item-level instructions

---

## AI/Bot Integration & Enrichment

### Bot Service Endpoints

**Base URL:** `v4BotBaseURL`

| Endpoint | Purpose |
|----------|---------|
| `/v4_intake_chat_1` | Main chat - General product inquiry |
| `/v4_intake_chat_5` | Parse request - Extract product details from text |
| `/v4_intake_chat_29` | Generate questions - AI clarifying questions |
| `/v4_intake_chat_31` | Question completion - Process questionnaire answers |
| `/v4_intake_canvas_33` | Canvas processing - Visual document support |
| `/v4_intake_canvas_45` | Canvas state management |
| `/v4_rfx_chat_102` | Catalog lookup - Commodity code extraction |

### Enrichment Process

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI ENRICHMENT FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. USER INPUT                                                  │
│     └── Text description or chat message                        │
│     └── Attachments (invoices, SOWs, quotes)                    │
│                                                                 │
│  2. PARSE REQUEST (/v4_intake_chat_5)                           │
│     └── Extract product details from text                       │
│     └── Return previously purchased prices (PPMs)               │
│                                                                 │
│  3. GENERATE QUESTIONS (/v4_intake_chat_29)                     │
│     └── AI generates clarifying questions                       │
│     └── Creates interactive questionnaire                       │
│                                                                 │
│  4. QUESTION COMPLETION (/v4_intake_chat_31)                    │
│     └── Process answered questionnaires                         │
│     └── Analyze responses                                       │
│                                                                 │
│  5. AI POLISHING                                                │
│     └── quoteRequestService.getAIPolishData()                   │
│     └── Enhance item descriptions                               │
│                                                                 │
│  6. ATTACHMENT ANALYSIS                                         │
│     └── Invoice detection                                       │
│     └── SOW expiration check                                    │
│     └── Quote validity (90-day window)                          │
│                                                                 │
│  7. BOT SUGGESTION                                              │
│     └── Updates IntakeItem.botSuggestion with:                  │
│         - sourceType: determined sourcing method                │
│         - supplierId: suggested supplier                        │
│         - suggestedPrice: AI-recommended price                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Chat Logging

All bot interactions are logged in `IntakeChatLog`:

```javascript
{
  sessionId: 'generated-session-uuid',
  threadId: 'conversation-thread-id',
  contentType: 'user-chat' | 'bot-chat' | 'questionnaire',
  extractedContent: { /* parsed response data */ },
  apiEndpoint: '/v4_intake_chat_1',
  status: 'success' | 'error'
}
```

---

## Budget Management

### Budget Integration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    BUDGET MANAGEMENT                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. VALIDATION (on submit)                                      │
│     └── Line-item budgets: Validate each item against budget    │
│     └── Header budget: Validate total intake value              │
│     └── Uses budgetItemService.validate()                       │
│                                                                 │
│  2. CONSUMPTION REQUEST (on approval)                           │
│     └── Creates BudgetItemConsumptionRequest                    │
│     └── On amend: Tracks delta (new value - old value)          │
│                                                                 │
│  3. BUDGET CONSUMPTION (on conversion)                          │
│     └── Updates budget when requisition/RFX created             │
│     └── Decrements available budget                             │
│                                                                 │
│  4. ROLLBACK (on cancellation)                                  │
│     └── Reverses budget consumption                             │
│     └── Updates budgetConsumptionUpdateFlag                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Budget Flags

| Flag | Values | Description |
|------|--------|-------------|
| `budgetConsumptionUpdateFlag` | 0=not updated, 1=updated, 2=pending | Tracks budget update state |
| `budgetItemId` | Foreign Key | Link to budget item |

### Currency Handling

- `exchangeRate`: Transaction currency to base currency rate
- `valueInBaseCurrency`: Calculated as `(totalPrice × exchangeRate)`
- Decimal precision from customer's `priceDecimalPlaces` setting

---

## Conversion to Downstream Transactions

### Requisition Conversion

```javascript
// IntakeItem → RequisitionItem
{
  intakeItemId: IntakeItem.id,
  productId: IntakeItem.productId,
  quantity: requestedQuantity,
  unitPrice: IntakeItem.suggestedPrice
}

// Tracking
IntakeItem.convertedQuantity += requisitionItem.quantity;
if (convertedQuantity >= quantity) {
  IntakeItem.status = 'processed';
} else if (convertedQuantity > 0) {
  IntakeItem.status = 'in-progress';
}
```

### Quote Request (RFX) Conversion

```javascript
// Intake → QuoteRequest
QuoteRequest = {
  intakeId: Intake.id,
  type: 'negotiation' | 'sourcing',
  items: [...IntakeItems],
  suppliers: [...Intake.supplierMappings]
}
```

### Converted Quantity Tracking

**Function:** `updateConvertedQuantityAndStatus()`

```javascript
// Aggregates all conversions from:
// - RequisitionItems created from intake item
// - QuoteRequestItems created from intake item

convertedQuantity = sum(requisitionItems) + sum(quoteRequestItems);

// Status determination:
if (convertedQuantity === 0) status = 'pending';
else if (convertedQuantity < quantity) status = 'in-progress';
else status = 'processed';
```

---

## Frontend Implementation (Spike)

### Page Structure

```
/sites/rfx/src/pages/
├── intake/
│   └── create.tsx          # Create/Edit/Clone/Amend intake
├── IntakesListing.tsx      # List all intakes
├── IntakesItemsListing.tsx # List intake items
├── IntakeView.tsx          # Main detail wrapper
├── IntakeOverview.tsx      # Overview tab
└── IntakeTransactions.tsx  # Linked transactions tab
```

### Routes

| Route | Component | Purpose |
|-------|-----------|---------|
| `/intakes` | IntakesListing | List all intakes with filtering |
| `/intakes/create` | IntakeRequestCreate | Create new intake |
| `/intakes/:id` | IntakeView | View intake details |
| `/intakes/:id/edit` | IntakeRequestCreate | Edit existing intake |
| `/intakes/:id/clone` | IntakeRequestCreate | Clone intake |
| `/intakes/:id/amend` | IntakeRequestCreate | Amend intake |
| `/intakes/chat` | IntakeChat | AI-powered intake creation |
| `/intake-items` | IntakesItemsListing | Manage intake items |

### Redux State Management

**API Endpoints** (`/redux/api/intakeEndpoints.ts`):

```typescript
// Queries
useGetIntakesQuery()
useGetIntakeByIdQuery(id)
useGetIntakeTransactionsQuery(intakeId)
useGetIntakeConversationsQuery(id)
useGetIntakesItemsQuery()

// Mutations
useCreateIntakeMutation()
useSaveIntakeMutation()
useAmendIntakeMutation()
useCancelIntakeRequestMutation()
useMarkIntakeAsProcessedMutation()
```

**Slices**:

1. **intakeItemsConversionSlice** - Tracks selected items for RFX conversion
2. **intakeChatSlice** - Manages AI chat state, enrichment items

### IntakeChat Module

**Location:** `/modules/IntakeChat/`

Features:
- AI-powered conversational intake creation ("Aiera" AI)
- Suggestion tiles for procurement scenarios
- Enrichment cart for product management
- Questionnaire support
- File attachment handling
- Streaming responses

**State:**
```typescript
{
  isTyping: boolean,
  content: Content[],  // Chat messages
  answers: Record<number, string>,  // Questionnaire answers
  enrichmentItems: EnrichmentItem[],  // Product cart
  cachedItems: CachedItem[],
  commodities: string[],
  suppliersData: Record[]
}
```

### Canvas Component

Universal form renderer used across all transaction types:
- Dynamic schema rendering
- Item tables with line items
- Section organization (Header Details, Notes, Item Details)
- Supplier suggestion tables
- Expand/Collapse functionality

### Access Control

```typescript
useIntakeAccess() = {
  hasViewAccess: boolean,    // intakeView permission
  hasCreateAccess: boolean,  // intakeCreate permission
  hasDashboardAccess: boolean
}
```

Guards:
- `IntakeViewGuard` - Controls listing access
- `IntakeCreateGuard` - Controls create/edit access

---

## API Reference

### Base Endpoint

```
/capp/v4/intakes/
```

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List intakes with filtering |
| POST | `/` | Create new intake |
| GET | `/:intakeId` | Get intake by ID |
| POST | `/:intakeId/edit` | Edit intake |
| POST | `/:intakeId/amend` | Amend intake |
| GET | `/:intakeId/transactions` | Get linked transactions |
| GET | `/:intakeId/conversations` | Get activity timeline |
| POST | `/:intakeId/conversation` | Add conversation entry |
| GET | `/transaction-items` | List intake items |
| GET | `/transaction-conversion` | Items eligible for conversion |
| GET | `/validate-grouping` | Validate item grouping |
| GET | `/item-listing-settings` | Column configuration |
| POST | `/chat` | AI chat interaction (streaming) |
| POST | `/parse-request` | Product detail extraction |
| POST | `/generate-question` | Generate clarification questions |
| POST | `/question-completion` | Process questionnaire responses |
| POST | `/canvas` | Canvas/drawing interaction |
| POST | `/:intakeId/cancel` | Cancel intake |
| POST | `/:intakeId/mark-processed` | Mark as processed |
| POST | `/:intakeId/reassign` | Reassign intake |
| POST | `/:intakeId/regenerate-document` | Regenerate PDF |
| POST | `/:intakeId/download` | Download intake document |

### Request/Response Examples

**Create Intake:**
```json
POST /capp/v4/intakes/

Request:
{
  "subject": "Office Supplies Request",
  "templateId": 123,
  "fieldResponses": { ... },
  "items": [
    {
      "productName": "Printer Paper",
      "quantity": 100,
      "unit": "reams",
      "suggestedPrice": 5.99
    }
  ],
  "workflowApprovals": [ ... ],
  "budgetItemId": 456
}

Response:
{
  "success": true,
  "data": {
    "id": 789,
    "code": "INTK-789",
    "status": "pending-approval",
    ...
  }
}
```

---

## Configuration & Templates

### Intake Template Schema

**Location:** `/config/templates/intake.js`

```javascript
{
  sections: [
    {
      name: 'Header Details',
      fields: [
        { name: 'currency', type: 'select' },
        { name: 'reference', type: 'text' },
        { name: 'exchangeRate', type: 'number' }
      ]
    },
    {
      name: 'Notes',
      fields: [
        { name: 'notes', type: 'textarea' }
      ]
    },
    {
      name: 'Item Details',
      type: 'table',
      fields: [
        { name: 'productName', type: 'text' },
        { name: 'quantity', type: 'number' },
        { name: 'unit', type: 'select' },
        { name: 'suggestedPrice', type: 'currency' },
        { name: 'attachments', type: 'file' }
      ]
    },
    {
      name: 'Supplier Selection',
      type: 'supplier-table'
    }
  ],
  conversionSettings: {
    prAutoRelease: true,
    rfxAutoRelease: false,
    fieldsFilterCriteria: { ... },
    agingSettings: { ... }
  }
}
```

### Listing Configuration

**Location:** `/config/listingConfigs/intake.js`

Filterable columns:
- Code, Subject, Status
- Created By, Created At
- Template, Approver(s), Purchaser(s)
- Reference, Budget Item
- Department, Cost Center

---

## Key Files Reference

### Backend (Jarvis)

```
src/
├── models/
│   ├── Intake.js                      # Main intake entity
│   ├── IntakeItem.js                  # Line items
│   └── IntakeChatLog.js               # Chat logging
├── capp/
│   ├── controllers/V4/
│   │   ├── intakeController.js        # Data access layer
│   │   ├── intakeItemController.js
│   │   └── intakeChatLogController.js
│   ├── services/V4/
│   │   ├── intakeService.js           # Core business logic (~46k LOC)
│   │   ├── intakeItemService.js
│   │   └── intakeChatLogService.js
│   ├── routers/V4/
│   │   └── intakeRouter.js            # API endpoints
│   └── routers/
│       └── intakeRouter.js            # Legacy router
├── config/
│   ├── templates/
│   │   └── intake.js                  # Form template schema
│   └── listingConfigs/
│       ├── intake.js                  # Intake listing columns
│       └── intakeItems.js             # Item listing columns
├── intakeChat/
│   └── index.js                       # Chat endpoint handler
└── integrations/
    └── TransactionFactory/
        └── IntakeTransaction.js       # External integration
```

### Frontend (Spike)

```
spike/sites/rfx/src/
├── pages/
│   ├── intake/create.tsx
│   ├── IntakesListing.tsx
│   ├── IntakesItemsListing.tsx
│   ├── IntakeView.tsx
│   ├── IntakeOverview.tsx
│   └── IntakeTransactions.tsx
├── modules/IntakeChat/
│   ├── index.tsx
│   └── reducer/
│       ├── slice.ts
│       └── actions.ts
├── components/
│   ├── intakeDetails/index.tsx
│   └── InteractiveConversationBody/
│       ├── IntakeQuestionnaire.tsx
│       └── EnrichmentCart.tsx
├── redux/
│   ├── api/intakeEndpoints.ts
│   └── slices/intakeItemsConversionSlice.ts
├── containers/canvas/components/
│   └── IntakeOverviewCard.tsx
├── hooks/
│   └── useSelectedIntakeItems.ts
└── routers.tsx
```

---

## Summary

The Intake system is a sophisticated procurement module that enables:

1. **Intelligent Creation** - Dynamic forms with AI-powered enrichment
2. **Workflow Management** - Multi-stage approvals with notifications
3. **Budget Control** - Real-time validation and consumption tracking
4. **Automated Sourcing** - Smart conversion to requisitions or RFX
5. **Collaboration** - Multi-stakeholder access with role-based permissions
6. **Full Traceability** - Complete audit trail from request to fulfillment

The system integrates deeply with:
- **Requisitions** - For direct purchase orders
- **Quote Requests (RFX)** - For competitive sourcing
- **Budgets** - For financial control
- **Products** - For catalog integration
- **Suppliers** - For vendor management
- **Workflows** - For approval orchestration
