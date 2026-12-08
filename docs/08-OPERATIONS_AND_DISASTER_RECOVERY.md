# Operations, reliability, and disaster recovery

## 1. Service reliability principles

STILL OPEN is an accountability record. A failed UI request, email provider, or worker must not silently erase an accepted report or an approved state transition.

- PostgreSQL is the canonical system of record.
- The outbox is written in the same transaction as the business change.
- Notifications and external integrations are asynchronous side effects.
- Jobs are idempotent and recoverable after worker restart.
- Provider status is not canonical issue status.
- All critical operations are observable and have an operator path.

## 2. Background job lifecycle

Persist job state before work begins. Use a lease or lock with expiry so crashed workers do not hold jobs forever. Update attempt count and next-attempt time transactionally. Use bounded exponential backoff with jitter and a maximum retry policy. Transition exhausted jobs into a dead-letter state and alert an authorized operator.

A replay must be explicit, authorized, audited, and idempotent. Never blindly resend a batch of jobs if duplicate external actions could harm users or create cost.

## 3. Failure modes to design and test

- Database unavailable before request commit: return a clear failure; do not claim report accepted.
- Database unavailable after commit: the issue remains recorded; outbox worker processes later.
- Email provider unavailable: retain job and retry; the issue workflow continues.
- Worker crash before send: lease expires and job retries.
- Worker crash after send but before recording success: provider idempotency or deduplication must limit duplicate effects; do not claim exactly-once delivery.
- Duplicate webhook: record and ignore/reconcile idempotently.
- Out-of-order webhook: compare provider event versions/timestamps where reliable; never downgrade canonical state blindly.
- Storage upload interrupted: keep quarantined partial state and provide safe retry/cleanup.
- Malware scanner unavailable: fail closed for ordinary downloads; do not mark clean.
- Staff member unavailable: preserve accountability and create reassignment task/queue.
- Institution timezone or policy changed: retain the original deadline calculation/policy version; changes to existing due dates require explicit policy migration or authorized recalculation event.

## 4. Monitoring and alerting

Monitor:
- HTTP error rate and latency;
- authentication failures and unusual rate patterns;
- database latency, connections, and failures;
- RLS/authorization denials at aggregate level;
- worker backlog, oldest job age, retry rate, lease expiry, dead letters;
- notification-provider failure and bounce rates;
- attachment quarantine and scan backlog;
- export generation and expiry;
- backup completion and restore-test age;
- deployment and migration status.

Alerts must go to a maintained operator route. Do not include report text, passwords, tokens, signed URLs, or attachment content in alert payloads.

## 5. Backups and recovery

Define:
- backup frequency and retention;
- point-in-time recovery availability;
- encryption and credential separation;
- backup access control;
- restore environment;
- database, storage object, and encryption-key recovery dependencies;
- backup verification and restore-test cadence;
- recovery communication owner.

A database backup alone may not restore attachments or provider configuration. Inventory all required state and recovery dependencies.

## 6. RTO and RPO

The service owner must explicitly set Recovery Time Objective (RTO) and Recovery Point Objective (RPO) before production. Do not invent targets and present them as approved. Document the rationale, achievable provider capability, operational coverage, and tested result.

Report actual recovery-test duration and actual data-loss window. If measured capability fails the target, record a blocker and remediation.

## 7. Recovery runbook outline

1. Declare incident and name incident lead.
2. Identify affected service, tenants, regions, and data classes.
3. Preserve logs, deployment identifiers, and forensic evidence.
4. Stop harmful writes or integrations if needed.
5. Restore infrastructure from trusted configuration and backups.
6. Recover database to a verified point and validate migrations.
7. Restore object storage and key dependencies.
8. Reconcile outbox and job state without duplicate effects.
9. Validate tenant isolation, authentication, issue counts, and latest event sequence.
10. Run controlled smoke tests.
11. Notify institution contacts according to incident policy.
12. Record timeline, data-loss assessment, recovery outcome, and follow-up actions.

## 8. Resilience boundaries

Do not promise zero downtime, exactly-once delivery, or zero data loss unless the deployed architecture and tested evidence support the claim. The product must distinguish accepted reports from unsubmitted drafts. Offline or intermittent network UX should preserve user input locally only where privacy and shared-device risks have been reviewed.

## 9. Required operational ownership

Before release, name the accountable service operator, backup operator, institution support contact process, incident escalation route, backup owner, and who may approve data export, support access, retention changes, and release rollback.
