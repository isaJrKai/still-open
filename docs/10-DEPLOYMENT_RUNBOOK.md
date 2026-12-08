# Deployment and release runbook

## 1. Environments

Maintain separate development, staging, and production:
- separate databases;
- separate object storage and quarantine buckets;
- separate authentication projects/configuration and redirect URLs;
- separate provider credentials and webhook secrets;
- separate monitoring projects or environment labels;
- explicit secret stores and access policies.

Never use production issue data as development fixtures. Test with synthetic institutions and users.

## 2. Configuration and secrets

- Keep a verified inventory of required environment variable names in the repository.
- Provide an example file containing placeholders only, never real values.
- Validate required variables at process startup and fail safely if missing.
- Keep all secret values in the deployment provider's secret manager.
- Separate public client configuration from server-only secrets.
- Do not expose Supabase service-role keys, database passwords, signing keys, webhook secrets, or email credentials to the browser.
- Rotate secrets after suspected exposure and document dependent services.
- Avoid logging environment values.

Do not write an .env.example until the implementation has verified the actual variable names and usage. This avoids misleading the builder or future operator.

## 3. CI requirements

On pull request and protected branch:
- formatting/lint;
- strict TypeScript type check;
- unit and integration tests;
- migration validation against a clean temporary database;
- RLS and tenant-isolation tests;
- dependency vulnerability scan;
- secret scan;
- static analysis;
- build;
- artifact inspection for client-exposed secrets.

Block merge or release on failed critical checks. Pin action versions where practical and review third-party CI actions.

## 4. Migration process

- All schema changes are reviewed migrations.
- Apply migrations to an empty database in CI.
- Test upgrade from the previous supported schema.
- Use expand-and-contract for changes that cannot be deployed atomically.
- Back up before production migration where required by risk and provider capabilities.
- Do not make destructive production changes without explicit approval and verified rollback/recovery strategy.
- Record migration ID, commit, environment, start/end, result, and verification.

## 5. Release steps

1. Confirm the target commit and release scope.
2. Confirm CI checks passed on that commit.
3. Review dependency and secret scan status.
4. Confirm environment secrets are configured without printing them.
5. Confirm backup/recovery readiness and active incident state.
6. Apply reviewed migrations using the release procedure.
7. Deploy application.
8. Run health checks and safe smoke tests.
9. Verify authentication, institution isolation, issue creation, assignment, resolution/verification path, and worker operation using designated test records.
10. Verify logs, metrics, alerts, and provider callbacks.
11. Confirm rollback path and owner.
12. Record release evidence and remaining issues.

## 6. Smoke-test rules

Use designated synthetic/test institutions or explicitly approved production test records. Never create fake reports in a real institution without consent. Confirm:
- login and logout;
- current membership checks;
- tenant A cannot access tenant B;
- report submission and stable reference;
- assignment and event history;
- resolution submission and separate verification;
- background worker picks up a safe notification job;
- unauthorized action is rejected;
- attachments remain private;
- error monitoring receives a safe test event.

Do not call a release successful merely because the homepage returns HTTP 200.

## 7. Rollback

Define separately:
- application rollback;
- database migration forward-fix or rollback;
- storage/config rollback;
- integration credential rollback;
- job queue reconciliation.

Do not blindly reverse a migration that has already accepted production data. Prefer tested forward fixes for irreversible data changes. Preserve issue and audit records.

## 8. Post-release

Monitor error rates, worker backlog, provider failures, database and storage health, and suspicious authorization denials. Keep a release window owner available. Document the deployment commit, migration state, smoke-test results, rollback decision, and any incidents.

## 9. Production readiness gate

Before onboarding real institutions:
- security acceptance gate passed;
- institution-specific policies configured;
- RTO/RPO set and recovery tested;
- backups verified;
- privacy and retention reviewed;
- support and incident contacts assigned;
- data export and termination process tested;
- no unresolved critical/high security findings by default.
