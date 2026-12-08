# Marketing Campaign Management — Implementation Plan

## 1. Objective
Allow Marketing Managers to create and manage campaigns, define target audiences, select matching companies, track campaign status, and review campaign performance.

Email delivery and advertising integrations are not mandatory. Engagement may be simulated or recorded through the demonstration website.

## 2. Data models
### Campaign
Fields:
- `name` (required)
- `description`
- `targetIndustry`
- `targetLocation`
- `minimumIntentScore` (0–100)
- `targetCompanySizes` (array containing Small/Medium/Large, if multi-select is supported)
- `startDate`, `endDate`
- `status`: `Draft`, `Active`, `Completed`
- `createdBy` (User reference)
- timestamps

The project brief lists target industry, location, minimum intent score, dates, status, and creator. Company size is part of its example audience criteria, so include it in targeting.

### CampaignAccount
Use a separate collection as required by the database design section:
- `campaignId` (Campaign reference)
- `companyId` (Company reference)
- `addedAt`
- optional engagement counters/summary fields if needed

Create a unique compound index on `{ campaignId, companyId }` to prevent duplicate association.

## 3. Suggested backend structure
```text
backend/
  models/Campaign.js
  models/CampaignAccount.js
  controllers/campaignController.js
  routes/campaignRoutes.js
  services/campaignService.js
  validators/campaignValidators.js
```

## 4. API implementation
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/campaigns` | List campaigns |
| POST | `/api/campaigns` | Create campaign |
| GET | `/api/campaigns/:id` | Campaign details |
| PUT | `/api/campaigns/:id` | Edit campaign |
| DELETE | `/api/campaigns/:id` | Delete/archive campaign |
| POST | `/api/campaigns/:id/companies` | Add selected companies |
| GET | `/api/campaigns/:id/companies` | List target companies |
| GET | `/api/campaigns/:id/analytics` | Campaign performance |

The brief's initial API table explicitly names campaign list/create; the other routes are recommended to cover required features.

## 5. Target audience workflow
1. Marketing Manager creates or edits targeting criteria.
2. Validate criteria and date range.
3. Query Companies using the shared company query service.
4. Match industry, location, minimum intent score, and company size.
5. Display matching companies for review.
6. Allow the manager to select companies or add all eligible matches.
7. Persist associations in `CampaignAccounts`, avoiding duplicates.
8. Display the associated companies on campaign details.

Do not copy complete company documents into CampaignAccount. Use references and read current company attributes when needed.

## 6. Campaign lifecycle
- `Draft`: being prepared; targeting can be edited.
- `Active`: campaign is running within its configured schedule/policy.
- `Completed`: campaign has ended or is manually marked complete.

The brief does not define automatic date-driven transitions. Decide whether status is manually managed or derived from dates, and document that rule. Validate start/end date ordering.

## 7. Performance metrics
Display:
- Total targeted companies: count of CampaignAccount records.
- Total contacts targeted: count of contacts belonging to associated companies, subject to the chosen targeting definition.
- Number of enquiries: count of contact-form enquiries associated with campaign companies or explicitly tagged to the campaign.
- Number of converted leads: count of leads with `Converted` status attributable to the campaign.
- Campaign conversion rate: define denominator explicitly; recommended `converted leads / campaign-attributed enquiries * 100`, with zero-denominator handling.

The brief requires these metrics but does not prescribe exact attribution mechanics. For reliable campaign reporting, add an optional `campaignId` reference to enquiry/lead attribution when the demo website records a campaign-originated enquiry. If attribution is unavailable, label metrics as company-associated rather than claiming exact campaign causation.

## 8. Frontend implementation
Create:
- Campaign list with status filters.
- Campaign create/edit form.
- Audience criteria panel.
- Matching-company selection table.
- Campaign detail page with target accounts and performance metrics.
- Status management and archive/delete confirmation.

Only Marketing Managers and Admins should access campaign management functions unless a more specific policy is defined.

## 9. Validation and indexes
- Validate campaign dates and score range.
- Validate enum values and company references.
- Index Campaign by `{ status: 1, startDate: 1 }` and `{ createdBy: 1 }` as query patterns require.
- Unique index CampaignAccount `{ campaignId: 1, companyId: 1 }`.
- Index CampaignAccount `{ companyId: 1 }` for reverse lookups.

## 10. Acceptance criteria
- Authorized users can create, edit, archive/delete campaigns.
- Target audience supports industry, location, minimum intent, and company size.
- Matching companies are retrieved from MongoDB, not hardcoded.
- Companies can be selected and associated without duplicates.
- Campaign status is persisted and displayed.
- Required analytics metrics are displayed with defined counting rules.
- Campaign reporting does not claim attribution when no campaign link exists.
- Unauthorized roles cannot manage campaigns.

## 11. Delivery sequence
1. Implement Campaign and CampaignAccount schemas.
2. Implement campaign CRUD APIs.
3. Build reusable company audience query logic.
4. Implement audience preview and company selection.
5. Persist campaign-account relationships.
6. Implement campaign metrics and attribution rules.
7. Build campaign list/detail UI.
8. Test role access, duplicate selection, criteria combinations, and metric calculations.

## 12. Completion checklist
- [ ] Campaign and CampaignAccount collections.
- [ ] CRUD and audience APIs.
- [ ] Industry/location/intent/size targeting.
- [ ] Campaign company associations.
- [ ] Status lifecycle.
- [ ] Required performance metrics and attribution definition.
- [ ] Marketing Manager authorization and tests.
