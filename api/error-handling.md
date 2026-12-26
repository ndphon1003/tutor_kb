# API Error Handling

## Status

TUTOR-5 implements a shared error envelope for controller exceptions, JWT/session validation, CSRF and rejected CORS requests in local source. TUTOR-6 extends the envelope with [Category errors](categories.md) in the pending backend PR; other feature-specific codes remain **TBD**.

## Verified current frontend behavior

- `ACCESS_TOKEN_EXPIRED` coordinates one refresh and at most one request replay. Authentication/bootstrap calls never recursively refresh.
- Invalid refresh or expired/revoked sessions clear memory and redirect to Login. Transient restoration failure exposes manual retry.
- Ordinary `403` does not clear authentication or refresh. Forms branch on stable codes, display field errors and preserve non-sensitive input.
- `RATE_LIMITED` can display server-provided `retryAfterSeconds`; ambiguous network failures never automatically replay business writes.

The envelope contains `code`, safe `message`, ISO `timestamp`, request `path`, server-generated `requestId`, and `fieldErrors` (an empty object when inapplicable). `X-Request-ID` repeats the identifier; errors use `Cache-Control: no-store`. Optional `retryAfterSeconds` is understood by Angular for future rate-limit responses.

| HTTP | Stable codes |
| --- | --- |
| 400 | `VALIDATION_FAILED` |
| 401 | `INVALID_CREDENTIALS`, `ACCESS_TOKEN_INVALID`, `ACCESS_TOKEN_EXPIRED`, `REFRESH_INVALID`, `SESSION_EXPIRED`, `SESSION_REVOKED` |
| 403 | `FORBIDDEN`, `ADMIN_REGISTRATION_FORBIDDEN`, `CSRF_REJECTED` |
| 404 | `CATEGORY_NOT_FOUND` (TUTOR-6) |
| 409 | `IDENTITY_CONFLICT`, `CATEGORY_CONFLICT` (TUTOR-6) |
| 500 | `INTERNAL_ERROR` |
| 503 | `SERVICE_UNAVAILABLE` |

No new account lockout or rate-limit business rule is implemented. Error bodies exclude parser/database diagnostics, stack traces, passwords and tokens. Login failures are generic. Refresh failure never changes the refresh cookie. See [authentication](authentication.md).

Category malformed path/query/body values use `400 VALIDATION_FAILED`; missing, wrong-root and customer-invisible IDs use the same `404 CATEGORY_NOT_FOUND`. Category conflicts (including stale versions and known database integrity failures) use safe `409 CATEGORY_CONFLICT`; transient database failures use `503 SERVICE_UNAVAILABLE`. Admin mutation failures keep the error visible during reconciliation; stale edits require explicit review before reuse of the current version. These are TUTOR-6 source/contract behavior, not evidence of final acceptance.

## To be defined

- Feature-specific error codes and not-found semantics beyond authentication and Category
- Infrastructure rate-limit policy and producers of 429 responses
- Application-wide error reporting and observability beyond the shared request identifier
- Localization
- Recovery behavior for future feature operations

## Documentation requirements

Once decided, this page should contain:

- Extensions to the existing shared error envelope, when approved
- A mapping from error categories to HTTP behavior
- Rules for separating safe public details from internal diagnostics
- Verified examples
- Compatibility expectations for clients

Do not expose stack traces, secrets, or internal implementation details in documentation examples.

