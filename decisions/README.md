# Architecture Decision Records

ADRs preserve accepted, cross-cutting decisions and their rationale. The owning domain, API, architecture and database pages define detailed rules and contracts. Jira and Confluence retain original decision and review evidence.

## Index

| ADR | Status |
| --- | --- |
| [ADR-001: Shared identity and single role](ADR-001-shared-user-identity.md) | Accepted |
| [ADR-002: Backend-owned authentication](ADR-002-backend-owned-authentication.md) | Accepted |
| [ADR-003: PostgreSQL and Flyway](ADR-003-postgresql-flyway.md) | Accepted |
| [ADR-004: Tutor approval and AI review boundary](ADR-004-tutor-approval-boundary.md) | Accepted |
| [ADR-005: Two matching paths and phased delivery](ADR-005-two-matching-paths.md) | Accepted |

These records summarize existing accepted decisions; they do not assert that all features are deployed.

## When to add an ADR

Record consequential decisions affecting multiple components, difficult-to-reverse choices or meaningful tradeoffs. Do not create ADRs for every ticket or copy detailed contracts.

Use `ADR-NNN-short-title.md` with Status (Proposed, Accepted or Superseded), Context, Decision, Rationale, Consequences and References. Include alternatives only when supported by the decision evidence; distinguish design implications from historically recorded rationale. Mark replaced decisions Superseded and link the replacement. Acceptance requires an explicit project decision, not merely a code change. Unresolved ADR lifecycle details remain TBD.
