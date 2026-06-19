# nextjs-api-builder

Cursor Agent Skill for building production-ready Next.js APIs.

Covers App Router Route Handlers and Pages Router API routes, with Zod validation, authentication, database access (Prisma/Drizzle), unified error handling, and OpenAPI documentation.

## Install

```bash
# Cursor (project)
npx skills add huchun666/nextjs-api-builder -y --agent cursor

# Cursor (global)
npx skills add huchun666/nextjs-api-builder -y --agent cursor -g
```

Replace `huchun666` with your GitHub username after publishing.

## Usage

In Cursor chat:

> Use nextjs-api-builder to create a paginated GET /api/posts endpoint

## Structure

```
├── SKILL.md           # Main skill instructions
├── references/        # Detailed guides (router, validation, auth, etc.)
└── evals/             # Test prompts for skill evaluation
```

## License

MIT
