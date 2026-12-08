# Engineering phase and test evidence report

Use this template after each phase and significant review. Replace every placeholder. Do not delete sections that have no results; mark them NOT RUN or NOT APPLICABLE with a reason.

## 1. Record identity

- Date/time (UTC):
- Repository:
- Branch:
- Commit SHA:
- Environment:
- Agent/operator:
- Phase:
- Scope:

## 2. Outcome

- Status: NOT STARTED / IN PROGRESS / BLOCKED / FAILED / PASSED WITH EVIDENCE
- Summary:
- Acceptance criteria evaluated:
- Explicit exclusions:

## 3. Changes made

| Path | Change | Reason | Related requirement |
|---|---|---|---|
| | | | |

## 4. Commands and results

| Command | Environment | Exit status | Result summary | Evidence reference |
|---|---|---:|---|---|
| | | | | |

Record commands exactly. Do not describe an unrun command as passed.

## 5. Tests

- Unit:
- Integration:
- RLS/tenant isolation:
- Authorization:
- API:
- End-to-end:
- Browser/mobile:
- Accessibility:
- Failure/recovery:
- Security scans:
- Manual adversarial review:

For each omitted category, state why it was not run and whether that blocks the phase.

## 6. Security properties verified

For each property, state the test method and result:
- Authentication and session handling:
- Membership revocation:
- Tenant isolation:
- Department scope:
- Role and permission checks:
- Lifecycle transition integrity:
- Independent verification:
- Attachment access:
- Webhook validation:
- Rate limits:
- Secrets and dependency hygiene:
- Audit and privileged access:

## 7. Findings

| ID | Severity | Finding | Reproduction | Fix/reference | Retest | Residual risk |
|---|---|---|---|---|---|---|
| | | | | | | |

## 8. Operational evidence

- Migration state:
- Worker/backlog state:
- Notification provider state:
- Backup state:
- Restore exercise:
- Monitoring/alerts:
- Deployment and rollback:
- RTO/RPO targets and actual measured result:

## 9. Known limitations and assumptions

List unresolved product, technical, provider, operational, privacy, or legal assumptions. Identify owner and decision date where known.

## 10. Final statement

State only what the evidence supports. Distinguish:
- implemented;
- tested;
- reviewed;
- deployed;
- operationally recoverable;
- accepted residual risks.

A passing build does not establish tenant isolation. Passing automated tests do not prove perfect security. A deployment does not establish operational readiness.
