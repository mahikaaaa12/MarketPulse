# Authentication and User Management — System Architecture

## 1. Architectural responsibility
This module establishes the identity and authorization boundary for MarketPulse. It authenticates users, provides safe profile data, and supplies trusted identity/role information to all other backend modules.

## 2. Context and component view
```mermaid
flowchart LR
  U[User] --> R[React Login / Profile UI]
  R -->|HTTPS REST| API[Express API]
  API --> MW[Authentication Middleware]
  MW --> JWT[JWT Verification]
  MW --> AUTHZ[Role Authorization]
  AUTHZ --> C[Auth / User Controllers]
  C --> S[Authentication Service]
  S --> M[(MongoDB Users)]
  C --> R
```

## 3. Main components
| Component | Responsibility |
|---|---|
| React authentication context | Holds current safe user/session state and exposes login/logout actions |
| Protected route | Prevents unauthenticated users from navigating to protected pages |
| Express auth routes | Exposes registration, login, logout, current-user, and password endpoints |
| Authentication middleware | Verifies the token and establishes trusted request identity |
| Role authorization middleware | Checks the authenticated user's role against route policy |
| Auth service | Handles password verification, hashing, and token issuance |
| User model | Persists account identity, role, status, and timestamps |

## 4. Request flow
### Login
1. React submits email and password to `POST /api/auth/login`.
2. Express validates the payload.
3. Auth service loads the normalized email from MongoDB.
4. `bcrypt` verifies the submitted password against the stored hash.
5. A JWT is signed with configured expiry.
6. The API returns the token/session according to the selected storage strategy and a safe user object.
7. React stores session state and redirects to the authorized landing page.

### Protected request
1. The client sends the JWT using the configured transport.
2. Authentication middleware verifies signature and expiry.
3. The middleware establishes the user ID and trusted role from verified identity data/current account state.
4. Role middleware checks route permissions.
5. The controller applies record-level checks and performs the requested operation.

### Logout
The client clears its session. If server-side revocation is implemented, the API also invalidates the relevant session/token identifier.

## 5. Data architecture
**Collection: `users`**

| Field | Type | Constraints / notes |
|---|---|---|
| `name` | String | Required |
| `email` | String | Required, unique, lowercase |
| `passwordHash` | String | Required, select:false where appropriate |
| `role` | String | Required enum: Admin, Sales Manager, Sales Representative, Marketing Manager |
| `phone` | String | Optional |
| `isActive` | Boolean | Defaults to true |
| timestamps | Date | Mongoose timestamps |

Create a unique index on normalized email. Avoid embedding permissions as arbitrary client-editable data; role policy is defined by the application.

## 6. Authorization design
Use two layers:
- **Role-level authorization:** whether a role may call a function.
- **Record-level authorization:** whether the user may access the specific company, lead, task, or other record.

The Admin has application-wide access as described in the brief. Sales Manager, Sales Representative, and Marketing Manager permissions are constrained by their responsibilities and the policies defined in the relevant modules.

A role check in React is only a user-experience feature. The Express API must independently enforce authorization.

## 7. Security and reliability
- Hash passwords with `bcrypt`; never store or log plaintext credentials.
- Keep JWT secrets in environment variables.
- Use token expiry and reject malformed, expired, or invalid signatures.
- Prevent privilege escalation during registration and profile updates.
- Return generic login errors to reduce account enumeration.
- Validate MongoDB ObjectIds and request bodies.
- Apply centralized error handling and avoid returning sensitive fields.
- Use HTTPS in deployed environments.
- Configure CORS for the known client origin.
- Rate-limit public authentication endpoints as a deployment hardening measure.

## 8. Integration contracts
All protected modules consume the authenticated request identity. A controller should use the verified user ID and role from middleware, never a user ID or role supplied as authoritative by the browser.

Related modules:
- Company and Account Management: record access and ownership.
- Contact and Lead Management: lead assignment and sales visibility.
- Campaign Management: Marketing Manager access.
- Task Management and Notifications: task ownership and recipient identity.
- Analytics Dashboard: role-scoped aggregation.

