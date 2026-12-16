# Reference Categories

## Decision and implementation status

The unified Category requirement is confirmed by [TUTOR-6](https://nguyenphon1003.atlassian.net/browse/TUTOR-6) and its approved Solution Design Revision 5 (Jira comments 10036–10037). The local implementation is in progress. This page describes the accepted target and identifies the current source boundary; it does not assert deployment or full acceptance.

The catalog has exactly three protected roots: `SUBJECT`, `LEARNING_LEVEL`, and `LOCATION`. Each root is a GROUP. Ordinary GROUPs can be at level 2; ITEMs can be at level 2 or 3. Only effectively available leaf ITEMs are selectable. Effective availability requires the row and every ancestor to be active. A GROUP's own flag does not change its descendants' own flags.

ADMIN manages categories, including creation, rename, within-root move, sort order, deactivation, reactivation, and conditional hard deletion. Codes are globally unique, normalized to uppercase snake case, and immutable. Type is immutable. Sibling names are unique without regard to case but with accents significant. Protected roots cannot be changed. Referenced categories may be renamed, moved, or deactivated, but not deleted. Old references remain readable; new references must target available ITEMs of the correct root.

The six business references are `tutor_subject.subject_id` and `connection_request.subject_id` to SUBJECT; `tutor_grade_level.grade_level_id` and `connection_request.grade_level_id` to LEARNING_LEVEL; and `tutor_teaching_area.location_area_id` and `connection_request.location_area_id` to LOCATION. Tutor subject and level associations remain independent. There is no catalog compatibility mapping or inferred pairing. `connection_request.current_proficiency` and teaching modes remain separate.

## Seed and source

The approved fresh seed has 130 rows: 3 roots, 13 ordinary GROUPs, and 114 ITEMs. It includes 42 Subject ITEMs, 38 Learning Level ITEMs, and 34 provincial-level Location ITEMs. The 34 official names and two digit codes come from [Decision 19/2025/QĐ-TTg, Appendix I](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/7/19ttg.signed.pdf), effective 2025-07-01. Application location codes use `LOCATION_` followed by the official code, preserving leading zeroes. The source-controlled manifest is `tutor_backend/src/main/resources/db/migration/V6__seed_category.sql`; no wards or communes are seeded.

## Migration boundary

`V5__create_category_and_convert_catalogs.sql` creates the unified table, preserves the old source catalogs, converts only unambiguous flat rows, retargets the six foreign keys, and retains legacy location metadata separately. It fails on UUID or normalized-code collisions and hierarchical legacy locations until explicit mappings exist. Source catalog retirement and live Supabase migration have not been performed. Any populated database needs a preflight inventory and approved mappings for cases the migration rejects; do not infer a Subject–Level pairing or discard `location_area.area_type`.

The backend currently provides the three root-specific API paths through shared Category logic. The Angular Admin page and customer demo are local source changes. Verification and coverage status must be read from the implementation report for the exact revision; source presence alone is not acceptance or deployment evidence.
