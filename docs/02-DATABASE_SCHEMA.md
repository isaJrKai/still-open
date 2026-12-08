# Database schema design

This document defines the logical schema. The implementation agent must convert it into reviewed PostgreSQL migrations, constraints, indexes, and RLS policies. It is not permission to create an incomplete schema by guessing column details.

## 1. Global conventions

- Use UUID primary keys unless a measured reason supports another type.
- Use timestamptz for instants and store them in UTC.
- Every tenant-owned entity must carry institution_id or be linked through a strictly tenant-owned parent with database-enforced constraints.
- Use created_at and updated_at where meaningful. Preserve actor IDs and event times for consequential actions.
- Prefer explicit enums or validated reference tables for controlled values. Choose one strategy consistently and document migration implications.
- Add foreign keys, NOT NULL, CHECK, UNIQUE, and indexes to encode invariants in the database wherever possible.
- Prefer soft-termination or state transitions over deleting operational records. Audit evidence must not disappear through ordinary user actions.
- Apply RLS to every tenant-owned table and storage-object metadata table.
- Define deletion and retention semantics before cascading destructive foreign keys.

## 2. Identity and institution tables

### institutions
- id, name, slug, status, timezone, locale, created_at, updated_at.
- slug unique under the product's tenancy rules.
- status controls onboarding, active, suspended, or terminated access.

### departments
- id, institution_id, name, code, status, parent_department_id nullable, created_at, updated_at.
- unique department code or normalized name within institution as policy requires.
- parent relationship must not cross institution boundary.

### profiles
- id matching the auth provider's stable user ID, display_name, email snapshot if needed, phone snapshot only if needed, status, created_at, updated_at.
- Do not store credentials or secrets here.
- Minimize personal data and avoid keeping stale provider identity fields as authoritative.

### memberships
- id, institution_id, user_id, status, invited_by, accepted_at, revoked_at, created_at, updated_at.
- Unique active membership per institution/user or an equivalent constraint.
- Revocation and suspension must immediately affect authorization.

### membership_role_grants
- id, institution_id, membership_id, role_id, scope_type, scope_id nullable, granted_by, granted_at, expires_at nullable, revoked_at nullable, reason nullable.
- Each grant attaches a role to a specific active membership and an explicit scope: institution or department.
- A department-scoped grant must reference a department in the same institution. An institution-scoped grant must not carry a department scope ID.
- Do not store role authority only in a mutable client token. Effective permissions are resolved from current grants.
- Revocations and expiry must affect authorization promptly and preserve historical grant events.
- Enforce foreign keys and a uniqueness rule that prevents duplicate active grants for the same membership, role, and scope.

### membership_departments
- membership_id, department_id, institution_id, created_at.
- Composite constraints ensure that department and membership belong to the same institution.
- Use for department-scoped roles and assignments.

### roles, permissions, role_permissions
- Define platform and institution role keys and explicit permission keys.
- Include scope semantics (platform, institution, department, own assignment) in permission evaluation.
- Do not encode authorization as ad hoc role-name comparisons scattered through routes.

### invitations
- id, institution_id, invited_email or normalized recipient, intended role/scope, token_hash, expires_at, accepted_at, revoked_at, created_by.
- Store only a hash of a high-entropy invitation token.
- Enforce expiry, one-time use, and replay prevention.

## 3. Issue tables

### issue_categories
- id, institution_id, name, description, active, verification_level, default_priority, default_deadline_policy_id nullable.
- Categories are institution-configurable. Protect category deactivation from orphaning issue history.

### issues
- id, institution_id, reference_code, reporter_user_id nullable, reporter_contact_mode, department_id nullable, category_id nullable, title or short_summary, description, location_text nullable, priority, status, accountable_queue_id, primary_owner_user_id nullable, due_at nullable, no_deadline_reason nullable, resolution_submitted_at nullable, verified_closed_at nullable, reopened_at nullable, version, created_at, updated_at.
- Unique reference_code within institution.
- CHECK exactly one of due_at or no_deadline_reason is set once triaged according to policy.
- Department, category, queue, and owner references must be institution-consistent.
- version supports optimistic concurrency.
- Do not assume reporter_user_id is always present; anonymous reporting is institution policy.

### triage_queues
- id, institution_id, department_id nullable, name, responsible_role_or_team, active, created_at.
- A report awaiting assignment is still owned by an accountable queue, not ownerless.

### issue_assignments
- id, institution_id, issue_id, owner_user_id, assigned_by, reason, assigned_at, ended_at, end_reason.
- Preserve complete assignment history.
- Enforce at most one active primary assignment per issue with a partial unique index.
- The active assignment and issues.primary_owner_user_id must agree; preferably remove duplication or enforce consistency through a transaction/constraint strategy.

### issue_comments
- id, institution_id, issue_id, author_user_id, body, visibility, created_at, edited_at nullable, deleted_at nullable, edit_reason nullable.
- User-visible edits/deletions must preserve audit context. Sensitive content should not be copied into generic logs.
- Define whether reporters can see internal-only comments. Default internal comments are hidden from reporters.

### issue_events
- id, institution_id, issue_id, sequence_number, event_type, actor_user_id nullable for system event, previous_state nullable, new_state nullable, reason nullable, safe_metadata JSONB, correlation_id, occurred_at.
- Unique issue_id + sequence_number.
- Append-only from application perspective. Ordinary users cannot update/delete.
- State mutation and event append occur in one transaction.
- Avoid storing entire report bodies, credentials, or file contents in event metadata.

## 4. Resolution and verification

