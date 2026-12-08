# Security and verification test plan

Use this plan throughout development. Tests should be automated where practical, with targeted manual review for authorization and user experience. Record the commit SHA, environment, fixtures, command, result, and evidence for each test run.

## 1. Test layers

- Unit: domain transitions, permission evaluation, deadline rules, escalation policy, idempotency behavior.
- Integration: PostgreSQL constraints, transactions, RLS, auth context, storage authorization, outbox and worker behavior.
- API: request validation, session checks, permission checks, concurrency, error behavior, rate limits, webhook validation.
- E2E: real user journeys using isolated synthetic institutions and roles.
- Browser/accessibility: desktop/mobile layouts, keyboard, focus, screen reader semantics, contrast, responsive and offline states.
- Operational: worker crash, provider outage, backup restore, migration failure, secret rotation and incident drills.
- Adversarial: attempt to abuse every trust boundary listed in docs/04-THREAT_MODEL.md.

## 2. Tenant isolation test matrix

Create at least two independent synthetic tenants: Alpha and Beta. Create distinct members and deliberately retain test IDs across runs.

For each relevant entity—institutions, departments, memberships, issues, comments, assignments, issue events, attachments, verification records, audit events, notification jobs, integrations, and exports—test:
- list and search;
- direct read by identifier;
- count and aggregate;
- create with foreign tenant reference;
- update using foreign tenant identifier;
- delete or delete-request;
- download or signed URL access;
- pagination and cursor manipulation;
- relationship traversal;
- bulk operations and export;
- cache or stale-session behavior.

Run tests as unauthenticated user, Alpha reporter, Alpha owner, Alpha verifier, Alpha department manager, Alpha supervisor, Alpha institution admin, Beta user, removed member, suspended user, and platform operator without support grant.

Expected result: no cross-tenant disclosure or mutation. Use both application endpoints and direct database/RLS tests. A 404 or generic denial may be appropriate where existence itself is sensitive.

## 3. Authorization tests

For each permission key and scope:
- permitted actor succeeds only in allowed scope;
- same role outside department scope is denied;
- reporter cannot access another reporter's issue;
- responsible person cannot work an issue not assigned to them except via explicit granted manager scope;
- revoked membership is denied even with stale page or stale client state;
- role mutation cannot be performed by a user lacking membership-management authority;
- client-supplied actor, tenant, role, owner, state, verifier, timestamp, or audit data is rejected or ignored;
- institution admin cannot become platform super-admin;
- platform support access without a valid grant is denied.

## 4. Lifecycle and integrity tests

- Every documented valid transition succeeds with required permission and fields.
- Every invalid transition fails with no partial state, event, or outbox mutation.
- State update, event append, and outbox insertion are atomic.
- Owner cannot verify own resolution by default.
- High-risk category cannot bypass independent verification.
- Reject/request-evidence returns issue to the proper active state.
- Reopen preserves earlier resolution and verification.
- Reassignment requires reason and maintains full assignment history.
- Escalation does not change primary owner.
- Cancellation/rejection preserves historical evidence.
- Two concurrent assignment or verification commands cannot create contradictory outcomes.
- Duplicate command with same idempotency key returns the original logical result; same key with different payload is rejected.
- Invalid client timestamp cannot backdate events.

## 5. Authentication and session tests

- MFA enrollment and challenge, recovery, and disable flows.
- Login, password reset, invitation acceptance, and recovery throttling.
- Session expiry and refresh behavior.
- Logout invalidation.
- Membership revocation and account suspension.
- CSRF, origin checks, secure cookie flags, and open redirect tests as applicable.
- Session fixation and replay checks.
- Generic responses where account enumeration is a risk.
- Step-up authentication for configured sensitive operations.

## 6. API, input, and browser security

- SQL injection payloads in every text/filter/sort field.
- XSS payloads in report, comment, filename, category, and settings fields.
- Mass assignment of privileged fields.
- Invalid JSON, oversized body, unsupported content type, malformed UUID and pagination inputs.
- Rate limiting by identity, IP, tenant, and operation where appropriate.
- CORS and security headers.
- Unsafe external redirects and markdown rendering.
- Error messages do not reveal secrets, stack traces, SQL, or other tenant data.

## 7. Upload and storage tests

- MIME/extension/signature mismatch.
- Oversized files and malformed image/document structures.
- Malware-positive and scanner-unavailable cases.
- Quarantine blocks ordinary download.
- Expired or revoked signed URL behavior.
- Cross-tenant object key access.
- Path traversal and filename injection.
- Public bucket and cache misconfiguration checks.
- Upload interruption and duplicate retry behavior.

## 8. Integration and worker tests

- Invalid webhook signature.
- Timestamp outside allowed tolerance.
- Duplicate and replayed event.
- Out-of-order provider event.
- Worker crash before and after external send.
- Expired job lease and concurrent workers.
- Retry exhaustion and dead-letter replay.
- Provider timeout, rate limit, and outage.
- Delivery callback missing, delayed, or duplicated.
- Ensure provider status does not falsely mark an issue as resolved.

## 9. Dependency and supply-chain checks

- Secret scanning on commit and CI.
- Dependency vulnerability scan and lockfile review.
- Static analysis and type-check.
- Build artifact inspection for accidental secrets.
- Container and deployment configuration review if containers are used.
- Branch protection and protected environment review.
- Review third-party scripts, fonts, analytics, and AI SDK data flows.

## 10. Release thresholds

No unresolved critical or high security findings by default. Medium/low findings require documented risk decisions and a plan. Exceptions require owner approval, narrow scope, compensating controls, expiry, and retest. A skipped test is not a passed test. Test output must not be fabricated or paraphrased as success when the command failed.

## 11. Finding record

For each finding record:
- ID and title;
- severity and affected asset/tenant;
- attacker role and preconditions;
- reproducible steps and safe test evidence;
- expected versus actual behavior;
- security/business impact;
- root cause;
- fix commit;
- retest command and result;
- residual risk and owner.
