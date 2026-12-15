# ADR-003: PostgreSQL and Flyway

## Status

Accepted — TUTOR-4. Live deployment remains unverified.

## Context

The backend needs a reproducible relational persistence foundation with controlled schema changes and runtime privileges.

## Decision

Use Supabase PostgreSQL, versioned Flyway SQL migrations in the private `tutor` schema, Hibernate schema validation and restricted runtime privileges separate from migration ownership.

## Rationale and consequences

Source-controlled migrations make schema changes reviewable and repeatable; validation detects mapping drift without allowing Hibernate to manage the schema. Applied shared-environment migrations must not be rewritten. Deployment preflight, privileges, approved catalog data and live migration verification remain necessary.

## References

- [TUTOR-4](https://nguyenphon1003.atlassian.net/browse/TUTOR-4)
- [Database schema](../database/schema.md)
- [Migration guide](https://github.com/ndphon1003/tutor_backend/blob/main/docs/database-migrations.md)
