# STILL OPEN — principal product and engineering specification

**Product statement:** Nothing reported should disappear.

**Category:** Institutional issue-accountability and verified-resolution system.

**Primary job:** Ensure operational issues raised inside an institution are captured, assigned, followed up, escalated when necessary, and independently verified before closure.

This document is the controlling product and engineering specification. Implementation details may evolve through recorded architecture decisions, but the product invariants below cannot be weakened casually.

## 1. The problem

Institutions already receive reports: a broken water point, a failed machine, an unsafe corridor, a missing supply, a leaking roof, a blocked process, a broken classroom projector, or a facility that is not functioning. The gap is often not the ability to record a complaint. It is what happens afterwards.

Reports can be lost in chats, verbal conversations, notebooks, email threads, spreadsheets, or personal memory. Ownership becomes unclear. Follow-up is inconsistent. Escalations happen informally. A task may be marked complete without evidence that the problem was actually fixed.

STILL OPEN turns this weak handoff into a traceable accountability workflow.

## 2. Product thesis and differentiation

The product is not another place to store tasks. It is an accountability mechanism with explicit ownership and independent verification.

- Recording an issue creates a traceable record, not a claim of resolution.
- Assignment creates a named responsibility, not merely a notification.
- Follow-up is durable and policy-driven, not dependent on someone remembering.
- Escalation makes overdue accountability visible, but does not silently change ownership.
- Resolution submission begins verification; it does not end the issue.
- Independent verification is the control that makes closure meaningful.

**Core capabilities:** Report, Assign, Remind, Escalate, Verify.

## 3. Users and institutional contexts

One configurable engine supports schools, universities, hospitals and clinics, factories, industrial facilities, offices, public departments, and NGOs.

Potential users include:
- Reporter: person submitting an issue.
- Triage staff: person or queue reviewing and categorizing new reports.
- Responsible person: person accountable for taking action.
- Department manager: supervises issues and staff within a department.
- Supervisor: sees authorized cross-department or institution-level operational work.
- Verifier: independently checks the submitted resolution.
- Institution administrator: configures the institution, departments, memberships, policies, and categories.
- Platform operator: operates the SaaS platform with restricted, audited support authority.

A person may have memberships in multiple institutions. The active tenant and scope must be explicit and independently verified for every request.

## 4. Product principles

1. Simple for users; rigorous underneath.
2. A report must never disappear silently.
3. Every active issue is accountable to a person or an explicitly accountable triage queue.
4. Every assigned issue has exactly one primary accountable owner.
5. Every transition is authorized, validated, and recorded.
6. Notification is not proof of delivery.
7. A submitted resolution is not a verified resolution.
8. Closure requires the institution's configured verification level.
9. Institution data belongs to the institution and is isolated from other tenants.
10. Core functionality works without AI or external messaging.
11. AI may assist with suggestions but cannot independently authorize or change workflow state.
12. Security decisions are enforced on the server and database, not in the interface.
13. The system must be observable, recoverable, testable, and honest about failures.
14. Do not add a module unless it solves a demonstrated part of the accountability workflow.

## 5. Product boundaries

STILL OPEN is not:
- an ERP, HRIS, payroll, finance, inventory, procurement, or full asset-management suite;
- a generic project-management board;
- a patient record, clinical record, diagnosis, prescribing, or hospital information system;
- a student discipline, child protection, safeguarding, social-work, or confidential case-management system;
- an emergency dispatch or life-safety response service;
- a generic AI chatbot.

Hospitals may use the first version for operational and facilities issues only. Do not collect patient-identifiable information, diagnoses, clinical records, or treatment details. Schools must not use ordinary issue reporting to process student safeguarding or disciplinary cases. The product must warn that imminent danger or clinical emergencies require existing emergency procedures.

## 6. First-release scope

Must have:
- institution onboarding and configuration;
- authentication, secure sessions, and MFA capability;
- institutions, departments, profiles, memberships, roles, and scoped permissions;
- issue intake with a stable reference;
- triage, category, priority, and status;
- accountable owner and assignment history;
- comments and a useful issue timeline;
- explicit due date or explicit no-deadline policy;
- durable reminders and escalation;
- resolution submission;
- independent verification;
- reopen and reject-with-reason paths;
- internal notifications and email adapter;
- institution-scoped basic operational overview;
- audit history and data export capability;
- responsive, accessible web UI;
- tenant isolation and a meaningful security test suite.

May follow after a safe core:
- Telegram and WhatsApp intake/notifications;
- advanced analytics;
- configurable SLA calendars;
- AI-assisted categorization or duplicate suggestions;
- integration with external asset or maintenance systems.

Do not implement optional features before the core workflow and security foundations pass their gates.

## 7. The reporting experience

A straightforward report should take less than 30 seconds to submit, excluding network delays and optional attachments.

