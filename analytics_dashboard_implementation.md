# Analytics Dashboard — Implementation Plan

## 1. Objective
Build a centralized dashboard whose metrics and charts are calculated from MongoDB records through backend APIs. Do not hardcode dashboard figures.

## 2. Required KPI cards
Implement:
1. Total Companies
2. Total Contacts
3. Total Leads
4. High Intent Accounts
5. Active Campaigns
6. Converted Leads
7. Conversion Rate
8. Revenue Pipeline

Define calculations consistently:
- Total Companies: count of company records under the caller's access scope.
- Total Contacts: count of contacts under the same scope.
- Total Leads: count of leads under the same scope.
- High Intent Accounts: companies with `intentScore >= 70`.
- Active Campaigns: campaigns with status `Active`.
- Converted Leads: leads with status `Converted`.
- Conversion Rate: converted leads divided by total leads, multiplied by 100; document this denominator.
- Revenue Pipeline: sum of `estimatedValue` for open/non-converted/non-lost opportunities. This requires an agreed numeric lead value field and currency convention; the brief describes the metric but does not specify the source field.

## 3. Required charts
1. Leads by status.
2. Companies by industry.
3. Monthly lead generation.
4. Campaign performance.
5. High-intent companies.
6. Sales representative performance.

Use Recharts or Chart.js as listed in the project brief.

## 4. Backend architecture and files
```text
backend/
  controllers/analyticsController.js
  routes/analyticsRoutes.js
  services/analyticsService.js
```

Expose:
- `GET /api/analytics/dashboard`: KPI summary.
- `GET /api/analytics/leads-by-status`
- `GET /api/analytics/companies-by-industry`
- `GET /api/analytics/monthly-leads`
- `GET /api/analytics/campaign-performance`
- `GET /api/analytics/high-intent-companies`
- `GET /api/analytics/sales-representative-performance`

The project brief explicitly lists the dashboard endpoint; the chart-specific endpoints are recommended decompositions. They may instead be combined into one dashboard response if payload size remains reasonable.

## 5. MongoDB aggregation implementation
Use MongoDB aggregation pipelines for relevant analytical queries:
- `$match` first to apply authorization and date filters.
- `$group` to count/sum by status, industry, month, campaign, or representative.
- `$project` to shape chart-friendly output.
- `$sort` to order results.
- `$lookup` only when cross-collection data is required.
- Use date boundaries and timezone conventions consistently.

Avoid loading entire collections into Node.js and aggregating in application memory.

## 6. Authorization and data scope
- Admin: application-wide metrics.
- Sales Manager: sales/team metrics across the manager's team.
- Sales Representative: assigned leads and accessible companies only.
- Marketing Manager: campaign and marketing metrics; limit sales data to what the role is allowed to view.

Apply the same access policy used by the underlying modules before aggregation. Do not expose global totals to users whose access is restricted.

## 7. Frontend implementation
- Build responsive KPI cards and chart panels.
- Fetch dashboard data from backend APIs.
- Show loading skeletons, empty chart states, and API errors.
- Use reusable chart components with consistent labels and formatting.
- Add date filters only if implemented consistently in all relevant queries.
- Refresh data after relevant mutations or refetch on dashboard entry/focus according to the app's state strategy.

## 8. Data definitions to finalize
Before implementation, agree on:
- Revenue currency and `estimatedValue` source.
- Conversion-rate denominator.
- Monthly grouping timezone.
- Whether archived/inactive companies are included.
- Campaign attribution rules.
- Sales representative performance definition (e.g. leads assigned, converted leads, conversion rate).

These definitions are not fully prescribed in the project brief and must not be silently assumed.

## 9. Acceptance criteria
- KPI values come from MongoDB.
- All six required charts are present.
- Aggregation pipelines return expected results for seeded test data.
- Dashboard metrics change when source records change.
- Role-based data scope is enforced.
- Empty datasets render without errors.
- Conversion rate handles zero denominator.
- Revenue pipeline excludes closed/lost opportunities according to the agreed definition.
- No hardcoded production metrics.

## 10. Delivery sequence
1. Agree on KPI definitions and data fields.
2. Implement analytics service and aggregation pipelines.
3. Add role-scoped `$match` filters.
4. Expose dashboard/chart API response contracts.
5. Seed representative test data and verify expected aggregates.
6. Build React KPI and chart components.
7. Test updates after company, lead, campaign, and score changes.
8. Validate access boundaries for each role.

## 11. Completion checklist
- [ ] KPI definitions documented.
- [ ] Dashboard and chart APIs.
- [ ] MongoDB aggregation pipelines.
- [ ] Role-scoped metrics.
- [ ] Six required charts.
- [ ] Responsive loading/empty/error states.
- [ ] Tests against known fixture data.
