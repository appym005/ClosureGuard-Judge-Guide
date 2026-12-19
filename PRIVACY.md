# ClosureGuard privacy

ClosureGuard is a Jira Cloud Forge app for reviewing visible work against a recorded stop-work decision.

## Data accessed and stored

The app reads Jira issue keys, summaries, statuses and visible worklogs as the signed-in user. It checks Jira administrator permission before app operations. Jira controls which issues and worklogs that user can see. Restricted or unrecorded work may be absent from results.

Saved decisions contain the initiative name, decision, effective time, selected issue keys, declared wind-down authorization and reason, and optional hourly rate and currency. Saved audit snapshots contain timestamps, issue keys, statuses, findings, hour totals, completeness indicators and estimated exposure. Raw worklogs and issue summaries are not saved in snapshots. One-off audit results are not saved.

Forge hosts app data in its key-value storage. The app hashes the authenticated Atlassian account ID with SHA-256 to namespace records privately for that account within the installation. Saved records remain visible to their creator even if their Jira access later changes. Avoid entering secrets or sensitive personal data in names or reasons.

The app requests read:jira-work and storage:app permissions. It makes no Jira changes and has no external service or analytics integration. A selected saved audit can be downloaded as CSV to the user's device. Handle that file according to your organization's policies.

Forge may make app operational logs available to the app owner for troubleshooting, subject to the site administrator's log-access controls. ClosureGuard does not intentionally log raw worklog bodies or credentials.

## Retention and deletion

The app retains up to 20 audit snapshots per decision under normal successful retention processing, removing older snapshots as new ones are saved. Use Delete audit to remove a snapshot or Delete record to remove a decision and its history. Confirm the deletion. If deletion fails, retry from the app. These actions do not delete Jira issues or worklogs. Atlassian controls platform storage, backups and uninstall lifecycle.

For help, see [Support](SUPPORT.md).
