---
name: plan-monitoring
description: Estimate how many SourceFinch runs a monitoring schedule will need and check whether the current plan or trial can support it. Use for trial reviews, quota questions, paused schedules, and deciding whether more frequent or broader monitoring is worth paying for.
---

# Plan monitoring in SourceFinch

1. Ask about the sources, required freshness and evidence retention if the user has not supplied them. For an existing workspace, use `find_sources` and `describe_source` when a saved schedule or source status matters. Avoid assuming every listed source runs on a schedule.
2. Call `get_usage`. Report the effective plan, subscription status if present, active trial end if present, source capacity and runs used against the allowance. Use the returned schedule and retention limits when present. If the tool is unavailable, offer only an estimate from the user's stated schedule and explain that workspace eligibility is unknown.
3. Estimate scheduled runs as the number of active sources at each cadence multiplied by the checks per month for that cadence. State the month length or billing period used. Add any expected manual checks separately. Compare a full month's expected use to the monthly allowance. Use the reported scheduled and manual ceilings only for the respective workload. Don't promise capacity after a trial from the temporary plan limits.
4. If the intended workflow fits, recommend only the cadence the user needs. If a measured capacity, retention or cadence requirement exceeds the current plan, show the size of the gap and any smaller workable scope. If the user wants pricing or needs capacity beyond that scope, share the `upgrade_url` returned by SourceFinch. Describe the capability to compare on the pricing page. Take prices and purchase terms from checkout.
5. End with one concrete action the user can choose. For discovery, suggest checking one catalog sample. For an existing monitor, suggest reviewing its last successful run or inspecting an available evidence export. This workflow reads account data and offers choices. It does not change schedules, start trials or buy a subscription.