The interface should feel like a guided conversation, not a complex form:
1. Ask what happened, in plain language.
2. Ask for the relevant location or department when not already known.
3. Ask for urgency/impact using understandable choices.
4. Offer optional photo or document evidence.
5. Summarize the report and allow correction.
6. Confirm receipt and provide a reference.

Required fields should be the minimum necessary to route and act. Do not require the reporter to know the institution's internal org chart. The application may suggest a category or priority, but the user or authorized triager must be able to correct it. Natural-language input is a convenience, not an authoritative decision.

Anonymous reporting is a policy option, not a default assumption. If enabled, it needs abuse controls and a secure way for the reporter to follow the status without disclosing identity. Do not promise anonymity if logs, identity providers, or institutional policy can reveal identity; explain the actual privacy model.

## 8. Issue lifecycle

Canonical states:
- REPORTED
- TRIAGED
- ASSIGNED
- IN_PROGRESS
- RESOLUTION_SUBMITTED
- AWAITING_VERIFICATION
- VERIFIED_CLOSED
- ON_HOLD
- REJECTED
- CANCELLED
- REOPENED

State changes occur only through explicit server-side domain commands. Do not provide a generic update endpoint that accepts arbitrary status values.

Canonical path:
REPORTED → TRIAGED → ASSIGNED → IN_PROGRESS → RESOLUTION_SUBMITTED → AWAITING_VERIFICATION → VERIFIED_CLOSED.

Alternative paths:
- Triage may reject a report with a reason or cancel an accidental/test report under permission.
- An issue may be put ON_HOLD with a reason, responsible actor, and review/resume condition. Resumption must return it to an allowed active state.
- Verification may reject the resolution or request additional evidence. The issue returns to an active working state, normally IN_PROGRESS, with the decision and reason preserved.
- A previously closed issue may be REOPENED by an authorized actor when the problem recurs or verification is invalidated. The prior closure remains in history.
- Cancellation and rejection are not deletion. They remain visible in authorized history and analytics with reasons.

Every transition records actor, institution, previous state, new state, timestamp, reason, and relevant command/correlation ID. State mutation and event creation commit atomically.

## 9. Ownership and accountability

Before assignment, every report must sit in an explicit triage queue with an accountable role or team and a defined triage expectation. It must not be ownerless.

After assignment, exactly one primary responsible person is accountable at a time. Followers, watchers, and commenters do not replace the primary owner.

Reassignment:
- requires permission and a reason;
- records old and new owner, actor, and timestamp;
- preserves all prior assignment history;
- notifies relevant parties through durable jobs;
- cannot be disguised as a new issue.

An escalation increases visibility and may notify a higher authority, but does not silently transfer ownership. A separate explicit reassignment is required.

Staff departure, suspension, leave, or membership revocation must not leave issues permanently orphaned. The system must flag, queue, and reassign affected issues under institution policy with a recorded reason.

## 10. Resolution and independent verification

The owner submits:
- a description of what was done;
- evidence required by the issue category or risk policy;
- optional structured completion details;
- a request for verification.

The verifier must be authorized for the institution and relevant scope. By default, the resolver cannot verify their own work. A verifier can:
- approve and close;
- reject the resolution with a reason;
- request additional evidence;
- reopen the issue when the reported problem remains or recurs.

Verification records include verifier, time, decision, reason, evidence references, policy/risk level, and any exception. Verification policy can be configured by institution and category. High-risk categories must not permit self-verification. Any exceptional policy must be explicit, narrow, and audited.

The system must distinguish time to resolution submission from time to verification and time to final closure.

## 11. Priority, deadlines, and escalation

Do not equate priority with deadline. Priority represents impact/urgency; deadline represents an institution-approved expected action time.

Every issue must have either:
- an explicit deadline, calculated from a documented policy; or
- an explicit no-deadline reason/policy.

Use server-side time calculations. Store timestamps in UTC and preserve institution timezone for display and calendar rules. Policies may later define business hours, holidays, working calendars, and pause rules. Do not implement silent deadline changes.

Escalation rules should be understandable and configurable:
- time-based reminder before due;
- overdue notification;
- subsequent escalation to a supervisor or manager;
- repeated escalation only within bounded policy;
- manual escalation with reason.

Record each escalation, target, attempted channel, outcome, and policy rule. Escalation must not falsely imply that the recipient saw or acted on it.

## 12. Tenant, departments, and membership model

An institution is the primary tenant boundary. Departments are scopes inside the tenant. A user may belong to multiple institutions and multiple departments, with different roles and scopes.

The server derives tenant context from the authenticated session and a current active membership. It must not trust an institution ID supplied by the browser. Every tenant-owned database row carries an institution identifier or is joined through a strictly enforced tenant-owned parent. Foreign keys and constraints should prevent cross-tenant relationships.

