# MarketPulse — Overall Project Implementation

## 1. Purpose

MarketPulse is a MERN-based account intelligence and sales/marketing operations platform. It centralizes company accounts, contacts, leads, website engagement activity, buying-intent scores, marketing campaigns, analytics, tasks, and notifications.

This document describes the application-wide implementation approach and the contracts that connect the eight core modules. It intentionally stays at the system level. Detailed schemas, endpoint-by-endpoint behavior, module-specific UI requirements, and module acceptance checklists remain in the corresponding module implementation documents.

## 2. Core technology and application shape

The documented target stack is:

- **Frontend:** React.
- **Backend:** Node.js with Express.js.
- **Database:** MongoDB with Mongoose.
- **Authentication:** JWT-based authentication and bcrypt password hashing.
- **Charts:** Recharts or Chart.js.
- **Real-time notifications:** Socket.IO.

The intended system has a React application communicating with an Express REST API. The backend owns business rules, validation, authorization, persistence, scoring, and analytics. MongoDB is the source of truth for business records. Socket.IO supplements REST for live notification delivery; it does not replace persisted notification records or REST recovery.

The supplied archive contains architecture and implementation documentation, not the application's frontend/backend source code. Therefore, this document defines the intended implementation contract rather than claiming that any component is already implemented.

## 3. Core modules and responsibilities

| # | Module | System responsibility |
|---|---|---|
| 1 | Authentication & User Management | User identity, login/session handling, profile management, role authorization, and admin user management. |
| 2 | Company & Account Management | System of record for target companies, account attributes, search/filter/sort/pagination, and account lifecycle. |
| 3 | Contact & Lead Management | People associated with companies and sales opportunities progressing through the defined lead lifecycle. |
| 4 | Website Activity & Visitor Tracking | Demonstration website and event ingestion for visitor engagement activity. |
| 5 | Buying Intent Scoring Engine | Authoritative calculation and classification of company intent from eligible activity events. |
| 6 | Marketing Campaign Management | Campaign setup, audience criteria, company associations, lifecycle, and campaign performance. |
| 7 | Analytics Dashboard | Role-scoped KPI summaries and chart-ready aggregates derived from persisted operational records. |
| 8 | Task Management & Notifications | Follow-up tasks, persistent notifications, reminders, and authenticated real-time delivery. |

Each module has its own architecture and implementation document. Codex should consult those documents before changing that module and should avoid duplicating their detailed specifications here.

## 4. Cross-module data ownership

The following ownership boundaries are important:

- **User** is owned by Authentication & User Management.
- **Company** is owned by Company & Account Management. It is the parent account referenced by contacts, leads, activities, and campaign associations.
- **Contact** and **Lead** are owned by Contact & Lead Management.
- **Activity** is owned by Website Activity & Visitor Tracking. Activities are the source events used by intent scoring.
- **Company intent score** is maintained by the Buying Intent Scoring Engine. The Company module stores and displays the latest authoritative score but must not independently calculate it.
- **Campaign** and **CampaignAccount** are owned by Marketing Campaign Management.
- **Task** and **Notification** are owned by Task Management & Notifications.
- **Analytics** is a read/aggregation layer. It derives metrics from source collections and must not become a second source of business records.

Use references between collections rather than copying entire related documents. Populate or join only the fields required for a particular response.

## 5. Main system workflows

### 5.1 Authentication and authorization

A user authenticates through the backend. The backend verifies credentials, issues a signed token according to the configured session strategy, and establishes a trusted identity on protected requests. The supported roles are:

- `Admin`
- `Sales Manager`
- `Sales Representative`
- `Marketing Manager`

Role checks determine whether a user may perform a class of operation. Record-level checks additionally determine whether the user may access the specific company, lead, task, or other record. Both checks belong on the backend. Frontend route guards and role-aware navigation are usability measures only and are never security boundaries.

Public registration must not allow users to grant themselves privileged roles. Privileged roles are assigned through an authorized administrative process.

### 5.2 Company, contact, and lead workflow

Companies act as parent accounts. Contacts reference a company. Leads reference a company and may reference a contact; if a lead has a contact, that contact must belong to the same company. Leads may be assigned to eligible sales representatives and move through the exact statuses:

`New` → `Contacted` → `Qualified` → `Proposal` → `Negotiation` → `Converted` or `Lost`

The implementation must not treat `Lost` as converted. Follow-up work should use the shared Task entity rather than creating a competing task representation inside the Lead module. Successful assignment and status-change operations can publish domain events for notification handling.

### 5.3 Website activity and intent scoring

The demonstration ERP website sends structured activity events to the MarketPulse API. Events may be associated with a company through an explicitly simulated/demo association, or remain associated only with visitor/session identifiers.

The backend validates and de-duplicates events before persistence. A newly persisted eligible event is handed to the intent scoring service. Scoring must be idempotent: retries or duplicate event submissions must not award points twice. The authoritative score is capped at 100 and classified as:

