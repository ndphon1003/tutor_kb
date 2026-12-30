# Own profile and private media APIs

## Implementation evidence

Backend PRs [#6](https://github.com/ndphon1003/tutor_backend/pull/6) and [#7](https://github.com/ndphon1003/tutor_backend/pull/7), frontend PRs [#5](https://github.com/ndphon1003/tutor_frontend/pull/5) and [#6](https://github.com/ndphon1003/tutor_frontend/pull/6) are merged with passing CI. Browser acceptance, persistent deployment storage and live Supabase remain unverified. These contracts describe merged behavior, not expanded product decisions.

## Own profiles

All routes require authentication. Writes require CSRF. Identity comes from the authenticated principal, never a request user ID. ADMIN has no customer profile.

| Method | Path | Request / response |
| --- | --- | --- |
| GET | /api/profiles/me/seeker | fullName, phoneNumber |
| PUT | /api/profiles/me/seeker | fullName, phoneNumber; returns updated profile |
| GET | /api/profiles/me/tutor | profile object and approvalStatus |
| PUT | /api/profiles/me/tutor | Tutor profile object; returns profile and approvalStatus |

Tutor fields: fullName, phoneNumber, introduction, education, major, experienceSummary, experienceYears, rateMin, rateMax, subjects, levels, locations, modes, availability. Catalog associations are arrays of UUIDs; modes are ONLINE or IN_PERSON. Weekly windows contain weekday, start and end in HH:mm; 24:00 is valid only for end. Overlapping and touching windows are merged. Rate fields must be both present or both absent; nonnegative ordered VND/hour. Drafts may be incomplete. Seeker name and phone are required.

Tutor writes are currently allowed only in DRAFT or REJECTED. Approved profile changes requiring re-review remain unimplemented. New catalog references must be active/selectable in the correct root; unchanged legacy references may be retained. Certificates and achievements remain unimplemented.

## Private media

Base path: /api/profiles/me/media. Responses are private and no-store. Multipart writes include CSRF. No object keys or original filenames are exposed by the metadata API.

| Method | Path suffix | Contract |
| --- | --- | --- |
| GET | (none) | hasAvatar, latestCv (null or id/version/sizeBytes) |
| POST | /avatar | multipart file; 204 |
| GET | /avatar | own normalized PNG |
| POST | /cv | Tutor only; multipart file and consent=true; 201 with id/version/sizeBytes |
| GET | /cv/{id} | Tutor only, own version, attachment cv.pdf |

Avatar accepts JPEG/PNG up to 5 MiB, width/height at most 2048 pixels; validates image decoding and re-encodes PNG. CV accepts PDF up to 10 MiB, checks extension/MIME/header only, stores a new version in quarantine. PDF security scanning, extraction, AI review and publication are not implemented on main. Consent is required per upload; durable consent policy/audit remains open. Original files never appear in discovery.

Storage uses UUID keys in the directory configured by MEDIA_PRIVATE_ROOT (default ./private-media). Multipart file/request limits are 10MB/11MB. Mount persistent private storage in deployments; local files are excluded from Git. Replacement avatar cleanup occurs after commit and new file cleanup after rollback; orphan reconciliation and retention remain open.

Errors include FORBIDDEN (403), MEDIA_NOT_FOUND (404), PROFILE_EDIT_CONFLICT (409), VALIDATION_FAILED (400), MEDIA_UNAVAILABLE (503). See backend source for exact framework-level multipart error behavior.

## Pending approval

Manual approval readiness, submission and administrator decisions are being developed separately. No AI configuration is required by the revised MVP target; draft branches currently still block submission/approval and require adaptation. No approved CV generation or safe publication is available on main. See [CV review architecture](../architecture/ai-cv-review.md).
