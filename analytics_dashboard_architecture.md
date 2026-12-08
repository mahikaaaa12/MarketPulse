# Analytics Dashboard — System Architecture

## 1. Responsibility
The Analytics Dashboard reads operational data from MarketPulse collections and presents role-appropriate business metrics and charts. It is a read/aggregation layer, not a source of business records.

## 2. Architecture
```mermaid
flowchart LR
  UI[React Dashboard / Recharts or Chart.js] --> API[GET /api/analytics/*]
  API --> AUTH[Authentication + Role Scope]
  AUTH --> CTRL[Analytics Controller]
  CTRL --> SVC[Analytics Service]
  SVC --> PIPE[MongoDB Aggregation Pipelines]
  PIPE --> CO[(Companies)]
  PIPE --> CT[(Contacts)]
  PIPE --> LD[(Leads)]
  PIPE --> CP[(Campaigns)]
  PIPE --> CA[(CampaignAccounts)]
  SVC --> DTO[Dashboard Response DTO]
  DTO --> UI
```

## 3. Data sources and metric definitions
| Metric | Source | Definition |
|---|---|---|
| Total Companies | Companies | Count in caller's access scope |
| Total Contacts | Contacts | Count in caller's access scope |
| Total Leads | Leads | Count in caller's access scope |
| High Intent Accounts | Companies | `intentScore >= 70` |
| Active Campaigns | Campaigns | `status = Active` |
| Converted Leads | Leads | `status = Converted` |
| Conversion Rate | Leads | Converted / total leads × 100, unless project team chooses another documented denominator |
| Revenue Pipeline | Leads | Sum of estimated value for open opportunities; requires an agreed value field |

The brief requires these metrics but leaves some definitions (revenue value, conversion denominator, timezone, and campaign attribution) open. Resolve them before finalizing the API contract.

## 4. Required chart read models
- Leads grouped by status.
- Companies grouped by industry.
- Leads grouped by creation month.
- Campaign performance metrics.
- High-intent companies.
- Sales representative performance.

Each response should be shaped for chart rendering, with stable category labels and numeric values. Campaign performance should use the campaign module's attribution rules.

## 5. Aggregation strategy
Use MongoDB aggregation pipelines:
1. `$match` for authorization scope and optional date filters.
2. `$group` for counts, sums, and category buckets.
3. `$lookup` for related collections only when necessary.
4. `$project` to return chart-friendly fields.
5. `$sort` and optional `$limit` for ranked lists.

Keep heavy aggregation in MongoDB rather than loading all documents into Node.js. Add indexes based on actual match/group access patterns.

## 6. API boundary
The required endpoint is `GET /api/analytics/dashboard`. Chart-specific endpoints may be exposed individually or combined into a single dashboard response:
- `/api/analytics/leads-by-status`
- `/api/analytics/companies-by-industry`
- `/api/analytics/monthly-leads`
- `/api/analytics/campaign-performance`
- `/api/analytics/high-intent-companies`
- `/api/analytics/sales-representative-performance`

## 7. Authorization architecture
The analytics service receives a trusted user context from authentication middleware and constructs role-scoped filters. Never calculate global counts and then hide rows only in the frontend.

- Admin: application-wide scope.
- Sales Manager: team scope.
- Sales Representative: assigned/access-controlled scope.
- Marketing Manager: campaign-focused scope and only authorized related metrics.

## 8. Freshness and performance
The brief expects metrics to update when underlying records change. For the educational application, on-demand aggregation at dashboard request time is a reasonable initial design. If performance later requires caching, define cache invalidation after relevant mutations and avoid stale role-scoped results.

## 9. Reliability and testing
- Use consistent date boundaries and timezone.
- Handle empty collections and zero denominators.
- Test aggregation outputs against known fixtures.
- Validate that changes to source records are reflected.
- Test every role's aggregation scope.
- Avoid hardcoded dashboard values.

