---
name: nextjs-api-builder
description: >-
  Builds production-ready Next.js API routes with REST CRUD, Zod validation,
  authentication, database access, unified error handling, and OpenAPI docs.
  Use whenever the user wants to create, scaffold, or modify API endpoints,
  route handlers, pages/api routes, REST APIs, CRUD operations, backend routes
  in Next.js — even if they only say "add an API" or "create an endpoint"
  without mentioning Next.js explicitly.
---

# Next.js API Builder

Build consistent, production-ready APIs in Next.js (App Router and Pages Router).

## Before You Code

1. **Detect router style** — check for `app/` (App Router) vs `pages/api/` (Pages Router). If both exist, match the surrounding project; default to App Router for new work.
2. **Scan existing patterns** — read nearby route files for response shape, error format, auth middleware, and DB client usage. Match them.
3. **Confirm the endpoint** — path, HTTP methods, request/response shape, auth requirements, and data source before writing files.

## Workflow

```
Task Progress:
- [ ] Step 1: Choose router pattern (see references)
- [ ] Step 2: Define Zod schemas for request/response
- [ ] Step 3: Implement handler with auth + DB
- [ ] Step 4: Wire unified error handling
- [ ] Step 5: Add OpenAPI path entry
- [ ] Step 6: Verify types and edge cases
```

### Step 1: Router pattern

| Router | File location | Reference |
|--------|-------------|-----------|
| App Router | `app/api/<resource>/route.ts` | [references/app-router.md](references/app-router.md) |
| Pages Router | `pages/api/<resource>/index.ts` or `[id].ts` | [references/pages-router.md](references/pages-router.md) |

Export one handler per HTTP method. Use dynamic segments (`[id]`) for resource IDs.

### Step 2: Validation

Define Zod schemas before handlers. Validate body, query, and params separately.

See [references/validation.md](references/validation.md) for schemas, `safeParse` pattern, and field-error mapping.

### Step 3: Auth + database

- Apply auth at the top of each handler (or shared wrapper). See [references/auth.md](references/auth.md).
- Use the project's existing DB client (Prisma, Drizzle, etc.). See [references/database.md](references/database.md).
- Never expose internal errors or stack traces to clients.

### Step 4: Error handling

Use the unified response helpers and error codes from [references/error-handling.md](references/error-handling.md).

Standard success envelope:

```json
{ "data": <payload>, "meta": { "requestId": "..." } }
```

Standard error envelope:

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "...", "details": [...] } }
```

### Step 5: OpenAPI

After implementing, add the path to the project's OpenAPI spec. See [references/openapi.md](references/openapi.md).

### Step 6: Checklist

- [ ] All inputs validated with Zod
- [ ] Auth checked before business logic
- [ ] 404 for missing resources, 409 for conflicts
- [ ] Consistent JSON response shape
- [ ] No `any` on request payloads
- [ ] OpenAPI path documented
- [ ] DELETE/PUT return appropriate status (204 or 200 with body)

## CRUD conventions

| Method | Purpose | Success status |
|--------|---------|----------------|
| GET (list) | Paginated collection | 200 |
| GET (one) | Single resource by ID | 200 / 404 |
| POST | Create resource | 201 |
| PUT/PATCH | Full/partial update | 200 / 404 |
| DELETE | Remove resource | 204 / 404 |

List endpoints support `page`, `limit` (or `cursor`), and optional `sort` query params. Cap `limit` at 100.

## File naming

```
app/api/users/route.ts          → GET list, POST create
app/api/users/[id]/route.ts     → GET one, PUT, PATCH, DELETE
pages/api/users/index.ts        → GET list, POST
pages/api/users/[id].ts         → GET one, PUT, DELETE
```

## Additional resources

- [App Router handlers](references/app-router.md)
- [Pages Router handlers](references/pages-router.md)
- [Zod validation](references/validation.md)
- [Authentication](references/auth.md)
- [Database access](references/database.md)
- [Error handling](references/error-handling.md)
- [OpenAPI documentation](references/openapi.md)
