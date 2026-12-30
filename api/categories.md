# Category APIs

**Confirmed design:** [TUTOR-6](https://nguyenphon1003.atlassian.net/browse/TUTOR-6), Solution Design Revision 5 (comments 10036–10037). Implementation is in [backend PR #4](https://github.com/ndphon1003/tutor_backend/pull/4) and [frontend PR #2](https://github.com/ndphon1003/tutor_frontend/pull/2); both PRs are merged; browser/live verification are separate. See [domain and seed rules](../domain/category.md).

## Operations

Each of `/api/subjects`, `/api/learning-levels` and `/api/locations` provides:

| Method/path (relative to base) | Contract |
| --- | --- |
| GET / | Flat paginated list |
| GET /tree | Unpaginated tree |
| GET /{id} | Scoped detail |
| POST / | ADMIN create; returns 201 |
| PATCH /{id} | ADMIN partial update; returns 200 |
| DELETE /{id}?expectedVersion=N | ADMIN conditional hard deletion; returns 204 |

All require a valid JWT/session. Writes require ADMIN and the existing CSRF protection. Root is fixed by the endpoint; root overrides are rejected. Unknown, wrong-root and customer-invisible detail IDs return the same 404. Read responses use `Cache-Control: no-store`.

## Contracts

- Flat query: `search` (code/display name), `parentId` (immediate children), `type`, own `active`, `effectiveAvailable`, zero-based `page` (default 0), `size` (default 20, max 100), `sort` (`sortOrder`, `displayName`, `code`) and `direction` (asc/desc). Default sort is order, case-insensitive name, ID. Apply visibility before filtering, counts and pagination. Response: `items`, `page`, `size`, `total`.
- Response Category: `id`, `parentId`, `rootCode`, `code`, `displayName`, `type`, `active`, `sortOrder`, `version`, `depth`, `effectiveAvailable`, `selectable`. Tree wrapper: `{ nodes: [{ category, children }] }`. Empty customer tree is `{ nodes: [] }`. Customers see available ITEMs in flat lists and only necessary available ancestors in trees/detail; ADMIN sees all scoped rows including protected roots and inactive/empty groups.
- Create requires `code`, `displayName`, `parentId`, `type`; optional `active` (default true), `sortOrder` (default zero). Normalize code to uppercase snake case, max 100; trim and NFC-normalize name, max 255. Immutable code/type/root. PATCH accepts only `displayName`, `parentId`, `active`, `sortOrder` and required `expectedVersion`; omitted fields stay unchanged. Version is a database bigint represented by a JSON number in the merged source, and by a numeric query parameter for DELETE. Current version required; reject stale writes rather than overwriting. No GROUP is selectable.

## Errors and verification

Use the [shared error envelope](error-handling.md): 400 `VALIDATION_FAILED` for malformed/invalid inputs, 401/403 for authentication/authorization, 404 `CATEGORY_NOT_FOUND`, 409 `CATEGORY_CONFLICT` for stale/protected/integrity conflicts, 503 `SERVICE_UNAVAILABLE` for transient database failures. No SQL diagnostics or credentials are returned. The implementation report, actual CI and independent review of exact PR heads determine verification; do not infer AC completion from this contract.
