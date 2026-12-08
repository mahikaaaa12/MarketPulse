# Task Management and Notifications — System Architecture

## 1. Responsibility
This module coordinates follow-up work and informs users about events that require attention. Tasks are persisted business records; notifications are persistent messages with optional real-time delivery.

## 2. Component architecture
```mermaid
flowchart LR
  UI[React Tasks / Notification Center] --> REST[Express REST API]
  UI <-->|Socket.IO| WS[Socket.IO Server]
  REST --> AUTH[Authentication / Authorization]
  AUTH --> TS[Task Service]
  AUTH --> NS[Notification Service]
  TS --> TDB[(MongoDB Tasks)]
  NS --> NDB[(MongoDB Notifications)]
  NS --> WS
  LEAD[Lead Module] --> NS
  SCORE[Intent Scoring Module] --> NS
  CAMP[Campaign Module] --> NS
  TS --> NS
```

## 3. Data model
**`tasks`**
- title, description
- assigned user and creator references
- optional company and lead references
- due date
- status: Pending, In Progress, Completed, Overdue
- timestamps

**`notifications`**
- recipient user reference
- type, title, message
- optional related entity type and ID
- read state (`readAt` or `isRead`)
- timestamps

## 4. Task lifecycle
1. Authorized user creates a task.
2. Task service validates assignee and related company/lead.
3. Task is stored with initial `Pending` status.
4. Assignee can update status to `In Progress` or `Completed`.
5. A non-completed task past its due date is considered `Overdue`.

The team must choose whether `Overdue` is derived at query time or persisted by a scheduled process. Completed tasks must never be treated as overdue.

## 5. Notification lifecycle
1. A source module emits a domain event.
2. Notification service resolves the intended recipient(s).
3. Notification is persisted in MongoDB.
4. Socket.IO emits the notification to the recipient's authenticated room.
5. React updates the notification center.
6. Offline users retrieve persisted notifications through REST.

Required event sources:
- Intent Scoring: high-intent company.
- Lead Management: new assignment and status change.
- Task Management: approaching due date.
- Campaign Management: campaign target reached.

## 6. Socket.IO security
- Authenticate socket handshake using the application's session/JWT strategy.
- Derive the room name from verified user identity.
- Never let a client subscribe to arbitrary user rooms.
- Persist notification before emitting.
- On reconnect, fetch missed notifications from REST.

## 7. API boundary
Tasks:
- `GET/POST /api/tasks`
- `GET/PUT/DELETE /api/tasks/:id`
- `PATCH /api/tasks/:id/status`

Notifications:
- `GET /api/notifications`
- `PATCH /api/notifications/:id/read`
- `PATCH /api/notifications/read-all`

The read-state endpoints are recommended additions to the required notification listing endpoint.

## 8. Scheduling and idempotency
The due-date reminder requires a scheduler or periodic job. The brief does not specify the reminder window; define it (for example, a project-configured interval) before implementation. Store a reminder-sent marker or unique event key to prevent repeated reminders on every scheduler run.

Likewise, use stable event identifiers or unique constraints for notification triggers that may be retried.

## 9. Integration contracts
- Lead assignment/status change calls the notification service with recipient and related lead.
- Intent scoring signals when a company first enters High Intent (avoid generating a notification for every recalculation while it remains high).
- Campaign service signals when its defined target condition is reached.
- Task scheduler identifies approaching due dates and sends reminders.

## 10. Quality attributes
- **Availability:** persisted notifications survive offline periods.
- **Timeliness:** Socket.IO delivers to connected users.
- **Security:** recipient-scoped rooms and record-level task access.
- **Reliability:** persistence-before-emit and duplicate-trigger protection.
