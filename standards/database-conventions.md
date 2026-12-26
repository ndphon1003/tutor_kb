# Database Conventions

## Status

**Confirmed — Engineering standards v1.0:** PostgreSQL and Flyway remain the approved persistence foundation. These rules apply to new and materially changed code and migrations; they do not authorize changing existing schema contracts or live database state. See [schema](../database/schema.md), [Flyway ADR](../decisions/ADR-003-postgresql-flyway.md), [backend conventions](backend-conventions.md) and [agent engineering rules](https://github.com/ndphon1003/tutor_agent/blob/main/rules/engineering.md).

MUST denotes a requirement; SHOULD is the default with justified exceptions; MAY is optional.

## Naming

- **DB-N01 (MUST):** Use singular snake_case table names and snake_case column names for new schema objects. Preserve existing identifiers and private schema boundaries.
- **DB-N02 (SHOULD):** Use id or the approved shared key (e.g. user_id) for identities; foreign key columns use meaningful entity/role names ending in _id. For explicitly named new constraints and indexes use fk_, uq_, ck_ and ix_ prefixes respectively (e.g. ix_category_parent). Keep names unambiguous and within PostgreSQL identifier limits. Do not rename existing database objects solely for style.
- **DB-N03 (MUST):** Use the next available Flyway version and descriptive snake_case migration name, e.g. V6__create_categories.sql (illustration only; inspect actual migrations before assigning a version).

## Engineering rules

- **DB-01 (MUST):** Represent schema changes in source-controlled Flyway migrations; database writes require scoped approval.
- **DB-02 (MUST):** Never edit an already applied versioned migration; add a corrective migration instead. Verify migration history and checksum compatibility.
- **DB-03 (MUST):** Use appropriate PK, FK, UNIQUE, CHECK and NOT NULL constraints for confirmed data invariants.
- **DB-04 (MUST):** Critical invariants must not rely solely on application prechecks when database constraints or a correct transactional mechanism can enforce them.
- **DB-05 (MUST):** Justify new indexes with intended access paths; avoid redundant indexes and consider write cost.
- **DB-06 (SHOULD):** Design composite index order using actual filter, join and sort patterns; assess query plans when material.
- **DB-07 (SHOULD):** Select required columns for explicit queries; avoid unnecessary SELECT * or loading unused data.
- **DB-08 (MUST):** Parameterize untrusted query values; allowlist dynamic identifiers/sort fields when necessary.
- **DB-09 (MUST):** Address read-modify-write races, lost updates and deadlocks with appropriate atomic operations, constraints, isolation or locks; preserve established lock order.
- **DB-10 (MUST):** Do not add cascading deletes or destructive lifecycle behavior without confirmed semantics and impact analysis.
- **DB-11 (MUST):** Assess data loss, existing data, migration locks, application compatibility and recovery before destructive or potentially disruptive migrations. Obtain explicit approval for live changes; verify fresh and upgrade paths when relevant.
- **DB-12 (MUST):** Use types consistent with approved semantics (e.g. numeric for exact monetary values, timestamptz for instants); handle precision and timezone intentionally.
- **DB-13 (SHOULD):** Add audit fields and soft-delete behavior only when justified by approved requirements or existing conventions.
- **DB-14 (MUST):** Keep entity mappings, nullability, keys, defaults, generated fields and schema consistent; do not rely on ORM auto-DDL as a migration replacement.

## Verification

Follow [testing standards](testing.md). Inspect existing migrations and actual source first. Verify schema constraints, meaningful failure paths, data migration and concurrent operations as applicable. Separate isolated database testing from live deployment verification. Never claim a migration was applied without evidence.
