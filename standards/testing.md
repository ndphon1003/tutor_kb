# Testing Standards

## Current CI baseline

Backend and frontend GitHub Actions are configured and have run successfully on main after TUTOR-5. Tests must pass; coverage of changed executable source lines must be strictly greater than 85% for each affected application. Exactly 85% fails; no changed executable lines are N/A. Verify actual workflow results for the reviewed revision. Required branch protection configuration remains unverified.

| Area | Current checks | Evidence and commands |
| --- | --- | --- |
| Backend | Java 21, Maven Wrapper, PostgreSQL 17 service, JaCoCo changed Java line coverage; integration tests must not be skipped | [CI guide](https://github.com/ndphon1003/tutor_backend/blob/main/docs/ci.md), [workflow](https://github.com/ndphon1003/tutor_backend/blob/main/.github/workflows/backend-ci.yml) |
| Database | Flyway/JDBC migration and JPA/HTTP integration tests on isolated PostgreSQL; no SQL line-coverage metric | [Migration verification](https://github.com/ndphon1003/tutor_backend/blob/main/docs/database-migrations.md); local PowerShell: `.\scripts\verify-migrations.ps1` |
| Frontend | Angular/Vitest tests, changed executable source line coverage, production browser/server build and prerender | [CI guide](https://github.com/ndphon1003/tutor_frontend/blob/main/docs/ci.md), [workflow](https://github.com/ndphon1003/tutor_frontend/blob/main/.github/workflows/frontend-ci.yml); `npm run test:ci`, `npm run build` |

Use repository CI guides for comparison bases, exact coverage commands and artifact reports. Backend CI has no Supabase production credentials and does not deploy migrations. Passing automated checks do not establish browser acceptance or live deployment.

## Verification evidence

Report the repository/ref or commit, environment, checks actually run, result, and important gaps. Distinguish failed, skipped, not run and unavailable checks. Do not claim a coverage threshold is satisfied without a measured result. Use the changed-code coverage policy in the current workflow rather than assuming full-project coverage is the same measure.

## To be defined

| Area | Open decision |
| --- | --- |
| Backend / Database | Additional unit, repository, API, security and integration testing conventions |
| Frontend | Additional component, SSR, accessibility and end-to-end testing requirements |
| API | Contract and compatibility testing |
| Payments (post-MVP) | Provider sandbox and failure-path testing |
| AI matching | Evaluation data, quality measures, and regression testing |
| AI CV review | Contact-data detection, obfuscation, OCR/QR extraction, false positives, fail-safe behavior and sanitized-copy review |
| CI | Required branch protection and release gates beyond current workflows |

Document accepted testing requirements, test naming/placement, data/environment handling and ownership of flaky-test resolution as decisions are made.
