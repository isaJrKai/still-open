# Permission model and matrix

## 1. General rules

Authorization is the intersection of:
1. authenticated identity;
2. active membership in the selected institution;
3. granted permission;
4. permitted scope (platform, institution, department, own assignment, or own report);
5. current issue state and any workflow-specific separation-of-duties rule.

No single role name automatically grants every action. A user may hold multiple roles, but permissions must be resolved through explicit grants and scope. Server-side use cases enforce authorization. UI checks are only presentation.

## 2. Roles

- SUPER_ADMIN: platform operations. No routine access to institution issue content. Any support access must be time-limited, justified, scoped, approved where required, and audited.
- INSTITUTION_ADMIN: configures one institution, membership, departments, categories, and policy. Does not automatically receive platform-wide rights.
- SUPERVISOR: institution-level oversight where granted. Can view/escalate/reassign within configured scope.
- DEPARTMENT_MANAGER: manages issues and memberships/policies only within assigned departments.
- RESPONSIBLE_PERSON: works on issues assigned to them; can update progress and submit resolution.
- REPORTER: submits issues and sees only their own reports and permitted public/status information.
- VERIFIER: independently reviews submitted resolutions within authorized scope. Cannot verify own work by default.
- TRIAGE_MEMBER: may be granted to staff who process the intake queue. This may be implemented as a permission bundle rather than a separate built-in role.

## 3. Permission catalogue

Use explicit permission keys, for example:
- institution.read / institution.update / institution.suspend
- department.read / department.create / department.update
- membership.invite / membership.read / membership.revoke / membership.role_change
- category.manage / policy.manage
- issue.report / issue.read_own / issue.read_department / issue.read_institution
- issue.triage / issue.assign / issue.reassign / issue.comment
- issue.start_work / issue.place_on_hold / issue.resume
- issue.submit_resolution / issue.verify / issue.reject_resolution / issue.reopen / issue.cancel
- issue.escalate
- attachment.upload / attachment.read / attachment.delete_request
- analytics.read / audit.read / data.export
- support_access.request / support_access.approve / support_access.use
- integration.manage

Permission keys are examples to standardize; implement the smallest explicit set that maps cleanly to use cases. Do not create route-specific one-off permissions without documenting why.

## 4. Baseline matrix

Legend: Y = allowed in the stated scope; C = conditional on explicit grant/policy; — = not allowed by default.

| Action | Super admin | Institution admin | Supervisor | Department manager | Responsible person | Reporter | Verifier |
|---|---:|---:|---:|---:|---:|---:|---:|
| Configure institution | — | Y | — | — | — | — | — |
| Manage institution members | — | Y | C | C | — | — | — |
| Manage departments | — | Y | C | C | — | — | — |
| Manage categories/policies | — | Y | C | C | — | — | — |
| Submit report | C | Y | Y | Y | Y | Y | Y |
| Read own report | C | Y | Y | Y | Y | Y | Y |
| Read department issues | — | C | C | Y | C | — | C |
| Read institution issues | — | C | C | — | — | — | — |
| Triage intake | — | C | C | C | — | — | — |
| Assign/reassign owner | — | C | C | Y | — | — | — |
| Work assigned issue | — | C | C | C | Y | — | — |
| Submit resolution | — | C | C | C | Y | — | — |
| Verify resolution | — | C | C | C | — | — | Y |
| Self-verify own resolution | — | — | — | — | — | — | — |
| Escalate | — | C | Y | Y | C | C | C |
| Read audit history | — | Y | C | C | — | — | C |
| Export institution data | — | Y | C | — | — | — | — |
| Use privileged support access | C | — | — | — | — | — | — |

The matrix is a baseline, not a substitute for scoped permission evaluation. “C” requires an explicit grant and auditable policy.

## 5. Reporter access

Reporters should see:
- their own submitted reports;
- reference, current status, and approved status history;
- messages or requests explicitly marked visible to reporter;
- verification outcome and closure information that policy permits.

Reporters must not see internal-only notes, unrelated institution reports, staff-only analytics, hidden attachments, or private member data.

Anonymous reporters may use a high-entropy follow-up capability where institution policy allows. Store only a hash of the capability, limit access to the single report, rate-limit attempts, and explain privacy limitations.

## 6. Separation of duties

- The owner and verifier must be different people by default.
- High-risk categories never allow self-verification.
- A supervisor cannot override verification requirements merely by changing the UI.
- Exceptional low-risk self-verification, if allowed at all, requires an explicit policy, narrow category scope, authorized approver, reason, and audit record.
- A user who can edit verification policy must not retroactively change the policy snapshot for an already submitted resolution.
- Platform operators cannot use broad standing access to browse tenant records.

## 7. Revocation and lifecycle of membership

Membership revocation must:
- deny new requests immediately;
- invalidate or re-evaluate active sessions and refresh tokens;
- remove access to signed links where technically possible, or ensure their lifetime is short;
- prevent the removed user from performing assigned work;
- identify open issues assigned to them and route them for authorized reassignment;
- preserve historical actor attribution.

Account suspension is separate from membership revocation. A suspended identity cannot act in any institution until reactivated through a controlled process.

## 8. Implementation requirements

- Central permission evaluator, not scattered role comparisons.
- Explicit scopes and tenant context.
- Deny by default.
- Server-side checks for every command and object query.
- Database RLS as a second independent boundary.
- Tests for both allow and deny cases for every permission.
- Test a user with multiple memberships, multiple departments, multiple roles, and revoked memberships.
- Do not infer SUPER_ADMIN from email address, domain, client payload, or institution administrator role.
