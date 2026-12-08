# Buying Intent Scoring Engine — System Architecture

## 1. Responsibility
The scoring engine converts recorded website activity into a normalized company-level buying intent score. It provides a consistent score for prioritizing accounts and supports company filtering, marketing audience selection, and analytics.

## 2. Architecture
```mermaid
flowchart LR
  ACT[Activity Ingestion] -->|new persisted activity| SCORE[Intent Scoring Service]
  SCORE --> RULES[Event-to-Points Rules]
  SCORE --> IDEM[Idempotency Check]
  IDEM --> DB[(MongoDB Activities)]
  SCORE -->|recalculate / update| CO[(MongoDB Companies)]
  CO --> COMP[Company Listing / Details]
  CO --> CAMP[Campaign Audience Selection]
  CO --> ANA[Analytics Dashboard]
```

## 3. Scoring rules
| Event | Points |
|---|---:|
| Homepage visit | 5 |
| Product page visit | 10 |
| Pricing page visit | 20 |
| Brochure download | 15 |
| Contact form submission | 30 |
| Repeated website visit | 10 |

Formula:
`intentScore = min(sum(points for eligible unique activities), 100)`

Classification:
- 0–39: Low Intent
- 40–69: Medium Intent
- 70–100: High Intent

Classification can be derived from the numeric score to avoid inconsistent stored values.

## 4. Processing sequence
1. Module 4 validates and persists an activity.
2. Only a newly accepted activity is passed to the scoring service.
3. Scoring service checks processing/idempotency state.
4. It resolves the activity's point value.
5. It computes the company's score from unique eligible activities, or applies a safe atomic increment backed by a unique processing ledger.
6. The score is capped at 100.
7. The company document is updated.
8. Company reads and campaign/analytics queries consume the stored score.

## 5. Data ownership and persistence
- `activities`: immutable or append-oriented source events; include a unique event ID and scoring processing marker/ledger reference.
- `companies`: stores `intentScore` as a denormalized, query-friendly summary.
- The scoring service is the only component permitted to update `intentScore`.

Recommended idempotency options:
1. `scoringProcessed` and related fields on Activity, with safe state transitions; or
2. A separate ledger with a unique `activityId`.

The database uniqueness constraint is important; an in-memory check alone is insufficient under concurrent requests.

## 6. Failure handling
- If activity persistence fails, do not score it.
- If scoring fails after activity persistence, retain a retryable processing state and provide a safe retry/recalculation path.
- Recalculation from unique source activities should repair score drift.
- A duplicate event should not cause a second score contribution.
- Activities without a company association are retained but do not affect a company score.

## 7. API boundary
No separate public scoring API is required by the brief. The primary trigger is successful activity ingestion (`POST /api/activities`). The updated score is read through company APIs.

An administrative repair/recalculation endpoint may be added as an optional operational tool, protected by authorization.

## 8. Integration contracts
- **Activity Tracking:** supplies persisted event identity, event type, and optional company ID.
- **Company Management:** stores and exposes `intentScore`.
- **Campaign Management:** filters accounts by minimum intent score.
- **Analytics:** counts high-intent accounts and uses score distributions.
- **Notifications:** Module 8 can generate a notification when a company becomes High Intent.

## 9. Consistency and concurrency
Prefer deterministic recomputation for this educational project because it is easier to reason about and recover. Ensure duplicate activities are excluded. If incremental updates are selected, use atomic database operations and a unique processed-event record so concurrent retries cannot add points twice.

## 10. Quality attributes
- **Correctness:** central scoring rules and boundary tests.
- **Reliability:** idempotent processing and repair by recalculation.
- **Performance:** indexed company activity queries and stored score for sorting.
- **Explainability:** expose the event/point breakdown on company details.

## 11. Detailed UML diagrams

### 11.1 Scoring domain class diagram

```mermaid
classDiagram
 class Activity {
  +ObjectId id
  +String eventId
  +String eventType
  +ObjectId companyId
  +Date timestamp
 }
 class ScoringRule {
  +String eventType
  +Number points
  +Boolean eligible
 }
 class ScoringRecord {
  +ObjectId id
  +ObjectId activityId
  +ObjectId companyId
  +Number pointsApplied
  +Date processedAt
 }
 class Company {
  +ObjectId id
  +Number intentScore
 }
 class IntentScore {
  +Number value
  +IntentClassification classification
  +Date calculatedAt
 }
 class IntentScoringService {
  +processActivity(activityId)
  +resolvePoints(eventType)
  +recalculateCompany(companyId)
  +classify(score)
 }
 class ScoringRepository {
  +findActivity(activityId)
  +findScoringRecord(activityId)
  +createScoringRecord(record)
  +sumEligiblePoints(companyId)
  +updateCompanyScore(companyId,score)
 }
 class IntentClassification {
  <<enumeration>>
  Low
  Medium
  High
 }
 Activity "1" --> "0..1" ScoringRecord : processed as
 IntentScoringService --> ScoringRepository
 ScoringRepository --> Company : updates score
 IntentScoringService ..> ScoringRule : resolves points
 IntentScoringService ..> IntentScore : calculates
 IntentScore --> IntentClassification
```

### 11.2 Activity scoring sequence

```mermaid
sequenceDiagram
 autonumber
 participant Activity as Activity Service
 participant Scoring as Intent Scoring Service
 participant ActivityDB as MongoDB Activities
 participant Ledger as Scoring Ledger
 participant CompanyDB as MongoDB Companies
 Activity->>Scoring: process newly persisted activityId
 Scoring->>ActivityDB: Load activity
 ActivityDB-->>Scoring: Event type and companyId
 alt No company association
  Scoring-->>Activity: Store event without score contribution
 else Company-linked event
  Scoring->>Ledger: Check unique activityId
  alt Already processed
   Ledger-->>Scoring: Existing record
   Scoring-->>Activity: Duplicate-safe result
  else Not processed
   Ledger-->>Scoring: No record
   Scoring->>Scoring: Resolve event points
   Scoring->>Ledger: Create unique scoring record
   Ledger-->>Scoring: Record created
   Scoring->>ActivityDB: Read eligible unique contributions
   ActivityDB-->>Scoring: Point contributions
   Scoring->>Scoring: Sum points and cap at 100
   Scoring->>CompanyDB: Update company.intentScore
   CompanyDB-->>Scoring: Updated score
   Scoring-->>Activity: Processing completed
  end
 end
```

### 11.3 Scoring processing state

```mermaid
stateDiagram-v2
 [*] --> Pending
 Pending --> Evaluating: Activity accepted
 Evaluating --> Skipped: No company or ineligible event
 Evaluating --> Processed: Unique contribution recorded
 Evaluating --> Failed: Storage or calculation error
 Failed --> Pending: Retry or repair
 Processed --> [*]
 Skipped --> [*]
```

### 11.4 Score classification

```mermaid
flowchart TD
 A[Sum eligible unique activity points] --> B[Cap score at 100]
 B --> C{Score range}
 C -->|0 to 39| D[Low Intent]
 C -->|40 to 69| E[Medium Intent]
 C -->|70 to 100| F[High Intent]
 D --> G[Persist company intentScore]
 E --> G
 F --> G
```

### 11.5 UML constraints

- A unique scoring record keyed by activityId prevents duplicate contributions under retries and concurrent processing.
- Company.intentScore is a denormalized summary; source activities and scoring records support repair.
- Recalculation must use the same event-to-points rules and uniqueness semantics.
- A High Intent notification should fire on entry into the High band, not on every recalculation while already High.
