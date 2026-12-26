# ADR-005: Two matching paths and phased delivery

## Status

Accepted product direction, 2026-12-26. The posting flow and its payment design remain planned later work; this record does not assert implementation.

## Context

The initial connection model lets Tutor Seekers discover existing Tutors and send requests. The product owner also wants Tutor Seekers to publish tutoring posts that Tutors can respond to, with Tutor-paid connections as a future revenue source.

## Decision

Support two matching paths and deliver discovery-based connections first. Add Tutor-Seeker-authored posts and Tutor-initiated responses later, outside the MVP. Preserve the existing free MVP boundary for the initial flow. Record Tutor-paid connection fees as the planned revenue direction for the posting flow, with the charging event, pricing, payment mechanism and response lifecycle TBD.

Detailed product rules are owned by the linked product and domain pages.

## Rationale

The product owner's requested sequence prioritizes the initial flow while retaining a later route to revenue through Tutor-paid connections on tutoring posts.

## Consequences

The initial connection feature must not depend on posts, Tutor applications, credits or payment integration. The existing request lifecycle applies only to that initial flow. The later flow requires its own reviewed lifecycle, contact-release and payment design before implementation. No change to the current database or API contract is implied by this product decision.

## References

- Product owner direction and authorization in the working conversation, 2026-12-26: document both matching paths, implement the initial flow first and create a KB pull request. No separate Jira decision record was supplied.
- [Product scope](../product/scope.md)
- [Monetization](../product/monetization.md)
- [Tutoring posts](../domain/job.md)
- [Connection requests](../domain/application.md)
- [Payment boundary](../domain/payment.md)
