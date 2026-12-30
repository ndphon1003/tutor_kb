# Tutor Domain

## Status

**Confirmed product scope:** Tutor is a customer account type. Tutor search, tutor list/search-results, tutor details, and AI-assisted tutor recommendations are required MVP capabilities for the Vietnamese market.

Tutor registration creates an incomplete draft profile. Own profile editing and private avatar/CV upload are merged and passed CI. Certificates/achievements, approval and discovery remain incomplete. See [Profile and media contracts](../api/profiles.md).

**TUTOR-4 foundation:** Local migrations now represent profile data, VND-per-hour rate ranges, recurring weekly availability, CV versions and manual administrator approval. AI review persistence is deferred. The foundation uses `DRAFT`, `PENDING_ADMIN_REVIEW`, `APPROVED`, `REJECTED`, `SUSPENDED`, with submission/re-review moving directly to administrator review. The eventual AI lifecycle below remains future integration work. See [Database schema](../database/schema.md) for the implemented persistence boundary; live deployment and approval/discovery services are pending.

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

In the confirmed MVP target, before approval, AI performs automated pre-validation and an administrator verifies that the public CV contains no phone number, email address, Zalo identifier, social-media handle, personal website, or other contact channel. A CV containing contact information must not be published. The original remains private; only an administrator-approved sanitized copy is public. See [AI-Assisted CV Review](../architecture/ai-cv-review.md).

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

Filter operators, sorting, pagination, default ranking, empty-state behavior, and the exact list-card layout remain **TBD**.

Only administrator-approved tutor profiles appear publicly or in tutor discovery. Approved profiles display a verification badge. Verification status is therefore not exposed as a search filter.

## Approval lifecycle

### Current persistence foundation (TUTOR-4)

The stored states are `DRAFT`, `PENDING_ADMIN_REVIEW`, `APPROVED`, `REJECTED` and `SUSPENDED`. The foundation's intended manual submission/re-review path moves directly to `PENDING_ADMIN_REVIEW`. Approval services are not implemented; the diagram is a design supported by the stored states, not a runtime claim.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_ADMIN_REVIEW: Submit
    PENDING_ADMIN_REVIEW --> APPROVED: Admin approves
    PENDING_ADMIN_REVIEW --> REJECTED: Admin rejects
    APPROVED --> PENDING_ADMIN_REVIEW: Important professional information changes
    APPROVED --> SUSPENDED: Admin suspends
```

### Confirmed MVP target (AI integration pending)

The following target includes `AI_REVIEW` and `CHANGES_REQUIRED`, which are not represented in the current backend enum or persistence foundation. Integrating AI requires a reviewed design for additional states and review data.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> AI_REVIEW: Submit for review
    AI_REVIEW --> CHANGES_REQUIRED: Validation issue found
    AI_REVIEW --> PENDING_ADMIN_REVIEW: Ready for human review
    CHANGES_REQUIRED --> AI_REVIEW: Tutor corrects and resubmits
    PENDING_ADMIN_REVIEW --> APPROVED: Admin approves
    PENDING_ADMIN_REVIEW --> REJECTED: Admin rejects
    APPROVED --> AI_REVIEW: Important verified information changes
    APPROVED --> SUSPENDED: Admin suspends
```

| Status | Public visibility |
| --- | --- |
| `DRAFT` | Hidden |
| `AI_REVIEW` | Hidden |
| `CHANGES_REQUIRED` | Hidden |
| `PENDING_ADMIN_REVIEW` | Hidden |
| `APPROVED` | Visible with a verification badge |
| `REJECTED` | Hidden |
| `SUSPENDED` | Hidden |

In the AI-assisted target, changing a CV, qualification, certificate, achievement, teaching experience, or other important professional information on an approved profile returns it to `AI_REVIEW`. Because only `APPROVED` profiles are public, the profile is hidden throughout automated and administrator re-review.

Rejection reasons, resubmission rules, suspension reasons, appeal behavior, review time targets, and which additional field changes trigger re-review remain **TBD**.

## To be defined

- CV upload formats, size, retention, storage and AI provider
- Actual populated legacy-data mapping decisions if preflight rejects a row; future profile-specific selection behavior. The approved initial Subject, Learning Level and Location datasets and source are in [Reference Categories](category.md).
- Discovery filtering, sorting, pagination and ranking details
- In-person travel-distance rules
- Review evidence, rejection/resubmission and suspension details beyond confirmed rules
- AI review persistence, execution and integration design

The rate, weekly availability, teaching modes, profile ownership and foundational approval states are already defined in [Database schema](../database/schema.md). No matching algorithm is approved; see [AI matching](ai-matching.md) for confirmed inputs and outputs.

Tutor subject and learning-level associations are independent; no fixed compatibility mapping is approved. New catalog references must satisfy [Reference Categories](category.md); profile editing is implemented after TUTOR-6; discovery is pending.

## Related domains

- [User](user.md)
- [Application](application.md)
- [Payment](payment.md)
- [Review](review.md)
- [AI tutor matching](ai-matching.md)
- [Product scope](../product/scope.md)

