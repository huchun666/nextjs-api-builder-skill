# OpenAPI Documentation

## Where to document

Check for existing spec: `openapi.yaml`, `openapi.json`, or `lib/openapi.ts`. Extend it — don't create a duplicate spec.

## Path entry template

```yaml
/users:
  get:
    summary: List users
    tags: [Users]
    parameters:
      - name: page
        in: query
        schema: { type: integer, default: 1 }
      - name: limit
        in: query
        schema: { type: integer, default: 20, maximum: 100 }
    responses:
      "200":
        description: Paginated user list
        content:
          application/json:
            schema:
              type: object
              properties:
                data:
                  type: array
                  items: { $ref: "#/components/schemas/User" }
  post:
    summary: Create user
    tags: [Users]
    requestBody:
      required: true
      content:
        application/json:
          schema: { $ref: "#/components/schemas/CreateUserInput" }
    responses:
      "201":
        description: User created
      "400":
        $ref: "#/components/responses/ValidationError"
      "409":
        $ref: "#/components/responses/Conflict"

/users/{id}:
  get:
    summary: Get user by ID
    parameters:
      - name: id
        in: path
        required: true
        schema: { type: string, format: uuid }
    responses:
      "200":
        description: User found
      "404":
        $ref: "#/components/responses/NotFound"
```

## Shared components

Define reusable schemas and error responses under `components`:

```yaml
components:
  schemas:
    User:
      type: object
      properties:
        id: { type: string, format: uuid }
        email: { type: string, format: email }
        name: { type: string }
    CreateUserInput:
      type: object
      required: [email, name]
      properties:
        email: { type: string, format: email }
        name: { type: string, minLength: 1 }
  responses:
    ValidationError:
      description: Invalid input
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorEnvelope"
```

## Code-first (optional)

If the project uses `zod-to-openapi` or similar, register routes in the registry alongside Zod schemas to keep spec and validation in sync.
