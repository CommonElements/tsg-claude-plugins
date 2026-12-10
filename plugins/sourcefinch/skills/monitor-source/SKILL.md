---
name: monitor-source
description: Start monitoring a public web page, feed or dataset with SourceFinch. Use when the user wants to track a public source over time, get notified when it changes, or turn a page into structured records — "monitor X", "watch this page for changes", "track the FDA recalls list".
---

# Monitor a public web source with SourceFinch

Use the bundled SourceFinch tools to turn one public page, feed or API into a monitored source. If the tools are unavailable, explain that the connector must be connected in Claude before you can inspect the catalog.

1. **Find one useful starting point.** Call `search_catalog` with the topic. If a Verified source fits, call `get_catalog_source` for fields, reliability and documented usage rights. Use `get_catalog_sample` when the user wants to see up to five representative records. Preserve returned attribution and explain any withheld values without trying another route to expose them. Show the catalog page from the tool result, what the source can answer and what a first check would establish.
2. **Check the workspace before a write.** Call `get_usage` for the effective plan, trial end, source capacity, run allowance and schedule limits. `whoami` can establish the workspace and scopes but cannot establish quotas. If usage is unavailable, keep the interaction at discovery. If a limit would block the workflow, offer a supported schedule or point the user to the **plan-monitoring** skill before setup.
3. **Confirm the rights.** Usage rights are documented provenance and terms at capture time, not legal advice. Ask the user to confirm they have the right to collect this data before you create anything. Never set `rights: true` on their behalf without that confirmation.
4. **Confirm the source and cadence, then create the monitor.**
   - For a catalog source, call `monitor_catalog_source` with the `slug` and `rights: true` (and an optional `name` and `schedule`). This pins the Verified recipe version and its usage rights. If that tool isn't available, call `create_source` with the `create_source_args` from `get_catalog_source`.
   - For a URL that isn't in the catalog, call `preview_source` with the URL first. It fetches one sample (robots.txt first), creates nothing and uses no run, and returns the records it found with a proposed recipe, record key and sample rows, plus any feed or API that carries the same data (usually the better source). Show the user the sample rows. Then call `create_source` with the returned `create_source_args` plus `rights: true` once they have confirmed their right to collect it; keep `dry_run: true` for a first validation and call it again without. If `preview_source` isn't available, use `create_source` with `dry_run: true` and adjust selectors until the preview is right.
5. **Take the baseline.** Offer an immediate baseline check, noting that it uses a run if successful. Once authorized, call `run_source` with the created `source_id` and `wait_seconds: 60`. If the result is still queued or running, report the pending status and use `get_run` with the returned run ID for progress. A timeout is not a reason to create another monitor or queue another run. For a completed baseline, report the status, validation findings and any record count returned. A degraded run can contain held results and needs human review.
6. **Confirm the next check.** Read the saved schedule and use the actual value. Make a later schedule change through `update_source` only if requested and supported by the plan.
7. **Stopping or removing a monitor.** `pause_source` stops the schedule and keeps everything. `delete_source` removes the source (it needs `confirm: true`, so ask the user first): it can be brought back with `restore_source` for 14 days, and its records and evidence are removed after the plan's retention period.
8. Finish with what happens next: when the next check runs, and that `/sourcefinch:status` or the **review-changes** skill shows what changed.

Rules: SourceFinch respects robots.txt and never bypasses logins, paywalls or bot challenges, whoever asks. Don't suggest workarounds. Runs count against the plan; failed runs are free.
