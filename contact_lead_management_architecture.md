# Contact and Lead Management — System Architecture

## 1. Responsibility
Contacts represent people at target companies. Leads represent potential sales opportunities associated with a company and, optionally, a contact. This module supports the sales workflow from initial interest through conversion or loss.

## 2. Component architecture
```mermaid
flowchart LR
  UI[React Contacts / Leads UI] --> API[Express REST API]
  API --> AUTH[Auth + Role / Record Checks]
  AUTH --> CC[Contact Controller]
  AUTH --> LC[Lead Controller]
  CC --> CS[Contact Service]
  LC --> LS[Lead Service]
  CS --> CDB[(MongoDB Contacts)]
  LS --> LDB[(MongoDB Leads)]
  LS --> CDB
  LS --> UDB[(MongoDB Users)]
  LS --> E[Domain Events]
  E --> TASK[Task Module]
  E --> NOTIF[Notification Module]
  LDB --> ANA[Analytics Module]
```

## 3. Data relationships
```mermaid
erDiagram
  COMPANY ||--o{ CONTACT : has
  COMPANY ||--o{ LEAD : has
  CONTACT o|--o{ LEAD : associated_with
  USER ||--o{ LEAD : assigned_to
```

- `Contact.companyId` references `Company._id`.
- `Lead.companyId` references `Company._id`.
- `Lead.contactId` references `Contact._id` when a contact is associated.
- `Lead.assignedTo` references `User._id`.

A lead's contact, if present, must belong to the same company as the lead.

## 4. Collection contracts
**`contacts`:** first name, last name, email, phone, designation, company reference, timestamps.

**`leads`:** opportunity title, company reference, optional contact reference, assigned user reference, status, notes or note history, follow-up date, optional estimated value, timestamps.

Lead status values are exactly:
`New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, `Lost`.

## 5. Main flows
### Lead creation and assignment
1. Client submits lead data.
2. Auth middleware establishes user identity.
3. Lead service validates company, contact-company consistency, and assignee.
4. Lead is persisted with initial status.
5. Assignment event is emitted when appropriate.
6. Module 8 creates a notification for the assigned representative.

### Lead status update
1. Authorized representative or manager requests a status change.
2. Service validates the status and record access.
3. Lead is updated; status history may be appended for traceability.
4. Module 8 is notified of the change.
5. Module 7 reads the updated lead state for dashboard metrics.

### Follow-up
A follow-up action should create a Task in Module 8. The lead may expose the next follow-up date, but the Task collection remains the source of truth for task status and completion.

## 6. API boundary
Contact endpoints:
- `GET/POST /api/contacts`
- `GET/PUT/DELETE /api/contacts/:id`

Lead endpoints:
- `GET/POST /api/leads`
- `GET/PUT /api/leads/:id`
- `PATCH /api/leads/:id/status`
- `PATCH /api/leads/:id/assign`
- `POST /api/leads/:id/notes`
- `POST /api/leads/:id/follow-ups`

The latter endpoints are recommended decompositions of the required lead operations.

## 7. Authorization model
- Admin: application-wide access.
- Sales Manager: view team leads and manage representative assignments.
- Sales Representative: view and update assigned leads, record interactions, and schedule follow-ups.
- Marketing Manager: no broad sales-record permissions are specified; grant only the access needed by campaign reporting/selection.

Apply record-level checks in services, not only route-level role checks.

## 8. Consistency and integration
- Company is the parent account; avoid duplicating company details in contact and lead documents.
- Keep lead status values consistent across UI, APIs, and analytics.
- Use a single Task entity for follow-up work.
- Emit domain events after successful database changes; do not emit events for failed or rolled-back operations.
- If status history is implemented, record actor, previous status, new status, and timestamp.

## 9. Quality attributes
- **Integrity:** enforce valid references and same-company contact relationships.
- **Security:** assignment and visibility checks on the server.
- **Traceability:** retain notes and optionally status history.
- **Extensibility:** task and notification modules consume lead events without tightly coupling their controllers to lead internals.

## 10. Detailed UML diagrams

### 10.1 Contact and lead class diagram

```mermaid
classDiagram
 class Company {
  +ObjectId id
  +String name
 }
 class Contact {
  +ObjectId id
  +ObjectId companyId
  +String firstName
  +String lastName
  +String email
  +String phone
  +String designation
 }
 class Lead {
  +ObjectId id
  +String title
  +ObjectId companyId
  +ObjectId contactId
  +ObjectId assignedTo
  +LeadStatus status
  +String notes
  +Date followUpDate
  +Number estimatedValue
 }
 class User {
  +ObjectId id
  +String name
  +UserRole role
 }
 class LeadNote {
  +ObjectId id
  +ObjectId leadId
  +ObjectId authorId
  +String body
  +Date createdAt
 }
 class LeadService {
  +createLead(payload,actor)
  +assignLead(leadId,userId,actor)
  +changeStatus(leadId,status,actor)
  +addNote(leadId,note,actor)
  +scheduleFollowUp(leadId,dueDate,actor)
 }
 class TaskService {
  +createFollowUpTask(lead,assignee,dueDate)
 }
 class NotificationService {
  +notifyLeadAssigned(lead,recipient)
  +notifyLeadStatusChanged(lead,recipient)
 }
 Company "1" <-- "0..*" Contact
 Company "1" <-- "0..*" Lead
 Contact "0..1" <-- "0..*" Lead
 User "1" <-- "0..*" Lead : assignedTo
 Lead "1" *-- "0..*" LeadNote
 LeadService --> TaskService : follow-up
 LeadService --> NotificationService : domain event
