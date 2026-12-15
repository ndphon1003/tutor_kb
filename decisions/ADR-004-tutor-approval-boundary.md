# ADR-004: Tutor approval and AI review boundary

## Status

Accepted product target and TUTOR-4 persistence boundary; approval services and AI integration remain unimplemented.

## Context

Tutor profiles and CVs must not expose private contact channels before an accepted connection. AI can assist validation but final publication requires human approval.

## Decision

Only administrator-approved profiles are eligible for discovery. The original CV remains private and only the approved sanitized version may be published. TUTOR-4 establishes manual-review states, CV version metadata and approval events; it defers AI-specific states, findings and persistence.

## Rationale and consequences

Human approval preserves the final publication boundary, while versioning separates approved output from new submissions. The AI integration requires a reviewed implementation design for its additional states and data, with failure handled safely. This ADR does not remove AI review from the confirmed MVP.

## References

- [TUTOR-4](https://nguyenphon1003.atlassian.net/browse/TUTOR-4)
- [Tutor domain](../domain/tutor.md)
- [AI CV review](../architecture/ai-cv-review.md)
- [Database schema](../database/schema.md)
