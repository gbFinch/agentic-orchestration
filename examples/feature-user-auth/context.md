# Project: User Authentication API

## Type
feature

## Description
Build a REST API authentication system supporting email/password login and JWT token management. The system should handle user registration, login, token refresh, and logout. It will be used as the auth layer for a Node.js/Express web application.

## Background
The application currently has no authentication. All endpoints are publicly accessible. We need to add auth before launching to production. The team chose JWT-based authentication over session-based for statelessness and scalability.

## Constraints
- Technology: Node.js, Express, PostgreSQL, TypeScript
- Must use bcrypt for password hashing
- JWT tokens must have configurable expiration (default: 15min access, 7d refresh)
- Must follow OWASP authentication best practices
- No third-party auth services (no Auth0, Firebase Auth, etc.)

## Existing Code/System
- Express app exists at `src/app.ts`
- PostgreSQL connection pool at `src/db/pool.ts`
- Existing middleware pattern at `src/middleware/`
- No existing user table or auth code

## Success Criteria
- Users can register with email and password
- Users can log in and receive access + refresh tokens
- Protected endpoints reject requests without valid tokens
- Tokens can be refreshed without re-login
- Passwords are never stored in plaintext
- Rate limiting on auth endpoints
