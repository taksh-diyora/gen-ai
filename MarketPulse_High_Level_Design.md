# MarketPulse — High-Level Design (HLD)

> **Build. Analyze. Prioritize. Convert.**  
> A MERN-based B2B account intelligence, sales operations, and campaign management platform.

**Document type:** High-Level Design (HLD)  
**Version:** 1.0  
**Prepared:** 7 December 2026  
**Target implementation:** Educational / portfolio-grade MERN application  
**Architecture style:** Modular monolith + event-driven workflows inside the application

---

## 1. Executive summary

MarketPulse helps a business identify which *companies* are most likely to buy its products. It brings company records, contacts, website engagement, sales leads, marketing campaigns, tasks, notifications, and business analytics into one application.

A fictional jewellery-ERP vendor is the running example:

1. The team adds jewellery manufacturers, wholesalers, and retailers as target companies.
2. A visitor explores the vendor's demonstration website and views product/pricing pages, downloads a brochure, or submits an enquiry.
3. The tracking layer records those events. A known visitor can be associated with a contact and a company; an unknown visitor remains anonymous until a legitimate association is made.
4. The backend calculates an account-level intent score and explains which activities contributed to it.
5. Sales representatives prioritize high-intent companies, manage leads, and schedule follow-ups.
6. Marketing managers select suitable companies for campaigns and monitor outcomes.
7. Managers review the resulting pipeline and performance through dashboards.

**The central idea:** turn scattered engagement signals into explainable, actionable account-level sales priorities.

### 1.1 What MarketPulse is — and is not

| MarketPulse is | MarketPulse is not (in this project) |
|---|---|
| A B2B account intelligence and sales workflow tool | A consumer social-media advertising network |
| A first-party website engagement tracker | A system that secretly identifies every anonymous website visitor |
| A rule-based account intent scorer | A proven prediction that a company will definitely purchase |
| A campaign audience selector and performance tracker | A full email-delivery or ad-buying platform |
| A lightweight educational implementation inspired by account-based marketing (ABM) | A replica of Demandbase or another commercial platform |

Demandbase describes account intent and engagement as signals that help Sales and Marketing prioritize accounts. Its commercial product can use broader sources, including business data, B2B content research, and website engagement. MarketPulse's initial scope is deliberately narrower: it scores activity recorded on its own demonstration website. [R1][R2]

---

## 2. Goals, scope, and assumptions

### 2.1 Primary goals

- Provide a centralized, searchable database of target companies and their contacts.
- Support role-aware sales and marketing workflows.
- Capture first-party website events in a consistent event format.
- Resolve events to a company only when the application has a defensible association.
- Produce an explainable buying-intent score on the company account.
- Support lead progression, tasks, campaign targeting, and notifications.
- Produce dashboards from stored application data rather than hardcoded values.
- Keep the codebase understandable and deployable by a student team.

### 2.2 In scope for the initial release

- MERN stack: React, Node.js, Express, MongoDB, and Mongoose.
- One deployable backend application organized into business modules.
- Four roles: Admin, Sales Manager, Sales Representative, and Marketing Manager.
- Company, contact, lead, activity, campaign, task, and notification management.
- A separate demonstration ERP website with a small tracking script/client.
- Rule-based account intent scoring.
- REST APIs, protected routes, Socket.IO notifications, and analytics aggregation.
- Basic deployment, logging, testing, and operational health checks.

### 2.3 Out of scope for the initial release

- Third-party intent-data providers and cross-site browsing profiles.
- IP-to-company enrichment, fingerprinting, or covert visitor identification.
- Real email delivery, paid-ad integrations, and ad bidding.
- Machine-learning purchase prediction.
- Microservices, Kubernetes, Kafka, or a data warehouse.
- Autonomous AI outreach or automatic sales decisions.

### 2.4 Assumptions and design choices

1. The demonstration website and MarketPulse dashboard are separate frontend applications, even if they share a repository.
2. The initial deployment serves one business workspace. The data model includes an `organizationId` boundary so the design can evolve into a multi-tenant SaaS product without redesigning every query.
3. Company identity is supplied through a demo form, a known contact, or a controlled test mapping. Unknown visitors are not automatically assigned to a company.
4. Website events are first-party events from the demo website only.
5. An intent score is a prioritization signal, not a guaranteed conversion probability.
6. Campaign audience selection and campaign performance can be simulated. Sending messages or serving advertisements is not required.
7. AI functions are optional extensions and are not required for the core workflow.

---

## 3. Architecture at a glance

### 3.1 System context

```mermaid
flowchart LR
    subgraph People[People]
        A[Admin]
        SM[Sales Manager]
        SR[Sales Representative]
        MM[Marketing Manager]
        V[Website Visitor]
    end

    subgraph MP[MarketPulse Platform]
        UI[MarketPulse React Dashboard]
        API[Node.js / Express API]
        RT[Socket.IO Notifications]
        DB[(MongoDB)]
        SCORE[Intent Scoring Engine]
        ANALYTICS[Analytics Services]
    end

    DEMO[Demo ERP Website + Tracking Client]
    LLM[Optional LLM Provider]

    A --> UI
    SM --> UI
    SR --> UI
    MM --> UI
    UI <--> API
    API <--> DB
    API <--> RT
    API --> SCORE
    SCORE --> DB
    API --> ANALYTICS
    ANALYTICS --> DB
    V --> DEMO
    DEMO -->|First-party activity events| API
    API -. Optional, curated context .-> LLM
    LLM -. Summary / suggestions .-> API
```

### 3.2 Main architectural layers

| Layer | Responsibility | Technology |
|---|---|---|
| Presentation | Dashboard, forms, tables, charts, visitor-facing demo pages | React, React Router, Tailwind/Bootstrap, Recharts |
| API / transport | REST endpoints, request validation, authentication, Socket.IO connection | Node.js, Express, Socket.IO |
| Application / domain | Use cases and business rules | Node.js service modules |
| Persistence | Documents, references, indexes, aggregation queries | MongoDB, Mongoose |
| External integration | Optional LLM; later email or enrichment integrations | Provider adapters behind interfaces |

### 3.3 Recommended architecture style: modular monolith

Use **one backend deployment** with well-separated modules. Each module owns its routes, controllers, services, schemas, and validation. Modules call one another through service interfaces rather than importing each other's controller internals.

This is a better starting point than microservices because the application has a moderate workload, a small team, and several related business workflows. It avoids distributed deployment, service discovery, network failure handling, and cross-service consistency work before those problems exist.

