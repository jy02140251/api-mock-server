# API Mock Server

Instant mock API server from OpenAPI/Swagger specification with auto-generated realistic fake data.

## Features

- Parse OpenAPI 3.0/Swagger 2.0 specs
- Auto-generate realistic fake data
- Hot reload on spec changes
- Request validation
- Custom response handlers
- Proxy to real API
- Record and replay

## Installation

```bash
npm install -g api-mock-server
# or
npx api-mock-server
```

## Quick Start

```bash
# From OpenAPI spec
api-mock openapi.yaml

# From URL
api-mock https://api.example.com/openapi.json

# Custom port
api-mock openapi.yaml --port 4000
```

## Programmatic Usage

```typescript
import { createMockServer } from 'api-mock-server';

const server = await createMockServer({
  spec: './openapi.yaml',
  port: 3000,
  
  // Custom handlers
  handlers: {
    'GET /users': (req) => {
      return { users: [{ id: 1, name: 'John' }] };
    },
  },
  
  // Middleware
  middleware: [
    (req, res, next) => {
      console.log(`${req.method} ${req.path}`);
      next();
    },
  ],
});

// Start server
await server.start();

// Stop server
await server.stop();
```

## Fake Data Generation

Based on schema types and formats:

| Type | Format | Example |
|------|--------|---------|
| string | email | `john@example.com` |
| string | uri | `https://example.com` |
| string | uuid | `550e8400-e29b-41d4-a716-446655440000` |
| string | date | `2026-01-15` |
| string | date-time | `2026-01-15T10:30:00Z` |
| integer | - | `42` |
| number | - | `3.14` |
| boolean | - | `true` |

### Custom Faker

```typescript
createMockServer({
  spec: './openapi.yaml',
  faker: {
    'User.name': () => faker.person.fullName(),
    'User.avatar': () => faker.image.avatar(),
  },
});
```

## Proxy Mode

```typescript
createMockServer({
  spec: './openapi.yaml',
  proxy: {
    target: 'https://api.example.com',
    // Mock only undefined routes
    fallback: true,
  },
});
```

## Record & Replay

```bash
# Record real API responses
api-mock openapi.yaml --record --proxy https://api.example.com

# Replay recorded responses
api-mock openapi.yaml --replay ./recordings
```

## License

MIT