# Request Validation (Zod)

## Schema layout

Place schemas in `lib/validations/<resource>.ts` or next to the route:

```typescript
import { z } from "zod";

export const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
});

export const updateUserSchema = createUserSchema.partial();

export const userIdSchema = z.object({
  id: z.string().uuid(),
});

export const listUsersQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  sort: z.enum(["createdAt", "name"]).default("createdAt"),
});
```

## safeParse helper

```typescript
function parseOrThrow<T>(schema: z.ZodSchema<T>, input: unknown) {
  const result = schema.safeParse(input);
  if (!result.success) {
    throw new ValidationError(result.error.flatten());
  }
  return result.data;
}
```

Map Zod errors to client-friendly `details`:

```typescript
const details = result.error.issues.map((i) => ({
  field: i.path.join("."),
  message: i.message,
}));
```

## What to validate

| Input | Schema target |
|-------|---------------|
| POST/PUT body | `createSchema` / `updateSchema` |
| URL params | `idSchema` on `params` |
| Query string | `listQuerySchema` on search params or `req.query` |

Never trust client input. Validate even for internal admin routes.