```mermaid
flowchart TB
    HTTP[Express HTTP Layer]
    MW[Global Middleware\nCORS · Helmet · Rate Limit · Request ID]
    AUTH[Authentication & Authorization]

    HTTP --> MW --> AUTH

    subgraph Modules[Application Modules — one Node.js process]
        USERS[Users]
        COMP[Companies / Accounts]
        CONTACTS[Contacts]
        LEADS[Leads]
        TRACK[Activity Ingestion]
        SCORE[Intent Scoring]
        CAMPAIGNS[Campaigns]
        TASKS[Tasks]
        NOTIFY[Notifications]
        ANALYTICS[Analytics]
    end

    AUTH --> USERS
    AUTH --> COMP
    AUTH --> CONTACTS
    AUTH --> LEADS
    AUTH --> TRACK
    AUTH --> CAMPAIGNS
    AUTH --> TASKS
    AUTH --> NOTIFY
    AUTH --> ANALYTICS

    TRACK --> SCORE
    LEADS --> NOTIFY
    SCORE --> NOTIFY
    TASKS --> NOTIFY
    CAMPAIGNS --> ANALYTICS
    COMP --> ANALYTICS
    LEADS --> ANALYTICS

    DB[(MongoDB)]
    Modules --> DB
    NOTIFY --> SOCKET[Socket.IO Gateway]
```

---

## 4. Core business workflows

### 4.1 End-to-end account intelligence workflow

```mermaid
flowchart TD
    A[Add target company] --> B[Add contacts / import demo data]
    B --> C[Visitor interacts with demo ERP website]
    C --> D[Tracking client sends event]
    D --> E{Event valid and new?}
    E -- No --> X[Reject or ignore duplicate]
    E -- Yes --> F[Store activity]
    F --> G{Company association available?}
    G -- No --> H[Keep event anonymous / unresolved]
    G -- Yes --> I[Associate activity with company]
    I --> J[Recalculate or update intent score]
    J --> K{Score crosses high-intent threshold?}
    K -- Yes --> L[Persist notification]
    L --> M[Emit real-time notification]
    K -- No --> N[Update company timeline]
    M --> O[Sales team reviews account]
    N --> O
    O --> P[Create or update lead]
    P --> Q[Assign owner and follow-up task]
    Q --> R[Track lead stage and outcome]
    R --> S[Dashboard and campaign analytics]
```

### 4.2 Visitor event capture

The demo website loads a small tracking client. It sends an event when a visitor views a tracked page or completes an interaction such as a brochure download or enquiry form.

**Event payload example**

```json
{
  "eventId": "client-generated-uuid",
  "siteId": "demo-erp-site",
  "visitorId": "pseudonymous-browser-id",
  "sessionId": "session-uuid",
  "eventType": "pricing_page_view",
  "pagePath": "/pricing",
  "occurredAt": "2026-12-07T10:00:00.000Z",
  "metadata": {
    "campaignCode": "winter-demo"
  }
}
```

**Important field rules**

- `eventId`: generated once by the client and reused on retry. This makes ingestion idempotent.
- `visitorId`: random, pseudonymous identifier; do not put a name, email, or phone number in it.
- `sessionId`: groups events from one browsing session.
- `occurredAt`: client-reported time for context. The server also records `receivedAt` and applies reasonable clock-skew validation.
- `eventType`: allowlisted enum; never accept arbitrary executable instructions or arbitrary score values from the browser.
- `metadata`: allowlisted, size-limited fields only. Never accept passwords, payment data, or sensitive form values as tracking metadata.
- `companyId` and `contactId`: never trust these IDs merely because the browser sends them. Validate the association against a server-issued demo mapping or an authenticated business action.

### 4.3 Company association / identity resolution

The MVP must not claim to know which company an anonymous visitor works for. Use one of these controlled approaches:

1. **Demo selector:** a visitor chooses a sample company on the demonstration website. Mark the record as `demo_assisted` so it is clear that this is simulated attribution.
2. **Enquiry form:** the visitor submits business details. The backend creates or links a contact and associates the event with that company after validation.
3. **Known contact flow:** an authenticated or verified contact uses a known link/session. Association is based on a server-side record, not an arbitrary browser-supplied company ID.
4. **Unresolved visitor:** retain only the permitted pseudonymous event data and leave `companyId` unset until a defensible association exists.

Do not use IP address alone to infer an employer. Shared networks, VPNs, mobile networks, remote work, and household networks make this unreliable. Commercial account-identification systems may use specialized data and probabilistic models; that is outside this educational scope.

### 4.4 Event processing sequence

```mermaid
sequenceDiagram
    autonumber
    actor Visitor
    participant Site as Demo Website / Tracker
    participant API as Express Tracking API
    participant DB as MongoDB
    participant Score as Intent Scoring Service
    participant Notify as Notification Service
    participant Socket as Socket.IO
    participant Sales as MarketPulse Dashboard

    Visitor->>Site: View pricing page
    Site->>API: POST /api/v1/tracking/events
    API->>API: Validate site, origin, schema, rate limit
    API->>DB: Insert activity using unique (organizationId, eventId)
    alt New activity
        DB-->>API: Insert successful
        API->>Score: Process accepted event
        Score->>DB: Update/recompute company score
        alt High-intent threshold crossed
            Score->>Notify: Create notification record
            Notify->>DB: Persist notification
            Notify->>Socket: Emit notification:new to authorized user room
            Socket-->>Sales: Real-time notification
        end
        API-->>Site: 202 Accepted
    else Duplicate eventId
        DB-->>API: Duplicate-key result
        API-->>Site: 200/202 idempotent acknowledgement
    end
    Sales->>API: GET company activity timeline
    API->>DB: Read activities and score explanation
    DB-->>API: Timeline + score details
    API-->>Sales: JSON response
```

**Processing principle:** persist the event before acknowledging success. A repeated request with the same `eventId` must not add points again. MongoDB unique indexes can enforce uniqueness at the database level. If the event already exists, inspect its `processingStatus`: acknowledge a completed event, but safely resume a `pending` or `failed` event. For a simple and retry-safe MVP, recompute the company score from its accepted activity records and replace the score snapshot instead of blindly applying `$inc` on every retry. [R3]

### 4.5 Lead lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Contacted: First outreach
    Contacted --> Qualified: Need and fit confirmed
    Qualified --> Proposal: Proposal shared
    Proposal --> Negotiation: Commercial discussion
    Negotiation --> Converted: Deal won
    New --> Lost: Disqualified
    Contacted --> Lost: No fit / no response
    Qualified --> Lost: Opportunity closed
    Proposal --> Lost: Proposal rejected
    Negotiation --> Lost: Deal lost
    Converted --> [*]
    Lost --> [*]
```

Only the backend should validate allowed state transitions. The frontend can hide invalid actions, but it is not the security or workflow enforcement boundary.

### 4.6 Campaign workflow

```mermaid
flowchart LR
    A[Marketing Manager defines audience rules] --> B[Query companies by industry, location, size, intent]
    B --> C[Preview matching accounts]
    C --> D[Save campaign]
    D --> E[Create CampaignAccount membership records]
    E --> F[Campaign becomes Active]
    F --> G[Track simulated engagement / enquiries]
    G --> H[Attribute resulting leads]
    H --> I[Calculate campaign metrics]
