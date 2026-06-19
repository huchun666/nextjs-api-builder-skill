# Unified Error Handling

## Error codes

| Code | Status | When |
|------|--------|------|
| `VALIDATION_ERROR` | 400 | Zod / invalid input |
| `UNAUTHORIZED` | 401 | Missing/invalid auth |
| `FORBIDDEN` | 403 | Auth ok but not allowed |
| `NOT_FOUND` | 404 | Resource missing |
| `CONFLICT` | 409 | Duplicate / state conflict |
| `METHOD_NOT_ALLOWED` | 405 | Wrong HTTP method |
| `INTERNAL_ERROR` | 500 | Unexpected failure |

## App Router wrapper

```typescript
// lib/api/handle-api.ts
export async function handleApi(fn: () => Promise<Response>): Promise<Response> {
  try {
    return await fn();
  } catch (err) {
    if (err instanceof ValidationError) {
      return jsonError("VALIDATION_ERROR", err.message, 400, err.details);
    }
    console.error(err);
    return jsonError("INTERNAL_ERROR", "An unexpected error occurred", 500);
  }
}
```

Usage:

```typescript
export async function POST(request: NextRequest) {
  return handleApi(async () => {
    const body = parseOrThrow(createSchema, await request.json());
    const data = await createUser(body);
    return jsonOk(data, 201);
  });
}
```

## Pages Router wrapper

```typescript
export function withErrorHandler(
  handler: (req: NextApiRequest, res: NextApiResponse) => Promise<void>
) {
  return async (req: NextApiRequest, res: NextApiResponse) => {
    try {
      await handler(req, res);
    } catch (err) {
      if (err instanceof ValidationError) {
        return res.status(400).json({ error: { code: "VALIDATION_ERROR", message: err.message, details: err.details } });
      }
      console.error(err);
      return res.status(500).json({ error: { code: "INTERNAL_ERROR", message: "An unexpected error occurred" } });
    }
  };
}
```

## Logging

Log `requestId`, user ID, and error stack server-side. Never return stack traces in JSON responses.
