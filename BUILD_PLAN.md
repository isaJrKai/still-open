# STILL OPEN — gated implementation plan

This plan is an execution contract, not a promise that work has already been completed. The coding agent must report the actual state after inspecting the repository.

## Phase 0 — Repository and environment audit

**Purpose:** establish what exists before changing it.

Tasks:
- Inspect source, framework, dependencies, scripts, lockfiles, tests, migrations, workflows, deployment files, and all tracked configuration.
- Identify repository history and current branch state.
- Run existing lint, type-check, tests, and build where safe.
- Inventory required services and environment-variable names without exposing values.
- Identify exposed credentials and report rotation requirements without reproducing them.
- Record baseline failures and technical debt.

Exit evidence:
- Repository inventory with paths and versions.
- Baseline command/result table.
- Environment/service dependency map.
- Verified current state, assumptions, and blockers.
- No implementation claim based solely on generated files or scaffold output.

## Phase 1 — Domain and architecture

**Purpose:** make the business rules and trust boundaries explicit before schema and UI decisions.

Tasks:
- Model issue lifecycle, state transitions, invariants, ownership, verification, duplicate handling, escalation, deadline semantics, and tenant membership.
- Finalize role scopes and action permission matrix.
- Complete data-flow and threat-model drafts.
- Define module boundaries, API contracts, event semantics, and provider adapters.
- Record architecture decisions and unresolved product choices.

Exit evidence:
- Reviewed domain model and transition table.
- Permission matrix with institution and department scope.
- Threat model covering external and insider threats.
- Architecture and data-flow diagrams or equivalent precise text.
- No unresolved ambiguity affecting tenant isolation, lifecycle integrity, or verification independence.

## Phase 2 — Database and security foundation

**Purpose:** make tenant boundaries and identity enforcement real before feature work.

Tasks:
- Establish migrations, constraints, foreign keys, indexes, and transaction conventions.
- Integrate authentication, secure session handling, MFA capability, invitations, account deactivation, and recovery.
- Implement membership and scoped authorization.
- Enable and test RLS on every tenant-owned table, including storage objects where used.
- Establish server-only privileged operations, audit events, request validation, security headers, and rate limits.
- Add tenant isolation and privilege-boundary tests before building the full application.

Exit evidence:
- Reproducible clean-database migration.
- Cross-tenant read/write/delete/storage tests pass for all relevant roles.
- Unauthenticated, removed-member, suspended-member, and wrong-department cases denied.
- Permission tests cover both allowed and denied actions.
- No service credential in client bundle, source control, or public runtime output.

## Phase 3 — Core issue engine

**Purpose:** implement the reliable record and lifecycle before analytics or integrations.

Tasks:
- Submit a report with a reference.
- Triage and categorize with correction capability.
- Assign one primary owner and maintain assignment history.
- Add comments and private attachments only after secure storage controls exist.
- Implement legal state transitions through domain use cases.
- Store append-only lifecycle events transactionally.
- Implement duplicate linking without silent merge/deletion.
- Handle retries, double submits, concurrency, and idempotency.

Exit evidence:
- End-to-end report → triage → assign → in-progress flow using real persistence.
- Invalid transitions and unauthorized actions rejected server-side.
- Duplicate request does not create duplicate issue or duplicate event.
- Event history accurately reflects actor, tenant, previous state, new state, reason, and time.

## Phase 4 — Accountability and verification

**Purpose:** ensure follow-up is durable and closure is trustworthy.

Tasks:
- Define and enforce institution-configured deadlines and escalation policies.
- Build durable notification outbox, workers, retry policy, dead-letter handling, and attempt records.
- Ensure escalation preserves owner and produces an auditable event.
- Allow the owner to submit a resolution with a clear description and required evidence.
- Route resolution to an independent authorized verifier.
- Support approve, reject, request-more-evidence, and reopen outcomes.
- Handle verifier absence, staff leave, reassignment, and policy exceptions.

Exit evidence:
- Jobs execute without an open browser.
- Provider outage does not lose reports or lifecycle transitions.
- Retry and duplicate delivery tests pass.
- Owner cannot self-verify by default.
- Issue cannot reach VERIFIED_CLOSED without a valid verification record.
- Rejected verification returns the issue to an active state with reason and history.

## Phase 5 — Frontend and usable institution workflow

**Purpose:** expose the real engine through a simple and accessible interface.

Tasks:
- Build authentication, onboarding, issue reporting, inbox, issue detail/history, assignments, verification queue, department view, member management, settings, and minimal operational overview.
- Use server-derived permissions for every action.
- Support mobile, keyboard navigation, accessible forms, loading, empty, error, offline, and permission-denied states.
- Keep report submission fast and avoid excess dashboards, cards, and duplicate navigation.
- Clearly communicate that a report was received without implying it was resolved.

Exit evidence:
- Desktop and mobile E2E tests for reporter, owner, verifier, manager, and institution admin.
- Accessibility checks and manual keyboard/screen-reader review.
- Report can be submitted and tracked with no AI service configured.
- No mock data presented as live institutional activity.

## Phase 6 — First integrations

**Purpose:** add communication channels without coupling them to the core engine.

Order:
1. Internal in-app status and assignment notifications.
2. Email.
3. Optional Telegram adapter.
4. Optional WhatsApp adapter only after provider, consent, cost, opt-in, and webhook requirements are reviewed.

Requirements:
- Verify webhook signatures.
- Enforce replay protection and idempotency.
- Do not trust provider-supplied identity without linking and verification.
- Record attempts and outcomes accurately.
- Provider outage must not block core reporting or assignment.

Exit evidence:
- Integration contract and failure-mode tests for each enabled provider.
- No integration secret in code or client bundle.
- End-to-end tests with provider sandbox or controlled test doubles clearly labelled.

## Phase 7 — Verification and hardening

Tasks:
- Run unit, integration, RLS, security, E2E, responsive, accessibility, and failure-mode suites.
- Conduct independent adversarial review against docs/04-THREAT_MODEL.md and docs/13-ADVERSARIAL_REVIEW.md.
- Review dependencies, secrets, static analysis, headers, cookies, uploads, logs, and backups.
- Fix findings and retest. Record accepted residual risk explicitly.
- Test restore, migration rollback strategy, and incident procedures.

Exit evidence:
- Test report with exact commands, environment, commit SHA, and results.
- No unresolved critical/high security findings by default.
- Every material finding has reproduction, severity, remediation, and retest evidence.
- Backup restore and operational recovery have been exercised.

## Phase 8 — Controlled release

Tasks:
- Deploy migrations and application through an explicit release process.
- Verify production configuration without disclosing secrets.
- Confirm monitoring, alerting, backups, restore path, rate limits, email/domain setup, and owner support process.
- Run safe production smoke tests with synthetic or designated test records.
- Define RTO, RPO, retention, support coverage, and institution onboarding policy.
- Prepare rollback and incident communication plans.

Exit evidence:
- Deployment commit and environment recorded.
- Production smoke-test evidence.
- Backup and recovery evidence.
- Named operational owner and support route.
- Release checklist signed off by an authorized human.

## Phase governance

A later phase cannot compensate for a failed earlier phase. Do not build dashboards to hide broken permissions, add AI to compensate for missing workflows, or claim completion because the deployment URL loads.

Each phase is recorded as NOT STARTED, IN PROGRESS, BLOCKED, FAILED, or PASSED WITH EVIDENCE. A phase marked passed must link to the evidence.