```

Campaign audience membership should be stored as a snapshot. This preserves which accounts were selected when a campaign was launched, even if their company attributes change later.

---

## 5. Functional module design

| Module | Owns | Key responsibilities |
|---|---|---|
| Auth & Users | User, refresh session | Login, logout, password changes, roles, account lifecycle |
| Organizations | Organization/workspace | Workspace identity and tenant boundary |
| Companies | Company account | Company CRUD, search, filtering, ownership, account timeline entry point |
| Contacts | Contact | Contact CRUD and company relationship |
| Leads | Lead/opportunity | Lead lifecycle, assignment, notes, conversion tracking |
| Tracking | Activity | Validate and store events from the demo site |
| Intent Scoring | Score configuration / score snapshot | Calculate score, classification, breakdown, recalculation |
| Campaigns | Campaign, CampaignAccount | Audience rules, account membership, campaign status and results |
| Tasks | Task | Follow-up work, due dates, assignment, completion |
| Notifications | Notification | Durable user alerts and real-time delivery |
| Analytics | Read models / aggregation results | Dashboard metrics and chart datasets |
| AI Extensions (optional) | AI provider adapter | Summaries, natural-language filtering, sales suggestions |

**Boundary rule:** controllers should be thin. Put business rules in services and data access in repositories or model-focused functions. Do not put scoring logic, authorization checks, or complex database aggregation directly in React components.

---

## 6. Roles and authorization model

### 6.1 Role-to-capability matrix

The matrix is a starting point. Every API operation must also enforce ownership and organization scope.

| Capability | Admin | Sales Manager | Sales Representative | Marketing Manager |
|---|:---:|:---:|:---:|:---:|
| Manage users and roles | Yes | No | No | No |
| View all companies | Yes | Yes | Assigned / permitted | Yes |
| Create and edit companies | Yes | Yes | Limited / assigned | Optional read-only |
| View all contacts | Yes | Yes | Assigned / permitted | Campaign audience only |
| Manage all leads | Yes | Yes | No | No |
| Manage assigned leads | Yes | Yes | Yes | No |
| Assign leads / reps | Yes | Yes | No | No |
| Create and manage campaigns | Yes | No | No | Yes |
| View organization-wide analytics | Yes | Sales scope | Personal / assigned scope | Marketing scope |
| Create and complete tasks | Yes | Yes | Yes | Yes, if needed |
| View own notifications | Yes | Yes | Yes | Yes |

### 6.2 Authorization layers

1. **Authentication:** identify the user from a valid session/token.
2. **Role check:** verify the role may perform the requested action.
3. **Tenant/workspace check:** constrain all reads and writes to the user's `organizationId`.
4. **Object-level check:** verify access to the specific company, lead, task, contact, or campaign.
5. **Field-level check:** prevent editing fields that a role is not allowed to change.

For example, a Sales Representative must not be able to read another representative's lead merely by changing `/leads/:id`. This is an object-level authorization requirement, not just a frontend routing rule. OWASP highlights broken object-level authorization and broken function-level authorization as major API risks. [R4][R5]

### 6.3 Authorization pattern

```mermaid
flowchart TD
    R[Incoming API request] --> T{Valid access token?}
    T -- No --> U[401 Unauthorized]
    T -- Yes --> O{Organization matches?}
    O -- No --> F[404 or 403 according to disclosure policy]
    O -- Yes --> P{Role permits action?}
    P -- No --> D[403 Forbidden]
    P -- Yes --> Q{User may access this specific record?}
    Q -- No --> F
    Q -- Yes --> S[Execute service operation]
```

**Deny by default:** an unrecognized role, missing scope, or unmatched policy must result in denial, not implicit permission. [R5]

---

## 7. Data architecture and MongoDB model

### 7.1 Collections

| Collection | Purpose | Important fields (illustrative) |
|---|---|---|
| `organizations` | Workspace / tenant | `name`, `slug`, `settings`, `createdAt` |
| `users` | Internal application users | `organizationId`, `name`, `email`, `passwordHash`, `role`, `isActive` |
| `companies` | Target business accounts | `organizationId`, `name`, `website`, `industry`, `location`, `employeeCount`, `annualRevenue`, `status`, `ownerId`, `intentScore`, `intentBand`, `scoreUpdatedAt` |
| `contacts` | People at a company | `organizationId`, `companyId`, `firstName`, `lastName`, `email`, `phone`, `designation` |
| `leads` | Sales opportunity records | `organizationId`, `companyId`, `contactId`, `title`, `status`, `ownerId`, `value`, `notes`, `convertedAt`, `lostReason` |
| `activities` | Immutable-ish website and engagement events | `organizationId`, `eventId`, `siteId`, `visitorId`, `sessionId`, `companyId?`, `contactId?`, `eventType`, `pagePath`, `occurredAt`, `receivedAt`, `processingStatus`, `scoreContribution`, `scoreRuleVersion` |
| `campaigns` | Marketing campaign definition | `organizationId`, `name`, `description`, `targetRules`, `status`, `startDate`, `endDate`, `createdBy` |
| `campaignAccounts` | Many-to-many campaign/account membership | `organizationId`, `campaignId`, `companyId`, `addedAt`, `membershipStatus`, `snapshot` |
| `tasks` | Follow-up work | `organizationId`, `title`, `dueAt`, `status`, `assignedTo`, `companyId?`, `leadId?`, `createdBy` |
| `notifications` | Durable notifications | `organizationId`, `recipientId`, `type`, `title`, `message`, `entityType`, `entityId`, `readAt`, `createdAt` |
| `refreshSessions` (recommended) | Refresh-token/session revocation | `organizationId`, `userId`, `tokenHash`, `expiresAt`, `revokedAt`, `createdAt` |
| `auditLogs` (recommended) | Security-sensitive business changes | `organizationId`, `actorId`, `action`, `entityType`, `entityId`, `occurredAt`, `changeSummary` |

### 7.2 Entity relationship diagram

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : contains
    ORGANIZATION ||--o{ COMPANY : owns
    ORGANIZATION ||--o{ CAMPAIGN : owns
    ORGANIZATION ||--o{ TASK : owns
    ORGANIZATION ||--o{ NOTIFICATION : owns

    COMPANY ||--o{ CONTACT : has
    COMPANY ||--o{ LEAD : generates
    CONTACT o|--o{ LEAD : associated_with
    COMPANY o|--o{ ACTIVITY : receives
    CONTACT o|--o{ ACTIVITY : performs

    USER ||--o{ LEAD : owns
    USER ||--o{ TASK : assigned_to
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ CAMPAIGN : creates

    CAMPAIGN ||--o{ CAMPAIGN_ACCOUNT : targets
    COMPANY ||--o{ CAMPAIGN_ACCOUNT : included_in

    COMPANY o|--o{ TASK : related_to
    LEAD o|--o{ TASK : follow_up_for

    ORGANIZATION {
      ObjectId _id PK
      string name
      string slug
    }
    USER {
      ObjectId _id PK
      ObjectId organizationId FK
      string email
      string role
    }
    COMPANY {
      ObjectId _id PK
      ObjectId organizationId FK
      string name
      number intentScore
      string intentBand
    }
    CONTACT {
      ObjectId _id PK
      ObjectId companyId FK
      string email
      string designation
    }
    LEAD {
      ObjectId _id PK
      ObjectId companyId FK
      ObjectId contactId FK
      ObjectId ownerId FK
      string status
    }
    ACTIVITY {
      ObjectId _id PK
      ObjectId companyId FK
      string eventId
      string eventType
      date occurredAt
    }
    CAMPAIGN {
      ObjectId _id PK
      string name
      string status
    }
    CAMPAIGN_ACCOUNT {
      ObjectId _id PK
      ObjectId campaignId FK
      ObjectId companyId FK
    }
    TASK {
      ObjectId _id PK
      ObjectId assignedTo FK
      ObjectId leadId FK
      date dueAt
    }
    NOTIFICATION {
      ObjectId _id PK
      ObjectId recipientId FK
      string type
      date readAt
    }
```

