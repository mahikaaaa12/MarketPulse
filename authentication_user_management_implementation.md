# Authentication and User Management — Implementation Plan

## 1. Objective and scope
Implement secure registration, login, logout, profile management, password changes, protected routes, and role-based authorization for MarketPulse.

Supported roles from the project brief:
- `Admin`
- `Sales Manager`
- `Sales Representative`
- `Marketing Manager`

The backend is authoritative for authentication and permissions. Frontend route guards improve navigation but do not replace API authorization.

## 2. Dependencies
- MERN stack: React, Node.js, Express.js, MongoDB, Mongoose.
- JWT for authentication and `bcrypt` for password hashing.
- Shared backend error handling, validation, and environment configuration.
- User model is referenced by leads, campaigns, tasks, and notifications.

## 3. Data model
Create a `User` Mongoose model with:
- `name` (required)
- `email` (required, unique, normalized to lowercase)
- `passwordHash` (required; never return in API responses)
- `role` (required enum of the four supported roles)
- profile fields needed by the profile page, such as `phone` (optional)
- `isActive` (boolean; supports account deactivation)
- timestamps (`createdAt`, `updatedAt`)

Do not store plaintext passwords. Do not accept `passwordHash` from client input.

## 4. Backend implementation
### 4.1 Suggested files
```text
backend/
  models/User.js
  controllers/authController.js
  controllers/userController.js
  routes/authRoutes.js
  routes/userRoutes.js
  middleware/authenticate.js
  middleware/authorizeRoles.js
  services/authService.js
  utils/token.js
  validators/authValidators.js
```

### 4.2 Registration
1. Validate name, email, and password.
2. Normalize email and check for an existing account.
3. Hash the password with `bcrypt` using an appropriate work factor configured for the deployment environment.
4. Create the user with an allowed role.
5. Return a safe user representation and authentication token if the application's registration policy permits it.

**Role assignment safeguard:** public registration must not allow a caller to choose `Admin`, `Sales Manager`, or `Marketing Manager`. The project owner should decide whether public registration is enabled and which default role is assigned. Privileged roles should be assigned by an authorized administrator.

### 4.3 Login and token validation
1. Find the user by normalized email.
2. Reject missing, inactive, or invalid-credential accounts with a generic authentication error.
3. Compare the submitted password with `passwordHash`.
4. Issue a signed JWT containing only necessary identity claims, such as user ID and role.
5. Configure signing secret and expiry through environment variables; never commit secrets.

The authentication middleware must verify signature and expiry, load or validate the current user, and attach a trusted user identity to the request. Do not trust role values sent in request bodies or headers.

### 4.4 Logout and password changes
- If using stateless short-lived JWTs, logout clears the client-held token. If immediate server-side revocation is required, introduce a token/session revocation mechanism and document its storage and expiry policy.
- For password change, require the current password, validate the new password, hash it, and update the stored hash. Consider invalidating existing sessions after a password change.

### 4.5 Profile and user administration
- Users may view and update only permitted profile fields on their own profile.
- Admin-only user administration supports listing users, creating/updating/deactivating accounts, and assigning roles.
- Prevent users from elevating their own role or changing protected account fields through profile endpoints.

## 5. API contract
| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public, subject to registration policy | Register an allowed account |
| POST | `/api/auth/login` | Public | Authenticate and issue JWT |
| POST | `/api/auth/logout` | Authenticated | End client session / revoke session if implemented |
| GET | `/api/auth/me` | Authenticated | Return current safe user profile |
| PUT | `/api/auth/change-password` | Authenticated | Change password |
| GET | `/api/users` | Admin | List users |
| POST | `/api/users` | Admin | Create user |
| PUT | `/api/users/:id` | Admin | Update user and role |
| PATCH | `/api/users/:id/status` | Admin | Activate/deactivate account |
| GET | `/api/users/:id` | Admin or permitted self-access | Get safe user details |

Use consistent JSON responses and HTTP status codes. Never return password hashes or JWT signing secrets.

## 6. Frontend implementation
- Build Login, Register (if enabled), Profile, and Admin User Management pages.
- Add an authentication context/provider that stores the safe user state and manages login/logout.
- Use Axios or Fetch with a shared API client. Attach the token using the selected secure storage strategy.
- Add `ProtectedRoute` and role-aware navigation components.
- On application startup, validate the session through `/api/auth/me`; handle expired or invalid tokens by clearing local session state and redirecting to login.
- Provide field-level validation, loading indicators, success messages, and useful authentication errors.

For a production deployment, prefer an appropriately configured secure, HttpOnly cookie strategy with CSRF protections where applicable. If the educational implementation uses browser storage for a bearer token, document the XSS exposure and keep token lifetime limited.

## 7. Authorization matrix
| Capability | Admin | Sales Manager | Sales Representative | Marketing Manager |
|---|---:|---:|---:|---:|
| Manage users and roles | Yes | No | No | No |
| View application-wide users | Yes | No | No | No |
| Access own profile | Yes | Yes | Yes | Yes |
| Access other modules | According to module policy | According to module policy | Assigned records | Campaign functions |

The remaining module documents define detailed record-level access. Enforce both role permissions and ownership/assignment restrictions.

## 8. Configuration
Example environment variables (names may be adapted consistently):
```env
MONGODB_URI=
JWT_SECRET=
JWT_EXPIRES_IN=
BCRYPT_ROUNDS=
CLIENT_ORIGIN=
```
Keep `.env` out of version control and provide `.env.example` with blank or safe placeholder values.

## 9. Acceptance criteria and tests
- Valid registration follows the configured role policy.
- Duplicate email registration is rejected.
- Passwords are hashed and never exposed.
- Valid login returns a usable token; invalid credentials are rejected.
- Expired, malformed, and tampered tokens are rejected.
- Unauthenticated requests cannot access protected APIs.
- Users cannot grant themselves a privileged role.
- Each role is denied endpoints outside its permissions.
- Profile updates cannot alter protected fields.
- Password changes require the current password.
- Logout clears the client session; revocation behavior matches the chosen token strategy.

## 10. Delivery sequence
1. Define the User schema and role enum.
2. Implement validation, password hashing, and auth service.
3. Implement register/login/current-user/password endpoints.
4. Add authentication and role middleware.
5. Implement admin user-management APIs.
6. Build React auth context, route guards, and pages.
7. Test authentication and role boundaries with Postman and frontend tests.
8. Document token storage, expiry, registration policy, and logout semantics.

## 11. Completion checklist
- [ ] User schema and indexes created.
- [ ] Registration policy and privileged-role assignment implemented.
- [ ] Password hashing and JWT verification tested.
- [ ] Backend authorization enforced on every protected route.
- [ ] Frontend protected routes and role-aware navigation implemented.
- [ ] User administration and profile flows tested.
- [ ] No secrets or password hashes exposed.