```

### 10.2 Lead creation and assignment sequence

```mermaid
sequenceDiagram
 autonumber
 actor SalesUser
 participant UI as React Leads UI
 participant API as Express Lead API
 participant Auth as Auth and Record Checks
 participant Service as Lead Service
 participant CompanyDB as MongoDB Companies
 participant ContactDB as MongoDB Contacts
 participant LeadDB as MongoDB Leads
 participant Notify as Notification Service
 SalesUser->>UI: Submit lead details and assignee
 UI->>API: POST /api/leads
 API->>Auth: Verify identity, role and record scope
 Auth-->>API: Trusted actor
 API->>Service: createLead(payload, actor)
 Service->>CompanyDB: Validate company
 CompanyDB-->>Service: Company result
 opt Contact supplied
  Service->>ContactDB: Validate contact belongs to company
  ContactDB-->>Service: Contact result
 end
 Service->>LeadDB: Persist lead with initial status
 LeadDB-->>Service: Created lead
 Service->>Notify: Send assignment event when applicable
 Notify-->>Service: Notification accepted
 Service-->>API: Lead DTO
 API-->>UI: Created response
```

### 10.3 Lead status lifecycle

```mermaid
stateDiagram-v2
 [*] --> New
 New --> Contacted
 Contacted --> Qualified
 Qualified --> Proposal
 Proposal --> Negotiation
 Negotiation --> Converted
 Negotiation --> Lost
 New --> Lost
 Contacted --> Lost
 Qualified --> Lost
 Proposal --> Lost
 Converted --> [*]
 Lost --> [*]
```

### 10.4 Follow-up task sequence

```mermaid
sequenceDiagram
 autonumber
 actor Rep as Sales Representative
 participant UI as Lead Detail UI
 participant LeadAPI as Lead API
 participant LeadSvc as Lead Service
 participant TaskSvc as Task Service
 participant DB as MongoDB Tasks
 Rep->>UI: Schedule follow-up
 UI->>LeadAPI: POST /api/leads/:id/follow-ups
 LeadAPI->>LeadSvc: Validate lead access and due date
 LeadSvc->>TaskSvc: Create task linked to lead
 TaskSvc->>DB: Insert Pending task
 DB-->>TaskSvc: Persisted task
 TaskSvc-->>LeadSvc: Task reference
 LeadSvc-->>LeadAPI: Follow-up confirmation
 LeadAPI-->>UI: Task reference
```

### 10.5 UML constraints

- A lead contact, when present, must belong to the same company as the lead.
- Lead assignment and status changes require server-side record authorization.
- Follow-up work is a Task record; the lead follow-up date is not the task status source of truth.
- Emit domain events only after successful database mutations.
