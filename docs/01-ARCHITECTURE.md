# Architecture and technical boundaries

## 1. Architectural shape

Use a **modular monolith** for the first release. One deployable web application and one relational system of record are simpler to reason about, test, secure, and operate than a premature fleet of services.

The architecture should separate:
1. Presentation: pages, forms, accessible UI, and view models.
2. Application: use cases, command handlers, queries, transaction orchestration.
3. Domain: issue rules, lifecycle, ownership, verification, escalation policy, and value objects.
4. Persistence: PostgreSQL repositories, transaction boundaries, RLS-aware data access.
5. Infrastructure: authentication provider, email, object storage, background jobs, logging, monitoring, optional AI and messaging adapters.

Domain logic must not import Next.js, Supabase client implementations, email SDKs, or provider-specific types. Adapters translate between provider details and internal contracts.

## 2. Suggested module boundaries

- Identity and Access: profiles, authentication integration, sessions, invitations, memberships, roles, permissions.
- Institution: institution profile, departments, timezone, settings, categories and policy configuration.
- Issue Intake: report validation, reference generation, anonymous-report policy, abuse controls.
- Issue Management: triage, assignment, comments, status transitions, timeline.
- Accountability: deadlines, reminders, escalation policy and execution.
- Resolution and Verification: submissions, evidence requirements, verification decisions, reopening.
- Notification: outbox, templates, job processing, attempts and provider adapters.
- Files: upload authorization, quarantine, scanning, download authorization and retention.
- Audit: lifecycle and security-relevant events, export records, privileged access.
- Analytics: tenant-scoped query models and metric definitions.
- Integrations: versioned adapters and webhook validation.
- Operations: health checks, jobs, monitoring, backup and maintenance.

Avoid circular imports and cross-module table mutation. A module should expose application contracts rather than letting other modules modify its persistence tables directly.

## 3. Technology selection

Preferred initial stack:
- Next.js App Router, TypeScript strict mode.
- PostgreSQL.
- Supabase Auth for identity and MFA capability.
- PostgreSQL RLS for tenant-bound data.
- Private object storage for attachments.
- Server-side background worker or durable job platform.
- Email provider behind an adapter.
- Structured application logging and error monitoring.
- CI with type-check, lint, tests, migration validation, dependency and secret scanning.

Exact versions and deployment vendor must be chosen after Phase 0. Keep hosting provider-specific code in adapters. Do not add a second framework, ORM, queue, or cache without a recorded reason.

## 4. Authentication and data access

Authentication proves who the user is; it does not prove they may access an institution or an issue.

For every request:
1. Validate the session/token.
2. Determine the intended institution context.
3. Verify that the user has a current, active membership in that institution.
4. Resolve effective permissions and department scope server-side.
5. Execute the use case with an immutable actor/tenant context.
6. Enforce the same tenant boundary at the database layer with RLS.

Where Supabase is used, ordinary user-scoped database access must use the authenticated user's JWT so auth.uid() and RLS evaluate correctly. Never use the service-role key for ordinary requests. Privileged background processes should use the narrowest database role and operations possible, with explicit audit and no browser exposure.

Do not trust tenant_id, actor_id, role, permission, issue status, owner, or verifier supplied by the client. Derive or validate them against server-side session and membership state.

## 5. Command/query separation and transactions

Use explicit application commands for consequential actions:
- SubmitIssue
- TriageIssue
- AssignIssue
- ReassignIssue
- StartWork
- PlaceOnHold
- ResumeIssue
- AddComment
- SubmitResolution
- VerifyResolution
- RejectResolution
- RequestMoreEvidence
- ReopenIssue
- EscalateIssue
- CancelIssue
- ExportInstitutionData

Each command validates permission, tenant scope, current state, required fields, and concurrency version. Write the state mutation and corresponding issue event in one database transaction. Queue downstream notifications through a transactional outbox record in that same transaction. A worker handles external side effects later.

Queries must apply tenant and scope filters before returning data. Pagination must be stable and tenant-scoped. Avoid returning unneeded sensitive fields.

## 6. Domain boundary and external systems

Use internal interfaces for:
- AuthProvider
- EmailSender
- FileStorage
- MalwareScanner
- JobScheduler
- Clock
- IdGenerator
- OptionalAiAssistant
- OptionalMessagingProvider

Inject a clock and ID generator in tests where deterministic behavior is required. External providers must never own the canonical issue state. Provider callbacks are input to an adapter, not instructions to alter the domain without verification.

## 7. Background jobs

A durable worker is required for reminders, escalation, notification sends, attachment scanning, export jobs, and maintenance.

Jobs need:
- unique idempotency key;
- status, attempt count, next attempt time, last error code;
- lease/lock owner and lease expiry;
- bounded retry with exponential backoff and jitter;
- dead-letter state and authorized replay;
- safe observability and alerting.

Workers must be safe under duplicate execution and process crashes. Job execution must not depend on a user's browser being open.

## 8. Files and storage

Store metadata in PostgreSQL and binary objects in private storage. Object keys must be random and not reveal tenant or issue identifiers. Validate extension, MIME type, size, and file signature. Upload first into quarantine; scan before ordinary access. Use short-lived signed access after a fresh authorization check. Do not store permanent public URLs.

## 9. Multi-environment discipline

Keep development, staging, and production separate:
- separate databases and storage buckets;
- separate auth configuration and redirect URLs;
- separate provider credentials;
- separate monitoring/environment labels;
- explicit migration and release process.

No production data in local fixtures. Synthetic test tenants and reports only. Production secrets exist only in the deployment secret manager.

## 10. Observability

Use structured logs with request/correlation ID, tenant-safe identifiers where permitted, operation, result, duration, and safe error code. Avoid sensitive report text and credentials. Metrics should cover request errors, worker backlog, retry rate, dead-letter count, notification provider failure, database latency, and upload scan backlog. Health checks must distinguish app process health from dependency readiness.

## 11. Architecture rules

- No microservices in the first release.
- No direct SQL string concatenation.
- No generic status mutation endpoint.
- No client-side authorization.
- No browser timers for critical work.
- No public attachment bucket.
- No service-role credential in client code.
- No AI dependency in core reporting or verification.
- No unreviewed schema mutation in production.
- No new module unless its ownership and interactions are documented.

Any exception requires an Architecture Decision Record in docs/11-ARCHITECTURE_DECISIONS.md.
