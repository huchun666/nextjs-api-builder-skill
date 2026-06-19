# Pages Router API Routes

## Basic structure

`pages/api/users/index.ts`:

```typescript
import type { NextApiRequest, NextApiResponse } from "next";

type ApiResponse<T> =
  | { data: T }
  | { error: { code: string; message: string; details?: unknown } };

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ApiResponse<unknown>>
) {
  switch (req.method) {
    case "GET":
      return handleList(req, res);
    case "POST":
      return handleCreate(req, res);
    default:
      res.setHeader("Allow", ["GET", "POST"]);
      return res.status(405).json({
        error: { code: "METHOD_NOT_ALLOWED", message: `Method ${req.method} not allowed` },
      });
  }
}
```

## Dynamic routes

`pages/api/users/[id].ts` — read ID from `req.query.id`.

```typescript
const id = req.query.id as string;
if (!id) {
  return res.status(400).json({
    error: { code: "VALIDATION_ERROR", message: "Missing id" },
  });
}
```

## Body parsing

Body is auto-parsed for JSON when `Content-Type` is `application/json`. For large payloads or raw streams, configure `export const config = { api: { bodyParser: false } }`.

## Status codes

```typescript
res.status(201).json({ data: created });
res.status(204).end(); // DELETE with no body
```

## Shared handler pattern

For complex routes, split by method into functions in the same file or `lib/api/handlers/users.ts`. Keep `handler` as a thin dispatcher.