### resolution_submissions
- id, institution_id, issue_id, submitted_by, description, submitted_at, status, supersedes_submission_id nullable.
- Preserve previous submissions and rejected attempts.
- Status values must be narrowly defined and transitions validated.

### verification_records
- id, institution_id, issue_id, resolution_submission_id, verifier_user_id, decision, reason, policy_snapshot, decided_at, exception_code nullable.
- Enforce decision enum and valid relationship to submission and issue.
- Resolver and verifier must differ unless an explicit institution policy exception applies; high-risk categories disallow the exception.
- Store a policy snapshot or version so later policy changes do not rewrite the meaning of a prior decision.

## 5. Deadline, escalation, and notifications

### deadline_policies
- id, institution_id, name, priority/category conditions, duration or calendar rule, business_hours_calendar_id nullable, active, version, created_at.
- Record which policy version produced a due date.

### escalation_policies
- id, institution_id, name, conditions, ordered_steps, active, version, created_at.
- Validate bounded escalation steps and authorized targets.
- Escalation does not change owner unless a distinct reassignment command is executed.

### escalation_events
- id, institution_id, issue_id, policy_id, step, target_user_or_role, reason, created_at, outcome.
- Record each actual escalation decision.

### outbox_events
- id, institution_id nullable for platform events, aggregate_type, aggregate_id, event_type, payload_minimized, idempotency_key, status, available_at, created_at, processed_at.
- Insert within the transaction that changes business state.
- Payload contains identifiers and minimal safe metadata, not full sensitive content.

### notification_jobs
- id, institution_id, issue_id nullable, recipient_ref, channel, template_key, payload_minimized, idempotency_key, status, attempts, next_attempt_at, created_at, completed_at.
- Unique idempotency key within defined scope.
- Distinguish queueing from provider acceptance/delivery.

### notification_attempts
- id, notification_job_id, provider, attempted_at, result, provider_message_id nullable, safe_error_code nullable, retryable, elapsed_ms nullable.
- Never store auth headers, provider secrets, or full sensitive payload.

### notification_preferences
- user_id, institution_id, channel, enabled, verified_at nullable, updated_at.
- Respect consent and policy for optional external channels.

## 6. Attachments

### issue_attachments
- id, institution_id, issue_id, uploaded_by, object_key, original_filename_sanitized, claimed_mime_type, detected_mime_type, byte_size, checksum, scan_status, quarantine_status, created_at, deleted_at nullable.
- Object keys must be random and private.
- Enforce scan status before download.
- Keep original filenames out of public URLs and sanitize when displayed.

## 7. Audit, support, exports, and integrations

### audit_events
- id, institution_id nullable, actor_user_id nullable, actor_type, action, object_type, object_id, outcome, reason nullable, correlation_id, safe_metadata, occurred_at.
- Append-only in ordinary application paths.
- Includes membership, role, policy, export, support access, and security-relevant activity.

### support_access_grants
- id, institution_id, granted_by, operator_user_id, scope, reason, starts_at, expires_at, revoked_at, approval_reference.
- Time-limited and least privilege. Emergency break-glass use requires a separate policy and prominent audit.

### export_jobs
- id, institution_id, requested_by, scope, status, object_key nullable, expires_at nullable, created_at, completed_at.
- Export objects private, time-limited, and audited.

### integrations
- id, institution_id, provider, status, config_public, credential_reference, created_at, rotated_at.
- Secrets live in a secret manager, not plaintext database configuration.
- Webhook replay/idempotency data is separately retained.

### idempotency_keys
- id, institution_id nullable, actor_scope, key_hash, request_fingerprint, response_reference, expires_at, created_at.
- Store a hash of client keys where appropriate. Prevent reuse of the same key with a different request payload.

### audit_integrity_checkpoints (higher-assurance option)
- checkpoint range, hash, algorithm, created_at, external_anchor_reference.
- Do not claim tamper-proof audit storage without an independent trust boundary and verified implementation.

## 8. Constraints and transaction requirements

At minimum:
- Composite foreign keys prevent cross-institution references.
- Unique institution-scoped issue reference.
- Unique issue event sequence.
- Partial unique index for one active primary assignment.
- Check constraints for due date versus no-deadline reason.
- Valid state/priority/decision enum constraints.
- Foreign keys preserve historical actor references according to deletion policy.
- RLS on every tenant-owned table.
- Atomic transaction for issue state change, issue event, and outbox insertion.
- Optimistic concurrency or row locking for concurrent transitions.
- Idempotency for report submission, lifecycle commands, provider webhooks, and job execution.
- No cascading delete that removes audit or lifecycle evidence.

## 9. RLS design rules

- Deny by default.
- Check active membership in the row's institution.
- Check department scope for scoped roles.
- Keep role grants institution-scoped; no user-controlled role claim.
- Recheck membership for every sensitive operation.
- Apply RLS to SELECT, INSERT, UPDATE, and DELETE; deny DELETE for append-only events.
- Ensure SECURITY DEFINER functions, if any, use a fixed search_path, minimal privileges, explicit caller authorization, and review.
- Test RLS directly with multiple JWT identities and hostile tenant/department identifiers.
- Protect storage object reads and writes consistently with metadata authorization.

## 10. Implementation caution

Do not create every optional table before a real use case needs it. This document is a target logical model. Start with the smallest schema that enforces the first-release invariants, but do not omit tenant isolation, membership, lifecycle events, assignment history, verification records, idempotency, or durable notifications where those capabilities are being implemented. Document deferred tables and migrations explicitly.
