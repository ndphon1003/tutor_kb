# ADR-004: Tutor approval and AI review boundary

## Status

Accepted, amended 2026-12-30: manual administrator review is MVP; all AI features are post-MVP. Approved profile edits do not trigger re-approval; replacement CVs require separate review.

## Context

Tutor profiles and CVs must not expose private contact channels before an accepted connection. Future AI can assist validation but MVP review and final publication require human approval.

## Decision

Only administrator-approved profiles are eligible for discovery. The original CV remains private and only the approved sanitized version may be published. Approved Tutors retain visibility when editing. The current sanitized CV stays published until a separately reviewed replacement is accepted; rejection preserves it. TUTOR-4 establishes manual-review states, CV version metadata and approval events; it defers AI-specific states, findings and persistence.

## Rationale and consequences

Human approval preserves the final publication boundary, while versioning separates approved output from new submissions. The AI integration requires a reviewed implementation design for its additional states and data, with failure handled safely. The amended decision explicitly defers AI review and AI recommendations beyond MVP; neither can block MVP release. Preserve private originals, safe sanitized copies and human approval.

## References

- [TUTOR-4](https://nguyenphon1003.atlassian.net/browse/TUTOR-4)
- [Tutor domain](../domain/tutor.md)
- [AI CV review](../architecture/ai-cv-review.md)
- [Database schema](../database/schema.md)
