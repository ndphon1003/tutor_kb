# Tutor Discovery API

## Implementation evidence

Backend [PR #9](https://github.com/ndphon1003/tutor_backend/pull/9), merge 5f77c299, CI 53223316757 (100% changed executable line coverage); frontend [PR #8](https://github.com/ndphon1003/tutor_frontend/pull/8), merge 1947572c, CI 53279064108 (98.62%). No migration added. Browser acceptance and live deployment remain unverified.

## Authorization and endpoints

Authenticated TUTOR_SEEKER only. All responses use no-store. Only APPROVED profiles with a same-owner, distinct sanitized PDF selected by approved_cv_version_id are eligible. Suspended, pending and draft profiles are excluded.

| Method | Path | Response |
| --- | --- | --- |
| GET | /api/tutors | items, page, size, total |
| GET | /api/tutors/{id} | tutor card, introduction, education, major, experienceSummary, availability |
| GET | /api/tutors/{id}/avatar | normalized PNG blob |
| GET | /api/tutors/{id}/cv | approved sanitized PDF attachment (approval module) |

Card fields: id, fullName, experienceYears, rateMin, rateMax, rating (null if no reviews), reviewCount, hasAvatar, subjects, levels, locations, modes. Categories contain id/name. Availability contains weekday/start/end. No direct email, phone, original CV or storage keys. Obvious contact patterns in public text cause that field to be suppressed; this heuristic is not complete contact-channel prevention. Avatar contents are not screened for embedded contacts. Review and connection actions are separate modules.

## Search parameters

All filters optional; different filters combine with AND. subject, level, location are exact category UUIDs with effective ancestor availability. mode is ONLINE or IN_PERSON. minRate/maxRate use inclusive range overlap, VND/hour. minExperience and minRating use lower bounds. weekday/start/end must appear together; requested time window must be fully contained in an available weekly window. End 24:00 allowed; no overnight window. Invalid values return 400. page defaults to 0, size to 20, max 50, max page 10000. sort DEFAULT (UUID), RATE_ASC, EXPERIENCE_DESC, RATING_DESC; UUID breaks ties. Rating is derived from existing review rows, null sorted last. No AI.

403 wrong role; 404 missing/ineligible detail or avatar; CV uses MEDIA_NOT_FOUND. Frontend uses role-guarded client-rendered routes /tutors and /tutors/:id and authenticated blob downloads; object URLs are revoked. Connection CTA is merged via [Connection API](connections.md). Listing images, credential editing/display, full review content and real browser checks remain pending. Current query uses per-card association reads; production-scale query performance not measured.
