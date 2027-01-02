# System Overview

## Status

TUTOR-4 establishes the locally verified database foundation; TUTOR-5 implements local authentication in backend and frontend. The live Supabase migration state, browser acceptance and production deployment are unverified. Own-profile and private media services are merged; manual approval is merged; discovery is merged; connection services are merged; review services remain incomplete; AI is deferred. See [Database schema](../database/schema.md) and [Authentication](../api/authentication.md).

## Current architecture

```mermaid
flowchart TD
    FE[Angular frontend] -->|REST / HTTP| BE[Spring Boot backend]
    BE -->|JDBC| DB[Supabase PostgreSQL]
```

| Component | Current source baseline |
| --- | --- |
| Angular frontend | Modern Education shell, authentication, category and own-profile routes |
| Spring Boot backend | Health, authentication, security, category, profile and private media services; JPA and JDBC persistence |
| Database | Four Flyway migrations in private tutor schema; verified on isolated PostgreSQL 17; live deployment unverified |
| Knowledge base | Active documentation repository |

The frontend and backend have communicated in local development. Browser acceptance of TUTOR-5 remains pending.

## Confirmed customer account types

- Tutor
- Tutor Seeker

These are separate, mutually exclusive customer account types. There is no separate Parent role. A student may register directly as a Tutor Seeker without being attached to a parent account.

The product serves these customers in Vietnam and supports online and in-person tutoring.

## Supporting actor

- Administrators

Administrators use the shared user identity with role `ADMIN` and no customer profile. Feature-specific permissions and account-type transitions remain **TBD**. See [User domain](../domain/user.md).

## Product domains

- Users
- Tutor profiles
- Job postings
- Tutor discovery
- Applications
- Sessions
- Payments
- Reviews
- AI-assisted tutor matching

These names describe product domains, not confirmed feature implementation. Domain workflows and cross-domain ownership are **TBD** unless documented in [`../domain/`](../domain/user.md).

Authentication, approved Tutor profiles, tutor search/list/details, free connection requests, contact unlock after acceptance, connection history, and reviews from connected Tutor Seekers are confirmed MVP requirements. All AI features, job postings, formal lesson/session management, tutoring-fee payments, and connection credits are post-MVP. See [Product Scope](../product/scope.md).

Post-MVP AI tutor recommendations are planned to use a conversational experience. The AI may ask follow-up questions and can recommend only administrator-approved Tutor profiles. See [AI Tutor Matching](../domain/ai-matching.md).

The confirmed MVP design requires manual administrator review and safe sanitized CV publication. No AI dependency is permitted in this workflow. Manual approval and CV replacement are merged; real scanner and browser acceptance remain unverified. See [AI-Assisted CV Review](ai-cv-review.md).

## Current component boundaries

- Angular calls Spring Boot through REST/HTTP. The backend owns authentication and authorization.
- PostgreSQL persistence is managed by Flyway; see [Database schema](../database/schema.md) for the private schema and deployment constraints.
- Authentication, reference categories, own profiles and private media are implemented and merged. See [Profile and media contracts](../api/profiles.md).
- Deployment topology, environments, infrastructure and observability remain **TBD**.

## Development context

```mermaid
flowchart LR
    J[Jira: work and requirements] --> A[Agent workflow]
    C[Confluence: reviewed design] --> A
    K[tutor_kb: durable knowledge] --> A
    S[Source: implementation] --> A
```

Jira is in use and [tutor_agent](https://github.com/ndphon1003/tutor_agent) defines Orchestrator, Backend, Frontend, Database and Reviewer roles plus four ticket skills. MCP availability and actual runtime configuration must be checked in the current environment. Consult Jira for current work and priorities.

## Related documents

- [Backend architecture](backend.md)
- [Frontend architecture](frontend.md)
- [AI-assisted CV review](ai-cv-review.md)
- [API conventions](../api/conventions.md)
- [Database schema](../database/schema.md)

