# Job Domain

## Status

**Post-MVP product domain:** Job postings are explicitly outside the MVP.

No job-posting feature implementation is confirmed by this page. MVP implementation must not depend on a Job entity or job-posting workflow.

## Planned matching path

A Tutor Seeker publishes a tutoring post describing a tutoring need. Tutors initiate applications or connection requests in response to the post. This reverses the initiation direction of the initial discovery flow, where the Tutor Seeker contacts an existing Tutor.

Deliver the initial discovery/connection flow first. Posting and Tutor-initiated responses remain planned later work. The planned revenue direction is Tutor-paid connection fees; the charging event, pricing and payment mechanism remain TBD in [Monetization](../product/monetization.md).

The response/acceptance lifecycle, contact-release rules and relationship to the existing connection-request model require a separate reviewed design. Existing MVP request expiry, cooldown, notifications and acceptance rules must not be assumed to apply to posting responses.

## To be defined

- Posting visibility, creator eligibility, editing, closure and deletion permissions
- Posting fields and validation
- Subject, level, location, schedule, and budget representation
- Draft, publication, closure, and archival lifecycle
- Discovery and visibility rules
- Relationship to applications and sessions
- Tutor response lifecycle, selection/acceptance and contact release
- Expiration and moderation rules

No job state machine or field schema is currently documented.

## Related domains

- [User](user.md)
- [Tutor](tutor.md)
- [Application](application.md)
- [Tutor connection and learning history](session.md)
- [Monetization](../product/monetization.md)