`o|` in the diagram represents an optional relationship. A visitor event can exist without a known company or contact.

### 7.3 Embed vs reference

Use **references** for entities that are independently searched, updated, assigned, or have their own lifecycle: companies, contacts, leads, activities, campaigns, tasks, users, and notifications.

Use **embedded subdocuments** for small values that are always read or updated with their parent, such as a company's address object, campaign `targetRules`, a lead's small notes array (if bounded), or a company score breakdown snapshot. Do not embed an unbounded activity timeline inside a company document; activity volume can grow indefinitely.

MongoDB recommends choosing the model based on workload and relationship access patterns. Embedding can make related reads and single-document atomic updates efficient; references are useful for independently changing entities and complex relationships. [R6][R7]

### 7.4 Index strategy

Create indexes for real query patterns rather than indexing every field. Candidate indexes:

| Collection | Candidate index | Why |
|---|---|---|
| `users` | `{ organizationId: 1, email: 1 }` unique | Unique account email within workspace |
| `companies` | `{ organizationId: 1, name: 1 }` | Workspace-scoped company search |
| `companies` | `{ organizationId: 1, intentScore: -1 }` | Sort by intent |
| `companies` | `{ organizationId: 1, industry: 1, location.country: 1 }` | Audience filters |
| `contacts` | `{ organizationId: 1, companyId: 1 }` | Company contact list |
| `leads` | `{ organizationId: 1, ownerId: 1, status: 1, updatedAt: -1 }` | Representative work queue |
| `activities` | `{ organizationId: 1, eventId: 1 }` unique | Ingestion idempotency |
| `activities` | `{ organizationId: 1, companyId: 1, occurredAt: -1 }` | Company timeline |
| `activities` | `{ organizationId: 1, eventType: 1, occurredAt: -1 }` | Event analytics |
| `campaignAccounts` | `{ organizationId: 1, campaignId: 1, companyId: 1 }` unique | Avoid duplicate campaign membership |
| `tasks` | `{ organizationId: 1, assignedTo: 1, status: 1, dueAt: 1 }` | Pending and overdue tasks |
| `notifications` | `{ organizationId: 1, recipientId: 1, createdAt: -1 }` | User inbox |

Index field order matters for compound indexes; design them around equality filters, sorting, and range conditions, and validate with `explain()` against realistic data. Unique indexes are the final guard against duplicate event processing and duplicate membership. [R3][R8]

### 7.5 Data ownership and deletion

- Every tenant-owned document carries `organizationId`.
- All repository queries include `organizationId`, even when a document ID is known.
- Prefer archive/soft-delete for companies, contacts, campaigns, and users where business history must remain understandable.
- Define what happens to linked activities, tasks, and leads when a company is archived.
- Add a documented retention policy for visitor events and audit logs. A TTL index can support automatic expiration where the policy calls for it; TTL indexes are single-field indexes and should not replace an explicit retention policy. [R9]

---

## 8. Intent scoring design

### 8.1 MVP scoring rules

The initial rules preserve the project specification:

| Event | Base points |
|---|---:|
| Homepage view | +5 |
| Product page view | +10 |
| Pricing page view | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeat website visit | +10 |

**MVP formula**

```text
rawScore = sum(scoreContribution for accepted, associated activities)
intentScore = min(rawScore, 100)
```

| Score | Classification |
|---:|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

For the documentation's example, one homepage view + one product page view + one pricing view + one brochure download + one enquiry = `5 + 10 + 20 + 15 + 30 = 80`, classified as **High Intent**.

### 8.2 Rules that make the score reliable

- Score only server-accepted events that are associated with a company.
- Never accept a score or score contribution directly from the browser.
- Process each `eventId` once. Enforce this with a unique index and idempotent service logic.
- A repeated visit is a distinct visit/session, not a duplicate network retry of the same event. Notify on a transition into High Intent rather than emitting a new alert for every later event while the account remains High Intent.
- Store `scoreContribution` and `scoreRuleVersion` on the activity so the company score can be explained and audited.
- Cap the score at 100, as required by the initial specification.
- Make scoring rules configurable in backend code or a database configuration document, not scattered across UI components.
- Provide a backend recalculation operation to repair cached company scores from activity records.

### 8.3 Score update flow

```mermaid
flowchart TD
    A[New event] --> B[Validate event type and payload]
    B --> C[Check unique eventId]
    C --> D{Already processed?}
    D -- Yes --> E{Existing status?}
    E -- processed --> F[Return idempotent acknowledgement]
    E -- pending / failed --> G[Resume safely]
    D -- No --> H[Persist activity as pending]
    H --> I{Company association valid?}
    G --> I
    I -- No --> J[Keep unresolved; do not score]
    I -- Yes --> K[Look up server-side score rule]
    K --> L[Recompute account score from accepted activities]
    L --> M[Clamp score to 0..100]
    M --> N[Assign Low / Medium / High band]
    N --> O[Mark activity processed + save contribution]
    O --> P{Crossed high-intent threshold?}
    P -- Yes --> Q[Persist notification]
    P -- No --> R[Finish]
    Q --> R
    J --> R
```

### 8.4 Why store both events and a score snapshot?

- `activities` are the explainable source records.
- `companies.intentScore` is a denormalized read snapshot that makes company-list sorting fast.
- The score snapshot can be rebuilt from activities if a bug or rule change requires recalculation.

For the student MVP, event insertion and score update can run synchronously in the backend service. Track a `processingStatus` such as `pending`, `processed`, or `failed`; a retry/reconciliation routine can safely resume pending records after an interrupted request. Where the deployment supports transactions, insert the activity and update the company score in one MongoDB transaction, then emit any Socket.IO event only after commit. Otherwise, keep the activity durable first and make score recalculation safely repeatable. MongoDB supports atomic single-document writes and multi-document ACID transactions for cases that need them. [R10]

### 8.5 Advanced scoring — later, not required initially

A later version may use recency decay, frequency caps, activity diversity, multiple contacts, company fit, and historical buying patterns. Keep the score breakdown visible; do not turn an unexplained AI number into the only reason a salesperson prioritizes an account.

A practical later model could look like:

```text
advancedScore = min(100,
    weightedEngagement
  * recencyMultiplier
  * frequencyQualityFactor
  * accountFitFactor
)
```

