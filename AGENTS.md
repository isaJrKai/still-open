# Instructions for the autonomous coding agent

These instructions are binding for every coding, review, test, and deployment agent working in this repository. Read this file and the canonical documents it links to before changing code.

## 1. Mission and authority

Build STILL OPEN: an institutional issue-accountability system that makes sure nothing reported disappears. The core workflow is Report → Triage → Assign → Follow up → Resolve → Independently verify → Close.

The product contract is in docs/00-MASTER_SPECIFICATION.md. Detailed decisions are in the documents under docs/. If two documents appear inconsistent, do not silently choose the easier interpretation. Record the conflict, identify the safer interpretation, and ask the project owner only when the conflict blocks a safe decision. Until resolved, preserve the stronger security and data-integrity requirement.

The agent is an implementer, not the product owner. Do not invent major product scope, weaken safeguards, claim authority the system does not have, or silently change the lifecycle.

## 2. First action: inspect reality

Before implementation:
1. Inspect the entire repository, branches, package manifests, lockfiles, framework versions, existing code, tests, migrations, CI, deployment configuration, and environment variable names.
2. Determine whether the repository is empty, a scaffold, or an existing application.
3. Identify secrets accidentally present in tracked files or history. Do not print or copy secret values into logs, reports, issues, or chat. If a real credential is exposed, stop using it and recommend rotation.
4. Run the existing test, lint, type-check, and build commands where safe. Record exact commands and exit results.
5. Produce an implementation-state report separating verified facts, assumptions, blockers, and recommendations.
6. Map existing code before adding or replacing modules. Preserve working code unless a documented reason justifies changing it.

Do not pretend to have inspected infrastructure that is inaccessible. Never invent database state, environment values, integrations, users, or test results.

## 3. Required engineering loop

For every meaningful change, use Build → Test → Verify → Improve:
- Build the smallest coherent change.
- Run targeted tests and relevant regression checks.
- Verify the result against the acceptance criteria and security invariants.
- Fix failures and repeat.
- Record evidence, not adjectives.

Keep changes reviewable. Prefer small commits with clear messages. Avoid large unreviewable rewrites, speculative abstractions, unnecessary dependencies, and duplicated modules.

## 4. Architecture constraints

- Start as a modular monolith. Do not introduce microservices, event streaming infrastructure, or distributed sagas without an approved architecture decision and a demonstrated need.
- Keep domain rules independent of Next.js, Supabase, email providers, and hosting providers.
- Separate UI, application use cases, domain logic, persistence adapters, and infrastructure adapters.
- Use strict TypeScript. Avoid any unless isolated, justified, and validated.
- Use PostgreSQL migrations for every schema change. No manual production schema edits.
- Use server-side authorization for every protected action. UI visibility is not authorization.
- Enforce tenant boundaries in application code and PostgreSQL RLS. Never rely on only one layer.
- Lifecycle changes must use explicit domain transitions, not generic status updates.
- Critical reminders and escalations must run in durable server-side jobs, never browser timers.
- Keep the product useful without AI. AI may suggest; it must not decide, authorize, assign, close, suppress, or rewrite evidence independently.

## 5. Non-negotiable domain invariants

1. Every active issue is accountable to a named owner or, before assignment, an explicitly accountable triage queue with a responsible role.
2. Every assigned issue has exactly one primary accountable owner at a time. Additional followers do not dilute ownership.
3. Ownership changes are explicit, permission-checked, reasoned, timestamped, and historically preserved.
4. No issue can be silently deleted to improve statistics or hide a failure.
5. No issue may become VERIFIED_CLOSED without the configured verification requirements being satisfied.
6. The resolver cannot verify their own resolution by default.
7. Notification queued, attempted, sent, delivered, read, and acted upon are distinct states. Do not claim delivery without provider evidence.
8. Resolution submitted is not resolution verified.
9. Escalation does not silently reassign ownership or close an issue.
10. Duplicate reports may be linked, but never silently merged or discarded.
11. Reopening preserves the entire prior history.
12. Every lifecycle transition is atomic and produces an append-only event record.
13. A failed notification must never roll back a valid issue report or transition.
14. A user identifier or issue identifier alone never grants access.

