# Data governance and privacy requirements

## 1. Purpose

STILL OPEN stores operational reports and the evidence used to manage them. The system must collect only what is needed to route, resolve, verify, and audit those issues. Each institution must understand what it is collecting, who can see it, how long it is kept, and how it can be exported or disposed of.

This document is an engineering baseline, not legal advice or a declaration of compliance with any particular jurisdiction. Each institution must review its own legal, contractual, employment, education, health, and records obligations before production use.

## 2. Data minimization

Collect the minimum required:
- concise issue title/summary;
- issue description;
- department or location needed to route;
- priority/impact;
- reporter identity only where policy and workflow need it;
- ownership and lifecycle metadata;
- optional evidence attachments;
- verification result and reason.

Do not collect passwords, payment data, national identity numbers, medical history, diagnoses, treatment records, student discipline files, child-protection records, or unrelated personal details. Form copy must warn users not to submit sensitive content.

## 3. Data classification and handling

Public: public product information and approved public documentation.

Internal: institution settings, department structure, categories, policy configuration.

Confidential: reports, comments, member identities, assignments, audit history, verification evidence, notification and export metadata.

Restricted: credentials, session tokens, private signing material, integration secrets, and any highly sensitive information submitted despite warnings.

Controls:
- encrypt in transit;
- use provider encryption at rest and document limitations;
- apply tenant and role access controls;
- keep attachments private;
- minimize logging;
- avoid sending confidential content to analytics or AI systems;
- use synthetic data in development and tests;
- review access to exports and support tools.

## 4. Purpose limitation

Use data only for institutional issue reporting, follow-up, accountability, verification, security, and documented service operations. Do not repurpose report content for marketing, staff profiling, employee scoring, model training, or unrelated analytics without an explicit and reviewed basis.

Avoid public leaderboards that rank departments or individuals without context. Analytics should explain issue volume, severity, assignment delay, resolution submission, verification delay, reopen rates, and escalation patterns with transparent definitions.

## 5. Retention and deletion

Do not hard-code a universal retention period without review. Retention must be configurable or documented per institution and data class, consistent with applicable requirements and contractual commitments.

Define separate periods and rules for:
- active issue records;
- closed, rejected, and cancelled issues;
- comments and attachments;
- audit and security events;
- notification attempts;
- exports and temporary download objects;
- invitation and authentication metadata;
- backups and disaster-recovery copies.

Deleting an issue must not erase required audit evidence. The institution needs a documented termination/export process. Legal hold or investigation preservation must suspend ordinary deletion for affected records. When data is deleted, record a safe deletion event without unnecessarily retaining the deleted content itself.

## 6. Institution ownership and access

The institution controls its operational records under the agreed service terms. Institution admins receive scoped export and management capabilities. Platform operators do not have unrestricted routine browsing access. Support access must be explicit, time-limited, minimal, and audited.

A platform account termination must not silently remove an institution's ability to export or manage its records. Define ownership and successor-admin procedures.

## 7. Data export

Exports must:
- be scoped to one institution and authorized requester;
- include a clear export manifest, time range, filters, schema version, and generation timestamp;
- preserve relationships and stable references;
- include the documented issue lifecycle and verification history;
- avoid exporting other tenants' data;
- be generated asynchronously for large datasets;
- be stored privately and expire;
- be logged and access-controlled;
- be validated with a re-import or integrity check where supported.

## 8. Anonymous reporting

Anonymous reporting is optional and must not overpromise privacy. Define whether the institution can identify the reporter from identity, device, network, email, or institutional systems. If follow-up is offered through a secret reference capability:
- use high entropy;
- store only a hash;
- scope it to one issue and limited functions;
- rate-limit attempts;
- support revocation/expiry;
- prevent use as a general login credential.

Anonymous reporting still needs abuse controls and careful handling of malicious or defamatory reports.

## 9. Analytics and AI

Use aggregate metrics by default. Restrict drill-down access to authorized roles. Do not expose confidential issue narratives in analytics dashboards.

AI is disabled by default. Before enabling an AI provider:
- document provider, data sent, purpose, retention, region, and subprocessors;
- minimize and redact content;
- obtain institution approval and any required user notice/consent;
- do not send attachments by default;
- prohibit training or reuse where contractually possible;
- keep AI output as a human-reviewed suggestion;
- log the feature use without duplicating sensitive content.

## 10. Access, correction, and incident handling

Provide a process for correcting inaccurate report details without erasing historical accountability. Preserve original and amended values where needed, with actor, time, and reason. Requests to access, correct, export, or delete personal data must be handled under the institution's approved process and applicable obligations.

If confidential data is exposed or misrouted, preserve evidence, contain access, assess scope, notify the responsible institution contact, and follow docs/09-INCIDENT_RESPONSE.md.

## 11. Required institution configuration before production

- institution owner and privacy/security contact;
- categories of reports permitted;
- prohibited data and user-facing warnings;
- membership and role policy;
- anonymous-reporting decision;
- verification levels by category;
- deadline and escalation policy;
- retention schedule and legal hold process;
- export/termination process;
- support access and incident notification rules;
- applicable legal and contractual review.
