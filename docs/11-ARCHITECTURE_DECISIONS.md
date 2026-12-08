# Architecture decision record log

This file records decisions that affect system structure, security, data, or operating cost. Update it when an option is selected or a provisional choice changes. Do not silently replace a decision in code.

## ADR-001 — Modular monolith for first release

**Status:** Accepted as initial direction.

**Decision:** Build one modular application with clear domain, application, presentation, persistence, and infrastructure boundaries.

**Reason:** The first milestone is a coherent institutional workflow. Microservices would add deployment, identity, observability, and consistency complexity before scale or team boundaries justify them.

**Consequences:** Modules must have explicit ownership and contracts. Extraction into services remains possible only after measured need and a documented decision.

## ADR-002 — PostgreSQL as system of record

**Status:** Accepted as initial direction.

**Decision:** Use PostgreSQL for institution, membership, issue, lifecycle, verification, audit, and job metadata.

**Reason:** Relational constraints and transactions support tenant boundaries, assignment uniqueness, workflow integrity, and atomic event/outbox writes.

**Consequences:** Schema changes are migrations. Constraints and RLS are required. Analytics and operational queries must remain tenant-scoped.

## ADR-003 — Supabase Auth and PostgreSQL RLS

**Status:** Preferred; validate in repository/environment audit.

**Decision:** Use Supabase Auth for identity and MFA capability, and PostgreSQL RLS for database-enforced tenant isolation, if the chosen deployment and operating model support correct JWT propagation.

**Reason:** Identity and database policy can be integrated without building a custom identity service.

**Consequences:** Ordinary user data access must execute in the user's auth context. Service-role access bypasses RLS and is not permitted for ordinary user requests. Validate RLS for every tenant-owned table and storage object. If the model cannot be enforced safely, reconsider the provider before building feature logic.

## ADR-004 — Explicit command-based issue lifecycle

**Status:** Accepted.

**Decision:** Consequential lifecycle changes use explicit application commands; no generic arbitrary status update.

**Reason:** Assignment, verification, cancellation, reopening, and escalation have different authorization and evidence requirements.

**Consequences:** Domain transition table and command tests are mandatory. API surface is more explicit.

## ADR-005 — Independent verification before closure

**Status:** Accepted product invariant.

**Decision:** The person who submits resolution cannot verify their own resolution by default. High-risk categories cannot allow self-verification.

**Reason:** Closure must provide evidence beyond the owner's own assertion.

**Consequences:** Separate verifier permission, verification records, and configurable policy are required. Any exception is explicit and audited.

## ADR-006 — Transactional outbox for notifications

**Status:** Accepted.

**Decision:** Business state changes and outbox event insertion commit in one database transaction; external provider sends happen asynchronously.

**Reason:** External delivery can fail or be delayed and must not corrupt the canonical issue workflow.

**Consequences:** Worker processing is at-least-once in practice; idempotency and duplicate-safe behavior are required. Do not claim exactly-once delivery.

## ADR-007 — Core product does not depend on AI

**Status:** Accepted.

**Decision:** All essential reporting, assignment, follow-up, escalation, resolution, and verification flows function with AI disabled.

**Reason:** Institutional accountability must remain predictable, available, and auditable regardless of AI provider.

**Consequences:** AI is an optional adapter. Model outputs are suggestions only and cannot mutate authority-bearing records.

## ADR-008 — Private attachment storage and quarantine

**Status:** Accepted.

**Decision:** Attachments are private and unavailable for ordinary download until validation and scanning are complete.

**Reason:** Issue evidence can contain confidential data and malicious files.

**Consequences:** Secure upload intent, scanning, short-lived authorized download, and retention controls are needed before attachment upload is released.

## ADR-009 — Public specification repository; no secrets or production data

**Status:** Accepted.

**Decision:** Product specifications are maintained in a public GitHub repository. No credentials, real reports, customer exports, or private configuration may be committed.

**Reason:** The builder needs transparent access to the canonical handoff; sensitive runtime material belongs in secret managers and protected environments.

**Consequences:** Every commit receives secret/data hygiene review. Exposed credentials must be rotated even if a later commit removes them.

## ADR-010 — First integration is email after internal notifications

**Status:** Accepted as rollout order.

**Decision:** Build internal notifications first, email second, and messaging platforms later as separate adapters.

**Reason:** External channels introduce identity, cost, consent, provider, and webhook concerns. They must not gate the core workflow.

**Consequences:** Provider interfaces, idempotency, signature validation, and outage behavior are designed before each integration is activated.

## Open decisions to close during implementation

- Exact Next.js, TypeScript, Supabase, PostgreSQL, and dependency versions.
- Data-access library and repository implementation style.
- Background job technology and hosting compatibility.
- Object-storage scanning provider and quarantine flow.
- Institution and department role granularity.
- Anonymous-reporting policy and follow-up mechanism.
- Verification levels by category and risk.
- Deadline calendar/business-hours requirements.
- Email provider and delivery status semantics.
- RTO, RPO, backup retention, and recovery location.
- Applicable legal and contractual requirements for each institution.

Record the selected option, alternatives considered, consequences, date, and evidence for each decision. Do not invent a provider or claim a capability before validating it.
