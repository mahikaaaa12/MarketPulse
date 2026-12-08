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

## 11. Detailed UML diagrams

### 11.1 Task and notification class diagram

```mermaid
classDiagram
 class Task {
  +ObjectId id
  +String title
  +String description
  +ObjectId assignedTo
  +ObjectId createdBy
  +ObjectId companyId
  +ObjectId leadId
  +Date dueDate
  +TaskStatus status
  +Date createdAt
  +Date updatedAt
 }
 class Notification {
  +ObjectId id
  +ObjectId recipientId
  +String type
  +String title
  +String message
  +String relatedEntityType
  +ObjectId relatedEntityId
  +Date readAt
  +Date createdAt
 }
 class User {
  +ObjectId id
  +String name
  +UserRole role
 }
 class Lead {
  +ObjectId id
  +ObjectId companyId
  +ObjectId assignedTo
  +LeadStatus status
 }
 class TaskService {
  +createTask(payload,actor)
  +updateTask(taskId,changes,actor)
  +changeStatus(taskId,status,actor)
  +findDueReminders(now)
 }
 class NotificationService {
  +createNotification(event)
  +listForRecipient(userId,filters)
  +markRead(notificationId,userId)
  +markAllRead(userId)
  +emitToRecipient(notification)
 }
 class ReminderScheduler {
  +runReminderCheck(now)
 }
 class SocketGateway {
  +authenticateSocket(handshake)
  +joinVerifiedUserRoom(userId)
  +emitNotification(userRoom,notification)
 }
 User "1" <-- "0..*" Task : assignedTo
 User "1" <-- "0..*" Task : createdBy
 User "1" <-- "0..*" Notification : recipientId
 Lead "0..1" <-- "0..*" Task : leadId
 TaskService --> NotificationService : task events
 ReminderScheduler --> TaskService : due task query
 ReminderScheduler --> NotificationService : reminder event
 NotificationService --> SocketGateway : real-time delivery
```

### 11.2 Task creation sequence

```mermaid
sequenceDiagram
 autonumber
 actor Creator
 participant UI as React Task UI
 participant API as Express Task API
 participant Auth as Auth and Record Authorization
 participant Service as Task Service
 participant DB as MongoDB Tasks
 participant Notify as Notification Service
 Creator->>UI: Create task and choose assignee
 UI->>API: POST /api/tasks
 API->>Auth: Authenticate and authorize
 Auth-->>API: Trusted actor
 API->>Service: createTask(payload,actor)
 Service->>Service: Validate assignee and related records
 Service->>DB: Insert task with Pending status
 DB-->>Service: Persisted task
 Service->>Notify: Publish assignment event
 Notify->>Notify: Persist recipient notification
 Notify-->>Service: Notification created
 Service-->>API: Task DTO
 API-->>UI: Created response
```

### 11.3 Task lifecycle

```mermaid
stateDiagram-v2
 [*] --> Pending: Task created
 Pending --> InProgress: Assignee starts work
 InProgress --> Completed: Assignee completes work
 Pending --> Overdue: Due date passes while incomplete
 InProgress --> Overdue: Due date passes while incomplete
 Overdue --> InProgress: Work resumes
 Overdue --> Completed: Task completed
 Completed --> [*]
 note right of Overdue
  Overdue may be derived at read time or
  maintained by a scheduled process.
  Completed tasks are never overdue.
 end note
```

### 11.4 Event-to-notification delivery sequence

```mermaid
sequenceDiagram
 autonumber
 participant Source as Lead, Intent, Campaign or Task Module
 participant Notify as Notification Service
 participant DB as MongoDB Notifications
 participant Socket as Socket.IO Gateway
 participant Client as Recipient React Client
 Source->>Notify: Publish event with stable event key
 Notify->>Notify: Resolve recipient and message
 Notify->>DB: Persist notification with duplicate protection
 DB-->>Notify: Persisted notification
 alt Recipient connected
  Notify->>Socket: Emit to authenticated recipient room
  Socket-->>Client: Push notification
  Client->>Client: Update notification center
 else Recipient offline
  Note over Notify,Client: Notification remains persisted
 end
 Client->>Notify: GET /api/notifications on load or reconnect
 Notify->>DB: Fetch recipient-scoped notifications
 DB-->>Notify: Stored notifications
 Notify-->>Client: Notification list
```

### 11.5 Reminder scheduler sequence

```mermaid
sequenceDiagram
 autonumber
 participant Scheduler as Reminder Scheduler
 participant TaskSvc as Task Service
 participant TaskDB as MongoDB Tasks
 participant Notify as Notification Service
 participant NotifDB as MongoDB Notifications
 Scheduler->>TaskSvc: Find tasks approaching due date
 TaskSvc->>TaskDB: Query incomplete tasks in reminder window
 TaskDB-->>TaskSvc: Candidate tasks
 TaskSvc-->>Scheduler: Reminder candidates
 loop Each candidate
  Scheduler->>Notify: Create reminder with stable task/reminder key
  Notify->>NotifDB: Insert only if key is new
  NotifDB-->>Notify: Created or already exists
 end
```

### 11.6 UML constraints

- Persist notifications before attempting Socket.IO delivery.
- Derive socket rooms from verified user identity; never trust client-supplied room names.
- REST reads and task operations enforce recipient and record-level access.
- Stable event keys prevent duplicate notifications on retries.
- Persisted notifications are the source of truth; Socket.IO is only a delivery channel.
