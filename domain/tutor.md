# Tutor Domain

## Status

**Confirmed product scope:** Tutor is a customer account type. Tutor search, tutor list/search-results, and tutor details are required MVP capabilities; AI-assisted recommendations are post-MVP for the Vietnamese market.

Tutor registration creates an incomplete draft profile. Own profile editing and private avatar/CV upload are merged and passed CI. Manual approval and version-specific CV replacement are merged with passing CI. Discovery is merged; certificates/achievements and connection/review actions remain incomplete. See [Profile and media contracts](../api/profiles.md).

**TUTOR-4 foundation:** Local migrations now represent profile data, VND-per-hour rate ranges, recurring weekly availability, CV versions and manual administrator approval. AI review persistence is deferred. The foundation uses `DRAFT`, `PENDING_ADMIN_REVIEW`, `APPROVED`, `REJECTED`, `SUSPENDED`, with initial submission moving directly to administrator review. AI review is explicitly post-MVP. See [Database schema](../database/schema.md) for the implemented persistence boundary; live deployment remains pending.

## Scope

This page owns tutor-specific product requirements. The implemented persistence model is described in [Database schema](../database/schema.md).

## Confirmed profile information

A tutor profile contains the following information:

| Information | Requirement | Visibility |
| --- | --- | --- |
| Full name | Required | Public tutor profile |
| Profile photo | Required | Public tutor profile |
| Personal introduction | Required | Public tutor profile |
| Province/city and teaching areas | Required | Public tutor profile |
| Online and/or in-person teaching mode | Required | Public tutor profile |
| Subjects and grade levels | Required | Public tutor profile |
| Education and major | Required | Public tutor profile |
| Teaching experience | Required | Public tutor profile |
| Certificates and achievements | Optional | Public tutor profile when provided |
| Tutoring rate | Required | Public tutor profile |
| Teaching availability | Required | Public tutor profile |
| Email address | Required | Private before connection; available to the connected Tutor Seeker after acceptance |
| Phone number | Required; not SMS-verified in the MVP | Private before connection; available to the connected Tutor Seeker after acceptance |
| Curriculum vitae (CV) | Required | Public on an approved tutor detail profile after administrator review |

In the confirmed MVP target, before approval, an administrator manually verifies that the public CV contains no phone number, email address, Zalo identifier, social-media handle, personal website, or other contact channel. A CV containing contact information must not be published. The original remains private; only an administrator-approved sanitized copy is public. See [CV Review](../architecture/ai-cv-review.md).

Current implementation defaults: PNG/JPEG avatar up to 5 MiB and 2048 pixels per dimension, re-encoded to PNG; PDF CV up to 10 MiB, versioned private originals. Product-level retention and third-party AI-processing rules remain **TBD**.

## Confirmed tutor discovery

Tutor search supports filtering by:

- Subject
- Grade level
- Province/city and teaching area
- Online or in-person teaching mode
- Tutoring-rate range
- Teaching availability
- Teaching experience
- Rating

The tutor list/search-results view displays:

- Profile photo
- Full name
- Subjects and grade levels
- Province/city or teaching area
- Online and/or in-person teaching mode
- Teaching experience
- Tutoring rate
- Rating
- Verification badge

The tutor detail view displays all confirmed public tutor-profile information, including the administrator-reviewed CV. Private contact information must not be exposed on either the list or detail view.

Current implementation: exact selectable leaf IDs, AND across filters, inclusive overlapping VND/hour ranges, minimum experience/rating, full weekly-window containment, 20 results per page by default (maximum 50), stable UUID default order and selectable rate/experience/rating sorts. See [Discovery API](../api/discovery.md). These are implementation defaults, not separately approved ranking requirements.

Only administrator-approved tutor profiles appear publicly or in tutor discovery. Approved profiles display a verification badge. Verification status is therefore not exposed as a search filter.

## Approval lifecycle

### Current persistence foundation (TUTOR-4)

The stored states are `DRAFT`, `PENDING_ADMIN_REVIEW`, `APPROVED`, `REJECTED` and `SUSPENDED`. The foundation's intended manual initial submission path moves directly to `PENDING_ADMIN_REVIEW`. This is the confirmed MVP target (2026-12-30); the manual approval service is merged; live acceptance remains unverified.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_ADMIN_REVIEW: Submit
    REJECTED --> PENDING_ADMIN_REVIEW: Correct and resubmit
    PENDING_ADMIN_REVIEW --> APPROVED: Admin approves
    PENDING_ADMIN_REVIEW --> REJECTED: Admin rejects
    APPROVED --> APPROVED: Edit profile or review replacement CV
    APPROVED --> SUSPENDED: Admin suspends
```

AI-specific states and lifecycle are deferred to post-MVP; see [CV review architecture](../architecture/ai-cv-review.md).

| Status | Public visibility |
| --- | --- |
| `DRAFT` | Hidden |
| `PENDING_ADMIN_REVIEW` | Hidden |
| `APPROVED` | Visible with a verification badge |
| `REJECTED` | Hidden |
| `SUSPENDED` | Hidden |

Confirmed revision (2026-12-30): approved Tutors may edit profile fields and media without re-approval or losing visibility. New CV uploads remain private; the previously approved sanitized CV stays visible until an administrator approves the latest replacement. Rejecting the replacement keeps the earlier approved version and APPROVED status. Suspended profiles remain hidden. Verification indicates initial profile approval, not independent verification of every subsequent edit.

Rejection reasons, resubmission rules, suspension reasons, appeal behavior, review time targets remain **TBD**.

## To be defined

- CV upload formats, size, retention, storage and AI provider
- Actual populated legacy-data mapping decisions if preflight rejects a row; future profile-specific selection behavior. The approved initial Subject, Learning Level and Location datasets and source are in [Reference Categories](category.md).
- Future discovery ranking improvements and browser usability validation
- In-person travel-distance rules
- Review evidence, rejection/resubmission and suspension details beyond confirmed rules
- Post-MVP AI review persistence, execution and integration design

The rate, weekly availability, teaching modes, profile ownership and foundational approval states are already defined in [Database schema](../database/schema.md). No matching algorithm is approved; see [AI matching](ai-matching.md) for confirmed inputs and outputs.

Tutor subject and learning-level associations are independent; no fixed compatibility mapping is approved. New catalog references must satisfy [Reference Categories](category.md); profile editing and discovery are implemented after TUTOR-6.

## Related domains

- [User](user.md)
- [Application](application.md)
- [Payment](payment.md)
- [Review](review.md)
- [AI tutor matching](ai-matching.md)
- [Product scope](../product/scope.md)

