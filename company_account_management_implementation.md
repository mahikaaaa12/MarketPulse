# Company and Account Management — Implementation Plan

## 1. Objective
Create the centralized account database for potential customer companies. Users must be able to create, view, update, archive/delete, search, filter, sort, and paginate company records.

## 2. Data model
Create a `Company` Mongoose model with:
- `name` (required)
- `website`
- `industry`
- `location` (city/country or a structured object if consistently implemented)
- `employeeCount`
- `annualRevenue`
- `companySize` (`Small`, `Medium`, `Large`)
- `status` (`Prospect`, `Customer`, `Inactive`)
- `intentScore` (number, backend-maintained, 0–100; default 0)
- optional `createdBy` and/or `owner` user reference if record ownership is used
- timestamps

The brief describes employee count and annual revenue as approximate/estimated values. Validate numeric fields as non-negative. Do not allow clients to directly set `intentScore`; Module 5 owns its calculation.

## 3. Suggested backend structure
```text
backend/
  models/Company.js
  controllers/companyController.js
  routes/companyRoutes.js
  services/companyService.js
  validators/companyValidators.js
```

Keep route definitions thin. Controllers handle HTTP concerns; services contain query construction and business rules.

## 4. API implementation
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/companies` | List with search, filters, sorting, pagination |
| POST | `/api/companies` | Create company |
| GET | `/api/companies/:id` | Get company details |
| PUT | `/api/companies/:id` | Update editable company fields |
| DELETE | `/api/companies/:id` | Delete or archive according to chosen policy |
| PATCH | `/api/companies/:id/status` | Update account status, if implemented separately |

### List query parameters
- `search`: company-name search
- `industry`
- `location`
- `companySize`
- `status`
- `sortBy`: allow-listed values such as `name`, `intentScore`, `annualRevenue`, `createdAt`
- `sortOrder`: `asc` or `desc`
- `page`
- `limit`

Build a MongoDB filter from validated, allow-listed parameters. Never pass raw client query objects directly into MongoDB operators. Apply server-side pagination and return `items`, `page`, `limit`, `totalItems`, and `totalPages`.

## 5. Backend workflow
### Create
1. Authenticate the user and check the role's company-creation permission.
2. Validate required fields and enum values.
3. Normalize values such as website and industry consistently.
4. Create the company with `intentScore = 0`.
5. Return the created company.

### List
1. Validate pagination bounds and sorting fields.
2. Build a filter from supported query parameters.
3. Apply role/ownership constraints if the application uses record assignment.
4. Execute count and paginated query.
5. Return stable sorting (add `_id` as a tie-breaker).

### Details and update
- Validate the ObjectId.
- Check access to the company.
- Return the company plus associated information through explicit related endpoints or controlled population.
- Allow updates only to editable company fields.
- Reject client attempts to modify server-owned intent score fields.

### Delete/archive
The brief permits deletion or archiving. Prefer archive/status change when preserving activity history is important. If hard deletion is selected, define what happens to contacts, leads, activities, and campaign associations before enabling it.

## 6. Frontend implementation
Create:
- Companies listing page with table, search, filters, sorting, pagination.
- Add/Edit Company form.
- Company Details page with company profile and intent score display.
- Archive/delete confirmation.
- Loading, empty, error, and success states.

Use debounced name search where appropriate. Keep filter state reflected in the API query. Refresh or update the list after successful mutations.

## 7. Indexing and performance
Recommended indexes:
- text or normalized-name index for company search (choose the query approach before defining the index)
- `{ industry: 1 }`
- `{ location: 1 }` or structured location fields
- `{ companySize: 1, status: 1 }`
- `{ intentScore: -1 }`
- `{ annualRevenue: -1 }`

Avoid creating redundant indexes without measuring query patterns. Confirm that compound indexes match the actual filters and sorts.

## 8. Acceptance criteria
- Company creation persists to MongoDB and appears in the list.
- Details and updates return the correct record.
- Archive/delete behavior is consistent with the chosen retention policy.
- Search by name works against backend data.
- Industry, location, size, and status filters can be combined.
- Sorting by intent score and revenue works server-side.
- Pagination metadata and boundaries are correct.
- Invalid ObjectIds and invalid enum/numeric values return meaningful errors.
- Non-permitted users cannot view or modify unauthorized records.
- Client-supplied intent scores are ignored or rejected.

## 9. Delivery sequence
1. Agree on company fields and deletion/archive policy.
2. Implement schema, validation, and indexes.
3. Implement CRUD service/controller/routes.
4. Add search, filter, sort, and pagination.
5. Add role and record-access checks.
6. Build list, form, and details UI.
7. Test combined query parameters and mutation flows using Postman.
8. Integrate Module 5 score updates into the company record.

## 10. Completion checklist
- [ ] Company schema, validation, and indexes.
- [ ] CRUD and archive/delete policy.
- [ ] Server-side search, filters, sorting, and pagination.
- [ ] Role/record access enforcement.
- [ ] React list, form, and details pages.
- [ ] Intent score is read-only to normal company API clients.
