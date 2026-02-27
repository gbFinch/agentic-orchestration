---
agent: spec
sequence: 1
references: []
summary: "Defines a REST API authentication system supporting email/password registration, JWT-based login with access/refresh tokens, and token management. Covers 8 functional requirements, 6 non-functional requirements, and 10 acceptance criteria targeting Node.js/Express with PostgreSQL."
---

# Specification: User Authentication API

## Overview
A REST API authentication system for a Node.js/Express application using JWT tokens and PostgreSQL. Supports user registration, login, token refresh, and logout with OWASP-compliant security practices.

## Goals
- Provide stateless authentication via JWT access and refresh tokens
- Secure user credential storage with bcrypt hashing
- Enable token lifecycle management (issue, refresh, revoke)
- Protect application endpoints with authentication middleware

## Non-Goals
- Social login (OAuth providers)
- Multi-factor authentication
- User profile management beyond basic registration
- Session-based authentication
- Third-party auth service integration

## Functional Requirements

- **FR-1**: User registration via POST /api/auth/register with email, password, and name. Returns user ID and access/refresh token pair.
- **FR-2**: User login via POST /api/auth/login with email and password. Returns access/refresh token pair.
- **FR-3**: Token refresh via POST /api/auth/refresh with refresh token. Returns new access/refresh token pair and invalidates the old refresh token.
- **FR-4**: User logout via POST /api/auth/logout with access token. Invalidates all refresh tokens for the user.
- **FR-5**: Authentication middleware that validates access tokens on protected routes. Returns 401 for missing/invalid/expired tokens.
- **FR-6**: Password validation enforcing minimum 8 characters, at least 1 uppercase, 1 lowercase, 1 digit, 1 special character.
- **FR-7**: Email uniqueness enforcement — registration with an existing email returns 409 Conflict.
- **FR-8**: Refresh token rotation — each refresh issues a new refresh token and invalidates the previous one.

## Non-Functional Requirements

- **NFR-1**: Passwords hashed with bcrypt, minimum 12 salt rounds.
- **NFR-2**: Access token expiration: 15 minutes (configurable via environment variable).
- **NFR-3**: Refresh token expiration: 7 days (configurable via environment variable).
- **NFR-4**: Rate limiting: max 5 failed login attempts per IP per 15-minute window. Returns 429 after exceeded.
- **NFR-5**: API response time under 200ms for p95 on auth endpoints.
- **NFR-6**: All auth endpoints must use HTTPS in production (enforced via middleware).

## Acceptance Criteria

- **AC-1**: POST /api/auth/register with valid email/password/name returns 201 with `{ userId, accessToken, refreshToken }`.
- **AC-2**: POST /api/auth/register with duplicate email returns 409 with error message.
- **AC-3**: POST /api/auth/login with correct credentials returns 200 with `{ accessToken, refreshToken }`.
- **AC-4**: POST /api/auth/login with incorrect password returns 401 with generic error (no password hint).
- **AC-5**: GET /api/profile with valid access token returns 200 with user data.
- **AC-6**: GET /api/profile without token returns 401.
- **AC-7**: GET /api/profile with expired token returns 401 with "token expired" indicator.
- **AC-8**: POST /api/auth/refresh with valid refresh token returns 200 with new token pair.
- **AC-9**: POST /api/auth/refresh with previously used (rotated) refresh token returns 401 and invalidates all user tokens (security measure).
- **AC-10**: After 5 failed login attempts from the same IP within 15 minutes, the 6th attempt returns 429.

## Open Questions
None — all requirements are specified.
