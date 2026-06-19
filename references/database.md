# Database Access

## Detect existing client

| Import pattern | ORM |
|----------------|-----|
| `@/lib/prisma`, `PrismaClient` | Prisma |
| `drizzle`, `@/db` | Drizzle |
| `knex`, `pg` | Raw SQL / Knex |

Reuse the project's singleton — never create a new `PrismaClient()` per request.

## Prisma CRUD examples

```typescript
// List with pagination
const [items, total] = await prisma.$transaction([
  prisma.user.findMany({ skip: (page - 1) * limit, take: limit, orderBy: { createdAt: "desc" } }),
  prisma.user.count(),
]);

// Create
const user = await prisma.user.create({ data: validated });

// Update
const updated = await prisma.user.update({ where: { id }, data: validated });

// Delete
await prisma.user.delete({ where: { id } });
```

## Error mapping

| DB error | HTTP response |
|----------|---------------|
| Unique constraint (P2002) | 409 CONFLICT |
| Record not found (P2025) | 404 NOT_FOUND |
| Foreign key violation | 400 BAD_REQUEST |

Wrap DB calls; map known errors to API errors. Log unexpected errors server-side only.

## Transactions

Use transactions when creating related records:

```typescript
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data: orderData });
  await tx.orderItem.createMany({ data: items.map((i) => ({ ...i, orderId: order.id })) });
  return order;
});
```

## Select only needed fields

Avoid `findMany()` without `select` on large tables. Exclude sensitive fields (password hashes, tokens) from responses.
