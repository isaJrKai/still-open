# Incident response plan

This is the baseline response process. Before production, the service owner must supply real contacts, escalation routes, and communication obligations.

## 1. Incident categories

Examples:
- suspected cross-tenant data exposure;
- lost, altered, or unavailable issue records;
- credential or signing-secret exposure;
- compromised administrator or operator account;
- malicious attachment or malware escape;
- webhook/integration compromise;
- notification abuse or spam;
- database, storage, or deployment compromise;
- backup failure or failed recovery;
- privacy complaint or prohibited sensitive data exposure.

## 2. Response roles

Assign a named incident lead, technical responder, security/privacy contact, institution liaison, and communications owner. One person may hold multiple roles in a small team, but responsibility must be explicit. The coding agent is not the incident commander unless explicitly appointed.

## 3. Response stages

### Detect and declare
- Capture alert, reporter, time, affected environment, and observed symptoms.
- Assign severity based on confidentiality, integrity, availability, tenant count, and potential harm.
- Start an incident record and a reliable timeline.

### Contain
- Revoke compromised sessions, keys, webhooks, or integration credentials.
- Disable a vulnerable route or provider integration if needed.
- Restrict affected storage objects and exports.
- Avoid destructive cleanup before evidence is preserved.
- Prioritize containment of cross-tenant exposure.

### Preserve and investigate
- Preserve relevant logs, deployment metadata, database audit evidence, and provider event identifiers.
- Restrict access to evidence.
- Determine attack vector, time window, affected tenants, records, and whether data was accessed or altered.
- Separate confirmed facts from hypotheses.
- Do not copy sensitive records into tickets or chat unnecessarily.

### Eradicate and recover
- Patch root cause and rotate compromised secrets.
- Rebuild compromised runtime from trusted source and configuration.
- Restore records or object state where required.
- Reconcile events and jobs using idempotent procedures.
- Run tenant-isolation, authorization, integrity, and smoke tests before reopening affected service.

### Communicate
- Notify the responsible institution contact and other stakeholders according to contractual and applicable legal requirements.
- Communicate verified facts, scope, actions, user impact, and next update.
- Do not speculate or conceal uncertainty.
- Do not assert that no data was accessed without evidence.

### Learn
- Complete a post-incident review with timeline, cause, control failure, impact, remediation, owners, due dates, and verification.
- Update threat model, tests, runbooks, and architecture decisions.
- Track actions to closure.

## 4. Severity model

Use a documented severity scale based on:
- confidentiality impact;
- integrity impact;
- availability impact;
- number and sensitivity of affected institutions/records;
- possibility of physical, operational, or reputational harm;
- duration and current exploitability.

Any suspected cross-tenant exposure, privileged account compromise, or unverified audit alteration receives urgent security triage. Final severity is decided by the incident lead, not automated scoring alone.

## 5. Evidence and communication discipline

Preserve UTC timestamps and relevant correlation IDs. Retain original log sources with access controls. Record exact commands used for containment and recovery. Never put secrets in the incident record. Mark all unconfirmed statements as hypotheses. Track who approved actions that affect production data.

## 6. Exercises

Before production, run at least one tabletop for cross-tenant exposure and one recovery exercise. Re-run after material changes to authentication, RLS, storage, integrations, or deployment architecture. Record exercise gaps and actions.
