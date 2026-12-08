# API and application contract specification

This document defines the logical contract. The implementation agent must adapt paths to the chosen Next.js routing structure, but must preserve the semantics, authorization boundaries, and error behavior.

## 1. API conventions

- Version public integration contracts, e.g. /api/v1.
- Use JSON for application APIs unless a file stream is required.
- Use authenticated sessions for human actions.
- Derive actor identity from the validated session.
- Derive tenant from verified active membership and explicit tenant selection, never solely from a client body field.
- Every protected resource lookup is tenant-scoped before returning data.
- Use request IDs/correlation IDs and structured safe errors.
- Use cursor pagination for large collections with stable deterministic ordering.
- Validate query filters, sorting, limits, body size, and content type.
- Never expose internal database errors, stack traces, or provider secrets.
- Use idempotency keys for create and other retry-sensitive commands.
- Use optimistic concurrency for issue transitions, such as an expected version or ETag.

## 2. Identity and institution context

### GET /api/v1/session
Returns the authenticated profile, active memberships, and permitted institution choices. Do not expose all platform memberships to an unauthenticated user.

### POST /api/v1/institutions/{institutionId}/context
Selects an institution context only after verifying active membership. The server stores or validates the selection; subsequent requests recheck membership and scope.

### POST /api/v1/institutions
Creates an institution only for an authorized onboarding flow. Use a transaction to create the institution and initial administrator membership.

### POST /api/v1/institutions/{institutionId}/invitations
Creates a one-time, expiring invitation with intended scope. The response must not reveal whether unrelated user accounts exist.

### POST /api/v1/invitations/{token}/accept
Validates token hash, expiry, revocation, intended recipient and one-time use. Do not accept a token twice.

## 3. Issue intake and queries

### POST /api/v1/issues
Command: SubmitIssue.
Input: description, concise summary if available, department/location where known, category suggestion, priority selection, optional attachment upload references, optional client idempotency key.
Server derives: actor, institution, report time, reference code, initial state REPORTED, triage queue, and audit context.
Response: issue reference, state, submitted timestamp, and permitted next-step information.
Must not accept client-supplied owner, verified status, actor, tenant authorization, event timestamp, or audit data.

### GET /api/v1/issues
Returns issues visible to the current actor within the active tenant and scope. Supports validated status, category, department, owner, due-state, and time-range filters. Pagination and counts must be tenant- and permission-scoped.

### GET /api/v1/issues/{issueId}
Returns only permitted fields and comments. A reporter sees only their own issue and reporter-visible comments unless institution policy says otherwise.

### GET /api/v1/issues/{issueId}/events
Returns an authorized, safe timeline. Do not expose hidden internal notes, security metadata, secrets, or other tenant events.

## 4. Lifecycle commands

No generic PATCH /issues/{id} endpoint may directly set state, owner, verification result, or arbitrary audit fields.

Provide explicit commands:
- POST /issues/{id}/triage
- POST /issues/{id}/assign
- POST /issues/{id}/reassign
- POST /issues/{id}/start-work
- POST /issues/{id}/hold
- POST /issues/{id}/resume
- POST /issues/{id}/comments
- POST /issues/{id}/submit-resolution
- POST /issues/{id}/verify
- POST /issues/{id}/request-evidence
- POST /issues/{id}/reject-resolution
- POST /issues/{id}/reopen
- POST /issues/{id}/escalate
- POST /issues/{id}/cancel

Every command:
1. validates session and current membership;
2. authorizes operation and scope;
3. validates current issue state;
4. validates required payload and reason;
5. checks expected issue version;
6. applies transition and appends event transactionally;
7. inserts outbox notification events in the same transaction;
8. returns current state and new version.

## 5. Assignment semantics

Assign input includes target owner, optional deadline policy selection, and reason where required. The server verifies target membership, department scope, active status, and responsibility eligibility.

Reassign requires reason and expected version. It closes the previous active assignment record and creates a new one in the same transaction. Exactly one active primary assignment must remain.

## 6. Resolution and verification semantics

Submit-resolution requires a meaningful description and category-required evidence. It references an immutable resolution submission record and moves the issue to RESOLUTION_SUBMITTED/AWAITING_VERIFICATION through approved transitions.

Verify input includes decision, reason where required, resolution submission ID, and expected version. The server verifies verifier permission, independent actor rule, policy snapshot, and correct pending state. A successful approval creates a verification record and transitions to VERIFIED_CLOSED atomically.

The client cannot submit a bare boolean such as verified=true or close=true.

## 7. Attachments

Use a two-step pattern:
1. Request an upload intent after checking issue scope, quota, file size, and policy.
2. Upload to private quarantine storage using a short-lived credential or server proxy.
3. Confirm upload and scan asynchronously.
4. Link only scanned, allowed content to an issue.
5. Download only after a fresh authorization check and short-lived access issuance.

The client cannot choose arbitrary object paths or mark a file scanned.

## 8. Notifications and operations

- GET /api/v1/notifications: user-visible notifications within scope.
- POST /api/v1/notifications/{id}/read: mark read by the user; does not imply the underlying issue was acted upon.
- GET /api/v1/admin/jobs: authorized operations view of job state and dead letters.
- POST /api/v1/admin/jobs/{id}/retry: audited, authorized replay with idempotency safeguards.
- GET /api/v1/admin/audit: scoped audit query.
- POST /api/v1/admin/exports: create tenant-scoped export job.
- GET /api/v1/admin/exports/{id}: check status.
- POST /api/v1/admin/exports/{id}/download: issue short-lived authorized download.

Admin paths are not automatically authorized by their URL prefix.

## 9. Webhooks

Webhook endpoint paths are versioned and provider-specific. Validate:
- signature over exact raw request bytes;
- provider timestamp and tolerance;
- event ID and replay state;
- provider account and expected tenant/integration association;
- allowed event type and schema;
- duplicate delivery idempotency.

A webhook must never directly set an issue to closed or verified. Translate a valid callback into an internal event and run the normal domain checks. Store minimal safe provider metadata.

## 10. Error model

Use stable machine-readable codes, for example:
- UNAUTHENTICATED
- FORBIDDEN
- NOT_FOUND
- VALIDATION_FAILED
- INVALID_STATE_TRANSITION
- VERSION_CONFLICT
- IDEMPOTENCY_CONFLICT
- RATE_LIMITED
- FILE_QUARANTINED
- POLICY_REQUIRES_VERIFIER
- EXTERNAL_PROVIDER_UNAVAILABLE
- INTERNAL_ERROR

Do not reveal whether a foreign tenant object exists. Return a generic not-found or forbidden response according to the chosen threat model. Include correlation ID for support without leaking internal details.

## 11. API versioning and compatibility

- Keep browser-internal API and external integration contracts conceptually separate.
- Version external webhook and integration schemas.
- Avoid breaking changes without migration or deprecation plan.
- Document pagination, rate limits, error codes, and permission requirements.
- Use contract tests for critical workflows.
- Never rely on undocumented provider payload behavior.
