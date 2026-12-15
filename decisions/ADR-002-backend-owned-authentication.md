# ADR-002: Backend-owned authentication

## Status

Accepted — TUTOR-4/TUTOR-5. Local authentication is implemented; activation and recovery are deferred.

## Context

The application needs username/password credentials, role-aware authorization and revocable sessions.

## Decision

The Spring Boot backend owns authentication rather than Supabase Auth. TUTOR-5 uses RSA-signed short-lived access JWTs and hashed, rotating refresh credentials with a persistent absolute session deadline; the frontend uses memory-only access tokens and an HttpOnly refresh cookie. See the canonical authentication contract for exact policy.

## Rationale and consequences

This design puts identity and revocation checks under application control. The backend is responsible for password hashing, session concurrency, cookie/CSRF protection and eventual OTP delivery. Production verification and key provisioning remain necessary. The exclusive local profile is a development boundary, not a production authentication policy.

## References

- [TUTOR-5](https://nguyenphon1003.atlassian.net/browse/TUTOR-5)
- [Authentication contract](../api/authentication.md)
- [Database schema](../database/schema.md)
