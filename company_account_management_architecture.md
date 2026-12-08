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