## 9. Key architecture decisions and open policy choices
1. **Token transport:** choose secure HttpOnly cookies with CSRF protection, or a documented bearer-token approach. Keep the choice consistent across frontend and backend.
2. **Registration:** decide whether self-registration is enabled. The brief requires registration but does not define public role selection.
3. **Logout:** clearing a stateless token on the client does not revoke a copied token. Add server-side revocation only if immediate invalidation is required.
4. **Account deactivation:** inactive users must be denied access even if they possess an unexpired token.

## 10. Quality attributes
- **Security:** backend-first authentication and authorization.
- **Maintainability:** auth logic is isolated in middleware and services.
- **Reliability:** centralized errors and account-status checks.
- **Usability:** clear login failures, loading states, and role-aware navigation.

## 11. Detailed UML diagrams

### 11.1 Domain class diagram

```mermaid
classDiagram
 class User {
  +ObjectId id
  +String name
  +String email
  +String passwordHash
  +UserRole role
  +String phone
  +Boolean isActive
  +Date createdAt
  +Date updatedAt
 }
 class AuthController {
  +register(payload)
  +login(credentials)
  +logout(context)
  +getCurrentUser(userId)
  +updatePassword(userId,payload)
 }
 class AuthService {
  +registerUser(payload)
  +verifyCredentials(email,password)
  +issueToken(user)
  +changePassword(userId,payload)
 }
 class UserRepository {
  +findByEmail(email)
  +findById(id)
  +create(data)
  +update(id,changes)
 }
 class AuthMiddleware {
  +authenticate(request)
  +verifyToken(token)
 }
 class RoleAuthorization {
  +authorize(allowedRoles)
 }
 class AuthSession {
  +String tokenId
  +ObjectId userId
  +Date expiresAt
  +Date revokedAt
 }
 class UserRole {
  <<enumeration>>
  Admin
  SalesManager
  SalesRepresentative
  MarketingManager
 }
 AuthController --> AuthService
 AuthService --> UserRepository
 UserRepository --> User
 AuthMiddleware ..> AuthService
 RoleAuthorization ..> AuthMiddleware
 AuthSession "0..*" --> "1" User
 User --> UserRole
```

### 11.2 Login and protected-request sequence

```mermaid
sequenceDiagram
 autonumber
 actor User
 participant UI as React Client
 participant API as Express Auth Routes
 participant Service as Auth Service
 participant DB as MongoDB Users
 participant MW as Auth and Role Middleware
 User->>UI: Submit email and password
 UI->>API: POST /api/auth/login
 API->>Service: Validate and authenticate credentials
 Service->>DB: Find normalized email
 DB-->>Service: User record
 Service->>Service: Compare bcrypt hash and check account status
 alt Valid active account
  Service->>Service: Sign JWT with configured expiry
  Service-->>API: Token/session and safe user DTO
  API-->>UI: Authentication response
 else Invalid or inactive account
  Service-->>API: Generic authentication failure
  API-->>UI: Login error
 end
 UI->>API: Request protected resource
 API->>MW: Verify token and role policy
 MW-->>API: Trusted user identity and role
 API-->>UI: Authorized response or access error
```

### 11.3 Account lifecycle

```mermaid
stateDiagram-v2
 [*] --> Active: Account created
 Active --> Active: Login or profile update
 Active --> Inactive: Account deactivated
 Inactive --> Active: Account reactivated
 Active --> [*]: Deletion or archival policy
 Inactive --> [*]: Deletion or archival policy
 note right of Inactive
  Inactive users are denied access even
  when a previously issued JWT is unexpired.
 end note
```

### 11.4 UML constraints

- The API is authoritative for identity and role; client-side route guards are only a usability layer.
- Password hashes are never returned in user responses.
- Downstream modules must still apply record-level authorization after role checks.
- Token transport and server-side revocation follow the open decisions in Section 9.