Revoked, suspended, expired, or removed memberships lose access immediately according to the session invalidation policy. Membership revocation must also address active sessions and long-lived tokens. Institution administrators cannot grant themselves platform super-admin authority.

## 13. AI and automation policy

The core app works when all AI services are disabled.

Permitted optional assistance:
- suggest a report category;
- suggest a priority for human confirmation;
- detect likely duplicate reports for human review;
- summarize a long thread for an authorized user;
- draft a neutral reminder using approved templates.

Prohibited autonomous actions:
- closing, rejecting, cancelling, or verifying an issue;
- changing owner or tenant;
- overriding permission checks;
- modifying submitted evidence or audit history;
- suppressing escalation;
- making safety-critical decisions;
- presenting generated text as a verified fact.

AI output is untrusted input. Validate it, label suggestions, preserve source records, require human confirmation, and log consequential use. Do not send sensitive issue contents to a third-party AI provider without a documented privacy basis, institution control, appropriate contractual safeguards, and explicit approval.

## 14. Notifications

The first release uses internal notifications and email. Other channels are adapters.

Notifications are queued durably after the business transaction using an outbox pattern. They are processed asynchronously with idempotency, bounded retries, backoff, attempt history, and a dead-letter path.

Separate these concepts in data and UI:
- queued;
- attempted;
- accepted by provider;
- delivered (only when the provider supplies a reliable delivery receipt);
- read (only if supported and confirmed);
- user action.

A notification failure must not undo a report, assignment, resolution submission, or verification decision.

## 15. Audit and evidence

Maintain an append-only application-level event history for lifecycle changes, assignments, verification, permissions, membership changes, policy changes, exports, privileged support access, and security-relevant operations.

Ordinary application users cannot edit or delete audit records. This does not make the table immutable against a database administrator, compromised server, or infrastructure operator. Do not claim cryptographic immutability unless implemented and independently validated. Higher assurance may use integrity checkpoints, separate backup credentials, or independently controlled exports.

Capture actor, tenant, action, object, time, outcome, reason, correlation ID, and safe metadata. Do not copy secrets or unnecessary report contents into audit logs.

## 16. Analytics

Tenant-scoped metrics:
- reports received;
- issues assigned;
- active and overdue issues;
- time to assignment;
- time to owner acknowledgement or first action;
- time to resolution submission;
- time to verification;
- time to verified closure;
- reopened issues;
- recurring categories or locations;
- escalation frequency;
- outstanding verification queue.

Definitions, time windows, denominators, and exclusions must be documented. Do not create simplistic public leaderboards or department rankings that hide issue severity, volume, staffing, complexity, or verification delays. Do not use fabricated demo metrics as institutional data.

## 17. User interface

Mobile-first responsive web application. Calm, professional, accessible and low-bandwidth aware. The UI should be simple and quiet, with clear hierarchy, readable statuses, restrained colour, minimal decoration, and no unnecessary dashboards or duplicated actions.

Core screens:
1. Authentication and recovery.
2. Institution onboarding and department setup.
3. Institution overview.
4. Guided report form.
5. Issue inbox and filters.
6. Issue detail with timeline.
7. My assignments.
8. Department view.
9. Verification queue.
10. Escalation overview.
11. Basic reports.
12. Member and role management.
13. Institution settings and policies.
14. Audit history.

Do not build every screen before the underlying permissions and workflow exist. Every screen must include loading, empty, error, offline or retry, expired-session, and permission-denied states as appropriate.

## 18. Technical direction

Preferred first implementation:
- Next.js App Router and strict TypeScript.
- PostgreSQL as system of record.
- Supabase Auth with MFA capability.
- PostgreSQL RLS plus server-side authorization.
- Private object storage for attachments.
- Durable background job processing.
- Structured logs and error monitoring.
- Hosting and email provider accessed through adapters.

Use a modular monolith. Keep business logic provider-independent. Choose exact library versions after the repository audit. Do not introduce Prisma or another ORM just because it is familiar; select one data-access approach and document it. If using Supabase, normal user queries must retain the user's JWT context so RLS executes. Do not route normal user operations through a service-role client that bypasses RLS.

## 19. Engineering and delivery phases

Follow BUILD_PLAN.md. The required order is repository audit, domain design, database/security foundation, core issue engine, accountability/verification, frontend, integrations, hardening, controlled release.

Every schema change uses a migration. Every lifecycle operation has tests. Every tenant-owned resource has isolation tests. Every critical job has failure and retry tests. Every release has backup/restore evidence.

## 20. What counts as success

The first milestone is not a polished dashboard. It is one real institution with two properly isolated users completing a full report → assignment → follow-up → resolution submission → independent verification workflow, with durable history and proven tenant boundaries.

A working page is not a working system. A passing build is not an acceptance test. Automated tests are evidence, not proof of perfect security. Deployment is not operational readiness.

The coding agent must report what exists, what was tested, what failed, what remains risky, and what evidence supports each claim.
