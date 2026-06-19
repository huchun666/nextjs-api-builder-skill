# App Router Route Handlers

## Basic structure

```typescript
import { NextRequest } from "next/server";
import { z } from "zod";

export async function GET(request: NextRequest) {
  // ...
  return Response.json({ data: result });
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  // validate, auth, db...
  return Response.json({ data: created }, { status: 201 });
}
```

## Dynamic routes

`app/api/users/[id]/route.ts`:

```typescript
import { NextRequest } from "next/server";

type RouteContext = { params: Promise<{ id: string }> };

export async function GET(request: NextRequest, context: RouteContext) {
  const { id } = await context.params;
  // ...
}
```

## Query params

```typescript
const page = Number(request.nextUrl.searchParams.get("page") ?? "1");
const limit = Math.min(Number(request.nextUrl.searchParams.get("limit") ?? "20"), 100);
```

## Response helpers

```typescript
function jsonOk<T>(data: T, status = 200) {
  return Response.json({ data }, { status });
}

function jsonError(code: string, message: string, status: number, details?: unknown) {
  return Response.json({ error: { code, message, details } }, { status });
}
```

Prefer shared helpers from the project; place new ones in `lib/api/response.ts` if missing.

## Route segment config (optional)

```typescript
export const dynamic = "force-dynamic"; // when auth/session required
export const runtime = "nodejs";      // when using native Node APIs
```

## Middleware interaction

Routes under `app/api/` may be protected by `middleware.ts`. Check `matcher` config — don't duplicate auth logic that middleware already enforces.
