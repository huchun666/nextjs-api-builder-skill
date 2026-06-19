# Authentication & Authorization

## Order of operations

1. Authenticate — who is the caller?
2. Authorize — can they perform this action on this resource?
3. Business logic

## Common patterns

### Session (NextAuth / Auth.js)

```typescript
import { auth } from "@/lib/auth";

const session = await auth();
if (!session?.user) {
  return jsonError("UNAUTHORIZED", "Authentication required", 401);
}
```

### JWT in header

```typescript
const token = request.headers.get("authorization")?.replace("Bearer ", "");
if (!token) return jsonError("UNAUTHORIZED", "Missing token", 401);
```

### Role checks

```typescript
if (session.user.role !== "admin") {
  return jsonError("FORBIDDEN", "Insufficient permissions", 403);
}
```

## Resource-level authorization

For update/delete, verify the user owns the resource or has admin role:

```typescript
const resource = await db.post.findUnique({ where: { id } });
if (!resource) return jsonError("NOT_FOUND", "Post not found", 404);
if (resource.authorId !== session.user.id && session.user.role !== "admin") {
  return jsonError("FORBIDDEN", "Cannot modify this resource", 403);
}
```

## Public vs protected routes

Document which endpoints are public. Apply auth wrapper consistently — prefer a shared `withAuth(handler)` helper in `lib/api/with-auth.ts`.
