---
name: my-golf-stats
description: Review the signed-in player's own rounds, scores and scoring trends. Use for a recent scorecard, scoring average or best round.
---

For recent rounds, call `my_rounds` with a small limit. If the user asks for older rounds, pass the returned `next` cursor as `before`. For a single scorecard, call `round_detail` with the round identifier returned by `my_rounds`. For scoring averages, complete-card trends and results by course, use `my_stats`.

On `plan_required`, explain that personal round and stats access is a ParHard Plus feature and offer public course research when it helps with the request. On `scope_missing`, ask the player to reconnect and grant the relevant read permission. If the tool is absent, explain that the connection does not expose personal data and ask the player to check access before drawing conclusions about their plan.

Report the period and number of rounds actually covered. Distinguish incomplete scorecards from counting rounds. Use the player's own gross strokes and score to par. Report putts, fairways and greens only when recorded. Never estimate a handicap or infer another player's scores.
