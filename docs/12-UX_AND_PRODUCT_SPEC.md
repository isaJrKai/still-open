# UX and product interaction specification

## 1. Experience goal

A person with a genuine operational issue should be able to report it quickly without understanding the institution's internal structure. Staff should immediately understand what is theirs to act on, what is overdue, what needs verification, and what is blocked.

The interface should be calm, clear, accessible, mobile-first, and low-bandwidth aware. Simplicity belongs on the surface; permissions, audit, reliability, and workflow rigor belong underneath.

## 2. Primary navigation

Keep navigation role-aware and short. Suggested areas:
- Overview
- Report an issue
- Issues
- My assignments
- Verification
- Administration (only when permitted)

Do not expose empty links or menus to users without permission. Avoid duplicate Help/Support/Report links, redundant dashboards, decorative tiles, and buttons that do not perform a real action.

## 3. Guided reporting

Use progressive questions:
1. What happened?
2. Where did it happen? (Only ask when needed.)
3. Which department or area is affected? Offer sensible choices, not an org chart.
4. How urgent or disruptive is it? Explain choices plainly.
5. Add a photo or supporting file (optional and subject to safe upload support).
6. Review and submit.

The interface may suggest a likely department/category from the description but must show that it is a suggestion and allow correction. Do not require the reporter to select a staff owner.

After submit, show:
- clear confirmation that the report was received;
- issue reference;
- current status;
- what happens next;
- a warning that submission is not the same as resolution.

Never show a false success screen if the server did not commit the report. Preserve draft input on recoverable client errors where privacy and shared-device risks allow.

## 4. Overview and work queues

The institution overview should prioritize actionable facts:
- open issues;
- overdue issues;
- awaiting assignment;
- awaiting verification;
- recently verified and closed.

Use tenant-scoped, permission-scoped counts with clear definitions and time range. The screen must not invent statistics or display seeded mock values in a production context.

Issue inbox filters:
- status;
- department;
- category;
- priority;
- owner;
- overdue/due state;
- created date.

Use stable pagination. Do not allow counts or filter results to leak data outside the user's scope.

## 5. Issue detail

Show:
- reference and concise summary;
- current status;
- priority and department/location;
- accountable queue or primary owner;
- due date or explicit no-deadline status;
- relevant reporter-visible information;
- issue timeline with actor and timestamps;
- comments separated into reporter-visible and internal;
- resolution submissions and verification decisions;
- escalation and reassignment history where permitted;
- next permitted action.

Only render actions the user may be allowed to take, but enforce the permission again on the server. Hide sensitive metadata from reporters.

## 6. Owner workspace

Show the responsible person:
- issues assigned to them;
- priority and deadline;
- time since assignment and last meaningful progress;
- information/evidence requested;
- actions to acknowledge, start work, add progress, place on hold, or submit a resolution.

An overdue issue must remain visible. Do not allow an owner to clear overdue status by editing a client-side date.

## 7. Verification experience

A verifier needs a focused queue of submitted resolutions, with:
- original report;
- what the owner claims was done;
- evidence;
- policy requirements;
- previous verification attempts;
- approve, reject, request-more-evidence, or reopen actions as allowed.

Make the separation between owner and verifier explicit. Do not use a one-tap “complete” action that bypasses review. Require a reason for rejection/reopen and any policy-defined evidence.

## 8. Administration

Institution admins configure:
- departments;
- memberships and role scopes;
- categories;
- verification levels;
- priority and deadline policy;
- escalation policy;
- anonymous-reporting decision;
- retention and export workflow;
- integration settings.

High-impact policy changes require step-up authentication where appropriate and always produce an audit event. Warn when a policy change affects future workflow or existing open issues; do not silently rewrite existing deadlines or verification requirements.

## 9. Visual design constraints

- Avoid gradients, excessive shadows, decorative animation, giant empty cards, and rainbow status colours.
- Use readable typography, clear labels, restrained borders, sufficient spacing, and meaningful status indicators.
- Do not rely on colour alone; pair state with text/icon.
- Keep forms short and reduce repeated data entry.
- Prefer clear action labels over ambiguous icons for consequential operations.
- Use native semantic controls where possible.
- Maintain consistent responsive behavior on small screens.
- Support reduced motion and high zoom.
- Design empty, loading, offline, error, permission-denied, and expired-session states, not only the ideal state.

## 10. Accessibility requirements

Target WCAG 2.2 AA as the design and test baseline, subject to expert review:
- semantic page structure and landmarks;
- keyboard operability and visible focus;
- associated labels and meaningful errors;
- correct heading order;
- adequate contrast;
- accessible status announcements;
- focus management after dialogs and validation;
- no keyboard traps;
- accessible file-upload progress and error states;
- screen-reader names for icon-only controls.

Automated scans are not sufficient. Include manual keyboard and screen-reader checks for core workflows.

## 11. Content and tone

Use clear, direct, non-accusatory language. Avoid bureaucratic or AI-generated-sounding copy. Do not shame individuals or expose private staff information. Explain what a user can expect and what the system can actually confirm.

Prefer:
- “Report received”
- “Assigned to …”
- “Waiting for verification”
- “Resolution needs more evidence”
- “Verified and closed”

Avoid unsupported:
- “Issue fixed” before verification;
- “Email delivered” without delivery confirmation;
- “Your anonymous report is untraceable” unless technically and institutionally true;
- “Guaranteed response” unless a policy and service commitment support it.
