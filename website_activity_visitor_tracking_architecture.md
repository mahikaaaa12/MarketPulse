# Website Activity and Visitor Tracking — System Architecture

## 1. Responsibility
This module captures meaningful interactions on the MarketPulse demonstration ERP website, persists them as activity records, and makes them available to company timelines and the intent scoring engine.

## 2. System context
```mermaid
flowchart LR
  V[Website Visitor] --> DEMO[ERP Demonstration Website]
  DEMO --> TRACK[Tracking Utility]
  TRACK -->|POST activity event| API[MarketPulse Express API]
  API --> AUTH[Validation / Ingestion Controls]
  AUTH --> SVC[Activity Service]
  SVC --> DB[(MongoDB Activities)]
  SVC --> SCORE[Intent Scoring Service]
  DB --> TIMELINE[Company Activity Timeline]
  TIMELINE --> APP[MarketPulse React Application]
```

## 3. Event lifecycle
1. Visitor enters a tracked page or performs a tracked action.
2. Tracking utility creates an event with `eventId`, event type, page, visitor/session identity, and optional simulated company association.
3. Backend validates and de-duplicates the event.
4. Activity service persists the event.
5. After successful persistence, the service signals Module 5 to process the event.
6. Company details retrieve activities ordered by timestamp.

## 4. Activity collection
**Collection: `activities`**

| Field | Type | Notes |
|---|---|---|
| `eventId` | String | Unique idempotency key |
| `companyId` | ObjectId ref | Optional |
| `visitorId` | String | Optional simulated visitor identifier |
| `eventType` | String | Required enum |
| `page` | String | Page or route identifier |
| `timestamp` | Date | Server-authoritative event time |
| `sessionId` | String | Session identifier |
| `metadata` | Object | Optional, validated and size-limited |
| timestamps | Date | Persistence timestamps |

The brief's required event types are homepage visit, product page visit, pricing page visit, brochure download, contact form submission, and repeated visit.

## 5. API design
- `POST /api/activities`: ingest event.
- `GET /api/activities`: authorized filtered activity query.
- `GET /api/companies/:id/activities`: company timeline.

The exact API list in the project brief includes `GET /api/activities` and `POST /api/activities`; the company timeline route is a recommended convenience endpoint.

## 6. Identity and association model
The educational project can use a simulated company identity or a demonstration form to associate a visitor with a company. `visitorId` and `sessionId` distinguish a visitor and a visit session in the demo.

Do not claim anonymous visitor-to-company resolution, IP-based enrichment, or commercial-grade identification. A visitor event may have no `companyId`; it can still be stored against its visitor/session identity.

## 7. Duplicate and retry handling
- Require a unique `eventId` or equivalent idempotency key.
- Create a unique index on `eventId`.
- A duplicate event should return a safe acknowledgement without creating a second activity or applying scoring again.
- The scoring handoff should occur only for a newly persisted event.
- If asynchronous processing is introduced, use a durable processing state/outbox pattern to avoid losing the scoring handoff; this is an implementation extension, not a stated mandatory technology.

## 8. Integration contracts
- **Company module:** validates and resolves optional `companyId`.
- **Intent scoring module:** receives a newly persisted eligible activity and applies the configured point rule once.
- **Lead module:** a successful contact enquiry may optionally create a lead.
- **Analytics module:** reads activity aggregates if campaign or account reporting requires them.

## 9. Security and privacy
- Validate event type and metadata; do not accept arbitrary unbounded objects.
- Avoid collecting passwords or unnecessary personal data.
- Treat client-provided timestamps as untrusted.
- Apply rate and payload-size limits to public event ingestion.
- Restrict activity timeline reads to authorized users and accessible companies.
- Keep the tracking API origin configurable for local and deployed environments.

## 10. Quality attributes
- **Reliability:** event acknowledgement and duplicate protection.
- **Low coupling:** activity persistence is separate from scoring implementation.
- **Privacy:** simulated association only; no IP enrichment.
- **Performance:** indexed company/time queries and bounded timeline pagination.

## 11. Detailed UML diagrams

### 11.1 Activity tracking class diagram

```mermaid
classDiagram
 class TrackingClient {
  +String visitorId
  +String sessionId
  +trackPageVisit(page)
  +trackAction(eventType,metadata)
  +sendEvent(event)
 }
 class ActivityEvent {
  +String eventId
  +String eventType
  +String page
  +String visitorId
  +String sessionId
  +ObjectId companyId
  +Object metadata
 }
 class Activity {
  +ObjectId id
  +String eventId
  +String eventType
  +String page
  +String visitorId
  +String sessionId
  +ObjectId companyId
  +Date timestamp
 }
 class ActivityController {
  +ingest(payload)
  +list(filters,actor)
  +companyTimeline(companyId,filters,actor)
 }
 class ActivityService {
  +validateEvent(payload)
  +persistOnce(event)
  +getTimeline(companyId,filters,actor)
 }
 class ActivityRepository {
  +findByEventId(eventId)
  +insert(event)
  +findByCompany(companyId,filters)
 }
 class IntentScoringService {
  +processActivity(activityId)
 }
 TrackingClient ..> ActivityEvent : creates
 ActivityController --> ActivityService
 ActivityService --> ActivityRepository
 ActivityRepository --> Activity
 ActivityService ..> IntentScoringService : newly persisted event
```

### 11.2 Event ingestion sequence

```mermaid
sequenceDiagram
 autonumber
 actor Visitor
 participant Site as Demo Website
 participant Tracker as Tracking Utility
 participant API as POST /api/activities
 participant Service as Activity Service
 participant DB as MongoDB Activities
 participant Score as Intent Scoring Service
 Visitor->>Site: Visit page or perform action
 Site->>Tracker: Tracking hook receives event
 Tracker->>Tracker: Add eventId, visitorId and sessionId
 Tracker->>API: Submit activity payload
 API->>Service: Validate event type and payload size
 Service->>Service: Normalize event and set server timestamp
 Service->>DB: Insert using unique eventId
 alt Newly inserted event
  DB-->>Service: Persisted activity
  Service->>Score: Process persisted activity
  Score-->>Service: Accepted or queued
  Service-->>API: Accepted acknowledgement
 else Duplicate eventId
  DB-->>Service: Duplicate-key result
  Service-->>API: Duplicate-safe acknowledgement
 end
 API-->>Tracker: Ingestion response
```

### 11.3 Event processing state

```mermaid
stateDiagram-v2
 [*] --> Received
 Received --> Validated: Valid schema
 Received --> Rejected: Invalid event or payload
 Validated --> Persisted: Insert succeeds
 Validated --> Duplicate: eventId exists
 Persisted --> ScoringPending: Eligible company-linked event
 Persisted --> StoredOnly: No company association or not scoreable
 ScoringPending --> ScoringAccepted: Handoff accepted
 ScoringPending --> RetryableFailure: Handoff fails
 RetryableFailure --> ScoringPending: Retry
 ScoringAccepted --> [*]
 StoredOnly --> [*]
 Duplicate --> [*]
 Rejected --> [*]
```

### 11.4 UML constraints

- The server timestamp is authoritative; client timestamps are untrusted.
- eventId has a unique index and is the ingestion idempotency key.
- Events without companyId are retained but do not contribute to company scoring.
- Metadata is allow-listed and size-limited; visitor/company association is simulated for this project and is not IP-based identification.
