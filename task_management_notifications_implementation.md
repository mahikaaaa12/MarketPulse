# Task Management and Notifications — Implementation Plan

## 1. Objective
Allow users, especially Sales Representatives, to manage follow-up tasks and receive persistent and real-time notifications for important sales and marketing events.

## 2. Data models
### Task
Fields:
- `title` (required)
- `description` (optional)
- `assignedTo` (User reference)
- `createdBy` (User reference)
- `companyId` (optional Company reference)
- `leadId` (optional Lead reference)
- `dueDate` (required or optional according to the chosen task policy)
- `status`: `Pending`, `In Progress`, `Completed`, `Overdue`
- timestamps

The brief lists Overdue as a task status. Define whether it is persisted by a scheduled status update or derived when `dueDate` has passed and the task is not completed. Do not let a completed task become overdue.

### Notification
Fields:
- `userId` (recipient User reference)
- `type` (event enum)
- `title`, `message`
- `relatedEntityType`, `relatedEntityId` (optional reference metadata)
- `readAt` or `isRead`
- timestamps

Required notification triggers:
1. High-intent company identified.
2. New lead assigned.
3. Follow-up task approaching due date.
4. Lead status changes.
5. Campaign reaches its target.

## 3. Suggested backend structure
```text
backend/
  models/Task.js
  models/Notification.js
  controllers/taskController.js
  controllers/notificationController.js
  routes/taskRoutes.js
  routes/notificationRoutes.js
  services/taskService.js
  services/notificationService.js
  sockets/socket.js
```

## 4. Task API
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/tasks` | List tasks for authorized user |
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks/:id` | Get task details |
| PUT | `/api/tasks/:id` | Update task |
| PATCH | `/api/tasks/:id/status` | Update task status |
| DELETE | `/api/tasks/:id` | Delete task if policy permits |

Support filters such as `assignedTo`, `status`, `dueBefore`, `dueAfter`, `companyId`, and `leadId`, with server-side pagination.

## 5. Notification API
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/notifications` | List current user's notifications |
| PATCH | `/api/notifications/:id/read` | Mark one notification read |
| PATCH | `/api/notifications/read-all` | Mark all current user's notifications read |

The brief explicitly requires listing notifications; read-state endpoints are implementation additions for a usable notification center.

## 6. Task workflows
### Create task
1. Authenticate and authorize.
2. Validate title, assignee, due date, and optional company/lead references.
3. Confirm referenced lead belongs to the supplied company if both are supplied.
4. Confirm caller may assign work to the selected user.
5. Persist task with `Pending` status.
6. Return task and notify the assignee if appropriate.

### Update and completion
- Only authorized users may edit the task.
- Mark completion explicitly as `Completed`.
- Determine overdue status from due date and completion state, either on read or through a scheduled update.
- Keep task ownership and due-date changes auditable where appropriate.

## 7. Notification event handling
Create a shared `notificationService` with a function to:
1. Validate recipient and notification payload.
2. Persist notification to MongoDB.
3. Emit a Socket.IO event to the recipient's authenticated socket room.
4. Let the client update its notification list/count.

Persist first, then emit. This ensures the notification remains available if the user is offline. Avoid emitting notifications before the database write succeeds.

Map triggers to source modules:
| Trigger | Source |
|---|---|
| High-intent company identified | Intent Scoring |
| New lead assigned | Lead Management |
| Task approaching due date | Task Management |
| Lead status changed | Lead Management |
| Campaign reaches target | Campaign Management |

For approaching due dates, define a reminder window and run a scheduled check. The project brief requires the trigger but does not specify the exact lead time or scheduler.

## 8. Socket.IO implementation
- Attach Socket.IO to the Node HTTP server.
- Authenticate socket connections using the same trusted session/token policy.
- Join each socket to a room scoped to its verified user ID.
- Emit only to the intended recipient room.
- Do not accept arbitrary room IDs from clients.
- Handle reconnects by fetching persisted notifications from the REST API.

## 9. Frontend implementation
- Tasks list with pending, in-progress, completed, and overdue filters.
- Create/edit task form and task detail view.
- Notification bell/count and notification center.
- Socket listener updates UI when a notification arrives.
- Fetch notifications on initial load/reconnect to recover missed events.
- Show due dates and clear task states.
- Include loading, empty, and error states.

## 10. Acceptance criteria
- Tasks can be created, assigned, updated, and completed.
- Tasks can be associated with companies or leads.
- Pending and overdue tasks can be viewed.
- Overdue behavior is consistent and completed tasks are excluded.
- All five required notification triggers generate records.
- Notifications are stored in MongoDB and delivered in real time to online recipients.
- Offline users can retrieve notifications later.
- Socket connections and notification reads enforce recipient authorization.
- Duplicate source events do not create duplicate notifications where retries are possible.

## 11. Delivery sequence
1. Implement Task and Notification schemas.
2. Implement task CRUD and role/ownership checks.
3. Implement notification persistence and REST listing/read APIs.
4. Configure Socket.IO and authenticated user rooms.
5. Connect lead assignment/status, intent, campaign, and due-date events.
6. Add a scheduled due-date reminder check.
7. Build task and notification UI.
8. Test online/offline delivery, recipient isolation, and duplicate event handling.

## 12. Completion checklist
- [ ] Task and Notification schemas.
- [ ] Task CRUD, filtering, and status handling.
- [ ] Overdue and reminder policy.
- [ ] Persistent notification APIs.
- [ ] Authenticated Socket.IO rooms.
- [ ] All five event triggers connected.
- [ ] Frontend task and notification experiences.
- [ ] Security and integration tests.
