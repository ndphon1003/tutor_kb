# Connection Management API

## Implementation evidence

Backend [PR #10](https://github.com/ndphon1003/tutor_backend/pull/10), merge a4e7e1b, CI 53285125585 passed; frontend [PR #9](https://github.com/ndphon1003/tutor_frontend/pull/9), merge 0ebda80, CI 53286167441 passed (99.12% changed line coverage). PostgreSQL integration tests include mocked SMTP failure/retry; live SMTP, production migration and browser acceptance remain unverified.

## Contracts

Authenticated Tutor or Tutor Seeker only; no-store. Writes require CSRF.

| Method | Path | Behavior |
| --- | --- | --- |
| POST | /api/connections/requests | Seeker creates request, 201 |
| GET | /api/connections/requests?page=0 | Own incoming or sent requests, 20/page |
| POST | /api/connections/requests/{id}/decision | {action: ACCEPT, REJECT or WITHDRAW}; 200 |
| GET | /api/connections/history?page=0 | Own accepted relationships, 20/page, includes counterpart email/phone |

Create fields: tutorId, subjectId, levelId (nullable with currentProficiency), currentProficiency, learningGoal, mode, locationId (required for IN_PERSON), availability, budgetMin, budgetMax, message (optional). VND/hour; category references validated. Tutor must have APPROVED profile and valid sanitized CV pointer. Requests include id, seekerId, tutorId, input fields, status, createdAt, expiresAt, decidedAt. History includes connectionId, otherUserId, fullName, email, phoneNumber, connectedAt. Wrong role 403, missing or nonowned request 404 CONNECTION_NOT_FOUND, conflicts 409 CONNECTION_CONFLICT, invalid payload 400 VALIDATION_FAILED. No contact details in pending requests; regex rejects obvious contact patterns in text but cannot guarantee detection.

## Lifecycle

PENDING -> ACCEPTED/REJECTED (recipient tutor), WITHDRAWN (sender seeker), EXPIRED (system). Seven-day deadline enforced on decisions; 30-day rejection cooldown. Pair advisory transaction lock plus pending-pair unique index. Acceptance atomically creates immutable connection history; repeat accepted relationships allowed. Expiry scheduler runs every 60 seconds by default, claims up to 100 rows with SKIP LOCKED; lazy expiry on list/create. Suspended tutors cannot accept. No payment.

## Email

V7 transactional outbox writes notification jobs alongside audit events: new and withdrawn to tutor; accepted to both; rejected and expired to seeker. Unique event/recipient, five-minute worker lease, max 20 jobs per 15-second scheduled run by default; SMTP outside business transaction. Failure retries at min(60, attempts*2) minutes. Reuses app.otp.from and JavaMailSender. At-least-once delivery, possible duplicates after uncertain SMTP outcome; no request content or counterpart contact details in email. SMTP configuration, operational monitoring, retention and production readiness remain pending.

## Frontend

Role-guarded /connections workspace and form on /tutors/:id. Tutor receives/accepts/rejects; seeker sends/withdraws; both view accepted history. Form offers tutor's available category selections, validates required fields and budget; backend authoritative. Current workspace does not show category display names for stored request IDs or counterpart names before acceptance. Browser acceptance and accessibility checks pending. Review actions are next module.
