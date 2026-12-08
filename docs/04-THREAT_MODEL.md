# Threat model

**Status:** Baseline threat model for design and implementation. It must be updated as actual code, infrastructure, integrations, and data flows become known.

## 1. System security objectives

1. A user can access only the institutions and records they are currently authorized to access.
2. Issue state, ownership, and verification cannot be forged through client input or unauthorized requests.
3. Report content, member data, attachments, and exports remain confidential within the institution's approved scope.
4. Reports and lifecycle events remain accurate and recoverable.
5. Background jobs and integrations cannot silently duplicate, drop, or falsify actions.
6. Privileged access is limited, justified, observable, and revocable.
7. The service communicates failures honestly and does not imply an issue is resolved merely because a message was sent.

## 2. Assets

- Identity credentials, sessions, refresh tokens, MFA enrollment and recovery state.
- Institution membership, departments, roles, permissions, and invitations.
- Issue descriptions, locations, priorities, ownership, due dates, and status.
- Comments, attachments, resolution evidence, and verification records.
- Lifecycle events, audit records, exports, and retention metadata.
- Integration credentials, webhook secrets, email provider credentials, and signed URLs.
- Background jobs, notification attempts, idempotency records, and policy configuration.
- Database backups, migration history, deployment secrets, and monitoring systems.

## 3. Trust boundaries

1. Browser/mobile client ↔ application server.
2. Application server ↔ authentication provider.
3. Application server ↔ PostgreSQL and RLS.
4. Application server ↔ private object storage and malware scanner.
5. Application server/worker ↔ email and messaging providers.
6. External webhook provider ↔ public webhook endpoint.
7. Tenant A ↔ tenant B.
8. Reporter ↔ internal staff.
9. Issue owner ↔ independent verifier.
10. Institution administrator ↔ platform operator.
11. Production ↔ development/staging and developer workstations.
12. Application audit writer ↔ database administrators/infrastructure operators.

Treat all trust-boundary inputs as hostile until validated. A provider response is also untrusted data.

## 4. Threat actors

- Unauthenticated internet attacker.
- Authenticated malicious reporter.
- Malicious or careless ordinary employee.
- Malicious responsible person attempting to hide unfinished work.
- Malicious supervisor or department manager.
- Compromised institution administrator.
- User from a competing or unrelated institution.
- Former employee with a still-valid session or signed URL.
- Malicious or compromised integration provider.
- Attacker controlling an attachment or webhook payload.
- Compromised application server, CI runner, dependency, or developer credential.
- Insider with database or infrastructure privileges.

## 5. Principal abuse cases and controls

### Cross-tenant access / IDOR / BOLA
**Threat:** Attacker changes issue, department, institution, attachment, export, or member identifiers to read or mutate another tenant's data.

**Controls:** Derive tenant from verified membership; enforce server authorization on every object; RLS on all tenant-owned tables; composite tenant foreign keys; random identifiers as defense in depth, not authorization; tenant-aware storage policies; negative tests using known IDs from synthetic tenants; avoid existence-revealing errors.

### Privilege escalation and mass assignment
**Threat:** Client submits role, owner, status, verifier, institution_id, created_by, or audit metadata.

**Controls:** Use allow-listed input schemas and command-specific DTOs; derive actor and tenant server-side; never spread raw request objects into database writes; central permission evaluator; RLS; deny unknown fields for sensitive commands; tests for every protected field.

### Authentication and session abuse
**Threat:** Credential stuffing, session theft, weak recovery, stale sessions after revocation, invitation replay, account enumeration.

**Controls:** MFA support; secure HttpOnly/Secure/SameSite cookies where applicable; CSRF protection for cookie-authenticated mutations; login and recovery throttling; generic outward-facing responses; high-entropy one-time invitation tokens stored as hashes; expiry; session invalidation and membership recheck; step-up authentication for sensitive actions.

### Workflow tampering and dishonest closure
**Threat:** Owner self-verifies, arbitrary status update, forged verification result, deletion or alteration of events, backdating.

**Controls:** Explicit transition commands; server-side state machine; separation of duties; transactionally appended events; database constraints; immutable-from-application audit path; privileged policy changes audited; tests for direct endpoint and database manipulation.

### Notification and escalation abuse
**Threat:** Spam, harassment, notification bombing, provider-cost abuse, forged webhook, duplicate delivery, false delivery claims.

**Controls:** Rate limits and per-tenant quotas; recipient validation; consent/preferences; idempotency; webhook signature and timestamp verification; replay store; bounded retries; dead-letter queue; distinguish provider acceptance from delivery/read; safe templates; abuse monitoring.

### Malicious uploads
**Threat:** Malware, HTML/script execution, parser exploit, oversized decompression bomb, path traversal, polyglot file, public URL leakage.

**Controls:** Private quarantine; extension/MIME/signature/size checks; malware scanning; randomized object keys; no inline execution of untrusted content; safe download headers; short-lived authorized URLs; storage access tests; retention and deletion controls.

### Injection and browser attacks
**Threat:** SQL injection, stored/reflected XSS, CSRF, open redirect, clickjacking, unsafe markdown rendering.

**Controls:** Parameterized queries; schema validation; contextual output encoding; sanitization for rich text; restrictive CSP and security headers; CSRF tokens/origin checks where applicable; allow-listed redirects; safe markdown policy; dependency review.

### Insider tampering and evidence manipulation
**Threat:** Authorized staff edit issue details, reassign without explanation, alter evidence, or conceal an incident.

**Controls:** Append-only event trail; version history for important user content; actor and reason; limited permissions; separation of duties; alerts for privileged changes; external integrity checkpoints or independent backup for higher assurance. Be explicit that ordinary audit tables do not defeat a privileged database administrator.

### Data loss and service disruption
**Threat:** Database failure, accidental deletion, bad migration, ransomware, worker outage, region/provider outage.

**Controls:** Automated backups and restore exercises; migration review; point-in-time recovery where available; job retry and lease recovery; idempotency; monitoring; incident plan; separate environments; least-privilege infrastructure credentials.

### AI manipulation
**Threat:** Prompt injection in issue text or attachments; model hallucination; model output treated as authority; sensitive data leaked to provider.

**Controls:** AI optional; treat outputs as untrusted suggestions; never allow model to perform lifecycle actions; human confirmation; strict data minimization; no tool authority; protect prompts and provider keys; institution control over enablement and data sharing.

## 6. Data classification

- Public: public product documentation and deliberately public marketing information.
- Internal: institution configuration and ordinary operational metadata.
- Confidential: issue narratives, staff identities, comments, assignments, audit records, exports.
- Restricted: credentials, session tokens, integration secrets, highly sensitive content accidentally submitted.

The product should discourage restricted content. If such content is submitted, restrict access, avoid downstream AI/notifications that expose it, and follow the incident/data handling process.

## 7. Security assumptions to validate

- Authentication provider MFA and session controls meet selected requirements.
- RLS is active and tested for every table and storage operation.
- Deployment provider protects secrets and isolates environments.
- Email provider supports the required delivery status semantics.
- Background worker guarantees are understood; do not assume “exactly once”.
- Backups are usable and sufficiently isolated from production compromise.
- Institution policies and applicable law have been reviewed by the institution before rollout.

## 8. Residual risk

No architecture or test suite guarantees perfect security. Document residual risk, affected data, likelihood/impact rationale, controls, owner, expiry, and retest requirement. Critical/high findings block release by default. A coding agent cannot accept risk on behalf of the institution or product owner.