This is an extension concept, not a statistically validated purchase-probability model. It should be calibrated against actual conversion outcomes before being described as predictive.

---

## 9. API design

### 9.1 API conventions

- Base path: `/api/v1`.
- Use resource-oriented REST endpoints and standard HTTP methods.
- Validate request bodies, path parameters, query parameters, and content types.
- Use server-side pagination, filtering, and sorting for company, contact, lead, activity, and task lists.
- Use a consistent error response shape and correct HTTP status codes.
- Never put passwords, access tokens, or API secrets in query strings.
- Protect every private endpoint with authentication and authorization.

### 9.2 Endpoint map

| Area | Method | Endpoint | Purpose |
|---|---|---|---|
| Auth | POST | `/auth/register` | Create an invited/approved user |
| Auth | POST | `/auth/login` | Authenticate |
| Auth | POST | `/auth/refresh` | Rotate refresh session |
| Auth | POST | `/auth/logout` | Revoke session |
| Auth | GET | `/auth/me` | Current user and permissions |
| Users | GET | `/users` | Admin user listing |
| Users | PATCH | `/users/:id/role` | Change role (Admin only) |
| Companies | GET | `/companies` | Search/filter/sort/paginate |
| Companies | POST | `/companies` | Create company |
| Companies | GET | `/companies/:id` | Company profile and score snapshot |
| Companies | PATCH | `/companies/:id` | Update company |
| Companies | POST | `/companies/:id/archive` | Archive company |
| Contacts | GET/POST | `/companies/:id/contacts` | List/create company contacts |
| Contacts | PATCH/DELETE | `/contacts/:id` | Update/archive contact |
| Leads | GET/POST | `/leads` | List/create leads |
| Leads | PATCH | `/leads/:id` | Update details or status |
| Leads | POST | `/leads/:id/assign` | Assign lead owner |
| Activities | GET | `/companies/:id/activities` | Company timeline |
| Tracking | POST | `/tracking/events` | Public, rate-limited event ingestion |
| Intent | GET | `/companies/:id/intent` | Score and contribution breakdown |
| Intent | POST | `/companies/:id/intent/recalculate` | Admin/manager recalculation |
| Campaigns | GET/POST | `/campaigns` | List/create campaigns |
| Campaigns | GET/PATCH | `/campaigns/:id` | Read/update campaign |
| Campaigns | POST | `/campaigns/:id/preview-audience` | Preview matching companies |
| Campaigns | POST | `/campaigns/:id/activate` | Snapshot audience and activate |
| Tasks | GET/POST | `/tasks` | List/create tasks |
| Tasks | PATCH | `/tasks/:id` | Update/complete task |
| Notifications | GET | `/notifications` | User notification inbox |
| Notifications | PATCH | `/notifications/:id/read` | Mark notification read |
| Analytics | GET | `/analytics/overview` | KPI summary |
| Analytics | GET | `/analytics/leads` | Lead status/time series |
| Analytics | GET | `/analytics/campaigns` | Campaign metrics |
| Health | GET | `/health/live` | Process liveness |
| Health | GET | `/health/ready` | Dependency readiness |

### 9.3 Example list query

```http
GET /api/v1/companies?industry=Jewellery&location.country=India&minIntent=60&size[]=Medium&size[]=Large&sort=intentScore:desc&page=1&limit=20
```

The backend must construct a safe MongoDB filter from validated allowlisted fields. Never pass raw client-supplied MongoDB operators or an unrestricted query object into Mongoose.

### 9.4 Example response envelope

```json
{
  "data": [
    {
      "id": "company-id",
      "name": "ABC Jewellery",
      "industry": "Jewellery",
      "intentScore": 80,
      "intentBand": "High Intent"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

### 9.5 Error response convention

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      { "field": "industry", "issue": "Unsupported value." }
    ],
    "requestId": "req-uuid"
  }
}
```

Suggested status codes: `200` success, `201` created, `202` accepted for event ingestion, `400` invalid request, `401` unauthenticated, `403` forbidden, `404` not found, `409` conflict/duplicate business operation, `413` payload too large, `422` semantically invalid transition, `429` rate limited, and `500` unexpected server error.

---

## 10. Real-time notifications

### 10.1 Design

Socket.IO is a delivery channel, not the notification database. The backend first stores a notification record, then emits an event to an authorized user or organization room.

```mermaid
sequenceDiagram
    participant S as Business Service
    participant DB as MongoDB
    participant G as Socket.IO Gateway
    participant C as Connected User Browser

    S->>DB: Insert notification document
    DB-->>S: notificationId
    S->>G: Emit notification:new to user room
    G-->>C: notification:new payload
    C->>G: Optional acknowledgement
    Note over C,DB: On reconnect, client fetches GET /notifications
```

### 10.2 Room model

- `org:{organizationId}` — only for broadcasts intended for all authorized workspace members.
- `user:{userId}` — personal notifications.
- Join rooms only after authenticating the Socket.IO handshake and resolving the user's organization on the server.
- Never let the client freely choose which room to join.

Socket.IO middleware can authenticate connections, and rooms can broadcast to selected sockets. By default, Socket.IO delivery is at-most-once and the server does not persist missed messages; therefore the application must persist notifications and fetch missed records after reconnect. [R11][R12][R13]

### 10.3 Event names

| Event | Direction | Purpose |
|---|---|---|
| `notification:new` | Server → client | New notification available |
| `notification:read` | Client → server | Mark a notification as read through an authorized API/service |
| `task:due-soon` | Server → client | Reminder event |
| `lead:assigned` | Server → client | Lead assignment alert |
| `account:high-intent` | Server → client | A company crosses the high-intent threshold |

The REST API remains the source of truth for reading or changing notification state.

---

## 11. Frontend architecture

### 11.1 Two React applications

**A. MarketPulse dashboard**

- Login and profile.
- Dashboard and charts.
- Companies and company details.
- Contacts and leads.
- Campaigns and campaign details.
- Tasks and notifications.
- Admin user management.

**B. Demonstration ERP website**

- Home, Product, Pricing, About, and Contact pages.
- Brochure download interaction.
- Small tracking client that emits allowlisted activity events.
- Optional demo-company selector / enquiry form for controlled company association.

Keeping the demo site separate makes it clear that visitor-facing pages and the internal sales console have different audiences and security requirements.

### 11.2 Dashboard component structure

```mermaid
flowchart TD
    APP[App / Router] --> AUTH[Auth Provider]
    AUTH --> SHELL[Protected App Shell]
    SHELL --> NAV[Sidebar / Topbar]
    SHELL --> ROUTES[Feature Routes]
    ROUTES --> DASH[Dashboard]
    ROUTES --> COS[Companies]
    ROUTES --> LEADS[Leads]
    ROUTES --> CAM[Campaigns]
    ROUTES --> TASK[Tasks]
    ROUTES --> NOTI[Notifications]
    COS --> TABLE[Reusable Data Table]
    COS --> DETAIL[Company Detail]
    DETAIL --> TIMELINE[Activity Timeline]
    DETAIL --> SCORE[Intent Score Breakdown]
    DASH --> KPI[KPI Cards]
    DASH --> CHART[Chart Components]
```

