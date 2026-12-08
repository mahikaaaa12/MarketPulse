# Buying Intent Scoring Engine — Implementation Plan

## 1. Objective
Calculate a company's buying intent from recorded website activities, normalize the result to a maximum of 100, classify intent, and update the company's stored score automatically.

## 2. Required scoring rules
| Activity | Points |
|---|---:|
| Homepage Visit | +5 |
| Product Page Visit | +10 |
| Pricing Page Visit | +20 |
| Brochure Download | +15 |
| Contact Form Submission | +30 |
| Repeated Website Visits | +10 |

Classification:
- `0–39`: Low Intent
- `40–69`: Medium Intent
- `70–100`: High Intent

Final score must be normalized/capped at 100. The example in the brief totals 80 and is classified High Intent.

## 3. Data ownership
- `Activity` records are the source events.
- `Company.intentScore` stores the latest calculated score for list sorting and display.
- The scoring service owns score calculation and classification.
- Frontend clients must not submit or directly change a company's score.

## 4. Scoring service implementation
Create a central mapping from event type to points. Do not duplicate point values across controllers or frontend code.

Suggested service functions:
- `getPointsForActivity(eventType)`
- `calculateCompanyIntentScore(companyId)`
- `classifyIntent(score)`
- `processActivityForScoring(activityId)`
- `recalculateCompanyIntentScore(companyId)`

### Processing workflow
1. Receive the ID of a newly persisted activity.
2. Load the activity and its company association.
3. Skip scoring if no company is associated.
4. Check whether this activity has already been processed.
5. Resolve points from the event mapping.
6. Calculate the company's total from eligible, uniquely processed activities.
7. Cap the score at 100.
8. Update `Company.intentScore` and its classification representation (classification may be derived rather than stored).
9. Record processing completion so retries cannot apply the event twice.

**Important:** Do not increment a score blindly on every delivery. The activity ingestion path may retry, so processing must be idempotent.

## 5. Persistence design for idempotency
A minimal implementation can add scoring fields to Activity:
- `scoringProcessed` (boolean, default false)
- `scoringProcessedAt` (date)
- optionally `scoringPoints` (number)

Alternatively, maintain a separate scoring-event ledger with a unique activity reference. Choose one approach and enforce uniqueness at the database level where possible.

A robust approach recalculates the total from the set of eligible activities after a new event is accepted. This prevents score drift, provided duplicate activities are excluded. For larger data volumes, an atomic incremental score plus a unique processed-event ledger can be considered.

## 6. Backend structure
```text
backend/
  services/intentScoringService.js
  utils/intentScoringRules.js
  controllers/companyController.js
  models/Activity.js
  models/Company.js
```

The activity service should call the scoring service after successful activity persistence, or publish an internal event that a scoring worker consumes.

## 7. API and read contract
The project brief does not prescribe a separate public scoring endpoint. Score updates should occur automatically when activities are recorded.

Read the score through:
- `GET /api/companies`
- `GET /api/companies/:id`

The company detail response should include a breakdown, for example each eligible event type/count/points and the normalized total. This can be computed from activities or returned from a maintained summary, but the calculation must have one source of truth.

An optional admin-only recalculation endpoint may be added for repair/testing; it is not required by the brief.

## 8. Frontend implementation
- Display score and Low/Medium/High classification in company listings.
- Display a score breakdown in company details.
- Sort companies by score using the backend list query.
- Do not calculate the authoritative score in React.
- Refresh the company data after an activity is recorded, or use a notification/update mechanism if implemented.

## 9. Acceptance criteria and tests
- Each event type maps to the exact configured points.
- The example sequence produces 80 and High Intent.
- Scores are capped at 100.
- Classification boundaries are correct at 39/40 and 69/70.
- An activity without a company does not change a company score.
- Duplicate event ingestion/processing does not double-count.
- A newly persisted eligible activity triggers score recalculation.
- Company list and detail show the latest stored score.
- Client-supplied score changes are rejected.
- Recalculation produces the same result as processing the full eligible activity set.

## 10. Delivery sequence
1. Confirm canonical event names with Module 4.
2. Implement and unit-test the scoring rules.
3. Add idempotency persistence to activity processing.
4. Implement company score recalculation and update.
5. Trigger scoring after successful event ingestion.
6. Expose score and breakdown through company reads.
7. Add UI score display and sorting.
8. Test boundaries, duplicates, retries, and the documented example.

## 11. Completion checklist
- [ ] Central event-to-points mapping.
- [ ] Score capped at 100.
- [ ] Correct classification boundaries.
- [ ] Backend-only score ownership.
- [ ] Duplicate processing protection.
- [ ] Automatic update after activity ingestion.
- [ ] Company list/detail integration and tests.
