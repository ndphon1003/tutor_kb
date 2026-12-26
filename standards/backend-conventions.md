# Backend Conventions

## Status

**Confirmed:** `tutor-backend` uses Spring Boot 4.1.1, Java 21, and Maven. The Maven Wrapper is configured for Maven 3.10.0, and the base Java package is `com.tutormarketplace`.

The repository uses a layered scaffold with Controller, Service, Repository, Entity, DTO, Mapper, Security, Exception, Config, and Util areas. Some of these areas are placeholders and must not be described as implemented behavior until corresponding source code exists.

Spring Data JPA and Flyway are configured for PostgreSQL. TUTOR-4 implements the persistence foundation; TUTOR-5 uses mapped JPA entities, Spring Data JPA repositories and JPA service transactions. Preserve user-before-session pessimistic lock ordering and explicitly refresh entities after locking to avoid stale persistence-context state. Database-generated normalization/audit fields are read-only mappings; shared user/profile/credential keys use `@MapsId`. Other feature repositories remain pending. See the [database](../database/schema.md) and [authentication](../api/authentication.md) contracts.

## Layer responsibilities

| Area | Responsibility currently documented |
| --- | --- |
| Controller | HTTP boundary |
| Service | Application/service logic |
| Repository | Spring Data JPA queries/locks and aggregate persistence coordination |
| Entity | JPA mappings of the existing private-schema tables, with enums persisted as strings |
| DTO | Boundary data transfer |
| Mapper | Representation mapping |
| Security | Cross-cutting security concerns |
| Exception | Exception concerns |
| Config | Configuration |
| Util | Shared utility code |

The confirmed base package is `com.tutormarketplace`. The naming and dependency rules below govern new and materially changed code. Existing unaffected code is not a mandatory refactoring target.

## Working rules

- Preserve the documented layered structure unless an accepted decision changes it.
- Verify current naming, package layout, and framework usage in `tutor-backend` before modifying code.
- Use the repository Maven Wrapper for project builds unless an accepted convention explicitly changes the build workflow.
- Do not place an unconfirmed business rule into code based only on a domain label.
- Update this KB when a new convention becomes accepted.

## Engineering standards v1.0 — confirmed