### 11.3 Frontend engineering rules

- Use reusable layout, table, form, modal, badge, and chart components.
- Use one API client for base URL, credentials, error normalization, and request IDs.
- Keep server data in a query/cache layer or predictable feature state; do not duplicate the same server record across unrelated components.
- Keep UI state (open modal, selected tab) separate from server state (company, lead, campaign).
- Provide loading, empty, success, validation, and failure states.
- Debounce search inputs and use backend pagination for large lists.
- Enforce route guards for user experience, but repeat all authorization checks on the backend.
- Display an intent score with a visible breakdown and last-updated time.

---

## 12. Security, privacy, and trust

MarketPulse records business interactions and may also process personal data about contacts and website visitors. Treat tracking and CRM data as sensitive business information.

### 12.1 Security baseline

| Area | Design requirement |
|---|---|
| Password storage | Never store plaintext. Use a salted adaptive password hash. If the project requires bcrypt, configure a work factor of at least 10 and enforce its input-length limit; OWASP currently prefers Argon2id for new systems. [R14] |
| Authentication | Short-lived access token; rotate and revoke refresh sessions. Keep secrets in environment/secret management, not source control. |
| Browser token handling | Prefer `HttpOnly`, `Secure`, appropriately `SameSite` cookies for refresh/session credentials. Add CSRF protection to cookie-authenticated state-changing endpoints. Do not put tokens in URLs. [R15][R16] |
| API authorization | Check role, organization, object ownership, and field-level permissions on the server. Deny by default. [R4][R5] |
| Transport | HTTPS in deployed environments. |
| Input validation | Validate schema, string length, enums, ObjectIds, date ranges, page limits, and request size. |
| Injection | Never accept arbitrary MongoDB filters/operators from the client. Escape user-controlled text before rendering. |
| Rate limiting | Protect login, password reset, tracking ingestion, and expensive analytics endpoints. |
| Browser security | Configure Helmet/security headers, restrictive CORS allowlist, and a suitable Content Security Policy. |
| Secrets | Use `.env` locally and secret variables in hosting. Commit only `.env.example`. |
| Dependencies | Pin versions with a lockfile, review package changes, and run dependency vulnerability checks. [R17] |
| Audit | Record security-sensitive actions such as role changes, lead reassignment, export, and deletion. Do not log passwords, tokens, or raw sensitive form values. [R18] |

### 12.2 Tracking privacy principles

- Give visitors a clear notice describing what activity is collected and why.
- Collect only the fields needed for the demonstration and sales workflow.
- Use a pseudonymous visitor ID; avoid collecting device fingerprints.
- Do not collect sensitive form fields in analytics events.
- Separate analytics events from contact details; link them only when a valid association is established.
- Provide a defined retention period and deletion process.
- Restrict activity timelines to authorized users.
- Do not send personal data to an LLM unless there is a defined purpose, appropriate authorization, and a reviewed data-handling arrangement.

**India-specific implementation note:** the Digital Personal Data Protection Act, 2023 and the DPDP Rules, 2025 have staged commencement provisions. The 13 November 2025 commencement notification schedules different provisions for immediate, one-year, and eighteen-month commencement. As this document is dated 7 December 2026, do not assume every substantive provision has already commenced; verify the latest Gazette notifications and the project's actual obligations before any real-user deployment. The engineering baseline above is privacy-by-design guidance, not legal advice. [R19][R20]

### 12.3 Threats to explicitly test

- A user changes a company or lead ID in the URL to access another team's record.
- A Sales Representative attempts to call an Admin-only endpoint directly.
- A client submits an arbitrary `intentScore` or invalid event type.
- The same event is replayed repeatedly to inflate an account score.
- A Socket.IO client attempts to join another user's room.
- A malformed search filter causes an expensive or unsafe database query.
- A public tracking endpoint is flooded with fake events.
- An error response exposes secrets, stack traces, or database internals.

Use the OWASP API Security Top 10 and OWASP ASVS as security review checklists. [R4][R21]

---

## 13. Analytics and reporting design

### 13.1 Dashboard metrics

| Metric | Suggested calculation |
|---|---|
| Total Companies | Count of non-archived companies in user's permitted scope |
| Total Contacts | Count of contacts in scope |
| Total Leads | Count of leads in scope |
| High-Intent Accounts | Companies with `intentBand = High Intent` |
| Active Campaigns | Campaigns whose status is Active |
| Converted Leads | Leads with `status = Converted` |
| Conversion Rate | Converted leads / eligible leads × 100; document the denominator |
| Revenue Pipeline | Sum of estimated value for open, non-lost opportunities; document included stages |
| Leads by Status | Group leads by status |
| Companies by Industry | Group companies by industry |
| Monthly Lead Generation | Count leads by created month |
| Campaign Performance | Targeted accounts, enquiries, and converted leads per campaign |
| Rep Performance | Assigned leads, converted leads, and open pipeline by owner |

### 13.2 Data flow

```mermaid
flowchart LR
    UI[Dashboard] --> API[Analytics API]
    API --> AUTH[Scope and date-range validation]
    AUTH --> AGG[MongoDB Aggregation Pipelines]
    AGG --> C[(Companies)]
    AGG --> L[(Leads)]
    AGG --> CAM[(Campaigns / CampaignAccounts)]
    AGG --> T[(Tasks)]
    AGG --> A[(Activities)]
    AGG --> DTO[Metric DTOs]
    DTO --> UI
```

Use MongoDB aggregation pipelines for grouped counts, time-series buckets, and conversion summaries. Filter by `organizationId` and permitted ownership scope before grouping. Aggregation pipelines process documents through stages such as filtering, grouping, and projection. [R22]

### 13.3 Metric definitions matter

A dashboard can be visually polished but still misleading if definitions are inconsistent. Document:

- Whether archived companies count in totals.
- Whether converted leads remain in the denominator for conversion rate.
- Which lead stages count as open pipeline.
- Whether a campaign enquiry is counted by form submission, created lead, or both.
- Whether campaign performance uses the launch-time audience snapshot or the current company filters.
- Which timezone defines a day or month.

For a student project, return aggregated metrics from the backend and keep calculations out of the chart components.

---

## 14. Deployment architecture

### 14.1 Initial deployment topology

```mermaid
flowchart TB
    USER[Browser] --> CDN[Static Hosting / CDN]
    CDN --> DASH[MarketPulse React App]
    CDN --> DEMO[Demo ERP React App]
    DASH -->|HTTPS REST + WebSocket| API[Node / Express + Socket.IO]
    DEMO -->|HTTPS event POST| API
    API --> DB[(MongoDB Atlas)]
    API --> LOG[Application Logs / Monitoring]
    API -. Optional .-> LLM[External LLM API]
```

### 14.2 Environments

| Environment | Purpose | Data |
|---|---|---|
| Local | Development and debugging | Seeded synthetic data |
| Test / staging | Integration, role, and workflow validation | Synthetic or anonymized data |
| Production demo | Final project walkthrough | Synthetic demo companies and contacts |

