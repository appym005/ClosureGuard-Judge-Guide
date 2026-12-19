# ClosureGuard support

For questions or reproducible defects, open an issue at [ClosureGuard GitHub Issues](https://github.com/appym005/ClosureGuard-Judge-Guide/issues). Include the app version, the steps to reproduce, expected and actual results, and whether the audit showed incomplete coverage. Use synthetic issue keys and redact account IDs, secrets, worklogs and other private information. Do not post sensitive data in public issues.

## Getting started

Install using the sharing link supplied by the app owner on a Jira Cloud site where you have administrator rights. Open Jira Settings → Apps → Connected Apps → ClosureGuard → Configure. You also need Jira permission to browse the selected issues. See [Judge guide](JUDGE_SETUP.md) for a synthetic walkthrough.

## Common questions

- **Access denied:** Verify Jira administrator permission. Saved decisions are private to the account that created them.
- **Incomplete audit:** Check issue keys, browse permissions and Jira availability. Retry with a smaller scope if a read times out. Restricted worklogs may be invisible even when a read succeeds.
- **Unexpected hours:** Check UTC worklog start times, duration, decision boundary and authorization expiry. Only visible logged time in the reviewed period is counted.
- **Missing history:** One-off audits are not saved. Load a saved decision and run its audit to create a snapshot. Refresh before retrying a failed save.
- **CSV download:** Load the decision, view a saved audit and use the download control. Check browser download permissions if it does not appear.

The app is read-only with respect to Jira. Its estimates are not verified expenditure and its findings do not establish the absence of work. Use Delete audit or Delete record to remove app data; confirm when prompted.