- `0–39`: Low Intent
- `40–69`: Medium Intent
- `70–100`: High Intent

The score is maintained on the backend and exposed through company read APIs. The client must never submit or modify the authoritative score.

The educational tracking scope does not include IP-based company enrichment or commercial-grade anonymous visitor identification. Do not imply that it does.

### 5.4 Campaign workflow

Marketing users define campaign criteria, preview matching companies using the shared company data/query capabilities, select eligible companies, and persist company associations. Campaign-company associations must not be duplicated.

Campaign performance must use explicit attribution rules. If an enquiry or lead is not explicitly linked to a campaign, report only company-associated activity and do not claim campaign causation. Email delivery and advertising integrations are not mandatory; engagement may be simulated or recorded through the demonstration website.

### 5.5 Analytics workflow

The dashboard reads operational collections and produces role-scoped KPI and chart data. Aggregation should happen in MongoDB where practical, using authorization filters before grouping or counting. Do not compute global totals and then hide restricted rows in React.

Required dashboard KPIs and chart definitions are detailed in `analytics_dashboard_implementation.md`. In particular, revenue pipeline, conversion denominator, timezone, campaign attribution, and sales-representative performance definitions must be confirmed and documented rather than silently assumed.

### 5.6 Tasks and notifications

Tasks are persisted records assigned to users and may reference companies or leads. A non-completed task past its due date is overdue; completed tasks must never be overdue. The team must choose whether overdue state is derived at read time or persisted by a scheduled process.

Notifications are persisted before being emitted through Socket.IO. Socket connections must authenticate using the application's trusted session/token policy and join only a room derived from the verified user identity. Clients must not choose arbitrary recipient room IDs. Offline users recover notifications through REST.

## 6. Authorization principles

Use the following role model as the baseline, while respecting more specific module policies:

- **Admin:** application-wide administrative access, including user administration.
- **Sales Manager:** sales/team visibility and representative assignment management.
- **Sales Representative:** assigned/access-controlled sales records and permitted updates.
- **Marketing Manager:** campaign management and only the company/sales information needed for permitted campaign workflows and reporting.

Do not infer unspecified write permissions. Where a module document leaves a permission or ownership policy open, inspect the existing implementation and tests, then document the decision or ask for clarification rather than silently broadening access.

Every protected API must enforce authentication and authorization server-side. Validate referenced record access as well as role access.

## 7. API and integration conventions

- Keep Express route declarations thin.
- Keep HTTP request/response handling in controllers.
- Put business rules and query construction in services.
- Keep schemas/models, validators, middleware, and shared utilities in their appropriate layers.
- Use consistent JSON response and error conventions across modules.
- Validate request bodies, query parameters, enum values, ObjectIds, dates, and numeric bounds.
- Build MongoDB filters from allow-listed inputs; never pass raw client query objects directly into MongoDB operators.
- Apply authorization scope before reads, updates, deletes, and aggregations.
- Emit cross-module domain events only after the originating database operation succeeds.
- Keep module integrations behind explicit service/event contracts instead of importing another module's controller internals.
- Avoid adding public endpoints where an internal service call or existing endpoint is sufficient. Follow the module document's API contract and distinguish required endpoints from recommended decompositions.

## 8. Data integrity, reliability, and security

- Use Mongoose references consistently and validate that referenced records exist and are accessible.
- Enforce same-company consistency for lead/contact relationships.
- Use database-level uniqueness for identities and idempotency keys where required.
- Prevent duplicate campaign-company associations.
- Make activity scoring and notification-trigger processing retry-safe.
- Persist notifications before real-time emission.
- Never store plaintext passwords or expose password hashes.
- Keep JWT secrets, database credentials, and other secrets in environment variables; never commit them.
- Provide a safe `.env.example` with placeholder values only.
- Do not log credentials, tokens, or sensitive form contents.
- Validate and bound public tracking payloads; do not collect unnecessary personal data.
- Configure CORS for known client origins and use HTTPS in deployed environments.
- Use centralized error handling and avoid leaking stack traces or sensitive internals to clients.
- Prefer archive/status changes over hard deletion when dependent records need to remain auditable. If hard deletion is implemented, define referential behavior first.

## 9. Frontend implementation principles

The React application should provide role-aware navigation and module-specific screens while using the backend as the source of truth.

Across screens:

- Use a shared API client and consistent authentication handling.
- Keep authoritative business calculations on the backend.
- Use reusable components for forms, tables, filters, status indicators, KPI cards, and charts where appropriate.
- Support responsive layouts.
- Provide loading, empty, validation, success, and API-error states.
- Prevent duplicate submissions and avoid firing tracking events on incidental React re-renders.
- Refresh affected data after successful mutations using the application's established state/data-fetching approach.
- Do not hardcode production records, KPI values, company lists, or campaign performance.
- Do not rely on hidden UI controls as authorization.