Apply to new and materially changed code. MUST denotes a requirement; SHOULD is the default with justified exceptions; MAY is optional. Preserve confirmed API and persistence contracts and existing security behavior. General engineering principles and exception handling for rules are in [agent engineering rules](https://github.com/ndphon1003/tutor_agent/blob/main/rules/engineering.md). See [database conventions](database-conventions.md), [API errors](../api/error-handling.md) and [testing](testing.md).

### Naming

- **BE-N01 (MUST):** Use PascalCase for classes, interfaces and enum types, lower camelCase for methods, fields and locals, UPPER_SNAKE_CASE for constants and enum values, lowercase Java packages under `com.tutormarketplace`. Use meaningful domain terms, verb-based operation names (or descriptive accessors), plural collection names and clear boolean predicates.
- **BE-N02 (SHOULD):** Name new types by their role (e.g. `CategoryService`, `CreateCategoryRequest`, `CategoryResponse`, `CategoryNotFoundException`). Group related packages within the existing layered layout when useful. Do not rename existing public types, fields or contracts merely to match a suffix; do not add a bespoke exception class if the shared error mechanism suffices.

### Architecture and code quality

- **BE-01 (MUST):** Controllers own HTTP transport, request binding and response mapping, not business decisions.
- **BE-02 (MUST):** Controllers must not access repositories directly; use application services.
- **BE-03 (MUST):** Services must not depend on controllers or servlet request/response objects. Preserve current shared API-error compatibility; do not introduce new transport coupling without justification.
- **BE-04 (MUST):** Repositories own queries, persistence and locking, not business workflow orchestration. Persistence coordination for an aggregate is allowed.
- **BE-05 (MUST):** Do not expose JPA entities directly through REST responses; use explicit DTOs.
- **BE-06 (SHOULD):** Isolate complex representation mapping from business decisions; simple mappings may remain inline.
- **BE-07 (MUST):** Do not introduce circular dependencies between modules or layers.
- **BE-08 (MUST):** Define business transaction boundaries in application/service operations; use read-only transactions where useful. Preserve existing lock ordering and refresh behavior.
- **BE-09 (MUST):** Use constructor injection for required dependencies in new Spring-managed classes.
- **BE-10 (SHOULD):** Use private final fields for dependencies that do not change.
- **BE-11 (SHOULD):** Prefer Java records for immutable DTOs when compatible with serialization and validation; redact secret-bearing representations.
- **BE-12 (SHOULD):** Use enums for closed sets of domain values, preserving approved persisted/API values.
- **BE-13 (MUST):** Give nontrivial business limits and repeated protocol values meaningful names or approved configuration. Do not invent configurable policies.
- **BE-14 (SHOULD):** Prefer clear guard clauses and focused methods over deeply nested logic.
- **BE-15 (MUST):** Do not introduce generic service/repository abstractions without a concrete need.
- **BE-16 (MUST):** Do not put business decisions in generic utility classes.
- **BE-17 (SHOULD):** Use explicit imports for new code rather than wildcard imports.
- **BE-18 (MUST):** Avoid unsynchronized mutable shared state in singleton beans; use appropriate scope or safe concurrency mechanisms.
- **BE-19 (SHOULD):** Explain non-obvious rationale, invariants and concurrency in comments; avoid redundant comments.

### Validation, errors and security

- **BE-20 (MUST):** Validate untrusted input at application boundaries; enforce authorization server-side. Prefer Bean Validation for suitable structural rules while preserving the agreed error contract.
- **BE-21 (MUST):** Enforce business invariants in the service/domain and critical integrity in the database as appropriate. Client validation is not authoritative.
- **BE-22 (MUST):** Reuse the shared exception handling and API error envelope; add stable feature errors only within approved contracts.
- **BE-23 (MUST):** Do not silently swallow failures; handle, propagate or explicitly justify intentional recovery.
- **BE-24 (SHOULD):** Do not use exceptions as ordinary branching when a clear alternative exists.
- **BE-25 (MUST):** Never expose stack traces, internal database diagnostics, secrets or sensitive credentials to clients.
- **BE-26 (MUST):** Identify application errors using stable codes, not message text.
- **BE-35 (MUST):** Do not log credentials, tokens, sensitive personal data or raw secret-bearing payloads. Use appropriate log levels and existing request correlation; avoid redundant logging.
- **BE-36 (MUST):** Keep secrets and environment-specific values outside source-controlled code; use validated configuration and existing project policies.

### Performance and reliability

- **BE-27 (MUST):** Avoid introducing N+1 query behavior; inspect fetch patterns for collection reads.
- **BE-28 (SHOULD):** Prefer batching to repeated database queries in loops when semantics permit.
- **BE-29 (MUST):** Bound potentially unbounded collection reads using the approved pagination/limit contract; do not silently change existing API contracts.
- **BE-30 (SHOULD):** Keep transactions and lock duration limited; avoid remote calls inside database transactions when possible.
- **BE-31 (MUST):** Assess races, lost updates and lock ordering for shared mutable state; protect relevant invariants and test concurrent failure paths when material.
- **BE-32 (MUST):** External calls must have bounded timeouts appropriate to their dependency.
- **BE-33 (MUST):** Bound retries and assess idempotency, backoff and failure behavior; do not blindly retry non-idempotent operations.
- **BE-34 (MUST):** Do not add cache, message queue, distributed lock or other infrastructure without a justified need and required approval.

## To be defined

- Supported upgrade policy for Java, Spring Boot, Maven, and dependencies
- Standard build, test, and local-run commands
- Detailed mapper tooling, project-wide transaction isolation defaults, logging/observability implementation and static analysis/formatting tooling (beyond the rules above)

