# ClosureGuard judge guide

## Install and open

**Installation link:** [Install ClosureGuard in Jira](INSTALL_LINK_PLACEHOLDER).

Use a Jira Cloud test site where you are a site and Jira administrator. You need permission to create issues, browse them, and log work. Use synthetic data only. No repository, Forge CLI or owner credentials are required.

1. Open the installation link, sign in to Atlassian, select your test site and review the requested permissions. Approve installation if acceptable.
2. In Jira open Settings → Apps → Connected Apps → ClosureGuard → Configure. The Jira administration → Apps → ClosureGuard entry may also be available.
3. Wait for the private portfolio and saved initiatives to load. Each administrator sees their own saved decisions on this installation.

## Create the test data

In a test project, create four issues named CG demo closed, CG demo drain, CG demo pending and CG demo control. Record their actual keys. Set their statuses to Done, In progress, To do and Done respectively (equivalent project statuses are fine).

Enable time tracking in the project if needed. For each of the first two issues, open the issue, choose ••• → Log work, set the start date and time, enter 1h and save. Set the Jira profile time zone to UTC first, or convert the entered times to UTC. Verify the saved start times in the issue activity.

| Issue | Start in UTC | Duration |
| --- | --- | --- |
| closed | 2026-12-16 08:30 | 1h |
| drain | 2026-12-16 09:30 | 1h |
| pending and control | No worklogs | — |

If these dates are unavailable, choose one different past UTC date. Use that same date for BOTH worklog starts, the decision effective time and the authorization expiry below. Keep the times of day unchanged and run after 10:30 UTC on the chosen date.

## Run the review

1. Under New stop-work decision enter initiative name CGQA demo, decision Cancelled, effective time `2026-12-16T09:00Z`. Enter the four actual issue keys separated by commas.
2. Under Wind-down authorization enter only the drain key, expiry `2026-12-16T10:00Z`, and reason Drain pending requests. Set estimated hourly labour rate to 50 and currency to USD.
3. Select Run audit. Expect 1h outside recorded authorization, 0.5h within authorization, USD 50 estimated exposure and zero incomplete issues if all reads succeed. The closed issue contributes 0.5h outside. The drain issue contributes 0.5h authorized and 0.5h outside. The pending issue is an open review signal. The control has no logged work.
4. The one-off result appears on screen only. It creates no saved initiative or history and does not change portfolio totals. Select Save new decision. The new record loads. Select Run audit twice, waiting for each run to finish. Saved audit history should now show two snapshots. Portfolio overview counts the latest saved audit once for this decision, with 1h outside authorization and one initiative needing attention.
5. Reload the page, select Load decision, then View audit on an older snapshot. Download its CSV using the download control. Open the file in a spreadsheet or text editor. Expect a summary with the audit totals, one finding per scoped issue and a coverage caveat. Check for 1h outside, 0.5h authorized and USD 50 estimated exposure. Select the other snapshot to compare. Downloading does not run a new audit.
6. Optionally edit a loaded decision and save it as a new record. The original remains available. Find related issue candidates can suggest visible direct children and links; use Add to explicitly include candidates within the 15-issue limit.

## Interpret results

Only selected issues and visible worklogs are reviewed. Restricted or unrecorded work can remain invisible even when reads succeed. Open status is a review signal. Wind-down authorization is an administrator's declaration. Estimated exposure is outside hours multiplied by the entered rate. It does not verify expenditure. Reads are bounded and may be partial; check warnings and incomplete counts before interpreting totals. Portfolio figures use the latest saved audit per loaded decision and may combine different timestamps. Saved history retains up to 20 snapshots per decision without raw worklogs.

## Optional checks and troubleshooting

- Try a nonexistent issue key in a separate one-off audit. Expect incomplete coverage and a warning. Restore the original keys afterward.
- If access is denied, verify Jira administrator permission and issue browse access. A second administrator has a separate private registry.
- If totals differ, check actual UTC start times, duration, issue keys, expiry, visibility and time-tracking configuration. Retry after transient read failures. A successful read cannot reveal restricted logs.
- If Configure is missing, check Connected Apps and the site selected during installation. If CSV does not download, reload the page, load the saved decision and view the snapshot again. Check browser download permissions.
- To clean up, use Delete audit or Delete record and confirm. Deleting a record also deletes its history. These actions leave Jira issues and worklogs unchanged. Remove the synthetic Jira issues separately if desired.

For help, use [ClosureGuard support](https://github.com/appym005/ClosureGuard-Judge-Guide/issues). Read the [privacy notice](https://github.com/appym005/ClosureGuard-Judge-Guide/blob/main/PRIVACY.md) before installing.