The demonstration website may be a separate React application or a clearly separated application area, but it must use a configurable MarketPulse API origin and must not break its primary page/form behavior if tracking fails.

## 10. Analytics definitions and unresolved decisions

The supplied documentation explicitly leaves several policy choices open. They must be resolved from existing project decisions or confirmed before the related behavior is finalized:

- Revenue pipeline numeric field and currency convention.
- Conversion-rate denominator.
- Monthly analytics grouping timezone and date-boundary convention.
- Whether archived/inactive companies are included in particular metrics.
- Campaign attribution mechanics and what qualifies as a campaign-attributed enquiry/conversion.
- Sales-representative performance definition.
- Campaign target-reached condition.
- Campaign status transition policy (manual or date-derived).
- Task overdue calculation policy and reminder window.
- Task due-date optionality.
- Company deletion/archive and dependent-record retention policy.
- Public registration policy and default role.
- Token storage, expiry, logout semantics, and whether immediate revocation is required.
- Exact record ownership/assignment rules where module documents leave them open.

Do not invent values or present an example policy as if it were already approved. Record confirmed choices in the relevant module document and keep related APIs, tests, and UI consistent.

## 11. Testing and quality expectations

Testing should cover both modules independently and their integration boundaries.

At minimum:

- Authentication success/failure, token expiry/tampering, account deactivation, and role escalation attempts.
- Role and record-level access for every protected resource.
- CRUD validation, pagination boundaries, combined filters, sorting, and reference integrity.
- Lead status values, assignment, and contact-company consistency.
- Tracking event validation, retry handling, unique event IDs, and failure isolation.
- Exact intent scoring points, 39/40 and 69/70 classification boundaries, 100-point cap, unassociated activity, and duplicate processing.
- Campaign audience criteria, duplicate association prevention, lifecycle, attribution, and role restrictions.
- Analytics calculations against seeded fixtures, zero denominators, empty collections, date boundaries, and role-scoped aggregates.
- Task overdue behavior, reminder de-duplication, notification persistence, recipient authorization, socket authentication, and reconnect recovery.
- Frontend loading, empty, validation, error, and successful mutation states.
- End-to-end cross-module workflows, not just isolated endpoint tests.

Use deterministic fixtures and assert actual database-backed behavior. Do not weaken or remove tests merely to make an implementation pass.

## 12. Recommended implementation order

The exact sequence may be adapted to the current repository, but the dependency-aware order is:

1. Inspect the repository and establish the actual frontend/backend structure, conventions, package scripts, environment setup, and existing test baseline.
2. Implement shared configuration, database connection, error handling, validation conventions, and authentication foundations.
3. Implement Company as the parent account entity and establish access/query policies.
4. Implement Contacts and Leads with reference integrity, assignment, and status workflows.
5. Implement Activity ingestion and the demonstration tracking website.
6. Implement idempotent intent scoring integrated with Activity and Company.
7. Implement Campaign and CampaignAccount using the shared company audience query.
8. Implement Tasks and Notifications, then connect source-module events and Socket.IO.
9. Implement role-scoped Analytics after source collections and definitions are stable.
10. Complete frontend integration, cross-module tests, security review, and deployment configuration.

Codex must not blindly follow this order if the repository already contains working components or a different dependency sequence. Preserve verified work and plan incremental changes around the current state.

## 13. Documentation map

Use the module-specific documents for implementation detail:

1. `authentication_user_management_architecture.md`
2. `authentication_user_management_implementation.md`
3. `company_account_management_architecture.md`
4. `company_account_management_implementation.md`
5. `contact_lead_management_architecture.md`
6. `contact_lead_management_implementation.md`
7. `website_activity_visitor_tracking_architecture.md`
8. `website_activity_visitor_tracking_implementation.md`
9. `buying_intent_scoring_engine_architecture.md`
10. `buying_intent_scoring_engine_implementation.md`
11. `marketing_campaign_management_architecture.md`
12. `marketing_campaign_management_implementation.md`
13. `analytics_dashboard_architecture.md`
14. `analytics_dashboard_implementation.md`
15. `task_management_notifications_architecture.md`
16. `task_management_notifications_implementation.md`

`README.md` is the documentation index and describes the module relationships.

## 14. Definition of done

A project-level change is complete only when:

- It follows the ownership and integration boundaries in this document and the relevant module documents.
- Backend validation and authorization are enforced, not merely represented in the UI.
- Existing behavior and APIs are preserved unless a deliberate, documented change is required.
- Data integrity, duplicate/retry behavior, and error paths are handled.
- Relevant automated tests pass, with new tests added for changed behavior.
- Frontend loading, empty, success, and error states are handled.
- Environment variables and setup instructions are documented without exposing secrets.
- The relevant module documentation and this system overview are updated when an approved cross-module contract changes.
- The final report states what changed, files touched, commands/tests run, results, known limitations, and any decisions still requiring confirmation.
