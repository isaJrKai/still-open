# STILL OPEN

**Nothing reported should disappear.**

STILL OPEN is an institutional issue-accountability system. It makes sure a reported operational issue is captured, assigned, followed up, escalated when necessary, and independently verified before closure.

This repository currently contains the product and engineering handoff specification. It is not an application implementation and does not claim that any software has been built, tested, or deployed.

## Canonical builder handoff

The complete specification package is maintained on:

**[`architecture/master-specification`](https://github.com/isaJrKai/still-open/tree/architecture/master-specification)**

Start with these files, in order:

1. `AGENTS.md` — binding instructions for the autonomous coding agent.
2. `docs/00-MASTER_SPECIFICATION.md` — product contract and principal engineering specification.
3. `BUILD_PLAN.md` — gated implementation sequence.
4. `ACCEPTANCE_CRITERIA.md` — evidence required to pass each milestone.
5. `docs/01-ARCHITECTURE.md` through `docs/11-ARCHITECTURE_DECISIONS.md` — detailed architecture, data, security, operations and product decisions.

## Non-negotiable product rule

A notification is not proof of delivery. A submitted resolution is not proof of resolution. An issue is complete only after the required independent verification has been recorded.

## Scope

Build one configurable, multi-tenant institutional engine. Do not build separate apps for schools, hospitals, factories, offices or government departments. Do not turn this into an ERP, HR suite, hospital information system, generic project-management product, or generic AI chatbot.

## Security

This repository is public by design. Never commit credentials, API keys, tokens, private customer data, production exports, or real incident records. Use placeholders in documentation and keep actual secrets in the deployment platform's secret manager.

## Implementation status

Specification repository only. The coding agent must inspect the actual repository and environment before making implementation claims. Every phase requires evidence; a successful build, passing tests, deployment, security review and operational readiness are separate claims.
