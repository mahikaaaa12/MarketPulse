# Marketing Campaign Management — System Architecture

## 1. Responsibility
This module defines marketing campaigns, selects target company accounts using stored company attributes and intent scores, and reports campaign-related outcomes.

## 2. Component architecture
```mermaid
flowchart LR
  UI[React Campaign UI] --> API[Express Campaign API]
  API --> AUTH[Auth + Role Middleware]
  AUTH --> CTRL[Campaign Controller]
  CTRL --> SVC[Campaign Service]
  SVC --> CO[(MongoDB Companies)]
  SVC --> CA[(MongoDB CampaignAccounts)]
  SVC --> CP[(MongoDB Campaigns)]
  SVC --> CONTACT[(MongoDB Contacts)]
  SVC --> LEAD[(MongoDB Leads)]
  SVC --> ACT[(MongoDB Activities)]
  SVC --> UI
```

## 3. Data model and relationships
```mermaid
erDiagram
  USER ||--o{ CAMPAIGN : creates
  CAMPAIGN ||--o{ CAMPAIGN_ACCOUNT : targets
  COMPANY ||--o{ CAMPAIGN_ACCOUNT : included_in
```

**`campaigns`** stores campaign name, description, target industry/location, minimum intent score, target company sizes, dates, status, creator reference, and timestamps.

**`campaignAccounts`** stores `campaignId`, `companyId`, and association time. Use a unique compound index to prevent the same company being added twice to one campaign.

CampaignAccount is the join collection required by the project database design.

## 4. Audience selection flow
1. Marketing Manager submits audience criteria.
2. Campaign service validates criteria.
3. Service queries Companies using industry, location, `intentScore >= minimumIntentScore`, and company size.
4. UI displays matching companies for review.
5. Selected companies are persisted as CampaignAccount records.
6. Campaign detail page retrieves associated accounts.

Use the Company module's query logic where practical so filtering semantics remain consistent.

## 5. Campaign lifecycle
Supported states are `Draft`, `Active`, and `Completed`. The implementation must define whether status is explicitly changed by a user or derived from schedule dates; the project brief does not specify automatic transition behavior.

## 6. Performance data flow
Required metrics:
- Total targeted companies: CampaignAccount count.
- Total contacts targeted: contacts associated with targeted companies, under the chosen counting definition.
- Number of enquiries.
- Number of converted leads.
- Campaign conversion rate.

For attribution-sensitive metrics, connect a campaign reference to the enquiry/lead when the demonstration website captures campaign-originated activity. Without such a link, report company-associated counts and label them accurately. Define the conversion-rate denominator and handle zero enquiries.

## 7. API boundary
- `GET/POST /api/campaigns`
- `GET/PUT/DELETE /api/campaigns/:id`
- `POST /api/campaigns/:id/companies`
- `GET /api/campaigns/:id/companies`
- `GET /api/campaigns/:id/analytics`

The campaign-company and analytics routes are recommended additions to implement the functional requirements.

## 8. Authorization
Marketing Manager owns campaign creation, audience definition, and performance monitoring. Admin has application-wide access. Other roles should not be granted campaign write access unless explicitly approved by the project access policy.

## 9. Consistency and operational rules
- Company intent scores are read from Module 5; campaign module must not recalculate them.
- CampaignAccount stores references, not duplicated company profiles.
- Use a unique `(campaignId, companyId)` constraint.
- Recompute or refresh campaign metrics from source collections rather than hardcoding dashboard values.
- Define whether archived/deleted campaigns retain account associations for reporting.
- Keep date and status rules consistent in API and UI.

## 10. Quality attributes
- **Targeting accuracy:** shared filters and validated criteria.
- **Data integrity:** unique campaign-company associations.
- **Transparency:** clear attribution and metric definitions.
- **Security:** Marketing Manager/Admin authorization.
