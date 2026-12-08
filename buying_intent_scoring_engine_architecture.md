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
