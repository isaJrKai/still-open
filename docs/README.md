# Specification index

This folder contains the canonical STILL OPEN product and engineering specifications.

## Read in this order

1. [00 — Master specification](00-MASTER_SPECIFICATION.md): product purpose, boundaries, lifecycle and non-negotiable invariants.
2. [01 — Architecture](01-ARCHITECTURE.md): modular monolith, module boundaries, provider adapters and runtime constraints.
3. [02 — Database schema](02-DATABASE_SCHEMA.md): logical model, constraints, transactions and RLS requirements.
4. [03 — Permission matrix](03-PERMISSION_MATRIX.md): roles, permission catalogue, scopes and separation of duties.
5. [04 — Threat model](04-THREAT_MODEL.md): assets, trust boundaries, attackers and principal abuse cases.
6. [05 — Security test plan](05-SECURITY_TEST_PLAN.md): the test strategy and minimum release gate.
7. [06 — Data governance](06-DATA_GOVERNANCE.md): minimization, access, retention, export and AI privacy controls.
8. [07 — API contracts](07-API_CONTRACTS.md): command semantics, versioning, idempotency and webhooks.
9. [08 — Operations and disaster recovery](08-OPERATIONS_AND_DISASTER_RECOVERY.md): jobs, monitoring, backup and recovery.
10. [09 — Incident response](09-INCIDENT_RESPONSE.md): contain, investigate, recover and communicate.
11. [10 — Deployment runbook](10-DEPLOYMENT_RUNBOOK.md): environments, migrations, release, smoke test and rollback.
12. [11 — Architecture decisions](11-ARCHITECTURE_DECISIONS.md): accepted decisions and open choices.
13. [12 — UX and product](12-UX_AND_PRODUCT_SPEC.md): interaction, navigation, accessibility and content rules.
14. [13 — Adversarial review](13-ADVERSARIAL_REVIEW.md): hostile review checklist and verdict rules.

## Supporting root documents

- AGENTS.md: binding instructions for autonomous coding agents.
- BUILD_PLAN.md: phases and exit evidence.
- ACCEPTANCE_CRITERIA.md: product, security, operational and release acceptance.

## Conflict handling

The master specification defines the product contract. The permission matrix, threat model, and security plan define mandatory security constraints. If a conflict appears, do not silently choose the easier option. Document it and preserve the safer invariant until the authorized owner resolves it.

These documents describe intended requirements. They do not prove implementation, deployment, compliance, or security. Those claims require evidence for a specific commit and environment.
