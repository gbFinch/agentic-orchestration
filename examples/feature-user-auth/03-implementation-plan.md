---
agent: impl-plan
sequence: 3
references:
  - artifact: 02-architecture.md
    sections: ["Components", "Data Model", "Security Design"]
summary: "Breaks the authentication feature into 8 ordered implementation steps following TDD. Starts with database schema, then repository, token service, auth service, controller, middleware, rate limiting, and integration wiring. Each step is under 200 lines."
---

# Implementation Plan: User Authentication API

(Example artifact — abbreviated for template demonstration. A real artifact would contain the full detailed plan.)

## Implementation Steps

1. Database migration: Create users and refresh_tokens tables
2. UserRepository: CRUD operations for users table
3. TokenService: JWT generation, validation, refresh token management
4. AuthService: Registration, login, refresh, logout business logic
5. AuthController: HTTP endpoints with input validation
6. AuthMiddleware: Token validation middleware for protected routes
7. RateLimitMiddleware: IP-based rate limiting for auth endpoints
8. Integration: Wire all components into Express app, add routes
