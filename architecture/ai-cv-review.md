# CV Review — Manual MVP and Future AI Assistance

## Status

**Confirmed scope revision, 2026-12-30:** All AI features are post-MVP. Manual administrator review replaces AI-assisted pre-validation in the MVP. File security, contact privacy, separate sanitized CV publication and human approval remain required. AI provider configuration, prediction, image/QR AI extraction and AI findings must not block MVP submission or approval.

Merged backend PR #7 and frontend PR #6 provide private uploads. Backend PR #8 (b562339, CI 52791881298) and frontend PR #7 (836089f, CI 52791945087) implement manual approval and CV replacement; CI passed and both PRs merged (backend 8fa0c7b, frontend bf1f128). Real ClamAV, resource isolation and browser verification remain pending.

## MVP review pipeline

```mermaid
flowchart TD
    U[Upload private CV] --> S[Validate file security]
    S -->|Unsafe or unreadable| R[Correct and resubmit]
    S -->|Pass| P[Pending administrator review]
    P --> M[Admin checks original and prepares separate sanitized PDF]
    M -->|Unsafe or incomplete| R
    M -->|Verified sanitized version| A[Admin approves exact version]
    A --> D[Approved profile and sanitized CV visible to authenticated seekers]
```

Manual review must check every page including visible text, images, watermarks, QR codes and embedded links for contact channels, and compare professional information against the profile. If uncertain, reject with a reason rather than publish. An administrator may prepare a separate sanitized PDF manually; verify file security and privacy again before approving the exact version. Never publish the original or unlock contact details before an accepted connection. Record administrator identity, version, decision, reason and timestamp. Approved profile edits do not require re-review. A replacement CV remains private; the last approved sanitized version stays visible until the replacement is approved. Rejection leaves the previous approved version unchanged.

## File security validation

Security controls run before manual review and must include:

- Allowlisted file formats
- File extension, MIME type, and file-signature validation
- File-size and processing-resource limits
- Malware scanning
- Safe application-generated storage names
- Storage outside the public web root or equivalent private object storage
- Authorization checks for every original-file access

Current upload implementation accepts PDF up to 10 MiB, with extension, MIME and header checks. The approval branch adds ClamAV scanning and bounded PDF text extraction; production scanner configuration and stronger resource isolation remain required. See [Profile and media contracts](../api/profiles.md).

## MVP privacy and audit

Inform tutors that administrators review private CVs and only a sanitized copy may be published. Restrict originals to owners and authorized reviewers, use attachments rather than inline rendering for untrusted originals, and never log extracted text or personal contact values. No CV content is sent to an AI provider in MVP. Retention and deletion policy remain TBD. Test malformed, unsafe, contact-bearing, image-only and QR-bearing documents, version ownership and publication authorization. A scanner pass alone is not approval.

## Deferred AI design (post-MVP)

### AI pre-validation scope

The review examines extracted text, images, watermarks, and QR codes. It must flag:

- Phone numbers
- Email addresses
- Zalo identifiers
- Social-media handles or links
- Personal websites
- QR codes or images containing contact channels
- Obfuscated contact information
- Files that do not appear to be CVs
- Missing expected CV content
- Material inconsistencies between the CV and structured Tutor-profile fields

AI findings must include a category, confidence, and page or location when available so an administrator can review them efficiently.

### Human-review boundary

AI must not:

- Give final profile approval
- Assert that qualifications, certificates, or experience are authentic
- Rank Tutor quality based on age, gender, appearance, or other irrelevant personal characteristics
- Silently alter the original CV

The original CV remains private. The system creates a sanitized public copy, and an administrator compares the source, AI findings, and sanitized copy before approval. Only the administrator-approved sanitized copy may appear on the Tutor detail page.

### Future AI privacy and data handling

- The upload flow must explain that the CV is processed using AI and may be published after sanitization and administrator approval.
- Processing must be limited to CV validation, profile review, and creation of the public sanitized copy.
- Extracted CV content and detected personal data must not be written to ordinary application logs.
- The AI service must not use CV content to train shared models unless a separately approved policy and valid consent permit it.
- Retention, deletion, third-party processing, and cross-border data-transfer rules remain **TBD** and require legal review for the Vietnamese market.

### Future AI quality and audit requirements

- Store review status, timestamps, rules/model version, findings, administrator decision, and decision reason.
- Maintain test cases for normal CVs, contact information, obfuscated contact information, QR codes, image-only CVs, malformed files, and false positives.
- Measure missed contact information and incorrect flags before allowing the system to publish sanitized copies.
- AI or extraction failure must fail safely into manual review; it must never publish the CV automatically.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Vietnam Personal Data Protection Law 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160)

