# AI-Assisted CV Review

## Status

**Confirmed MVP target, partially implemented:** AI performs automated pre-validation of Tutor CVs. An administrator remains responsible for final approval before publication. TUTOR-4 provides CV metadata and foundational manual-review states only; AI-specific data and review services are deferred. See [Tutor approval lifecycle](../domain/tutor.md#approval-lifecycle).

Merged backend PR #7 and frontend PR #6 implement private CV upload and version metadata. PDF header checking is not full parsing or malware scanning. Original downloads are owner-only attachments. No publication path is implemented. Unmerged development branch [feat/mvp-tutor-approval](https://github.com/ndphon1003/tutor_backend/tree/feat/mvp-tutor-approval) now has readiness, ClamAV INSTREAM scanning and PDFBox preliminary text extraction wired into owner-only POST /api/profiles/me/tutor/approval/security-check. This diagnostic returns malwareScanPassed, aiReviewAvailable=false, pages and findings (category/page only). It does not persist evidence or change status. Limits: 10 MiB input, 10 pages, 50,000 extracted characters; not a complete resource sandbox. Regex findings cover explicit email, phone, contact links and no extractable text; image/QR and AI are pending. Submission and approval remain disabled. Backend draft PR #8 passed CI at 0b553ca693cfcb9ba54be2d4c5ad96eb55d6ce3a (run 52713473468); real ClamAV and browser verification remain pending. Unmerged frontend branch feat/mvp-tutor-approval adds tutor readiness/diagnostic panel and ADMIN-only /admin/tutor-approvals queue (20 rows per page, reject with reason). Approval remains disabled; frontend tests and CI pending. AI provider, model, prompts, confidence thresholds and production storage policy remain **TBD**.

## Review pipeline

```mermaid
flowchart TD
    U[Authenticated Tutor uploads CV] --> Q[Private quarantine storage]
    Q --> S[File security validation]
    S -->|Unsafe or unreadable| C[Changes required]
    S -->|Pass| E[Text, image, and QR extraction]
    E --> A[AI pre-validation]
    A -->|Issues found| C
    A -->|Ready for human review| P[Pending admin review]
    P -->|Rejected| R[Rejected]
    P -->|Approved| D[Publish admin-approved sanitized copy]
```

## File security validation

Security controls run before AI processing and must include:

- Allowlisted file formats
- File extension, MIME type, and file-signature validation
- File-size and processing-resource limits
- Malware scanning
- Safe application-generated storage names
- Storage outside the public web root or equivalent private object storage
- Authorization checks for every original-file access

Current upload implementation accepts PDF up to 10 MiB, with extension, MIME and header checks. Additional parsing, malware scanning integration and resource controls are required before review. See [Profile and media contracts](../api/profiles.md).

## AI pre-validation scope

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

## Human-review boundary

AI must not:

- Give final profile approval
- Assert that qualifications, certificates, or experience are authentic
- Rank Tutor quality based on age, gender, appearance, or other irrelevant personal characteristics
- Silently alter the original CV

The original CV remains private. The system creates a sanitized public copy, and an administrator compares the source, AI findings, and sanitized copy before approval. Only the administrator-approved sanitized copy may appear on the Tutor detail page.

## Privacy and data handling

- The upload flow must explain that the CV is processed using AI and may be published after sanitization and administrator approval.
- Processing must be limited to CV validation, profile review, and creation of the public sanitized copy.
- Extracted CV content and detected personal data must not be written to ordinary application logs.
- The AI service must not use CV content to train shared models unless a separately approved policy and valid consent permit it.
- Retention, deletion, third-party processing, and cross-border data-transfer rules remain **TBD** and require legal review for the Vietnamese market.

## Quality and audit requirements

- Store review status, timestamps, rules/model version, findings, administrator decision, and decision reason.
- Maintain test cases for normal CVs, contact information, obfuscated contact information, QR codes, image-only CVs, malformed files, and false positives.
- Measure missed contact information and incorrect flags before allowing the system to publish sanitized copies.
- AI or extraction failure must fail safely into manual review; it must never publish the CV automatically.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Vietnam Personal Data Protection Law 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160)

