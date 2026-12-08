# Company and Account Management — System Architecture

## 1. Responsibility
This module is the system of record for target business accounts. It stores company profile data and exposes query capabilities to sales, marketing, intent scoring, and analytics modules.

## 2. Component architecture
```mermaid
flowchart LR
  UI[React Companies / Details UI] -->|REST| ROUTE[Express Company Routes]
  ROUTE --> AUTH[Authentication + Role Middleware]
  AUTH --> CTRL[Company Controller]
  CTRL --> SVC[Company Service]
  SVC --> DB[(MongoDB Companies)]
  SVC -->|company IDs / profile data| OTHER[Contacts, Leads, Activities, Campaigns, Analytics]
```

## 3. Collection design
**Collection: `companies`**

| Field | Type | Notes |
|---|---|---|
| `name` | String | Required |
| `website` | String | Optional |
| `industry` | String | Used for filtering and campaign targeting |
| `location` | String or structured object | City/country; choose one consistent representation |
| `employeeCount` | Number | Approximate, non-negative |
| `annualRevenue` | Number | Estimated, non-negative; define currency convention |
| `companySize` | String | Small, Medium, Large |
| `status` | String | Prospect, Customer, Inactive |
| `intentScore` | Number | Backend-maintained, normalized 0–100 |
| `createdBy` / `owner` | ObjectId ref | Optional access/ownership policy |
| timestamps | Date | Creation and update dates |

References:
- `contacts.companyId`
- `leads.companyId`
- `activities.companyId` (nullable when only visitor identity is available)
- `campaignAccounts.companyId`

Do not duplicate complete company documents in related collections. Store references and populate only the fields required by a view.

## 4. Request and data flow
### Company creation
React submits a validated form. Express authenticates the caller, validates fields, and invokes the company service. The service creates the MongoDB document with a default intent score of zero and returns a safe representation.

### Company search
React sends search/filter/sort/page parameters. The service constructs a safe query from an allow-list, applies authorization constraints, executes count and paginated retrieval, and returns records with pagination metadata.

### Company detail
The detail page fetches the company by ID. Related contacts, leads, and activity timeline can be retrieved through dedicated endpoints or a composed details endpoint with explicit limits.

### Intent score integration
Module 5 recalculates the score after eligible activity events and updates `companies.intentScore`. The company module displays and sorts by that stored score; it must not independently recalculate it.

## 5. API boundary
- `GET /api/companies`
- `POST /api/companies`
- `GET /api/companies/:id`
- `PUT /api/companies/:id`
- `DELETE /api/companies/:id` (hard delete or archive semantics must be explicit)

List endpoint supports validated `search`, `industry`, `location`, `companySize`, `status`, `sortBy`, `sortOrder`, `page`, and `limit`.

## 6. Authorization
Use the authenticated user from Module 1. The project brief grants broad company visibility to Admin and Sales Manager, assigned-company visibility to Sales Representative, and campaign-related company selection to Marketing Manager. Enforce these rules server-side; the exact write permissions should be finalized as a shared access policy.

## 7. Query and index strategy
- Use server-side pagination.
- Allow-list sort fields to prevent arbitrary query behavior.
- Add stable tie-break sorting.
- Index fields frequently used in filters and sorting.
- Choose either normalized prefix search or MongoDB text search and align indexes and query semantics with it.
- Review compound indexes against actual combined filter patterns.

## 8. Consistency and lifecycle considerations
- The company is the parent account for contacts and many sales/marketing records.
- Archiving is safer than hard deletion when dependent records need to remain auditable.
- If hard deletion is supported, define referential cleanup or restriction behavior for contacts, leads, activities, and campaign associations.
- `intentScore` is owned by the intent scoring service and should be updated through a controlled internal service path.

## 9. Quality attributes
- **Performance:** indexed filters and server-side pagination.
- **Integrity:** validated company fields and stable references.
- **Usability:** combined filters, sorting, and immediate list refresh.
- **Maintainability:** query and business logic isolated from route declarations.

## 10. Detailed UML diagrams

### 10.1 Company domain class diagram

```mermaid
classDiagram
 class Company {
  +ObjectId id
  +String name
  +String website
  +String industry
  +Location location
  +Number employeeCount
  +Number annualRevenue
  +CompanySize companySize
  +CompanyStatus status
  +Number intentScore
  +ObjectId createdBy
  +Date createdAt
  +Date updatedAt
 }
 class Contact {
  +ObjectId id
  +ObjectId companyId
  +String firstName
  +String lastName
  +String email
  +String phone
  +String designation
 }
 class Lead {
  +ObjectId id
  +ObjectId companyId
  +ObjectId contactId
  +ObjectId assignedTo
  +LeadStatus status
 }
 class Activity {
  +ObjectId id
  +ObjectId companyId
  +String visitorId
  +String eventType
  +Date timestamp
 }
 class CampaignAccount {
  +ObjectId campaignId
  +ObjectId companyId
  +Date associatedAt
 }
 class CompanyService {
  +create(payload,actor)
  +search(filters,actor)
  +getDetails(id,actor)
  +update(id,changes,actor)
  +updateIntentScore(id,score)
 }
 class CompanyRepository {
  +insert(data)
  +findPage(query,sort,page,limit)
  +findById(id)
  +updateById(id,changes)
 }
 CompanyService --> CompanyRepository
 CompanyRepository --> Company
 Company "1" <-- "0..*" Contact : companyId
 Company "1" <-- "0..*" Lead : companyId
 Company "0..1" <-- "0..*" Activity : companyId
 Company "1" <-- "0..*" CampaignAccount : companyId
```

### 10.2 Company creation sequence

```mermaid
sequenceDiagram
 autonumber
 actor User
 participant UI as React Company Form
 participant API as Express Company API
 participant Auth as Auth and Role Middleware
 participant Service as Company Service
 participant DB as MongoDB Companies
 User->>UI: Enter company details
 UI->>API: POST /api/companies
 API->>Auth: Authenticate and authorize
 Auth-->>API: Trusted actor context
 API->>Service: create(validated payload, actor)
 Service->>Service: Validate fields and access policy
 Service->>DB: Insert company with intentScore zero
 DB-->>Service: Persisted company
 Service-->>API: Safe company DTO
 API-->>UI: Created response
 UI-->>User: Display company details
```

### 10.3 Company lifecycle

```mermaid
stateDiagram-v2
 [*] --> Prospect: Company created
 Prospect --> Customer: Relationship confirmed
 Prospect --> Inactive: Account deactivated
 Customer --> Inactive: Account deactivated
 Inactive --> Prospect: Reactivated as prospect
 Inactive --> Customer: Reactivated as customer
 note right of Inactive
  Archival is preferred when related records
  must remain available for audit and history.
 end note
```

### 10.4 UML constraints

- Company is the parent account for contacts and leads; related records store references rather than embedded company copies.
- The intent scoring module owns updates to intentScore.
- List and detail operations enforce the same server-side visibility policy.
- Deletion or archival must respect dependent contacts, leads, activities, and campaign associations.