### 14.3 Operational requirements

- Store MongoDB credentials and JWT secrets outside the repository.
- Restrict database network access to the application environment.
- Configure production CORS to exact dashboard/demo origins.
- Enable TLS for API, dashboard, demo site, and database connections.
- Add `/health/live` and `/health/ready` endpoints.
- Log structured events with a request ID; redact tokens and personal data.
- Back up the database and test a restore process before a real deployment.
- Configure allowed upload types and size limits if brochure or document uploads are added.
- Keep a production build separate from local development settings.

### 14.4 How the architecture can evolve

Do not start with microservices. Extract a worker or service only when workload or team boundaries justify it.
| Trigger | Possible evolution |
|---|---|
| Event volume makes request latency unstable | Add a durable job queue and a dedicated event-processing worker |
| Real-time notifications must scale across multiple API instances | Add a shared Socket.IO adapter / message broker |
| Dashboard aggregation becomes expensive | Add scheduled rollups or a reporting read model |
| External email/ad providers are added | Add provider adapters and background delivery jobs |
| AI workloads become slow or costly | Isolate AI calls behind a service/worker with timeouts and usage limits |
| Multiple customers are onboarded | Enforce organization-level isolation, tenant-aware indexes, and tenant administration |

---

## 15. Suggested backend and repository structure

```text
marketpulse/
├── apps/
│   ├── dashboard/                 # React internal dashboard
│   └── demo-website/               # React demo ERP website + tracker
├── backend/
│   └── src/
│       ├── config/                 # environment, database, CORS
│       ├── middleware/             # auth, RBAC, tenant scope, validation, errors
│       ├── modules/
│       │   ├── auth/
│       │   ├── users/
│       │   ├── organizations/
│       │   ├── companies/
│       │   ├── contacts/
│       │   ├── leads/
│       │   ├── tracking/
│       │   ├── intent/
│       │   ├── campaigns/
│       │   ├── tasks/
│       │   ├── notifications/
│       │   └── analytics/
│       ├── realtime/               # Socket.IO setup, auth, room handling
│       ├── jobs/                    # optional scheduled/background jobs
│       ├── utils/                   # shared helpers
│       ├── app.js
│       └── server.js
├── docs/
│   ├── HLD.md
│   ├── ERD.md
│   └── API.md
├── postman/
│   └── MarketPulse.postman_collection.json
├── .env.example
├── .gitignore
└── README.md
```

### 15.1 Typical request path

```mermaid
flowchart LR
    ROUTE[Route] --> MW[Auth / RBAC / Tenant Middleware]
    MW --> VALID[Request Validation]
    VALID --> CTRL[Controller]
    CTRL --> SERVICE[Domain Service]
    SERVICE --> REPO[Model / Repository]
    REPO --> DB[(MongoDB)]
    SERVICE --> EVENT[Domain Event / Notification]
    CTRL --> RESP[Response Mapper]
```

---

## 16. Non-functional requirements and quality targets

These are initial project targets, not production service-level guarantees.

| Quality attribute | Design target |
|---|---|
| Correctness | Backend owns validation, lead transitions, association rules, and scoring |
| Security | Authentication + RBAC + tenant scope + object-level authorization on every protected operation |
| Performance | Paginated list APIs; indexes for demonstrated query patterns; avoid unbounded document arrays |
| Responsiveness | Dashboard usable on desktop and tablet; mobile layouts remain functional |
| Reliability | Persist events and notifications; idempotent event ingestion; centralized error handling |
| Maintainability | Feature modules, thin controllers, service-layer business logic, documented API contracts |
| Observability | Request IDs, structured logs, health checks, error tracking, auditable high-impact actions |
| Testability | Unit tests for scoring and permission rules; integration tests for APIs; end-to-end tests for critical flows |
| Privacy | Data minimization, visitor notice, access restriction, retention policy, no covert identity resolution |

---

## 17. Testing strategy

### 17.1 Test layers

| Layer | What to test | Example |
|---|---|---|
| Unit | Pure business rules | Intent weights, 100-point cap, score band boundaries |
| Unit | Authorization policy | Rep cannot edit an unassigned lead |
| Integration | API + MongoDB | Create company, add contact, create lead |
| Integration | Event ingestion | Valid event persists; repeated `eventId` does not add points twice |
| Integration | Tenant isolation | Workspace A cannot read Workspace B's company |
| Integration | Socket authentication | Unauthenticated or unauthorized room join is rejected |
| End-to-end | User journeys | Login → company → activity → high intent → lead → task |
| End-to-end | Campaign | Filter audience → preview → activate → view results |
| Security | Negative cases | BOLA, role escalation, injection, rate-limit bypass attempts |
| UI | Error/loading states | Empty table, invalid form, API unavailable, expired session |

### 17.2 Critical acceptance scenarios

- [ ] A user cannot view the dashboard without authentication.
- [ ] A Sales Representative cannot access Admin user-management APIs.
- [ ] A representative cannot edit another representative's restricted lead.
- [ ] A company can have multiple contacts and leads.
- [ ] A pricing-page event is saved with a server-generated score contribution of 20.
- [ ] Re-sending the same event ID does not change the score twice.
- [ ] Unresolved visitor activity is not silently attached to a company.
- [ ] The example event combination produces a score of 80 and High Intent.
- [ ] A score cannot exceed 100.
- [ ] An authorized campaign audience preview returns only matching companies in the user's workspace.
- [ ] Campaign activation records a membership snapshot.
- [ ] A persisted notification appears after refresh/reconnect, even if its Socket.IO event was missed.
- [ ] Analytics values change when the underlying records change.
- [ ] API errors do not reveal stack traces, passwords, or secrets.

---

## 18. Implementation sequence

Build vertical slices so each milestone produces something testable.

| Phase | Deliverable | Exit condition |
|---|---|---|
| 0. Design | Wireframes, role matrix, ERD, API contracts, HLD | Team agrees on data ownership and core flows |
| 1. Foundation | React apps, Express app, MongoDB connection, config, error handling | Health endpoint and app shells work |
| 2. Identity | Users, login/logout, roles, protected APIs | Backend authorization tests pass |
| 3. CRM core | Companies, contacts, leads, assignment | CRUD and lead lifecycle work end-to-end |
| 4. Tracking | Demo site, tracking client, event endpoint, activity timeline | Events persist and duplicate IDs are ignored |
| 5. Intent | Scoring service, score breakdown, high-intent notification | 80-point example and threshold tests pass |
| 6. Campaigns | Audience filters, preview, campaign membership snapshot | Campaign account selection works |
| 7. Operations | Tasks, durable notifications, Socket.IO | Due tasks and live notification flow work |
| 8. Analytics | Dashboard metrics and charts from MongoDB aggregation | Metrics reconcile with seed records |
| 9. Hardening | Security tests, responsive UI, deployment, documentation | Demo walkthrough works from a clean deployment |

