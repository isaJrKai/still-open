# Mandatory completeness and adversarial review supplement

This is a release-blocking review checklist for the product and implementation. It supplements the principal specification. The reviewer should behave as a motivated attacker or a staff member trying to bypass accountability, not as a friendly demo user.

## 1. Review against hostile actors

Test each scenario and record reproduction evidence:
1. Malicious ordinary employee attempts to read or modify another department's or tenant's issue.
2. Malicious reporter submits abusive, oversized, automated, or misleading reports.
3. Responsible person attempts to self-verify, backdate, erase, or conceal a failed resolution.
4. Supervisor attempts unrecorded reassignment, premature closure, or suppression of escalation.
5. Compromised institution administrator attempts to obtain platform-wide access or erase audit history.
6. User from a competing institution guesses IDs, references, storage paths, or export links.
7. Unauthenticated internet attacker probes login, recovery, invitation, API, upload, and webhook endpoints.
8. Malicious integration provider replays, duplicates, delays, forges, or reorders events.
9. Attacker with a previously issued attachment URL attempts access after membership revocation or expiry.
10. Insider with database access attempts to alter events or remove evidence.
11. Compromised CI/deployment credential attempts to inject code or exfiltrate secrets.
12. AI prompt injection inside a report or attachment attempts to trigger unauthorized actions or reveal other records.

## 2. Tenant isolation completeness

Do not test only issue read endpoints. Include:
- member lists and profile joins;
- search and autocomplete;
- aggregate counts and analytics;
- notifications and unread counts;
- assignment queues;
- audit history;
- attachments and object metadata;
- export jobs and generated files;
- integration settings and webhook registration;
- category and deadline policy joins;
- idempotency and job metadata;
- support access grants;
- caching, server actions, route handlers, and background jobs.

A tenant identifier embedded in a URL, header, cookie, request payload, pagination cursor, or object key must not bypass membership and RLS.

## 3. Workflow integrity adversarial checks

Try:
- setting status directly to VERIFIED_CLOSED;
- submitting a fake verifier ID or approval flag;
- changing owner and state in a single mass-assignment payload;
- submitting a resolution against an issue not assigned to the actor;
- verifying a resolution submitted by the same actor;
- replaying a prior valid verification request;
- submitting conflicting concurrent verification decisions;
- changing due_at to null without a no-deadline reason;
- changing priority to avoid escalation;
- changing institution timezone to rewrite an existing deadline;
- deleting/replacing an attachment after verification;
- editing comments or issue details without leaving history;
- silently merging duplicate reports;
- reopening without preserving the previous closure record.

Expected outcome: deny or process through the proper explicit command, with no silent mutation and a verifiable event record.

## 4. Operational failure checks

Simulate:
- database unavailable;
- database connection loss during transaction;
- worker termination before send and after send;
- job lease expiry;
- duplicate job execution;
- email provider outage and rate limit;
- webhook duplicate, replay, and out-of-order delivery;
- storage outage and partial upload;
- malware scanner timeout;
- expired signing key;
- migration failure;
- backup restore to isolated environment;
- staff member suspension with open assignments;
- institution administrator departure;
- external provider credentials rotation.

For each, document whether the user sees a truthful state, whether data is preserved, how recovery proceeds, and whether duplicates or omissions can occur.

## 5. Data governance and human-risk review

Challenge whether the reporting form might collect patient, student, child-protection, disciplinary, employment, or other highly sensitive material. Verify warnings and category limits. Review anonymous-report claims. Verify who can view reports, attachments, comments, exports, and audit events. Test that analytics cannot be used to infer restricted report details or produce misleading rankings.

## 6. Architecture review

Confirm:
- one modular monolith unless an approved ADR says otherwise;
- domain logic independent from provider SDKs;
- lifecycle commands explicit and transactional;
- PostgreSQL constraints and RLS present;
- ordinary user requests do not bypass RLS with service credentials;
- notification outbox and worker are durable;
- attachments private and scanned;
- AI optional and non-authoritative;
- environment separation and secrets management;
- migrations, backup, restore, monitoring, and runbooks exist.

## 7. Test quality review

Do not accept tests that only assert a component renders or a route returns HTTP 200. Security tests must create distinct actors, tenants, scopes, and persisted records. Prefer tests that demonstrate a forbidden operation fails with no partial side effect.

Review for:
- meaningful assertions;
- realistic auth context;
- direct RLS testing;
- race/concurrency tests;
- job retry and idempotency tests;
- negative cases;
- test cleanup that does not conceal production-like bugs;
- no reliance on mock authorization in tests for actual database policies.

## 8. Required finding disposition

Every finding must include severity, affected tenant/asset, attacker role, prerequisites, reproduction, actual and expected result, impact, root cause, remediation, retest evidence, and residual risk. Critical/high findings block release by default.

Risk acceptance must be approved by an authorized human, not the builder agent or the same implementer who introduced the weakness. It must be explicit, scoped, time-limited, and paired with compensating controls.

## 9. Final adversarial verdict

The reviewer must choose exactly one:
- BLOCKED — critical/high finding or required evidence missing.
- CONDITIONAL — no known critical/high finding, but specific unresolved risks or controls remain.
- PASS WITH EVIDENCE — defined test scope completed, no unresolved critical/high finding, and all required evidence linked.

Never report “perfectly secure” or “fully safe”. The verdict applies only to the tested commit, environment, configuration, and test scope.