## 10. Quality attributes
- **Accuracy:** database-backed calculations and explicit metric definitions.
- **Performance:** server-side aggregation and appropriate indexes.
- **Security:** role-aware filtering before aggregation.
- **Usability:** chart-ready responses and graceful empty/error states.

## 11. Detailed UML diagrams

### 11.1 Analytics domain and service class diagram

```mermaid
classDiagram
 class DashboardController {
  +getDashboard(query,actor)
  +getLeadsByStatus(query,actor)
  +getCompaniesByIndustry(query,actor)
  +getMonthlyLeads(query,actor)
  +getCampaignPerformance(query,actor)
  +getHighIntentCompanies(query,actor)
  +getSalesPerformance(query,actor)
 }
 class AnalyticsService {
  +buildDashboard(filters,actor)
  +aggregateLeadsByStatus(scope,filters)
  +aggregateCompaniesByIndustry(scope,filters)
  +aggregateMonthlyLeads(scope,filters)
  +aggregateCampaignPerformance(scope,filters)
  +getHighIntentCompanies(scope,filters)
  +aggregateSalesPerformance(scope,filters)
 }
 class AccessScope {
  +ObjectId userId
  +UserRole role
  +ObjectId[] teamUserIds
  +ObjectId[] assignedRecordIds
 }
 class DashboardDTO {
  +MetricSummary totals
  +ChartSeries leadsByStatus
  +ChartSeries companiesByIndustry
  +ChartSeries monthlyLeads
  +ChartSeries campaignPerformance
  +Object[] highIntentCompanies
  +ChartSeries salesPerformance
  +Date generatedAt
 }
 class MongoAggregationRepository {
  +runPipeline(collection,pipeline)
 }
 class Company
 class Contact
 class Lead
 class Campaign
 class CampaignAccount
 DashboardController --> AnalyticsService
 AnalyticsService --> AccessScope
 AnalyticsService --> MongoAggregationRepository
 MongoAggregationRepository ..> Company : read
 MongoAggregationRepository ..> Contact : read
 MongoAggregationRepository ..> Lead : read
 MongoAggregationRepository ..> Campaign : read
 MongoAggregationRepository ..> CampaignAccount : read
 AnalyticsService --> DashboardDTO : constructs
```

### 11.2 Dashboard request sequence

```mermaid
sequenceDiagram
 autonumber
 actor User
 participant UI as React Dashboard
 participant API as GET /api/analytics/dashboard
 participant Auth as Authentication Middleware
 participant Controller as Analytics Controller
 participant Service as Analytics Service
 participant DB as MongoDB Aggregations
 User->>UI: Open dashboard or change date filter
 UI->>API: Request metrics
 API->>Auth: Verify identity and role
 Auth-->>API: Trusted user context
 API->>Controller: getDashboard(filters,actor)
 Controller->>Service: buildDashboard(filters,actor)
 Service->>Service: Derive role-scoped access filters
 Service->>DB: Run scoped aggregation pipelines
 DB-->>Service: Metric and chart result sets
 Service->>Service: Normalize labels and numeric values
 Service-->>Controller: Dashboard response DTO
 Controller-->>API: JSON response
 API-->>UI: Dashboard metrics
 UI-->>User: Render cards and charts
```

### 11.3 Role-scoped aggregation flow

```mermaid
flowchart TD
 A[Authenticated request] --> B{User role}
 B -->|Admin| C[Application-wide scope]
 B -->|Sales Manager| D[Team scope]
 B -->|Sales Representative| E[Assigned record scope]
 B -->|Marketing Manager| F[Campaign-focused scope]
 C --> G[MongoDB aggregation pipelines]
 D --> G
 E --> G
 F --> G
 G --> H[Dashboard response DTO]
 H --> I[React dashboard]
```

### 11.4 Read-model constraints

- Analytics is a read/aggregation layer and does not own operational business records.
- Authorization filters are applied inside aggregation pipelines before counts and groupings.
- Dashboard metrics and chart series use consistent date boundaries and role scope.
- Empty result sets and zero denominators return defined safe values.
- If caching is introduced, cache keys and invalidation must account for user scope and source mutations.