**Recommended build order:** finish authentication and the CRM core before visitor tracking. Finish event persistence and idempotency before adding scoring. Finish scoring before connecting notifications and analytics. This makes bugs easier to isolate.

---

## 19. Key architecture decisions (ADRs)

| Decision | Chosen approach | Reason |
|---|---|---|
| Backend topology | Modular monolith | Small team, shared domain, simplest deployment |
| API style | Versioned REST + Socket.IO for push | CRUD and reporting fit REST; notifications benefit from push |
| Database | MongoDB with references for core entities | Fits MERN and flexible event/document data; references preserve independent lifecycles |
| Account scoring | Explainable backend rules | Reproducible and testable; no false claim of ML prediction |
| Event ingestion | Durable insert + unique event key | Prevents duplicate scoring on client retries |
| Visitor identity | Explicit demo/contact association | Avoids unreliable or covert IP-based identity claims |
| Notification reliability | Persist first, emit second | Socket delivery is not a durable inbox |
| Dashboard analytics | Server-side aggregation | Keeps metric definitions consistent and prevents hardcoded charts |
| Multi-tenancy | `organizationId` on tenant-owned records | Establishes a clear isolation boundary for SaaS evolution |
| AI | Optional adapter, not a core dependency | Core platform remains useful without LLM availability or cost |

---

## 20. Risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| False company attribution | Wrong account receives a high-intent score | Keep unknown visitors unresolved; use explicit association and label demo attribution |
| Duplicate or fabricated events | Inflates intent and corrupts analytics | Unique event IDs, allowlisted event types, rate limits, server-side scoring |
| Score treated as purchase probability | Sales team may over-trust a heuristic | Label it as an intent score; show contribution breakdown and caveat |
| Role checks only in React | Direct API calls bypass the UI | Enforce authorization in backend middleware and services |
| Cross-tenant data leak | Critical SaaS isolation failure | `organizationId` scoping in every query and automated isolation tests |
| Lost live notifications | Socket disconnect can miss an event | Persist notifications and fetch unread/recent records on reconnect |
| Slow dashboard queries | Charts can become unresponsive | Indexes, bounded date ranges, aggregation pipelines, later rollups |
| Overengineering | Team spends time on infrastructure instead of features | Start with modular monolith; extract workers/services only when needed |
| Privacy overcollection | Unnecessary exposure and compliance risk | Notice, minimization, retention, access control, and no covert fingerprinting |

---

## 21. Final architecture summary

MarketPulse can be understood as four connected capabilities:

```mermaid
flowchart TB
    A[1. KNOW ACCOUNTS\nCompanies + Contacts] --> B[2. UNDERSTAND INTEREST\nWebsite Events + Intent Scoring]
    B --> C[3. TAKE ACTION\nLeads + Tasks + Campaigns]
    C --> D[4. MEASURE RESULTS\nNotifications + Analytics]
    D -. Feedback improves prioritization .-> A
```

- **Know accounts:** maintain the companies and people the business may sell to.
- **Understand interest:** capture first-party engagement and calculate an explainable account-level score.
- **Take action:** assign leads, schedule follow-ups, and target relevant companies in campaigns.
- **Measure results:** track pipeline, conversion, campaign performance, and team activity.

The project succeeds when it demonstrates this complete flow with real persisted data, correct role enforcement, reliable event processing, explainable scoring, and useful dashboards—not merely when it has many pages.

---

## 22. Research and reference material

The design uses the following primary documentation and standards. Links were reviewed for this HLD on **7 December 2026**; always check the source for later changes before implementation.

| Ref | Source | Design topic |
|---|---|---|
| R1 | [Demandbase — Understanding Demandbase Intent](https://support.demandbase.com/hc/en-us/articles/360056755791-Understanding-Demandbase-Intent) | Account intent, signal sources, and account prioritization |
| R2 | [Demandbase — What is an Engagement Point?](https://support.demandbase.com/hc/en-us/articles/360050620191-What-is-an-Engagement-Point) | Account-level engagement vs. individual lead scoring |
| R3 | [MongoDB — Unique Indexes](https://www.mongodb.com/docs/manual/core/index-unique/) | Enforcing event idempotency and unique memberships |
| R4 | [OWASP API Security Top 10](https://owasp.org/www-project-api-security/) | BOLA, broken authentication, and API authorization risks |
| R5 | [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | Deny-by-default and least privilege |
| R6 | [MongoDB — Data Modeling: Schema Design Process](https://www.mongodb.com/docs/manual/data-modeling/schema-design-process/) | Workload-first schema design and indexes |
| R7 | [MongoDB — Embedded Data](https://www.mongodb.com/docs/manual/data-modeling/embedding/) and [Document Relationships](https://www.mongodb.com/docs/manual/applications/data-models-relationships/) | Choosing embedded documents versus references |
| R8 | [MongoDB — Compound Indexes](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/) | Query-oriented index design |
| R9 | [MongoDB — TTL Indexes](https://www.mongodb.com/docs/manual/core/index-ttl/) | Automated expiration where appropriate |
| R10 | [MongoDB — Transactions](https://www.mongodb.com/docs/manual/core/transactions/) | Atomicity across multiple document operations |
| R11 | [Socket.IO — Middlewares](https://socket.io/docs/v4/middlewares/) | Authentication and authorization at connection time |
| R12 | [Socket.IO — Rooms](https://socket.io/docs/v4/rooms/) | User- and organization-scoped broadcasts |
| R13 | [Socket.IO — Delivery Guarantees](https://socket.io/docs/v4/delivery-guarantees/) | At-most-once delivery and application-level persistence |
| R14 | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Password hashing and bcrypt configuration |
| R15 | [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) | CSRF controls for cookie-authenticated requests |
| R16 | [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) | HTTPS, JWT, API validation, and safe REST design |
| R17 | [Node.js Security Best Practices](https://nodejs.org/en/learn/getting-started/security-best-practices) | Dependency and runtime security practices |
| R18 | [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | Secure application logging and sensitive-data redaction |
| R19 | [MeitY — Digital Personal Data Protection Rules, 2025 and related notifications](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa?pageTitle=Digital-Personal-Data-Protection-Rules-2025-2) | Official rules, corrigendum, and enforcement timeline |
| R20 | [Gazette of India — DPDP Act commencement notification, 13 November 2025](https://egazette.gov.in/WriteReadData/2025/267647.pdf) | Staged commencement dates for Act provisions |
| R21 | [OWASP Application Security Verification Standard](https://asvs.owasp.org/) | Security verification checklist (ASVS 5.0.0) |
| R22 | [MongoDB — Aggregation Pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/) | Server-side analytics and grouped metrics |

### Notes on using the references

- Demandbase materials are used to understand the ABM/account-intent concept, not to claim feature parity.
- MongoDB documentation informs data modeling, indexing, uniqueness, transactions, and aggregation decisions.
- OWASP and Node.js guidance inform the security baseline; this document is not a substitute for a security audit.
- The DPDP references are official India government sources. Legal applicability and commencement can depend on the specific provision, date, entity, and processing activity; obtain qualified advice before production use.

---

**End of document**