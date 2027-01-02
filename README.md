# Tutor Marketplace Knowledge Base

This repository records accepted product requirements, architecture, domain rules, API contracts, database design and engineering conventions. It contains documentation only.

## Repository ecosystem

| Repository / system | Responsibility |
| --- | --- |
| [tutor_frontend](https://github.com/ndphon1003/tutor_frontend) | Angular frontend; authentication, categories, own profiles and media |
| [tutor_backend](https://github.com/ndphon1003/tutor_backend) | Spring Boot backend; identity, categories, own profiles and media |
| tutor_kb | Confirmed project knowledge, conventions and decision records |
| [tutor_agent](https://github.com/ndphon1003/tutor_agent) | Agent roles, rules and ticket lifecycle skills |
| [Jira TUTOR](https://nguyenphon1003.atlassian.net/browse/TUTOR-5) | Work items, requirements, approvals and workflow state |
| [Confluence schema design](https://nguyenphon1003.atlassian.net/wiki/spaces/TUTOR/pages/950277/Tutor+Marketplace+Database+Schema+Version+01) | Detailed reviewed design |
| Supabase PostgreSQL | Target application database; live schema deployment not verified |

## Current baseline

- TUTOR-4: four Flyway migrations establish the MVP persistence foundation; verified on isolated PostgreSQL 17. See [Database schema](database/schema.md).
- TUTOR-5: registration, JWT/session authentication and Angular authentication flows are implemented and merged. Automated tests passed; browser acceptance and live deployment remain unverified. Email activation/recovery OTPs are implemented and merged via backend PR #5 and frontend PR #4. See [Authentication contract](api/authentication.md).
- TUTOR-6: unified Category design and initial dataset are confirmed. Backend [PR #4](https://github.com/ndphon1003/tutor_backend/pull/4) and frontend [PR #2](https://github.com/ndphon1003/tutor_frontend/pull/2) have been merged into their respective main branches; [Reference Categories](domain/category.md) and [Category APIs](api/categories.md) describe the approved design and current source boundary. Browser acceptance and live migration are not established by source changes.
- Backend and frontend CI workflows run tests and changed-code coverage checks. See [Testing standards](standards/testing.md).
- Own profile editing, private media and manual approval/CV replacement are merged (backend PR #8, frontend PR #7); Tutor Discovery is merged (backend PR #9, frontend PR #8); Connection Management is merged (backend PR #10, frontend PR #9); reviews remain incomplete. See [Connection API](api/connections.md). See [Discovery API](api/discovery.md). All AI product features are deferred to post-MVP by the 2026-12-30 scope decision. See [Profile and media contracts](api/profiles.md) and [CV review](architecture/ai-cv-review.md).
- Modern Education UI foundation is merged via [frontend PR #3](https://github.com/ndphon1003/tutor_frontend/pull/3). Read [Product scope](product/scope.md) for confirmed MVP requirements, not implementation claims.
- Read Jira for current ticket status and priority; do not infer completion from a merged PR.

## Knowledge and evidence status

Decision and delivery status are independent. Use the following vocabulary when the distinction matters:

| Dimension | Label | Meaning |
| --- | --- | --- |
| Decision | Confirmed | Accepted requirement or design decision |
| Decision | Proposed / Planned | Suggested or intended direction; not itself approval of a particular design |
| Decision | TBD | Unresolved decision |
| Implementation | Not implemented | No corresponding feature implementation |
| Implementation | Partial | Only part of the capability exists (for example, persistence without services) |
| Implementation | Implemented | Verified in source, but not necessarily exercised |
| Verification | Verified / Unverified | State the actual check, target revision or environment and limits when known |

A confirmed requirement can be unimplemented. A local test does not prove browser acceptance or live deployment. Do not convert an unapproved implementation into an accepted requirement. Unmarked design detail must not be assumed approved.

## Knowledge base map

| Area | Contents |
| --- | --- |
| [Product](product/scope.md) | Market, roles, MVP scope and monetization |
| [UI/UX](product/ui-ux.md) | Modern Education direction and Vietnam-first MVP design guidance |
| [Architecture](architecture/system-overview.md) | System boundaries and implementation baseline |
| [Domain](domain/user.md) | Business rules; related domains linked within each page |
| [API](api/conventions.md) | API, authentication and error contracts |
| [Database](database/schema.md) | Persistence model, migration and deployment boundary |
| [Standards](standards/testing.md) | Engineering, testing and collaboration conventions |
| [Decisions](decisions/README.md) | Accepted architecture decisions, rationale and references |

## How to use and maintain the KB

- Use Jira for ticket-specific scope, acceptance criteria and workflow state; use approved Jira comments and Confluence designs as decision evidence. Use source and tests to verify implementation. The KB records durable accepted project knowledge.
- Read the relevant owning pages, not only this README. Resolve conflicts between confirmed requirements, designs, source and live state explicitly; never silently choose one.
- Keep each rule in its owning document and link to it elsewhere. ADRs explain consequential decisions rather than duplicating detailed contracts.
- Synchronize the KB as a required step of every module delivery before closing its implementation workflow. Record verified source, test status and outstanding requirements separately.
- When a ticket changes durable knowledge, check related product, domain, architecture, API, database and standards pages as applicable. Replace superseded wording and resolved TBDs instead of accumulating contradictory addenda.
- Document the implemented scope and verification limits separately from the accepted target design. Link the relevant issue, reviewed design, source or test evidence.
- Review affected links and diagrams before merging. Keep Jira task tracking, code and temporary work notes out of this repository.

The development workflow is defined in [tutor_agent](https://github.com/ndphon1003/tutor_agent). Agent and MCP availability depends on the current execution environment; repository instructions do not prove that a connection is configured.
