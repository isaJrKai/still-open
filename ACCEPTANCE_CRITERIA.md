# Acceptance criteria and evidence standard

These criteria define what a functioning first release must demonstrate. They are not assertions that the current repository or application already satisfies them.

## A. First-release product outcome

A single institution can onboard, invite at least two distinct users, and complete this workflow with real persistence:

1. A reporter submits an operational issue and receives a stable reference.
2. An authorized triager reviews it and assigns one primary accountable owner.
3. The owner acknowledges or progresses the issue and can add progress notes.
4. The system calculates or records a deadline according to the institution's explicit policy.
5. The system creates durable reminders and escalations when configured conditions are met.
6. The owner submits a resolution description and any required evidence.
7. A separate authorized verifier reviews the resolution.
8. The verifier approves, rejects, requests more evidence, or reopens with a reason.
9. Only a valid verification decision can produce VERIFIED_CLOSED.
10. The reporter and authorized institutional users can see an accurate history according to their permissions.

The workflow must work without AI and without a messaging provider being available.

## B. Tenant isolation

Acceptance requires adversarial tests, not visual inspection.

For two independently created institutions, verify that a user in institution A cannot:
- list, search, count, read, modify, delete, export, attach to, or infer institution B's issues;
- retrieve B's issue by changing an ID, URL, query parameter, pagination cursor, or API payload;
- access B's attachments, signed URLs, storage object paths, audit records, notification jobs, or member information;
- use a manipulated institution ID, department ID, role, or membership claim to cross the boundary.

Repeat using reporter, responsible person, verifier, supervisor, department manager, institution admin, removed member, suspended account, and unauthenticated contexts where applicable.

RLS and server-side authorization must both enforce the boundary. Tests must exercise the database policies directly as well as API routes.

## C. Authorization and workflow integrity

- Every protected operation checks authenticated identity, active institution membership, scope, and permission on the server.
- Client-supplied role, tenant, actor, owner, status, verification result, or audit fields are ignored or rejected.
- Invalid lifecycle transitions are rejected with no partial database mutation.
- State changes and their corresponding issue event commit atomically.
- Assignment and reassignment preserve history and require a reason.
- Exactly one primary owner is active for assigned issues.
- Escalation does not silently transfer ownership.
- Self-verification is denied by default.
- Rejected verification cannot leave an issue closed.
- Reopening preserves previous resolution and verification history.
- Concurrent actions cannot create two primary owners or conflicting final states.

## D. Notifications and durability

- A committed issue or transition is not lost when email or a messaging provider fails.
- Jobs are persisted and retried with bounded exponential backoff and jitter.
- Duplicate job execution does not create duplicate logical effects.
- Each attempt records provider, time, outcome, and safe diagnostic code.
- Dead-letter jobs are visible to authorized operations staff and can be safely replayed.
- The product distinguishes queued, attempted, accepted by provider, delivered (only if confirmed), read (only if supported), and acted upon.
- Reminders/escalations continue when the browser is closed.

## E. Data and attachment safety

- No public bucket or permanent public attachment URL.
- Download requires current authorization and short-lived access.
- Type, size, content signature, and malware scan status are checked.
- Unscanned or quarantined content cannot be downloaded by ordinary users.
- Logs and analytics do not expose full report bodies, secrets, or private attachments.
- Data export is institution-scoped, authorized, auditable, and complete for the documented export scope.
- Deletion and retention follow an explicit policy and preserve required audit evidence.

## F. Accessibility and usability

- Report flow is mobile-first and can be completed in under 30 seconds for a straightforward report during usability testing, excluding network delays and optional attachments.
- Essential actions are keyboard reachable and operable.
- Forms have associated labels, useful validation messages, and focus management.
- Colour is not the only status indicator.
- Contrast, headings, landmarks, and screen-reader names are checked.
- Loading, empty, error, offline, expired session, and permission-denied states are designed and tested.
- No core workflow requires AI, Telegram, WhatsApp, or a high-bandwidth connection.

## G. Reliability and operations

- Database migrations can build a clean environment from zero.
- Failed deployment or migration does not silently corrupt or drop data.
- Backups are configured and a restore has been tested.
- RTO and RPO are defined by the service owner and tested against an actual recovery exercise.
- Logs, metrics, and alerts reveal failures without leaking sensitive content.
- Time calculations use server-side UTC timestamps and institution timezone/calendar policy.
- Worker crashes, lease expiry, duplicate execution, and provider outages are tested.

## H. Security release gate

- No unresolved critical or high security issue is accepted by default.
- Any exception has written, time-limited, owner-approved risk acceptance and compensating controls.
- Dependency, secret, static-analysis, and vulnerability scans have run.
- Authentication, authorization, RLS, IDOR/BOLA, mass assignment, replay, rate limit, upload, webhook, and session tests have run.
- Security findings have severity, reproduction, fix reference, and retest outcome.
- Passing automated tests are recorded as evidence, not described as proof that the system is perfectly secure.

## I. Evidence package

A release candidate must include:
- commit SHA and deployment environment;
- commands and exact test results;
- migration status;
- RLS and role test matrix;
- security scan summaries;
- E2E run results;
- accessibility findings;
- notification worker failure/retry evidence;
- backup restore evidence;
- unresolved issues and accepted risks;
- release owner and rollback procedure.

A deployment that loads is not enough. “Works on my machine” is not acceptance.
