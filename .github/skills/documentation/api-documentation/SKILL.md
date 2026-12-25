---
name: api-documentation
description: API documentation standards using OpenAPI/Swagger, including endpoints, authentication, examples, and error handling
license: Apache-2.0
---

# API Documentation Skill

## Purpose

Provides comprehensive API documentation that enables developers to quickly understand and integrate with APIs through clear examples, authentication guidance, and error handling.

## Rules

### OpenAPI/Swagger Specification

**MUST USE OpenAPI 3.0+:**
```yaml
openapi: 3.0.0
info:
  title: Hack23 API
  version: 1.0.0
  description: Cybersecurity services API
  contact:
    email: api@hack23.com
  license:
    name: Apache 2.0
    url: https://www.apache.org/licenses/LICENSE-2.0.html

# Public spec lists production only; staging/internal hosts belong in a
# separate, access-controlled spec (never in published documentation)
servers:
  - url: https://api.hack23.com/v1
    description: Production

paths:
  /users:
    get:
      summary: List users
      operationId: listUsers
      tags: [Users]
      description: Returns personal data (email). Requires the users:read scope (admin only).
      security:
        - oauth2: [users:read]
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 20
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '429':
          $ref: '#/components/responses/TooManyRequests'
    post:
      summary: Create user
      operationId: createUser
      tags: [Users]
      security:
        - oauth2: [users:write]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserCreate'
      responses:
        '201':
          description: Created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          description: Request body failed schema validation
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '429':
          $ref: '#/components/responses/TooManyRequests'

components:
  responses:
    Unauthorized:
      description: Missing or invalid access token
    Forbidden:
      description: Token lacks the required scope
    TooManyRequests:
      description: Rate limit exceeded
      headers:
        Retry-After:
          schema:
            type: integer

  schemas:
    User:
      type: object
      additionalProperties: false
      required: [id, email]
      properties:
        id:
          type: string
          format: uuid
          readOnly: true
        email:
          type: string
          format: email
          maxLength: 254
        name:
          type: string
          minLength: 1
          maxLength: 100
        createdAt:
          type: string
          format: date-time
          readOnly: true

    # Separate input schema: only client-settable fields (prevents mass
    # assignment of id, createdAt, roles, etc.)
    UserCreate:
      type: object
      additionalProperties: false
      required: [email, name]
      properties:
        email:
          type: string
          format: email
          maxLength: 254
        name:
          type: string
          minLength: 1
          maxLength: 100
  
  securitySchemes:
    oauth2:
      type: oauth2
      flows:
        clientCredentials:
          tokenUrl: https://auth.hack23.com/oauth2/token
          scopes:
            users:read: Read user accounts (contains personal data)
            users:write: Create user accounts
```

**Security rules for documented endpoints:**
- MUST declare an authorization scope per operation (least privilege), not only authentication
- MUST document `401`, `403` and `429` responses for every protected endpoint
- MUST bound pagination parameters (`minimum: 1`, `maximum: 100`)
- Endpoints returning personal data (PII) MUST require a dedicated scope, return only the fields needed, and be flagged in the description
- Schemas MUST be strict: `additionalProperties: false`, `maxLength`/`maximum` bounds, and `readOnly` on server-generated fields
- Write operations MUST use a separate input schema (e.g. `UserCreate`) containing only client-settable fields (prevents mass assignment)
- The published spec MUST list only public production servers; never staging, internal or pre-production hosts

### API Reference Structure

**MUST INCLUDE:**
```markdown
1. Overview & Getting Started
   - What the API does
   - Base URL
   - Authentication
   - Rate limits
   - Quick start example

2. Authentication
   - How to obtain credentials
   - How to authenticate requests
   - Token refresh process
   - Security best practices

3. Endpoints
   - HTTP method and path
   - Description
   - Request parameters
   - Request body schema
   - Response schema
   - Error responses
   - Code examples

4. Error Handling
   - Error code list
   - Error response format
   - Common errors
   - Troubleshooting

5. SDKs & Libraries
   - Official SDK links only (signed releases, pinned versions, provenance/checksums)
   - No third-party/community libraries unless security-reviewed and labelled "unofficial"
   - Code samples

6. Changelog
   - Version history
   - Breaking changes
   - Migration guides
```

### Code Examples

**MUST PROVIDE examples in:**
- cURL
- JavaScript/Node.js
- Python
- (Other popular languages as needed)

**Example:**
```markdown
## Create User

`POST /users`

Creates a new user account.

### Request Body
```json
{
  "email": "user@example.com",
  "name": "John Doe"
}
```

### Example Request (cURL)
```bash
curl -X POST https://api.hack23.com/v1/users \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","name":"John Doe"}'
```

### Example Request (JavaScript)
```javascript
const response = await fetch('https://api.hack23.com/v1/users', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    name: 'John Doe'
  })
});
const user = await response.json();
```

### Response (201 Created)
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2026-02-06T10:00:00Z"
}
```
```

### Error Documentation

**Standard Error Format:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address"
      }
    ],
    "requestId": "req_123456",
    "timestamp": "2026-02-06T10:00:00Z"
  }
}
```

## Related Policies

- [Secure Development SKILL](../../security/secure-development/SKILL.md)
- [Documentation Portfolio SKILL](../../architecture/documentation-portfolio/SKILL.md)

## Related Documentation

- [simon-moon Agent](../../../agents/simon-moon.md)

## Tools

- Swagger UI
- ReDoc
- Postman
- Insomnia
