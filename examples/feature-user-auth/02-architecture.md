---
agent: architecture
sequence: 2
references:
  - artifact: 01-spec.md
    sections: ["Functional Requirements", "Non-Functional Requirements"]
summary: "Defines a layered architecture with AuthController, AuthService, UserRepository, and TokenService components. Uses JWT with RS256 signing, bcrypt for passwords, and PostgreSQL for user/token storage. Includes auth middleware and rate limiting middleware."
---

# Architecture: User Authentication API

## Architecture Overview
The authentication system follows a layered architecture pattern within the existing Express application:

```
Request → Rate Limiter → Auth Middleware → Controller → Service → Repository → PostgreSQL
```

## Components

### AuthController (`src/controllers/auth.controller.ts`)
- Handles HTTP request/response for auth endpoints
- Input validation and sanitization
- Delegates to AuthService
- Routes: POST /register, POST /login, POST /refresh, POST /logout

### AuthService (`src/services/auth.service.ts`)
- Core authentication business logic
- Coordinates between UserRepository and TokenService
- Handles registration, login, refresh, and logout flows

### UserRepository (`src/repositories/user.repository.ts`)
- Database access for users table
- CRUD operations: create, findByEmail, findById

### TokenService (`src/services/token.service.ts`)
- JWT token generation and validation
- Refresh token storage and rotation
- Token invalidation (single and bulk)

### AuthMiddleware (`src/middleware/auth.middleware.ts`)
- Express middleware for protected routes
- Validates access token from Authorization header
- Attaches user data to request object

### RateLimitMiddleware (`src/middleware/rate-limit.middleware.ts`)
- IP-based rate limiting for auth endpoints
- Uses in-memory store (suitable for single-instance, PostgreSQL-backed for multi-instance)

## Data Model

### users table
| Column | Type | Constraints |
|--------|------|------------|
| id | UUID | PK, default gen_random_uuid() |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| name | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL, default NOW() |
| updated_at | TIMESTAMP | NOT NULL, default NOW() |

### refresh_tokens table
| Column | Type | Constraints |
|--------|------|------------|
| id | UUID | PK, default gen_random_uuid() |
| user_id | UUID | FK → users.id, NOT NULL |
| token_hash | VARCHAR(255) | NOT NULL, INDEX |
| expires_at | TIMESTAMP | NOT NULL |
| revoked | BOOLEAN | NOT NULL, default false |
| created_at | TIMESTAMP | NOT NULL, default NOW() |

## Technology Choices

| Choice | Selected | Alternatives Considered | Rationale |
|--------|----------|------------------------|-----------|
| Token signing | RS256 (asymmetric) | HS256 (symmetric) | Allows token verification without secret key distribution |
| Password hashing | bcrypt (12 rounds) | argon2, scrypt | Required by constraints; well-supported in Node.js ecosystem |
| Token storage | PostgreSQL | Redis | Uses existing database; refresh tokens need persistence |
| Rate limiting | express-rate-limit | custom implementation | Battle-tested, configurable, supports custom stores |

## Security Design

- Refresh tokens stored as SHA-256 hashes (never plaintext)
- Refresh token rotation: old token invalidated when new one issued
- Reuse detection: if a revoked refresh token is used, ALL tokens for that user are invalidated
- Access tokens are short-lived (15min) and not stored server-side
- Password timing-safe comparison via bcrypt.compare()
- Generic error messages on auth failure (no user enumeration)
