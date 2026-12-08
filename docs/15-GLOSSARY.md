# Domain glossary

Use these terms consistently in code, API contracts, UI labels, tests, analytics, and operational documentation.

- **Institution / tenant:** An organization whose records are isolated from every other organization.
- **Department:** An organizational scope within one institution.
- **Membership:** A user's active relationship with an institution. Authentication alone is not membership.
- **Role grant:** A role assigned to a membership at institution or department scope.
- **Reporter:** A person submitting an issue.
- **Triage:** Review and routing of a newly reported issue.
- **Triage queue:** The accountable intake destination before a primary owner is assigned.
- **Primary owner / responsible person:** The one person accountable for progressing an assigned issue at a given time.
- **Follower / watcher:** A person who may receive updates but does not replace the primary owner.
- **Verifier:** An independently authorized person who reviews a submitted resolution.
- **Issue:** The durable record of an operational problem and its accountability history.
- **Resolution submission:** The owner's claim and evidence that the issue has been addressed. It is not closure.
- **Verification record:** The verifier's decision, reason, actor, time, policy context, and evidence reference.
- **Verified closure:** The terminal closed state reached only after the required verification succeeds.
- **Escalation:** A policy-driven increase in visibility or notification to an authorized higher authority. It does not itself reassign ownership.
- **Deadline:** The explicit due time or institution-defined no-deadline decision for an issue.
- **SLA policy:** The institution's rule for expected timing, reminders, escalation, or service handling. Do not assume a legal or contractual SLA unless explicitly configured.
- **Issue event:** A domain event in the issue's chronological lifecycle history.
- **Audit event:** A record of a security-relevant or administrative action, including access, permissions, policy changes, exports, and support operations.
- **Outbox event:** A durable record written with a business transaction so external side effects can be processed asynchronously.
- **Idempotency:** The property that safe retry or duplicate processing does not create duplicate logical effects.
- **RLS:** PostgreSQL Row-Level Security, an additional database enforcement layer for tenant and row access.
- **Service role:** A privileged database/API credential that may bypass RLS. It must never be exposed to browsers or used for ordinary user requests.
- **Anonymous report:** A report where the reporter's identity is not attached to the institutional report record under a defined policy. It does not automatically guarantee technical untraceability.
- **Restricted data:** Credentials or highly sensitive personal/operational information that should not be collected in ordinary issue reports.
- **Evidence:** Supporting information used to assess a report or verify resolution. Evidence must be authorized, private, and preserved according to policy.
- **Independent verification:** Verification performed by an authorized actor other than the person who submitted the resolution, unless a narrow, approved policy exception applies.
