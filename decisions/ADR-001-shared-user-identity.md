# ADR-001: Shared identity and single role

## Status

Accepted — TUTOR-4; consumed by TUTOR-5.

## Context

Tutor and Tutor Seeker are mutually exclusive customer types; administrators support platform operation without a customer profile.

## Decision

Use a shared `app_user` identity with one role (`TUTOR`, `TUTOR_SEEKER`, `ADMIN`), separate customer profiles and normalized unique usernames and emails. Do not introduce a separate administrator identity or parent role.

## Rationale and consequences

A common identity provides one credential/session boundary; separate customer profiles keep role-specific data distinct. Services must enforce role/profile compatibility and protect administrator provisioning. Feature permissions and account-type transitions remain TBD. This describes design implications, not an independently recorded alternatives analysis.

## References

- [TUTOR-4](https://nguyenphon1003.atlassian.net/browse/TUTOR-4)
- [Database schema](../database/schema.md)
- [User domain](../domain/user.md)
