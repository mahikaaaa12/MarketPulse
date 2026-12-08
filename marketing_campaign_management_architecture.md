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

## 11. Detailed UML diagrams

### 11.1 Campaign domain class diagram

```mermaid
classDiagram
 class Campaign {
  +ObjectId id
  +String name
  +String description
  +String targetIndustry
  +String targetLocation
  +Number minimumIntentScore
  +String[] targetCompanySizes
  +Date startDate
  +Date endDate
  +CampaignStatus status
  +ObjectId createdBy
 }
 class CampaignAccount {
  +ObjectId id
  +ObjectId campaignId
  +ObjectId companyId
  +Date associatedAt
 }
 class Company {
  +ObjectId id
  +String industry
  +String location
  +CompanySize companySize
  +Number intentScore
 }
 class Contact {
  +ObjectId id
  +ObjectId companyId
 }
 class Lead {
  +ObjectId id
  +ObjectId companyId
  +ObjectId campaignId
  +LeadStatus status
 }
 class User {
  +ObjectId id
  +UserRole role
 }
 class CampaignService {
  +createCampaign(payload,actor)
  +selectAudience(criteria,actor)
  +addCompanies(campaignId,companyIds,actor)
  +getCampaignAnalytics(campaignId,actor)
  +changeStatus(campaignId,status,actor)
 }
 class CampaignRepository {
  +insertCampaign(data)
  +findMatchingCompanies(criteria)
  +insertCampaignAccounts(records)
  +getCampaignMetrics(campaignId)
 }
 Campaign "1" *-- "0..*" CampaignAccount
 Company "1" <-- "0..*" CampaignAccount
 Company "1" <-- "0..*" Contact
 Company "1" <-- "0..*" Lead
 User "1" <-- "0..*" Campaign : createdBy
 CampaignService --> CampaignRepository
```

### 11.2 Audience selection sequence

```mermaid
sequenceDiagram
 autonumber
 actor Manager as Marketing Manager
 participant UI as React Campaign UI
 participant API as Campaign API
 participant Auth as Auth and Role Middleware
 participant Service as Campaign Service
 participant CompanyDB as MongoDB Companies
 participant CampaignDB as MongoDB Campaigns
 participant JoinDB as MongoDB CampaignAccounts
 Manager->>UI: Enter audience criteria
 UI->>API: Submit criteria
 API->>Auth: Authenticate and authorize
 Auth-->>API: Authorized actor context
 API->>Service: selectAudience(criteria,actor)
 Service->>CompanyDB: Filter industry, location, size and intent score
 CompanyDB-->>Service: Matching companies
 Service-->>API: Candidate list
 API-->>UI: Display candidates for review
 Manager->>UI: Confirm selected companies
 UI->>API: POST /api/campaigns/:id/companies
 API->>Service: addCompanies(campaignId,selectedIds,actor)
 Service->>CampaignDB: Validate campaign
 CampaignDB-->>Service: Campaign record
 Service->>CompanyDB: Validate selected company IDs
 CompanyDB-->>Service: Valid companies
 Service->>JoinDB: Insert unique campaign-company pairs
 JoinDB-->>Service: Persisted associations
 Service-->>API: Confirmation
 API-->>UI: Updated audience
```

### 11.3 Campaign lifecycle

```mermaid
stateDiagram-v2
 [*] --> Draft: Campaign created
 Draft --> Active: Authorized activation
 Active --> Completed: Authorized completion
 Draft --> [*]: Archive or delete policy
 Completed --> [*]: Archive or delete policy
 note right of Active
  Audience associations and reporting follow
  the configured dates and campaign rules.
 end note
```

### 11.4 Campaign reporting sequence

```mermaid
sequenceDiagram
 autonumber
 actor Manager as Marketing Manager
 participant UI as Campaign Detail UI
 participant API as Campaign Analytics API
 participant Service as Campaign Service
 participant JoinDB as CampaignAccounts
 participant ContactDB as Contacts
 participant LeadDB as Leads
 Manager->>UI: Open campaign performance
 UI->>API: Request campaign analytics
 API->>Service: getCampaignAnalytics(campaignId,actor)
 Service->>JoinDB: Count targeted companies
 JoinDB-->>Service: Target count
 Service->>ContactDB: Count contacts using defined rule
 ContactDB-->>Service: Contact count
 Service->>LeadDB: Aggregate enquiries and converted leads
 LeadDB-->>Service: Lead metrics
 Service->>Service: Apply attribution and conversion denominator
 Service-->>API: Campaign metrics DTO
 API-->>UI: Chart-ready response
 UI-->>Manager: Display campaign metrics
```

### 11.5 UML constraints

- Enforce a unique compound key on campaignId and companyId.
- Audience selection reads Company.intentScore and never recalculates it.
- Report directly attributed enquiries separately from company-associated counts when campaign attribution is unavailable.
- Campaign status transitions and retention rules remain explicit implementation decisions.
