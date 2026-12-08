# Contact and Lead Management — Implementation Plan

## 1. Objective
Manage people associated with target companies and track potential sales opportunities through the required lead stages.

## 2. Data models
### Contact
Create a `Contact` model with:
- `firstName`, `lastName` (required)
- `email`, `phone`
- `designation`
- `companyId` (required reference to Company)
- timestamps

A company may have multiple contacts. Validate that the referenced company exists and is accessible to the caller.

### Lead
Create a `Lead` model with:
- `title` or concise opportunity name (required; implementation field to identify the opportunity)
- `companyId` (required Company reference)
- `contactId` (optional/required according to the selected lead workflow; if supplied, it must belong to the same company)
- `assignedTo` (User reference, usually Sales Representative)
- `status` enum: `New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, `Lost`
- `notes` (or a separate LeadNote collection if note history is required)
- `followUpAt` (optional date)
- `estimatedValue` (optional numeric value used by revenue pipeline analytics)
- timestamps

The brief requires notes and follow-ups but does not prescribe a separate notes collection or estimated-value field. Treat those as implementation choices and keep them consistent with the dashboard.

## 3. Suggested backend structure
```text
backend/
  models/Contact.js
  models/Lead.js
  controllers/contactController.js
  controllers/leadController.js
  routes/contactRoutes.js
  routes/leadRoutes.js
  services/contactService.js
  services/leadService.js
  validators/contactValidators.js
  validators/leadValidators.js
```

## 4. Contact APIs
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/contacts` | List/search contacts; filter by `companyId` |
| POST | `/api/contacts` | Create contact |
| GET | `/api/contacts/:id` | Get contact |
| PUT | `/api/contacts/:id` | Update contact |
| DELETE | `/api/contacts/:id` | Delete contact |

Implement company-scoped listing, search by name/email, and pagination where lists can grow.

## 5. Lead APIs
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/leads` | List leads using role-aware filters |
| POST | `/api/leads` | Create lead |
| GET | `/api/leads/:id` | Get lead details |
| PUT | `/api/leads/:id` | Update lead |
| PATCH | `/api/leads/:id/status` | Change lead status |
| PATCH | `/api/leads/:id/assign` | Assign/reassign lead |
| POST | `/api/leads/:id/notes` | Add a note |
| POST | `/api/leads/:id/follow-ups` | Record/schedule follow-up |

The brief's initial API list includes lead list/create/update. The additional endpoints above separate important actions and are implementation recommendations.

## 6. Business workflows
### Contact creation
1. Authenticate and authorize the caller.
2. Validate required contact fields and email format.
3. Verify `companyId` exists and is accessible.
4. Create contact.
5. Return the contact with a limited company reference.

### Lead creation
1. Validate company and optional contact references.
2. If `contactId` is provided, verify its `companyId` matches the lead's `companyId`.
3. Validate the assignee and ensure the assignee is an eligible Sales Representative.
4. Apply assignment permissions (e.g. Sales Manager assigns across team; representative creates/owns only permitted records according to policy).
5. Create the lead with initial status `New` unless an authorized workflow specifies otherwise.
6. Emit a lead-assigned event when assignment occurs.

### Lead progression
- Allow only supported statuses.
- Record status changes with actor and timestamp if audit history is required.
- On conversion, mark status `Converted`; avoid silently treating `Lost` as converted.
- Trigger notifications through Module 8 when a lead is assigned or changes status.
- Make lead data available to Module 7 analytics.

### Notes and follow-ups
Store notes with author and timestamp if history matters. Follow-up scheduling should create or link a Task in Module 8 rather than maintain conflicting task records. The lead may retain a `followUpAt` summary field if useful.

## 7. Frontend implementation
Build:
- Contacts list and company-specific contact view.
- Contact create/edit form.
- Leads list with status filters and assignment filters.
- Lead detail view with company/contact information, notes, and follow-up actions.
- Status progression controls and assignment UI based on role.
- Empty, loading, validation, and API error states.

Sales Representatives should see assigned leads and update progress. Sales Managers should see leads across their teams. Admin access follows the application-wide policy.

## 8. Validation and indexes
- Validate all ObjectIds before database operations.
- Ensure referenced company/contact/user records exist.
- Ensure contact-company consistency for leads.
- Validate lead status enum and follow-up dates.
- Suggested indexes: `{ companyId: 1 }` on contacts; `{ assignedTo: 1, status: 1 }`, `{ companyId: 1, status: 1 }`, and `{ createdAt: -1 }` on leads.
- Avoid duplicate indexes and inspect actual query patterns.

## 9. Acceptance criteria
- Multiple contacts can be associated with one company.
- Contact CRUD and company-scoped retrieval work.
- Leads can be created and associated with a company and contact.
- Leads can be assigned to sales representatives.
- All seven required statuses are supported.
- Representatives see assigned leads and can update progress.
- Sales Managers can view team leads.
- Notes and follow-ups are recorded and traceable.
- Conversion reporting uses the `Converted` status consistently.
- Unauthorized users cannot access or reassign restricted records.

## 10. Delivery sequence
1. Implement Contact and Lead schemas and references.
2. Implement validation and CRUD APIs.
3. Add role-aware listing, assignment, and record-level authorization.
4. Implement status, note, and follow-up workflows.
5. Integrate task creation and notification events.
6. Build React contacts/leads pages.
7. Test ownership, cross-company reference integrity, and status transitions.

## 11. Completion checklist
- [ ] Contact and Lead models and indexes.
- [ ] CRUD endpoints and validation.
- [ ] Assignment and role-based visibility.
- [ ] Required lead status lifecycle.
- [ ] Notes and follow-up workflow.
- [ ] Notifications and analytics integration.
- [ ] Frontend pages and API tests.