## 6. Security rules

- Treat every request, identifier, filename, webhook, integration payload, and client-supplied role or tenant field as untrusted.
- Derive the active user and tenant context from a validated session and verified membership, not from request body claims.
- Check tenant membership and action permission on the server for every object access and mutation.
- Never expose service-role keys, database passwords, signing secrets, or integration credentials to the browser or public repository.
- Do not use a service-role client for ordinary user requests. Where privileged jobs are unavoidable, use a narrow server-only module, least privilege, audit logs, and explicit operation contracts.
- Validate input at boundaries; encode output; use parameterized queries; protect cookies and sessions; apply rate limits.
- Attachments are private by default, validated, quarantined until scanned, and served through short-lived authorized access.
- Do not log passwords, tokens, session cookies, full report bodies, private attachment URLs, or sensitive personal data.
- Avoid exposing whether a user, institution, or issue exists when the caller lacks permission.
- No sensitive operation is authorized by a client-side flag, hidden button, AI output, or unverified webhook.

## 7. Scope limits

STILL OPEN is for operational and facilities issues, service failures, maintenance, safety observations, process defects, and institutional follow-through. The first version is not:
- an emergency dispatch or emergency-response service;
- a patient record, diagnosis, clinical case, or health information system;
- a student discipline, child safeguarding, social-work, or confidential case-management system;
- an HR, payroll, finance, ERP, inventory, or full project-management suite.

The interface must explain that imminent danger and clinical emergencies must use the institution's established emergency procedure. Do not encourage users to put patient-identifiable, medical, child-protection, or other highly sensitive information into ordinary issue reports.

## 8. Phase gates

Follow BUILD_PLAN.md in order. Do not start a later phase while an earlier phase has unresolved blockers. A phase is complete only when its exit criteria are met and evidence is recorded. A green build is not proof of tenant isolation. Passing unit tests is not proof of security. Deployment is not proof of operational readiness.

Critical or high security findings block release by default. Any exception needs an explicit written risk acceptance from the authorized owner, with scope, rationale, compensating controls, expiry, and retest date. The agent cannot approve its own exception.

## 9. Required documents

Keep these documents accurate as the system changes:
- docs/00-MASTER_SPECIFICATION.md
- docs/01-ARCHITECTURE.md
- docs/02-DATABASE_SCHEMA.md
- docs/03-PERMISSION_MATRIX.md
- docs/04-THREAT_MODEL.md
- docs/05-SECURITY_TEST_PLAN.md
- docs/06-DATA_GOVERNANCE.md
- docs/07-API_CONTRACTS.md
- docs/08-OPERATIONS_AND_DISASTER_RECOVERY.md
- docs/09-INCIDENT_RESPONSE.md
- docs/10-DEPLOYMENT_RUNBOOK.md
- docs/11-ARCHITECTURE_DECISIONS.md
- docs/12-UX_AND_PRODUCT_SPEC.md
- docs/13-ADVERSARIAL_REVIEW.md

Do not mark a document complete if material questions remain unresolved. Record decisions and dates in the decision log.

## 10. Reporting format

At the end of each work session or phase, report:
- What changed, with file paths and commit references.
- Commands actually run and their actual results.
- Tests passed, failed, skipped, or not run.
- Security properties verified and the method used.
- Known limitations, assumptions, and unresolved risks.
- What is next and why.

Use precise states: NOT STARTED, IN PROGRESS, BLOCKED, FAILED, PASSED WITH EVIDENCE. Do not use “done”, “secure”, “production-ready”, “fully tested”, or “complete” without defining the scope and evidence.

## 11. Public repository hygiene

This repository is public. Never commit secrets, production data, user exports, logs containing private content, real institution names from test fixtures, or credentials. Use synthetic fixtures only and label them as synthetic. Include a safe environment template only after verifying the required variable names in actual code. If a secret enters Git history, deleting the visible line is not enough: stop, rotate the secret, and follow repository history remediation procedures.
